# gitlayout 设计基础（v0）：方向、约束、与三大决策

> 状态：**讨论中**，非定稿。本文档记录 D+E 路线的初步设计推论，作为后续原型与决策的起点。
> 起草日期：2026-05
> 前置阅读：[01-prior-art-survey.md](./01-prior-art-survey.md)

---

## 1. 方向倾向：D + E（探索中，未定稿）

经过对六条路线的调研（见 01 调研报告），本项目当前**倾向探索 D + E** 方向：

- **D**：commit 操作而不是状态（op-log / event sourcing，未来可向 CRDT 演化）
- **E**：KLayout 风格的几何级 XOR diff，作为验证层

> **注**：D + E 是当前的探索方向，**不是已锁定的最终决议**。如果设计深入后发现根本性障碍，或其他路线（A、B、C）的某些做法更契合实际需求，仍可调整。本文以下讨论以"假设走 D + E"的视角推进，但每条结论都允许被推翻。

**核心价值（如果走 D + E）**：每一个 git commit 是**一次有语义的版图操作**，回退是干净精确的（不是 binary blob 的回滚，而是 op log 的回放）。

**为什么倾向 D+E 而非 A+E**：A 把版图源从 GDS 换成代码，让 commit 历史等价于"代码历史"。这虽然立刻可用，但**操作的载体不是一等公民**，而是源代码改动的副产物。D 把"操作"作为版本控制的原语本身——这正是这个项目想探索的价值。

**时间预期（若走到底）**：1 年以上，作为独立工具来做。承认目前没有现成开源 IC layout op-log 系统，**造它本身就是探索的价值**。

---

## 2. 关键使用场景（架构的决定性约束）

这一节看起来"只是用例"，但它实际上把 D 的最大工程难点直接消解了——必须放在所有设计决策之前。

### 2.1 用户描述的场景

> 很多时候，有一个非常庞大的版图文件，然后频繁做极少的修改。修改可能是通过代码产生的，也可能是通过 Virtuoso 手动修改的。

三个特征：
1. **大底盘**：基线 GDS 可能几十 MB 到 GB 级
2. **小增量**：单次修改通常涉及很少的 cell / 形状
3. **来源异质**：编辑可能来自代码（gdsfactory、SKILL 脚本）或 GUI（Virtuoso、KLayout）

### 2.2 这意味着什么

D 路线最大的工程障碍原本是 **"如何在编辑发生的瞬间拦截到 op"**——需要给 KLayout 写插件、给 Virtuoso 写 SKILL hook（且 SKILL 是封闭的）。这个问题让 D 看起来像 1–2 年的"造轮子"项目。

但如果场景是"大底盘 + 小增量 + 来源异质"，**我们不需要实时拦截**：可以让用户继续用任何工具编辑、产出 GDS，由我们的工具**事后**比较两份 GDS、计算出最小 op 序列、再提交到 git。

这就是下一节要展开的架构推论。

---

## 3. 架构推论：Snapshot-Diff（而非 Real-time Interception）

### 3.1 两条架构路径对比

| 维度 | 实时拦截 | Snapshot-Diff |
|---|---|---|
| op 来源 | 编辑器内的每一次鼠标动作 | 两份 GDS 之间的差异 |
| Virtuoso 支持 | 几乎不可能（SKILL 封闭） | ✅ 任何能写出 GDS 的工具都行 |
| KLayout 支持 | 需要写 undo stack 插件 | ✅ 直接拿 GDS |
| 代码生成支持 | 需要在生成器里埋点 | ✅ 编译产物比较即可 |
| 工具开发成本 | 高（每个编辑器都要适配） | 中（只要写一个 GDS-to-GDS 提取器） |
| op 颗粒度 | 等同于编辑器的 undo 单元 | **由提取算法决定**（可设计） |
| 协同编辑（CRDT） | 天然契合 | 需要额外设计（推迟到 Phase 2+） |
| 实时性 | 真实时 | 准实时（保存 → 提取 → 提交） |

### 3.2 决策

