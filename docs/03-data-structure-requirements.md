# gitlayout 数据结构需求收集（v0，进行中）

> 本文档记录 2026-05-23 起的需求收集对话，逐条捕获用户给出的需求、应用场景，以及为支撑这些需求所做的 gap 分析与 scope 决策。
>
> 状态：**进行中**，未完成。已收集到的需求与决策可以作为后续设计输入；尚未列出的需求与未裁决的 gap 不应提前假设答案。
>
> 与已有文档的关系：本轮讨论的"AI 驱动闭环"定位是更根本的视角，会反作用到 `02-design-foundations.md` 里的若干决策（特别是 4.3 节的"单 LFS baseline + 周期 chip-snapshot"结构）。这些反作用在本文档第 7 节明确列出。

---

## 1. 文档定位

之前的设计（02）面向"人编辑 + git 版本化"。本轮需求收集把视角整体上移：**先设计 layout 的核心数据结构**，让 git 化、AI 访问、DRC/LVS/PEX 自动迭代等需求都从同一个数据结构自然导出，而不是在某条单一路线上加补丁。

由此引出本文档要做的事：

1. 把用户逐条列出的硬需求 + 应用场景 + 根本目的，按原话忠实记录
2. 把每条需求对"数据结构"施加的硬约束分析清楚
3. 把分析中浮现的、用户尚未表态的缺口（gap）汇总成清单
4. 把用户已经做出的 scope 决策记录下来（in scope / out of scope / 待裁决）

本文档**不**做的事：在用户表态前推方案选型、定接口、画架构图。这些留到需求阶段结束后另起文档。

---

## 2. 根本目的（用户 2026-05-23 表述）

> 这种 layout 的数据结构，是为了在 AI agent 控制下的 DRC / LVS / PEX 的自动化，包括一个正向的流程，也包括迭代修复的流程。通过 AI agent 自动迭代，能够不断优化 layout，最终实现我们的目标。

**重定调含义**：AI agent 是**主驱动者**，不是次要用户。前面所有需求（R1–R4 + S1）都从"人因需求"重新被解释为"AI agent 的运行环境需求"。

人在系统中的角色：
- 设定 GoalSpec（要达到的目标规约）
- 审核关键安全边界（受保护 cell 的修改、waiver 的 approval、deliverable 的最终签字）
- AI 闭环卡住 / infeasible 时介入

---

## 3. 硬需求（用户已显式列出 4 条）

### R1 大容量

> 支持大容量，比如对于 full chip 的 layout 文件，可能有好几百个 G 的大小。

**硬约束**：

| 维度 | 100 GB 级强制的事 |
|---|---|
| 加载 | 不能整体进内存，必须 lazy / paged / mmap |
| 存储 | **不能单文件**，必须分片（per-cell 或 per-tile） |
| 解析 | 不能要求全文件扫一遍（百 GB 单次 parse 即 5–10 分钟，禁不起交互） |
| 索引 | "某 cell 在哪儿"、"layer X 在 bbox Y 内的 shape" 必须 O(log N) 或 O(命中数) |
| 更新 | 改 1 个 shape 不能重写整个 100 GB；必须支持就地修改某个分片 |
| 去重 | 强制依赖层级 + cell 引用；可能还要 shape-level content hash dedup |
| 空间索引 | 每 cell × 每 layer 至少要有 R-tree / hierarchical bbox |

**直接判死了 02 文档里的两条决策**：
- `baseline/chip.gds` 作为单 LFS 大文件
- `snapshots/*.gds` 作为周期性整 chip snapshot

两者都必须从"一个文件"变成"一组分片文件"，且分片粒度在 cell 或更细。

### R2 快速访问查询

> 支持快速访问查询，候选的查询形式可以是 RAG 向量数据库、文本 grep、数据库或其他。比如用户想查询一个特定位置的 pattern，可以很快从这总共几百 G 的数据结构里找到。

**"特定位置的 pattern" 实际是两类不同查询**：

- (a) **空间点/范围查询**："这个坐标点上有什么 shape" → R-tree / quadtree 解决，技术成熟
- (b) **pattern 匹配 / 子图同构**："这个 pattern 在版图里别处出现在哪里" → 难得多，是 vector DB / RAG 可能真正有用的场景

**硬约束**：