**v1 走 Snapshot-Diff。** 实时拦截作为 Phase 2+ 的可选增强，不进 v1 范围。

### 3.3 由此而来的工作流（**用户手动驱动，不自动追踪**）

**核心 UX 原则**：本工具的提交节奏完全由用户手动控制，**不在编辑器里自动记录每一次操作**——那会产生远超用户心智负担的 op 量。模仿 git 的 `add` / `commit` 模型：

- **编辑期**：用户在 Virtuoso / KLayout / 代码里自由编辑，产生 `working.gds`。期间想撤几次、改几次、试几次，都不会被工具察觉，更不会被记录。
- **决定提交时**：用户主动跑 `gitlayout add` / `gitlayout commit`，把"从上次提交到现在"的累积 delta 作为一次有意义的语义变更纳入历史。
- **commit 颗粒度由用户决定**：用户可以一次大改一次提交，也可以拆成多次保存+多次提交——但每一次 commit 都是用户深思熟虑后的"一个 change"。

```
[baseline.gds] ← 仓库里 LFS 存一份基线
       ↓
[用户编辑] (Virtuoso / KLayout / Python 任选；自由编辑、不被监视)
       ↓
[working.gds] ← 当前工作树状态，可能编辑了 N 次
       ↓
gitlayout add [<scope>]    ← 用户主动决定：暂存当前 delta（全部 / 指定 cell）
       ↓
gitlayout status            ← 查看 staged / unstaged 的语义变更
       ↓
gitlayout commit -m "..."   ← 用户主动提交
       │
       ├─ 1. delta extractor: HEAD-state vs staged.gds → ops
       ├─ 2. write ops to ops/NNNN.jsonl
       ├─ 3. (E) verify: replay(HEAD + ops) XOR staged.gds == ∅
       ├─ 4. git add ops/NNNN.jsonl + meta updates
       └─ 5. git commit
```

CLI 模仿 git，覆盖核心动词：

```
gitlayout init <baseline.gds>      # 初始化仓库
gitlayout status                   # 显示 staged / unstaged 的语义变更
gitlayout diff [--staged]          # 显示 op 级 diff
gitlayout add [path|cell]          # 暂存（颗粒度见 §4.4）
gitlayout reset [path|cell]        # 取消暂存
gitlayout commit -m "..."          # 提交已暂存的 ops
gitlayout log                      # 看 op 历史
gitlayout checkout <commit>        # 回退（replay 到指定 commit）
gitlayout xor <commit-a> <commit-b>  # 几何 XOR diff（E 路线）
```

提取算法本身是后面 §5 的核心研究问题。

### 3.4 这条架构换来什么、放弃什么

**换来**：
- 工具无关：所有现有 EDA 流程不需要改一行
- 立刻可用：第一阶段不必动用户的编辑器
- v1 可以聚焦在"提取 + replay + 验证"的闭环
- 用户视角下，D 看起来"已经能用"，而不是一个永远在路上的研究项目

**放弃**：
- 失去"鼠标级"的真实操作流（用户拖一根线 1nm 的物理操作不会出现在 log 里——只会出现"线段 X 的某顶点位移 1nm"这个数学等价的 op）
- 多人实时协同推迟（CRDT 是 Phase 2+ 的事）
- op 词表受"提取器能识别的模式"限制（不能识别的 fallback 为低级 add/delete）

这些妥协对核心价值（每个 commit 是语义操作、回退干净）几乎没影响。

---

## 4. 四大基础决策

下面四个决策互相耦合，但必须先各自论清。其他细节（编辑器、CRDT、IO 边角）等这几个定了再展开。前三个是数据模型与存储；第四个是用户在手动驱动模型下的交互颗粒度。

---

### 4.1 Op 词表（颗粒度）

**问题**：每一个 op 是什么？粒度越细 log 越大、可读性越差；粒度越粗 replay 越难、提取越难。

#### 候选层级

| 层级 | 例子 | 优 | 劣 |
|---|---|---|---|
| **顶点级** | `move_vertex(shape_id, vert_idx, dxy)` | 极细，能 replay 任意几何变化 | log 爆炸；review 看不出意图 |
| **图形级** | `add_polygon`, `move_shape`, `delete_shape`, `change_layer` | 通常的"图元"语义；提取器能稳定识别 | flatten / 大批量 array 要拆很多步 |
| **结构级** | `add_instance`, `move_instance`, `replace_cell_ref` | 命中"对 cell 引用层"的高频操作 | 对单 cell 内部图形改动无能为力 |
| **意图级** | `create_via_array(rows, cols, pitch)` | 一行 commit 抓住设计意图 | 词表会爆炸；要为每种 PCell 定义；提取器需要模式识别 |

#### 倾向：分层混合词表

- **底层**（必须、有限闭集）：图形级 + 结构级，约 10–15 个 op，覆盖 GDS 几何模型的全集，保证 replay 完备性
- **上层**（可选、开放集）：意图级 macro op，定义为"底层 op 的命名序列"——提取器能识别就用，不识别就 fallback 到底层

底层候选清单（v0 草案）：

```
# 形状层
add_shape(cell, layer, datatype, geom)             # geom = polygon | path | box | text
delete_shape(cell, shape_id)
move_shape(cell, shape_id, dxy)
transform_shape(cell, shape_id, matrix)
change_shape_layer(cell, shape_id, layer, datatype)
modify_polygon(cell, shape_id, new_points)         # 顶点改变多时退化为这个

# 结构层
add_cell(cell_name)
delete_cell(cell_name)
rename_cell(old_name, new_name)
add_instance(parent_cell, child_cell, xy, transform, name?)
delete_instance(parent_cell, instance_id)
move_instance(parent_cell, instance_id, dxy)
transform_instance(parent_cell, instance_id, matrix)

# 整体（仅 baseline 时使用）
big_bang(baseline_blob_ref)
```

上层 macro op 留待 v0 之后扩展，例子：
- `create_via_array(parent, child_cell, rows, cols, pitch_xy)` ≡ N×M 个 `add_instance`
- `route_wire(cell, layer, points, width)` ≡ 一个 `add_shape` with path geom（也可以是底层的特化）
- `swap_cell(parent, instance_id, new_cell)` ≡ delete + add

#### 关键开放问题

- 词表演化：v0.3 加了一个 macro op，老仓库里 v0.2 时代的 commit 怎么办？→ 必须保证向后兼容，永远能 fallback 到底层重放
- 顶点级编辑（极细微的几何调整）：用 `modify_polygon` 整体替换还是单独建顶点级 op？倾向用前者，因为 IC 版图很少做单顶点拖拽
- 文本（label）单独算图形级还是单独类别？倾向并入 `add_shape` 的 geom 类型

---

### 4.2 稳定 ID 系统

**问题**：op 必须引用对象（cell / instance / shape）。如果 ID 不稳定，对象一改名/重排序，全部历史 op 失效。在 snapshot-diff 架构下尤为严峻——我们没有"编辑过程"，只能从两份 GDS 倒推 ID。

#### 三层对象的 ID 策略（候选）

**Cell 层**

GDSII 里 cell 已有名字，但名字可改。候选：
- (a) 用 cell 名作 ID，重命名走 `rename_cell` op 显式声明
- (b) 给每个 cell 分配一个 UUID，存在 sidecar metadata 里
- (c) 对 cell 内容做规范化哈希作 ID（重命名 = 哈希不变 = 自动识别）

倾向：**(a) + (c) 混合**——名字作主 ID（人类可读、Virtuoso 等工具天然认名字），同时维护内容哈希作为"重命名检测"的辅助信号。提取器看到一个新名字 cell 的内容哈希等于一个消失名字 cell 的哈希 → 推断为 `rename_cell`。

**Instance 层（cell 内的 SREF/AREF）**