1. **查询路径 ≠ 存储路径**：存储按 cell 分片，但查询经常按 layer / 按区域 / 按内容 → 必须有多种二级索引（空间、按 layer、按 cell name、可能的 content hash / embedding），与底层存储解耦
2. **索引可增量构建**：commit 来一个 op，索引就要能局部更新；不能"每次查询前重建"或"百 GB 全量重算"
3. **索引落盘策略**：百 GB layout 的空间索引 GB 级；这些索引不一定要进 git，可以放本地缓存按需重建。但 manifest（cell name → file 的总账）必须进 git
4. **查询接口必须分页 / cursor-based**：一个 layer 在 region 内可能命中几百万 shape，结果不能整块返回

### R3 CRUD 一等公民

> 用户可以很容易增加新的版图内容，修改版图内容，查询版图内容，删除版图的内容。

**硬约束**：

1. **不能是"归档型"数据结构**（如打包好的 GDS / OASIS），必须是"数据库型"，底层存储须**局部可变**（log-structured 如 LSM 或 page-based mmap），不能 stream-format
2. **CRUD 原语 = op 词表**：用户的每次增/改/查/删都应该天然映射到一条可 commit 的 op；op 词表**同时承担版本控制原语 + 用户/AI 的 CRUD API**
3. **modify 必须是第一类 op**：在百 GB 下 `modify_shape(id, new_geom)` 比 `delete + add` 便宜得多（前者只动一个空间索引条目）
4. **delete 是逻辑删除**：op-log 里 `delete_shape` 是一条 op，shape 的几何字节在历史里仍可访问；物理 GC 可选、异步、不由 delete 触发

### R4 任意版本回退

> 用户可以比较容易回退到上一个版本或某个特定的历史版本。类似 git 的功能，但 git 只是一个候选，不一定要用 git。

**硬约束**：

1. **版本控制是数据结构的内建一等概念**，不是外挂层
2. **Backend 可插拔**。最小接口：
   - `put(blob) → content_hash`
   - `get(content_hash) → blob`
   - `set_ref(name, version_hash)` / `get_ref(name) → version_hash`
   - 可选：`push/pull`、`gc(reachable_set)`
   
   任何能实现这四件事的东西都可以做 backend：本机文件系统、git、自建对象存储（S3/MinIO）、嵌入式 KV（LMDB/RocksDB）、SQL DB
3. **骨架是 Merkle DAG**，cell 为内容寻址的最小单位：
   - shape blob 按内容 hash
   - cell = "shape hash 列表 + metadata" 的 tree 对象，按内容 hash
   - chip manifest = "cell hash 列表" 的 tree 对象，按内容 hash
   - version (commit) = manifest hash + 父 version + 元信息
4. **回退是 O(1) 指针操作**，不是 O(commits) replay：每次 commit 必须物化新 manifest
5. **Op-log 不再是 state 的唯一真相**：与 manifest 并存——op-log 是人类可读 delta，manifest 是机器寻址 state
6. **Per-cell COW 是 R1+R3+R4 联合后的唯一可行路径**：整 chip COW（每次 commit 复制 100 GB）不可行
7. **"git" 作为产品命名的地位需重新审视**：可能借用 git 对象模型但自建 ref/transaction 层，git 仅作可选同步后端

---

## 4. 应用场景

### S1 DRC/LVS/PEX 迭代修复（用户 2026-05-23 给出）

> 对于这个 layout，我们可以很快进行 DRC 和 LVS 以及 PEX 的后续操作，然后如果 DRC 有报错，可以很快从 DRC 的 error log 信息定位到具体的 layout pattern，然后进行迭代修改。如果一次修改不成功，允许回退到修改前的版本。
>
> 对于 LVS，也有这样的需求。

把多条需求落地并坐实几个细节：

- **增量 hierarchical export**：cell content hash 直接当 hierarchical DRC 的 cache key（R4 Merkle DAG 的意外回报）；需要 `diff --cells` 接口告诉外部工具"哪些 cell 变了"
- **DRC error 反查**：world 坐标 → cell instance path → cell-local shape ID 是核心 UX；空间索引必须穿透 hierarchy 反推 transform matrix；**稳定 ID 必须是 path-style**（`top/sram/bitcell/inv_x1/poly#7`），UUID 在此场景下出局
- **验证结果是 version-attached first-class artifact**：DRC errors / LVS / PEX 网表都按 `(version_hash, tool_id, settings_hash) → result` 存进同一个 content-addressed backend；结果按 cell 切片，局部失效
- **局部 cherry-revert 是高频操作**：一个修复周期内可能尝试 5 次改、回退 3 次中的某 1 次；op-log 模式下"提取 commit 中关于 cell X 的 op 子集 + 取逆 + 应用到 HEAD"是必需能力