GDSII 里 instance **没有**显式 ID。这是最棘手的一层。候选：
- (a) 按 (child_cell_name, x, y, transform) 元组当 ID——但移动一个 instance 元组就变了
- (b) 在 sidecar 里给每个 instance 编 UUID（要求第一次 ingest baseline 时建立）
- (c) 用稳定哈希：`hash(parent_cell, child_cell, ordinal_in_parent)` —— 但 ordinal 不稳定
- (d) **位置-内容指纹**：对 baseline 提取每个 instance 的 (child_cell, position, transform) 作为初始 ID；后续提取器用最近邻匹配做 ID 维持（移动的 instance 仍然是同一个 ID）

倾向：**(b) + (d)**——sidecar 维护 UUID（写在仓库里），提取器靠 (d) 的位置-内容指纹做"哪个 UUID 对应到新 GDS 里的哪个 instance"的对齐。一旦对齐失败（找不到匹配），fallback 为 `delete_instance` + `add_instance`。

**Shape 层（cell 内的几何图形）**

数量最多、ID 问题最棘手。候选：
- (a) sidecar UUID（数量太大，几十 GB sidecar 不现实）
- (b) **不维护稳定 shape ID**——把 shape 视为"无身份的几何"，提取器靠几何匹配启发式直接产出 op：相似几何 + 小位移 → `move_shape`；几何变化大 → `delete + add`
- (c) 局部 ID：cell 内 shape 编号（cell 编辑时维护）

倾向：**(b)**。不强行维护 shape 持久 ID，靠提取器的启发式合成 op。这降低 sidecar 复杂度，代价是 shape 重命名/精确身份追踪不可能（但 IC 版图工作流里也很少需要）。

#### 关键开放问题

- Sidecar metadata 文件结构（cells UUID、instances UUID 表）的存储格式与提交节奏
- 多人协作时 UUID 冲突（推迟到 CRDT 阶段）
- 大型 array（AREF）展开后能否保持元素级 ID？倾向把整个 array 当一个 instance，不展开

---

### 4.3 存储格式与 git 集成

**问题**：op log 怎么落到 git 里？baseline 怎么存？sidecar 怎么存？git commit 的边界是什么？

#### 仓库结构（v0 提案）

```
mychip/
├── baseline/
│   └── chip.gds                      # LFS 存，只在仓库初始化时存一次
├── ops/
│   ├── 0001-init.jsonl                # big_bang op 指向 baseline blob hash
│   ├── 0002-add-decap.jsonl           # 一次保存 → 一个文件
│   ├── 0003-fix-via-overlap.jsonl
│   └── ...
├── meta/
│   ├── cells.yaml                     # cell name ↔ UUID
│   └── instances.yaml                 # instance UUID 表（按 cell 分文件）
├── snapshots/                         # 可选：周期性 snapshot 加速 replay
│   └── 0050-snapshot.gds              # LFS
└── .gitlayout/
    ├── config.yaml                    # op 词表版本、提取器配置
    └── lockfile                       # 当前 head op 序号
```

#### 三个具体决策

**(a) op 文件格式：JSONL（v0 锁定）**

每行一个 op，JSON 编码。理由：
- 人可读（`git log -p ops/` 直接有意义）
- grep / jq 等工具可用
- diff 友好
- 不依赖二进制 CRDT 库

```jsonl
{"op": "move_instance", "parent": "top", "instance": "u_alu_0", "dxy": [0, -200], "ts": "2026-05-08T11:23Z", "author": "yifei"}
{"op": "add_shape", "cell": "decap_cell", "layer": [70, 0], "geom": {"type": "polygon", "points": [[0,0],[1000,0],[1000,500],[0,500]]}, "ts": "..."}
```

未来如有协同需求，可以在 JSONL 之上叠 CRDT 层（仍向 git 提交 JSONL）。

**(b) commit 边界：一次"保存"= 一个 op 文件 = 一个 git commit**

不要"每个 op 一个 commit"（commit 数会爆，git 也撑不住）。也不要"多次保存合一个 commit"（破坏增量语义）。

每次 `gitlayout commit edited.gds`：
1. 提取出本次 delta 的所有 op，写成一个新文件 `ops/NNNN-<auto-summary>.jsonl`
2. 文件可能是几十行 op
3. git commit 这一个文件
4. commit message 自动生成：`feat: NNN ops on cells [a, b, c]`

git history 仍然是"每次保存一个 commit"，但**每个 commit 内部已经是语义化 op 序列**，`git log -p` 看到的就是 op 列表。

**(c) baseline 与 snapshot 用 LFS，op 走普通 git**

- `baseline/*.gds` → LFS（大文件，少变化）
- `snapshots/*.gds` → LFS（周期 snapshot，加速 replay）
- `ops/*.jsonl` → 普通 git（小文本，频繁变化）
- `meta/*.yaml` → 普通 git

`.gitattributes`:
```
baseline/*.gds  filter=lfs diff=lfs merge=lfs -text
snapshots/*.gds filter=lfs diff=lfs merge=lfs -text
ops/*.jsonl     text diff
meta/*.yaml     text diff
```

#### 关键开放问题

- snapshot 频率（每 N 次 commit？还是当 op 数累计超阈值？）
- baseline 替换策略：当 design 演化到面目全非时，要不要"重新基线"？
- ops 文件命名包含序号还是只用 git topology？序号便于人类阅读，但和 git 分支模型有摩擦——倾向加序号但允许 rebase 时重排

---

---

### 4.4 Staging 颗粒度（用户手动 add/commit 模型下的关键决策）

**问题**：用户产生了一个 `working.gds`，它相对 HEAD 包含 N 个语义变更（move、add、delete……）。`gitlayout add` 应当让用户**以什么颗粒度**选择"这次提交我要包含哪些变更"？

#### 候选模型

**模型 A：全有或全无**

```
gitlayout add               # 暂存当前 GDS 与 HEAD 的全部 delta
gitlayout commit -m "..."
```

最简单。等价于 `git add .` + `git commit`。但失去了"分多次提交不同改动"的能力——一旦工作树有 5 个不相关的改动，无法分别成 5 个 commit。

**模型 B：按 cell 分组**

```
gitlayout status            # 列出 staged / unstaged 的变更，按 cell 分组
gitlayout add cell:inv_x1   # 暂存 inv_x1 内的所有变更
gitlayout add cell:nand2    # 再暂存一个
gitlayout commit -m "shrink inv_x1 + retime nand2"
```

颗粒度天然——版图工作里 cell 通常对应一个逻辑改动单位。实现也容易：cell 已经是 GDS 的天然边界。

**模型 C：按 op 单选（git add -p 风格）**

```
gitlayout status            # 列出所有提取出的 ops
gitlayout add op-3 op-7     # 选择性暂存
gitlayout commit
```

最贴近 `git add -p`，灵活度最高。但实现极难：要求"暂存这些 op、不暂存那些 op"产生的中间状态必须几何自洽（一个 `move_shape` op 不能和它依赖的 `add_shape` op 分离暂存）。还要解决"未暂存的改动怎么保留在工作树"的问题——可能需要维护两份"虚拟" GDS（HEAD+staged 与 HEAD+all），跑两次 replay。

**模型 D：分层组合（B + C）**

- 默认按 cell 暂存（模型 B）
- 高级用户可用 `gitlayout add --interactive` 进入 op 级别交互（模型 C）

最完整，但实现成本最高。

#### 倾向

**v0 起步走模型 B（按 cell）**——它给到 90% 实用性、与版图心智模型高度契合、实现复杂度可控。模型 C 留给 v1+ 当增强；模型 A 太弱不考虑。

#### 配套的 CLI 设计