---

## 5. AI-first 框架带来的横向约束

由"AI 是主驱动者"重定调推出的、之前未显式列出的硬约束：

1. **MCP / tool-API 是一等公民**
   - schema 稳定可枚举（能在 system prompt 里列全）
   - 错误返回结构化、AI 能 recover（不是 stack trace）
   - 输出 bounded size + 分页

2. **延迟预算**
   - 每个工具调用要在几十–几百 ms 级
   - 反推：cell summary 预计算 + cache O(1) 读取；"cell 改没改"O(1)（content hash 直接比）；空间查询 O(命中数 + log N)

3. **沙盒 transaction**
   - `try_op(op) → preview_id`：不真正落 commit，只算"假设应用了会怎样"
   - `eval(preview_id) → metrics`：在 preview 状态上跑（局部）DRC
   - `commit(preview_id) / discard(preview_id)`：二选一
   - 数据结构需要原生支持 preview / staging 多版本并存，不只 HEAD + working tree 两个

4. **轻量并行 branch**
   - AI 多臂探索"分支 A 改 cell X / 分支 B 改 cell Y 看谁更优"
   - branch 是一个 ref + manifest，零拷贝

5. **目标规约 + version-attached metric 时间序列**
   - 让 AI 知道收敛方向
   - GoalSpec 是 first-class 版本化对象

6. **AI 动作的可审计性**
   - 每个 op 带 `agent_id / model_version / prompt_hash / rationale / pre_metrics / post_metrics`
   - 用于失败调试、训练数据、人工审核

7. **Bounded blast radius**
   - 受保护 cell（PDK IP / sign-off macro）默认 AI 只读
   - 写权限分层；超出范围要走"提权"通道
   - 每次 commit 自动跑轻量 sanity check

---

## 6. Gap 分析与裁决状态

由我提出的、用户需求里没显式覆盖的潜在缺口共 16 条（G1–G16）+ 3 条隐性 meta 决策（M1–M4）。用户正在逐条裁决。

### 已裁决（5 条）

#### G1 PDK 版本化 — **out of scope**
PDK 视为固定环境常量，不进数据结构、不版本化、不考虑 v1→v2 迁移。最多在 repo 配置里记 PDK 名/版本作 sanity check。验证结果缓存 key 不必带 PDK 维度。

#### G2 DRC/LVS waiver — **in scope，尽量支持**
- waiver 至少覆盖 rule / cell / instance-path / bbox 四类；pattern 与 per-error 为高级
- waiver 是 first-class 对象，按内容 hash 进 Merkle DAG，与 commit 一起版本化
- waiver 与 layout 版本耦合策略需双轨（`anchor_to_version` 与 `re_resolve` 共存）
- **AI 不能用 waiver 当逃生通道**：AI 创建的 waiver 默认 `tentative`，不计入自己的 reward，必须 approve 后才生效
- DRC 结果存 raw + effective 双视图，waiver 应用在查询时（不改写 raw）
- 自动翻译成工具原生 waiver 格式（Calibre SVRF 等）
- 目标函数从 `errors == 0` 改为 `errors_unwaived == 0`，waiver 数本身也是 metric

**待用户表态**：waiver 审批权机制（纯人工 / 规则自动 / AI 互审 / 组合）

#### G3 目标规约 — **纯合取式硬约束**
- 用户给的所有目标 AI 必须**全部满足**才算交付，没有权重 / 优先级 / 软目标
- `GoalSpec = AND[{metric, predicate, threshold}, ...]`，是 first-class 版本化对象
- 简化掉了多目标 tradeoff / Pareto / "够好就行"

**新增硬需求 infeasibility 处理**：
- AI 必须能检测"无解"并停止，不能死循环
- 不可行时输出可解释报告 + 失败轨迹 + 最接近的部分解（保留为 `refs/candidates/best_partial`）
- 用户可编辑 GoalSpec 松弛后续跑（GoalSpec 改动本身是一次 commit）
- 迭代内 reward 仍需连续（unmet 数 / 距离阈值）