```
gitlayout status
# Working tree changes (vs HEAD):
#   modified cell:  top         (12 ops: 3 move_instance, 1 add_shape, ...)
#   modified cell:  inv_x1      (5 ops:  modify_polygon ×5)
#   added cell:     decap_v2    (1 op:   add_cell + 47 add_shape)
# Staged for next commit:
#   (none)

gitlayout add cell:inv_x1
gitlayout status
# Staged for next commit:
#   modified cell:  inv_x1      (5 ops)
# Working tree changes (vs HEAD+staged):
#   modified cell:  top         (12 ops)
#   added cell:     decap_v2    (1 op)

gitlayout commit -m "tighten inv_x1 active region"
# [main abc1234] tighten inv_x1 active region
#  5 ops in 1 cell, geometry verified by XOR

gitlayout status
# Working tree changes (vs HEAD):
#   modified cell:  top         (12 ops)
#   added cell:     decap_v2    (1 op)
```

#### 关键开放问题

- 如果用户暂存了 cell A 的改动但 cell A 引用的 cell B 也有未暂存的改动 → 是否阻止提交？倾向：警告但允许（让用户判断），同时 E（XOR）会兜底证明 commit 后的 GDS 自洽
- `gitlayout add --all` 与 `gitlayout add cell:*` 的关系
- `gitlayout reset cell:foo` 的语义：取消暂存而已，不动工作树
- 工作树本身的状态怎么定义？倾向：working.gds 是"用户当前编辑产物"的物理存在；HEAD+staged 是"虚拟"状态，需要时 replay 出来供比较；不在仓库里物理保存

---

## 5. 关键算法：Delta 提取器

snapshot-diff 架构把整个项目的"研究"重量集中到了这一个组件上。它要回答：

> 给定 GDS_A 和 GDS_B（B 是 A 的小增量编辑），输出一个最小、可读的 op 序列，使 replay(A, ops) ≡ B（XOR == ∅）。

### 5.1 输入输出

```
fn extract_delta(
    a: GDS,
    b: GDS,
    a_meta: Sidecar,                   // 含 cells/instances UUID 表
) -> (ops: Vec<Op>, b_meta: Sidecar)   // 同时维护 b 的新 sidecar
```

### 5.2 算法骨架（候选）

**Stage 1：Cell 级 diff（廉价）**
- 对 a 和 b 的每个 cell 计算结构哈希（layer 集合、shape 数量、bbox、子 cell 引用）
- 哈希一致的 cell 直接跳过
- 哈希不一致 → 进入 Stage 2

**Stage 2：Cell 内 instance + shape 匹配**
- 用 KLayout `LayoutDiff` API 拿到逐 shape 的 diff（A-only、B-only、common）
- 对 A-only 和 B-only 列表做几何匹配：
  - 同 layer + 几何相似（IoU > 阈值）+ 小位移 → `move_shape`
  - 同 layer + 几何相似（点数变化 < 阈值）+ 大位移或形状微变 → `transform_shape` / `modify_polygon`
  - 不匹配 → `delete_shape` + `add_shape`
- instance 走相同思路，但匹配键是 (child_cell_uuid, position)

**Stage 3：宏 op 提升（可选，v0 之后）**
- 检测连续 op 序列是否匹配某个 macro 模板（如 N 个均匀分布的 `add_instance` → `create_via_array`）
- 匹配则替换；不匹配则保留底层 op