**待用户表态**：infeasibility 判定准则（固定轮数 / 无改进窗口 / 在线人工终止 / 组合）

#### G4 多工具对账 — **两阶段模型**
- 迭代期用单组工具（DRC_a / LVS_a / PEX_a / SIM_a）
- 交付期生成标准 GDS 用独立第二组工具（DRC_b / LVS_b / PEX_b）做 cross-verify 出报告
- B 组**不参与**迭代反馈

**简化**：迭代期 verification 结果 key 不带 `tool_id`（恒为 A），AI reward 单源，waiver 只需 tool A 原生格式。

**新增硬需求**：
1. `refs/deliverables/*` 是新一类 ref，只有 GoalSpec 全满足才能产生
2. **"任意版本 → 无损 GDS 导出"成为系统级不变量**（百 GB 规模可慢但必须能完成 + round-trip 一致），需 CI 保护
3. cross-verification 报告作为 deliverable 的附属 artifact 进 backend
4. waiver 跨工具翻译是轻量需求（cell/path/bbox 天然跨工具，rule-name 需映射表，翻译失败的 waiver 不阻塞交付）
5. **tool B 的发现严格不进 AI 闭环**，人看 B 报告若想 fix 只能改 GoalSpec 或换 A=B 重跑

#### G5 schematic / 对手方数据 — **收窄至 analog flow + frozen schematic**

子裁决：
| # | 决策 |
|---|---|
| 5.1 | schematic 与 layout 同 repo |
| 5.2 | schematic 在 AI 迭代期假设不变，只迭代 layout |
| 5.3 | 每个 layout commit 隐式绑定 frozen schematic ref，commit 内不冗余存版本 |
| 5.4 | AI 只读 schematic |
| 5.5 | **只考虑 analog flow**，数字流程的 SDC/UPF/LEF/DEF/PnR 全部 out of scope |
| 5.6 | LVS 结果（含 net mapping、device mapping）作为 `(layout_version_hash, lvs_settings_hash) → {...}` 的 version-attached 报告，schematic_hash 不进 key |
| 5.x | **testbench**：AI 在 setup 阶段可写，iteration 阶段只读 |

**Analog scope 确认**带来的硬需求：
- SIM 在迭代闭环内
- GoalSpec 须支持 simulation-derived metric（gain / BW / noise / power / settling time / distortion 等）
- 数据结构必须存 testbench
- **PEX → SPICE 反馈链路是 analog 迭代的核心数据流**：layout 改 → PEX → post-layout SPICE → metric → AI，要可缓存可重放可分步

**Phase-aware 权限模型**（由 5.x 引出）：每类 first-class artifact 有自己的"AI 可写阶段"声明，状态位 / lock ref 控制；锁定是显式 commit 操作。可能将来抽象为通用机制（schematic / testbench / frozen cell 共用）。

**GoalSpec ↔ testbench 天然耦合**：testbench 是 GoalSpec metric 的测量手段，AI setup 阶段大部分工作是把 GoalSpec 翻译成 SPICE 测试代码。

**AI 不能用宽松 testbench 当逃生通道**：可能 testbench lock 需要人 review 或外部 sanity check（类似 waiver approval，未决）。

### 待裁决（G5 子项）

| # | 内容 |
|---|---|
| 5.7 | Schematic 支持哪些输入格式（CDB / xschem / SPICE / 自定义）。**建议**：canonical 格式选 SPICE netlist（CDL 风味），原始 schematic 源作为可选 opaque 伴生 blob。下游工具（LVS/PEX/SPICE）全吃 netlist，AI 友好（text）、git 友好（diff 可读）、跨工具源、天然 hierarchy（`.subckt`）映射 layout cell |
| 5.8 | 派生 netlist 的存储策略 — **若 5.7 采纳建议，此项自动解决**（canonical 即 netlist，无 derive 步骤） |
| 5.9 | Schematic 的初始导入工作流（CLI / 格式约束 / 与 baseline 同时初始化） |
| 5.10 | PEX → SPICE 链路里 post-layout netlist 是 first-class 存 artifact 还是 ephemeral |
| 5.11 | Schematic 内部 hierarchy 切分粒度 |
| 5.12 | Schematic ↔ layout 的 cell 对应关系（隐式名约定 vs 显式 mapping） |
| 5.13 | commit schema 给 `schematic_ref` 留扩展字段（默认填同值）— 需确认/否决 |
| 5.14 | "Phase-aware 权限模型"抽象成通用机制 vs 各自特例 |