**Stage 4：验证（E 在这里登场）**
- replay(GDS_A, ops) → GDS_A'
- strmxor(GDS_A', GDS_B) 必须为空
- 不为空 → 提取器有 bug 或词表覆盖不全 → 拒绝提交，让用户介入

### 5.3 关键开放问题

- 几何相似度阈值怎么定？需要经验数据
- 大型 array（数百万 instance）的匹配复杂度——必须能 O(n log n) 或更好
- 跨 cell 的"剪切粘贴"识别——v0 不做，fallback 到 delete+add
- 用户介入接口：当提取器报告"无法生成最小 op 序列"时，UI 长什么样？v0 直接报错由用户检查；v1+ 可以做交互辅助

### 5.4 起步策略

第一版**只支持图形级 + 结构级底层 op，不做 macro 提升，不做精确 move 识别**——所有 diff 都展开成 delete + add。然后逐步加：
1. 简单几何匹配（move_shape / move_instance）
2. modify_polygon（顶点小变）
3. rename_cell（哈希匹配）
4. macro op 提升

每加一层，提取出的 op 序列就更紧凑、更"语义化"。但 v0 即使全是 delete+add，replay 与回退**已经完全可用**——它只是 commit message 不那么好读。

---

## 6. E 的位置：验证而非版本控制

E（KLayout XOR）在本架构里是**断言层**，不参与版本控制本身：

- **commit 时**：`replay(baseline + ops) XOR claimed_edited.gds == ∅` —— 否则拒绝提交
- **CI/PR 时**：每个 PR 跑可视化 XOR 给 review artifact
- **回退时**：用户可对 `replay(target_commit)` vs 当前 working tree 跑 XOR 看几何差异

E 不是可选的——它是 D 正确性的唯一外部判据。一旦提取器有 bug 或词表覆盖不全导致 op 序列不能完美 replay，**只有 E 能在合并代码进 main 前发现**。

---

## 7. 留待后续的事（不在 v0 范围）

- **CRDT 合并**：两条分支并行编辑同一个 cell 时如何自动合并（路线 D 的远期形态）
- **实时拦截**：KLayout 插件 hook undo stack，实时产生 op，用户保存动作即提交
- **Web 编辑器**：自研 GUI 用 op-log 作 native data model
- **Macro op 库**：跨项目共享意图级词表（如 `add_decap_array`、`add_ESD_protection`）
- **多人协同（实时）**：Yjs/Automerge 包住 op 流
- **Branching 工作流的几何语义**：分支合并时不仅文本合并 op，还要做几何复检

这些都是值得做的，但**只有等核心闭环（提取 → 存储 → replay → 验证）跑通了才有意义**。

---

## 8. Phase 划分（粗略）

| Phase | 范围 | 验收 | 估时 |
|---|---|---|---|
| **0** | 设计文档（本文）+ 关键决策对齐 | 用户与作者对三大决策达成共识 | — |
| **1** | 最小闭环 prototype：底层 op 词表（10 个）、JSONL 存储、Cell 哈希 + delete/add 提取、replay、E 验证 | 跑通"baseline → 编辑 → commit → checkout 历史 → XOR pass" | 2–3 月 |
| **2** | 提取器升级：几何匹配（move/modify）、cell rename 识别、sidecar UUID | 一次"移动 1 个 instance"产出 1 行 `move_instance` op，而不是 delete+add | 2–3 月 |
| **3** | Macro op 框架 + via_array / route_wire 等首批 macro | commit message 看起来像设计意图而非低级图元 | 2–3 月 |
| **4** | KLayout / Virtuoso 集成插件（保存即提交、内置 viewer） | 用户工作流不用离开 EDA 工具 | 3–6 月 |
| **5+** | 实时拦截 / CRDT / Web 编辑器 / 协同 | 远期 | 6 月+ |

总计 v1（Phase 1–4）大致 9–15 个月，符合"1 年以上"的预期。

---

## 9. 当前未决，需要继续讨论的事

1. **方向本身是否走 D + E**（§1）——目前是倾向，不是定论；如果在下面任何一项卡住，仍可重评估
2. **Op 词表的最终底层清单**（§4.1）——上面给了 v0 草案，需要逐个 op 推敲是否冗余/缺失
3. **Instance ID 方案的最终选择**（§4.2）——倾向 UUID + sidecar，但 sidecar 的并发更新问题没想清楚
4. **Staging 颗粒度模型**（§4.4）——倾向按 cell（模型 B），但需要与你确认是否够用
5. **Snapshot 频率与 baseline 重置策略**（§4.3）——纯研究问题，可以先 punt 给 v0 经验
6. **Macro op 的扩展机制**（§4.1）——是 plugin 式还是配置式？v0 之后再定
7. **几何相似度阈值的来源**（§5.3）——需要真实 layout 样本来标定，建议 Phase 1 prototype 后再固化

---

*下一步建议：在 Phase 0 阶段，针对 §4.1 的底层 op 词表与 §4.2 的 instance ID 方案分别开专题讨论，敲定后再进入 Phase 1 prototype。*