### 未讨论（G6–G16，原始优先级）

#### 高优先级

| # | 内容 |
|---|---|
| **G6** | 重型工具的资源 / 预算感知 — DRC/LVS/PEX/SPICE 代价差几个数量级，AI 必须能查 cost model 才不会无脑调用烧 license。analog scope 确认后此项优先级上升 |

#### 中优先级

| # | 内容 |
|---|---|
| **G7** | 并发与一致性 — 多 AI agent / AI + 工具同时读写时的隔离级别（snapshot isolation / MVCC / 乐观锁） |
| **G8** | AI agent 自身的版本与可重放 — agent_id / model_version / prompt_template 进 commit metadata |
| **G9** | GC / 存储生命周期 — AI 大量试探产生的 unreachable blob 怎么清理 |
| **G10** | 外部 IP / sign-off macro 的 frozen 标记 — cell-level 权限模型；可能与 5.14 phase-aware 模型合并 |
| **G11** | Pcell / 生成式 cell 的特殊待遇 — AI 改参数 vs 改几何的区分 |

#### 低优先级

| # | 内容 |
|---|---|
| **G12** | 多 top-cell / 多 view 支持 |
| **G13** | 精度 / 单位 / DBU 处理 |
| **G14** | 灾难恢复 / bit rot 检测 |
| **G15** | AI 训练数据导出友好性（成功 trace → RL 训练集） |
| **G16** | Viewer 兼容（KLayout 能否直接打开我们的格式） |

### Meta 决策（隐性，待方案阶段处理）

| # | 内容 |
|---|---|
| **M1** | "git" 作为产品命名的地位 — 真用 git 做 backend，还是借用对象模型自建？R4 已把 git 降级为候选 |
| **M2** | cell 分片粒度（per-cell / per-cell + 内部 tile / pack by hierarchy） |
| **M3** | 输入形态（单 GDS / 分片 + manifest / 两种都要） |
| **M4** | 存储后端选型（git LFS / git + 对象存储 / 先 LFS 后留切换抽象） |

---

## 7. 本轮讨论对 02 文档的反作用

下列 02 文档（`02-design-foundations.md`）里已写的决定，被本轮需求**判死**或**显著修订**：

| 02 节 | 原决定 | 本轮判定 |
|---|---|---|
| 4.3 | `baseline/chip.gds` 作为单 LFS 大文件 | **判死**（R1）。baseline 必须是一组按 hash 寻址的 cell blob，由初始 manifest 索引 |
| 4.3 | `snapshots/*.gds` 周期性整 chip snapshot | **判死**（R1 + R4）。snapshot 必须是 per-cell 增量（Merkle 自带），不再需要"周期性整 chip 物化" |
| 4.3 | "git + LFS 是默认 backend" | **降级为候选**（R4）。backend 抽象可插拔，git 是选项之一 |
| 4.2 | sidecar UUID 作为 instance 稳定 ID | **判死**（S1）。DRC error 反查必须用 path-style ID（`top/sram/bitcell/poly#7`），UUID 退居 sidecar 内部或完全去除 |
| 4.1 | op 词表面向 replay 完备性设计（10–15 op） | **角色升级**（R3 + AI-first）。op 词表同时承担"版本控制原语 + 用户/AI 的 CRUD API + AI 的 action space"，按 RL 准则重新评估 |
| 1 | "方向：D + E（探索中）" | **本质仍成立**，但 D（op-log）的角色明确：op-log 不是 state 唯一真相，与 manifest（Merkle DAG）并存 |
| 3.4 | "snapshot-diff 架构换来什么、放弃什么"的权衡 | **基本仍成立**，但需补充"AI agent 是主驱动者"带来的新维度（延迟预算、沙盒 transaction、轻量 branch、可审计性、bounded blast radius） |

具体修订留到本文档需求收集完成后，统一在 02 上做一次 revision。

---

## 8. 接下来的事

1. 用户继续逐条裁决 G5 剩余子项 + G6–G16 + 已决项中残留的子问题（G2 审批权、G3 infeasibility 准则、5.7–5.14 等）
2. 需求收集完成后：基于本文档汇总写一份数据结构候选方案对比文档（对应 04），届时再处理 M1–M4
3. 方案选定后：修订 02 文档，把被本轮反作用判死/修改的决定一并更新
