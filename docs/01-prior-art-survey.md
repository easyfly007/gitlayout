# IC 版图增量提交 / Git 化工作流：调研报告

> 调研日期：2026-05
> 适用范围：IC（集成电路）版图（GDSII / OASIS）的版本控制与增量编辑
> 目标读者：本项目设计与决策参与者

## 0. 背景与方法

本仓库（gitlayout）的目的是探索一种方法——让 IC 版图文件能够**增量提交**、用 **git 跟踪历史**、**方便回退**。

挑战：GDSII / OASIS 是**二进制**且**层级化**的格式，标准 `git diff` 对它们几乎不可读；同时本项目假设的工作流是**混合**的：既有人在 EDA GUI（KLayout / Virtuoso / Magic）里手画，也有人用代码（gdsfactory / PHIDL 等）程序化生成。

调研把可能的解决路线归纳为六条独立但可组合的方向：

- **A**：code-as-layout —— 版图源是代码，GDS 是编译产物
- **A'**：把二进制 layout **导出**为结构化文本（YAML/JSON）再提交
- **B**：保留二进制，给 git 装 textconv + 自定义 diff driver
- **C**：按 cell / layer 拆文件，让 git 在文件粒度上有语义
- **D**：commit 操作而不是状态（op-log / CRDT / event sourcing）
- **E**：几何级 diff（KLayout XOR）作为 `git difftool` 的后端

下面对每一条做"现状—典型用法—真实案例—混合工作流契合度—坑/限制"五段式分析，最后给出跨路线对比与推荐组合。所有具体工具版本号、命令、链接都在 2026-05 经 WebSearch / WebFetch 核实过。

---

## 路线 A：Code-as-Layout

### 现状与代表工具

- **gdsfactory** — https://github.com/gdsfactory/gdsfactory
  当前主流方案。最新版本 **v9.41.0（2026-04-29）**。Python / YAML 驱动，输出 GDS / OASIS / STL / Gerber，并自动产出 component settings YAML 与 netlist。9.x 之后底层从 gdstk 切换到 KLayout（即 KFactory），原生支持 DRC、LVS、连通性检查、dummy fill。
- **KFactory** — https://github.com/gdsfactory/kfactory
  gdsfactory 的纯 KLayout backend，可独立使用；`@autocell` 装饰器自动按函数名 + 参数命名 cell，避免重名。
- **PHIDL** — https://github.com/amccaugh/phidl
  仍维护（v1.7.2，2024-07）。port-based 拼接、coordinate-free 定位（`a.xmin = b.xmax + 5`），超导/学术实验室常用入门工具。
- **gdstk** — https://github.com/heitzmann/gdstk
  C++/Python 库，**v1.0.0（2026-02）**。gdspy 的官方继任者，读 GDS 比 gdspy 快约 28×。
- **glayout (OpenFASOC)** — https://github.com/idea-fasoc/OpenFASOC
  专攻模拟 IC，PDK-agnostic generator，已支持 sky130 / gf180。MLCAD 2024、ICCAD 2024 论文用其结合 RL / LLM 生成 OpAmp。
- **openPCells** — https://github.com/patrickschulz/openPCells
  Lua 写 PCell，工艺无关，可导出 GDSII / OASIS / SKILL / Magic / TikZ / SVG。
- **IPKISS (Luceda)** — 商业但 Python-based，光子领域活跃。文档：https://docs.lucedaphotonics.com/

### 典型用法/工作流

最小 gdsfactory 示例：

```python
import gdsfactory as gf

@gf.cell
def mzi_test(length=20.0):
    c = gf.Component()
    mzi = c << gf.components.mzi(delta_length=length)
    c.add_ports(mzi.ports)
    return c

c = mzi_test(length=42.0)
c.write_gds("out.gds")  # GDS 是编译产物，可放 .gitignore
c.show()                # 通过 klive socket 推送给 KLayout 实时刷新
```

仓库结构示例：

```
project/
├── pdk/              # PDK 定义（Python）
├── components/       # 自定义 PCell
├── circuits/         # 高层电路
├── tests/            # pytest + diff-image 回归
├── tapeout.py        # 顶层 mask 装配
└── .gitignore        # *.gds *.oas build/
```

文件监视器：`gf watch --path .` —— 改动 `.py` / `.pic.yml` 自动重编并通过 klive 在 KLayout 刷新。

### 真实案例

- **SiEPIC openEBL 系列** —— 多伦多/UBC 的 openEBL shuttle 流片公开项目，每期一个 repo，例如 https://github.com/SiEPIC/openEBL-2025-02 与 https://github.com/SiEPIC/openEBL-2024-10。学生提交 `.py` 或 `.gds/.oas`，GitHub Actions 自动跑 DRC + 功能验证 + 合并到 reticle。
- **Luxtelligence LXT PDK** — https://github.com/Luxtelligence/lxt_pdk_gf 商业 LNOI 工艺以 gdsfactory PDK 形式开源。
- **Mabrains generic PDK** — https://github.com/mabrains/gdsfactory-generic-pdk 全开源 PDK + gdsfactory。
- **OpenFASOC tapeouts** —— IDEA-FASOC group 用 GitHub 主线开发 + CI 验证。

### 对"混合工作流"的契合度

**这是最干净的 git 路线**：版本控制 `.py` / `.pic.yml`，GDS 永远是 build artifact。

- **GUI 方向**：gdsfactory 9.x 通过 KLayout backend，可在 KLayout 中以 PCell 形式即时操作；GDSFactory+ 商业版做了 schematic-driven layout 编辑器（GUI ↔ pic.yml 双向）。
- **手画 → 代码化**：通过 `gf.read.import_gds()` 把 KLayout 手画的小 cell 当 black-box 引入 Python 顶层。妥协：手画 cell 内部的细微改动 git 看不见，只能靠 hash / DRC 做边界保护。
- **代码 → GUI**：klive 实现 hot reload，体验接近 web 前端 dev server。

### 坑/限制

- **PDK 锁定**：foundry PDK 大多以 SKILL（Cadence）/ Calibre rules 形式分发，gdsfactory PDK 多需 NDA。
- **gdsfactory 9 大改**：从 gdstk 切到 KLayout 是 breaking change，旧脚本可能要迁移；老项目有锁在 v7 (`gdsfactory7`) 的。
- **PHIDL/gdspy 停滞**：仍能用，但生态正在迁移。
- **手画 cell 黑盒化**：cell 名冲突、bbox 漂移会导致顶层 layout 静默错误（gdsfactory issue #2688 长期讨论 `gds_import` cell name collision）。
- **diff 仍是文本 diff**：对几何意图无感（移动一个 cell 5nm vs 50µm 在源代码中可能只是数字小改）。
- **不适合所有领域**：先进节点的标准单元、模拟版图的"工艺感性手感"，全代码化代价很高。

---

## 路线 A'：二进制版图 → 结构化文本

### 现状与代表工具

- **python-gdsii (`gds2txt` / `gds2yaml` / `txt2gds`)** — https://github.com/eugmes/python-gdsii
  老牌但仍可用。GDS ↔ 简单文本 / YAML，且 `txt2gds` 可逆。更新缓慢。
- **deparkes/gds2txt** — https://github.com/deparkes/gds2txt python-gdsii 之上的 CLI 封装。
- **Anuvad (SoftJin)** — 免费源码 GDSII↔OASIS 翻译器与 ASCII text 表示库；OASIS ASCII record format 的事实标准。
- **OASIS2ASCII (Artwork Conversion)** — 商业 https://www.artwork.com/gdsii/oasis2ascii/oa2ascii_function.htm
- **OASIS-Utility (TOOL Corporation)** — 商业 https://www.tool.co.jp/en/products/oasis-utility/
- **Xic 的 ASCII 输出** — http://www.wrcad.com/manual/xicmanual/node380.html 内置 GDS/OASIS ASCII dump。
- **gdsfactory pic.yml**：`Component.write_netlist()` —— 等价于 A'+A 的混血。

### 典型用法/工作流

```bash
pip install python-gdsii
gds2yaml mychip.gds > mychip.gds.yaml      # 提交 .yaml
git add mychip.gds.yaml && git commit -m "tweak via1"

# 反向
txt2gds < mychip.txt > mychip.gds
```

`.gitattributes`：

```
*.gds.yaml diff=yaml linguist-language=YAML
*.gds      filter=lfs diff=lfs merge=lfs -text   # 二进制原件留 LFS
```

工作流变种：**双轨提交** —— 仓库里同时存 `.gds`（LFS）与 `.gds.yaml`（normal git），pre-commit hook 强制两者一致。

### 真实案例

- **gdsfactory pic.yml** 是这条路线最好的活样例：

  ```yaml
  instances:
    mmi_top: { component: mmi2x2 }
  placements:
    mmi_top: { x: 100, y: 100 }
  routes:
    optical:
      links: { mmi_bottom,o4: mmi_top,o1 }
      settings: { cross_section: strip }
  ```

  完整 schema：https://gdsfactory.github.io/gdsfactory/notebooks/10_yaml_component.html

- **SoftJin Anuvad** 是工业界事实标准 ASCII GDS/OASIS。

### 对"混合工作流"的契合度

中等。

- **GUI 端**：手画完后跑一次 `gds2yaml` 即得到文本。但**坐标抖动**（GUI 里轻微 snap 变化）会产生大量假 diff。
- **Code 端**：gdsfactory 的 pic.yml 路径几乎就是这条路线的最佳实践。
- **混合关键**：要求 GUI 工具有"可重现 dump"——KLayout OASIS save 是确定的，Virtuoso Stream-out 也基本可控；但 cell ordering / dbu / layer ordering 这些细节会让原始 yaml diff 噪声很大，需要先做 normalization (sort cells, canonical layer order, round coordinates to dbu)。

### 坑/限制

- **不是真正的语义 diff**：把"移动一个 via 1nm"展开成数百行 yaml 改动，可读性其实有限。
- **可逆性不完全**：python-gdsii 的 yaml 是低级 record dump，可逆；但**信息密度差**（GDS 几 MB → yaml 几百 MB），git 仓库迅速膨胀。
- **OASIS 的高级特性**（trapezoid、placement repetition）在 ASCII 表示里很臃肿，反而抵消了 OASIS 压缩的全部好处。
- **维护活跃度低**：python-gdsii / Anuvad 都不是高频更新项目。
- **没有合并语义**：yaml 本身能 3-way-merge，但合并出来的 yaml 转回 GDS 不一定 DRC 干净。

---

## 路线 B：textconv + 自定义 diff driver

### 现状与代表工具

- **Git textconv 机制本身** — https://git-scm.com/docs/gitattributes
  Git 原生支持，对 PDF/docx/xlsx 都已是惯用法。`cachetextconv` 把转换结果存 `refs/notes/textconv/<driver>`。
- **KLayout `strmcmp`** — buddy 工具，object-by-object 结构对比。
- **KLayout `strmxor`** — buddy 工具，几何（mask-level）XOR 对比。
- **`klayout -b -r script.py`** — batch 模式跑任意 Python，可作为 textconv backend。
- **KLayout LayoutDiff Python API** — `pya.LayoutDiff().compare(layoutA, layoutB)` 返回 bool。
- 类似先例：**syntevosmartgit/textconv** https://github.com/syntevosmartgit/textconv 给 docx/pdf/jpg 配 textconv 的范式可以照搬。

### 典型用法/工作流

`.gitattributes`：

```
*.gds  diff=gds binary
*.oas  diff=gds binary
```

`.git/config` 或 `~/.gitconfig`：

```ini
[diff "gds"]
    textconv = klayout -b -r /usr/local/bin/gds-textconv.py
    cachetextconv = true
    binary = true
```

`gds-textconv.py`（输出稳定文本表示，不必可逆）：

```python
import sys, pya
ly = pya.Layout(); ly.read(sys.argv[1])
for cell in sorted(ly.each_cell(), key=lambda c: c.name):
    print(f"CELL {cell.name}  bbox={cell.bbox()}  shapes={cell.shapes(ly.layer(0,0)).size()}")
    for li in ly.layer_indexes():
        info = ly.get_info(li)
        n = cell.shapes(li).size()
        if n: print(f"  L{info.layer}/D{info.datatype}: {n}")
```

### 真实案例

- **KiCad-Diff** — https://github.com/Gasman2014/KiCad-Diff PCB 上的同思路成熟实现，把每层渲染成 SVG 给 git 比较，支持 `git -a HASH1 -b HASH2`。
- **syntevo SmartGit textconv repo** — https://github.com/syntevosmartgit/textconv pdf/docx/jpg 范式仓库，结构可直接套用到 GDS。

### 对"混合工作流"的契合度

这是**对混合工作流最友好**的方案之一：

- 工程师正常用 KLayout / Virtuoso 存 `.gds`，git 这边自动得到一份文本摘要 diff。
- 不强迫团队改变工具链。
- 唯一要约定的是：**textconv 脚本必须确定性**（同样输入 → 同样输出），否则 cache 会失效。

但 textconv 只解决"看 diff"——不解决合并冲突。

### 坑/限制

- **textconv 不影响 `git merge`**：合并仍按 binary 处理，会冲突；只是 review 好看一点。
- **`git difftool` 不走 textconv**（要走 `[diff] tool` 配 external program）。这是常被忽略的一点。
- **大 GDS 性能**：5 GB OASIS 即便是 strmxor 也分钟级，`git log -p` 会爆。`cachetextconv = true` 是必须。
- **稳定排序**：Layout 里 cell / shape / layer 顺序在 GDS 文件中不保序，textconv 必须显式 sort，否则全是噪声。
- **DBU / 单位**：strmxor 比对时 dbu 不同会导致结果失真（KLayout issue #1743）。
- **可逆性**：textconv 是单向，合并仍要靠路线 A/A' 或路线 D。

---

## 路线 C：按 cell / layer 拆文件

### 现状与代表工具

- **KLayout `Cell#write` / "Save selected cell as"** — http://www.klayout.de/forum/discussion/1661/splitting-gds-cell-hierarchies-into-separate-files
  把每个 cell 及其子树写成独立 `.gds`。
- **Magic `.mag` 文件格式** — https://github.com/RTimothyEdwards/magic 每个 cell 一个 `name.mag` 文本文件，天然 per-cell。
- **OpenLane / OpenROAD-flow-scripts** — https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts 已经事实上把 design 拆成 `verilog/ def/ lef/ gds/ mag/ maglef/` 多级目录，**Caravel 项目**就是这种结构（https://github.com/efabless/caravel）。
- **Cadence Library Manager / OpenAccess** — Cadence 库结构本身就是 per-cellview-per-file，但 OA 在 git 上几乎无法管（参见 F-Si wiki: https://wiki.f-si.org/）。
- **IC Manage GDP-XL** — https://www.icmanage.com/design-ip-management-gdp-xl/ 商业方案，提供 Git API 与 atomic change list。

### 典型用法/工作流

仓库布局示例：

```
chip/
├── cells/
│   ├── inv_x1/
│   │   ├── layout.gds        # 单 cell，10–100 KB 量级
│   │   ├── layout.lef
│   │   └── meta.yaml         # bbox, ports, hash
│   ├── nand2_x1/...
├── blocks/
│   ├── alu/
│   │   ├── layout.gds
│   │   └── instances.yaml    # 引用 cells/* 的 placement
└── top/
    └── reticle.yaml          # 顶层装配脚本（用 gdsfactory）
```

KLayout split 脚本：

```python
import pya
ly = pya.Layout(); ly.read("chip.gds")
for cell in ly.top_cells():
    out = pya.Layout(); out.dbu = ly.dbu
    cell.copy_tree(out.create_cell(cell.name))
    out.write(f"cells/{cell.name}/layout.gds")
```

### 真实案例

- **efabless/caravel** — https://github.com/efabless/caravel `gds/`、`lef/`、`mag/`、`maglef/` 目录分离，每个子模块独立 `.gds`/`.mag`。**这是开源最完整的 per-block git tracking 案例**。
- **OpenROAD-flow-scripts** — designs 按 `designs/<pdk>/<design>/` 拆分。
- **SiEPIC openEBL** — `submissions/` 目录每个用户一个 `.gds`/`.oas`/`.py`，CI 把它们 merge 成 reticle。

### 对"混合工作流"的契合度

**很好，但需要约定边界**：

- GUI 用户在自己 cell 文件内自由手画，git 看到的是该 cell 单文件 binary 改动；review 焦点天然落在 cell 级。
- Code 生成器写顶层装配 yaml/Python；底层 cell 既可手画也可 code。
- 妥协：**cell 间接口必须冻结**——port 位置、layer 用法。可以引入 `meta.yaml` 记录每个 cell 的 port 列表 + bbox + sha256，作为接口契约纳入 git。

### 坑/限制

- **Cell 重命名 = 文件路径变更**：git rename detection 对二进制不灵敏。
- **flatten / hierarchy 改动跨多文件**：一次"把 inv_x1 inline 到 nand2_x1"涉及多文件原子提交，且 review 难。
- **EDA 工具锁定**：Cadence OA 强行 git 化"几乎不可能"。Magic `.mag` 文本格式则非常 git 友好，但生态小。
- **Cell name collision**：跨子库合并时重名 cell 自动改名，破坏 git 可追溯性。GOTmerge 这种商业工具就是为此而生（https://www.xyalis.com/eda-software/gotmerge-gds-oasis-merging-tool/）。
- **大量小文件**：先进节点几万个标准单元，git repo 元数据本身会变重，需要 sparse checkout。
- **不解决"几何 diff"**：cell 内部仍是 binary，要看清改动还得叠加路线 B/E。

---

## 路线 D：op-log / CRDT / event sourcing

### 现状与代表工具

- **Cadence Virtuoso Concurrent Layout Editing (CLE)** — https://community.cadence.com/cadence_blogs_8/b/cic/posts/cle-concurrent-layout-editing-design-partition-merge-commit
  manager 模式分 partition、designer 并行、merge & commit。事实上是 op-log 思路在商业 EDA 的成熟实现。**不开源，但这条路线最完备的存在证明**。
- **Automerge** — https://automerge.org/ Rust+JS CRDT，JSON 数据模型；2.0 之后性能可用。
- **Yjs** — https://github.com/yjs/yjs 工程上最成熟的 CRDT，被 JupyterLab 等用。
- **Geometry-Aware CRDT 论文（2025 ISPRS）** — https://www.mdpi.com/2220-9964/14/12/468 专门为几何编辑设计 CRDT，引入 spatial-semantic data model + 几何 vector clock + MBR 来定义空间-时间依赖。
- **CQRS-event-sourcing-undo-redo** — https://github.com/miapuffia/CQRS-event-sourcing-undo-redo 演示 event sourcing 实现 undo/redo（思想可移植）。
- 结合 **gdsfactory 的 PCell 函数本身**（确定性的 `func(args) -> cell`）就已是"操作"的隐式记录。

### 典型用法/工作流

概念性 op-log（无现成 IC 工具，需自建）：

```jsonl
{"op":"add_cell","name":"inv_x1","ts":1730000000}
{"op":"place","parent":"top","child":"inv_x1","xy":[0,0],"orient":"R0"}
{"op":"add_path","cell":"top","layer":"M1","points":[[0,0],[1000,0]],"width":140}
{"op":"move_inst","parent":"top","ref":"inv_x1#1","dxy":[200,0]}
```

每行是一次 commit；replay 整个 log 就重建 GDS。Git 提交粒度 = 操作粒度。

CRDT 集成：用 Automerge 的 `Doc` 包住 `{cells, placements, routes}`，几何字段套 Geometry-Aware CRDT。落盘时 `Doc.save()` 出二进制 op log，再 git add。

### 真实案例

- **Virtuoso CLE**：实际商业生产中 100+ 工程师并行编辑同一个 reticle 已经是标准。
- **Onshape / 一些 PartCAD 类项目**：工业界 CAD 已经普遍内建 op-log（"feature history"），但都是私有 server。
- **Excalidraw、Figma、tldraw**：UI 领域 CRDT/op-log 的成功示范，可借鉴架构。

### 对"混合工作流"的契合度

理论上**最优雅**，工程上**最难落地**：

- GUI 工具必须暴露"操作流"——KLayout 的 macro / undo stack 接口可以拦截，但需要写较多胶水代码。Virtuoso 的 SKILL hook 可以做，但封闭。
- Code 一端天然就是操作（每行 Python = 一组操作），可以用 AST / decorator 自动转成 op log。
- 最大的妥协：**目前没有现成开源 IC layout op-log 工具**，得自建。

### 坑/限制

- **没有现成的开源版图 op-log/CRDT 实现**——这是个研究方向而非工程方案。
- **几何语义的合并仍然难**：CRDT 解决"两个用户同时改字符 5"很容易，解决"两个用户同时把同一根 wire 移到不同位置"会被自动合并成两根 wire，必须 DRC 复检。
- **op-log 易腐**：操作里若引用 cell ID 而 cell 后来重命名，整个 log 失效；需要稳定 ID（UUID）。
- **scaling**：先进节点一颗芯片几亿个图形，操作流可能本身比最终 GDS 还大；需要 snapshot + log 截断。
- **review 难度**：commit 是"move inst by (5,0)"读起来很 minor，但配合上下文可能是大问题——code review 机制需要重新设计。

---

## 路线 E：几何级 diff（KLayout XOR）作为 difftool

### 现状与代表工具

- **KLayout XOR Tool（GUI + script）** — https://www.klayout.de/doc/manual/diff.html 严格 mask-level 比较。
- **`strmxor`** — KLayout buddy CLI，几何 XOR，输出差异 GDS。
- **`strmcmp`** — KLayout buddy CLI，object 级结构 diff。
- **`pya.LayoutDiff` Python API** — `compare()` 返回 bool；XOR 模式输出多边形差。
- **DRC 脚本式 XOR** — `klayout -r xor.drc -rd a=a.gds -rd b=b.gds -rd ol=xor.gds -zz`，KLayout DRC 引擎可任意 layer 映射。
- **KiCad-Diff（同思路 PCB 版）** — https://github.com/Gasman2014/KiCad-Diff

### 典型用法/工作流

CLI（buddy tool）：

```bash
strmxor -t 2 a.gds b.gds xor_result.gds
# 结果 GDS 可在 KLayout 中打开看高亮差异
```

Python（用 `LayoutDiff`，可作 textconv 后端或独立 difftool）：

```python
import pya
a = pya.Layout(); a.read("a.gds")
b = pya.Layout(); b.read("b.gds")
ld = pya.LayoutDiff()
identical = ld.compare(a.top_cell(), b.top_cell(), pya.LayoutDiff.SilentCompare)
```

注册成 git difftool（注意：是 difftool 不是 textconv）：

```ini
[difftool "klayout-xor"]
    cmd = strmxor "$LOCAL" "$REMOTE" /tmp/xor.gds && klayout /tmp/xor.gds
[diff]
    tool = klayout-xor
```

```bash
git difftool -t klayout-xor HEAD~1 HEAD -- chip.gds
```

### 真实案例

- **KLayout 论坛 discussion/100, 815, 2274** 大量 strmxor 实战脚本。
- **`pya.LayoutDiff` 完整脚本 (urish gist)** — https://gist.github.com/urish/ed306950fcc5374f7aeb4a881b942e84
- **SiEPIC GitHub Actions** — 在 CI 里跑 strmxor / DRC 比较，把 XOR 结果作 artifact 上传，等价于"PR-level 几何 diff review"。
- 多家 foundry sign-off 流程用 Calibre `diffopt` + KLayout strmxor 做最终 mask 比较。

### 对"混合工作流"的契合度

**几何级 diff 是混合工作流真正需要的"语义"**：不管 GUI 还是 code 改动，最终问题都是"形状有没有变"。

- **GUI 改 5nm 拐角**：源代码 / yaml 看不出，XOR 立刻显示一片差异区域。
- **Code 重构**：cell 重命名、PCell 参数等价变换，结构 diff 看着满屏改动，但 XOR 一片绿——证明 mask-level 等价。

因此通常作为"最后一道把关"，与 A/A'/B 组合而非取代。

### 坑/限制

- **XOR 慢**：纯 XOR 需要 flatten，先进节点单 reticle 几小时甚至失败；DIFF+XOR 模式快得多但需要结构相似。
- **不可读为 patch**：XOR 输出是 GDS（多边形差），适合"看"，不适合"读 diff text"，几乎不能用于 PR conversation 引用具体行。
- **dbu / layer mapping 敏感**：两边 dbu 不一致直接误报（KLayout issue #1743）。
- **内存爆炸**：strmxor 在大 fence/fill 情况下需 40 GB 内存（KLayout issue #1636）。
- **不解决合并**：仅用于 review/regression。
- **没有"行号"概念**：错误难以精确定位到代码 commit；需要配合路线 A/A'。
- **`textconv` ≠ `difftool`**：前者出现在 `git diff` / `git log -p`，不需用户特意调用；后者必须 `git difftool`。这一点很多教程混淆。

---

## 跨路线对比

|  | A | A' | B | C | D | E |
|---|---|---|---|---|---|---|
| 真正可读 patch | ✅ | △ | △ | × | ✅ | × |
| 三方合并可行 | ✅ | △ | × | △ | ✅(理论) | × |
| 不强迫工具改变 | × | △ | ✅ | △ | × | ✅ |
| 大规模性能 | ✅ | × | △(需缓存) | ✅ | △ | × |
| 几何意图保真 | △ | × | × | × | △ | ✅ |
| 现成开源工具 | ✅ | ✅ | ✅ | ✅ | × | ✅ |
| GUI 友好 | △ | △ | ✅ | ✅ | △ | ✅ |

### 推荐组合

**组合 1（黄金组合）：A + E + C**
- A：用 gdsfactory 写顶层装配 + 大部分电路（git 跟踪 `.py` / `.pic.yml`）
- C：手画的 leaf cell 拆成 per-cell `.gds`，存目录 + `meta.yaml` 接口契约（用 LFS）
- E：CI 跑 strmxor，对每个 PR 输出几何 XOR artifact，作"几何回归"

适合：**新建项目的混合团队**。代码工程师写顶层、版图工程师画底层 cell；review 时看 PR 的 yaml/py diff + XOR 图。SiEPIC openEBL 与 OpenFASOC 接近此模型。

**组合 2（存量保护）：B + E + LFS**
- 继续用 GDS 二进制；LFS 存大文件；textconv 出文本摘要给 `git diff` 看；CI 跑 XOR 出几何 artifact
- 不改变工作流，立刻可用

适合：**已有大量历史 GDS 的团队**，无重写成本。

**组合 3（前沿/研究）：A + D + E**
- 把代码层升级为 op-log（用 Automerge 包 gdsfactory 的 Component graph）
- 几何级仍由 XOR 把关
- 直接获得"实时协同 + 完整历史 + 几何回归"

适合：**愿意投入工具研发的实验室或 startup**。目前没有现成框架，需要自己写 6–12 个月。

**组合 4（极简最小可用）：A' + B**
- gdsfactory 用户：天然 yaml 化（A'）；KLayout 用户：textconv（B）。两类人协作时各自走各的 git 路径，但同一个 `.gds` 由 LFS 链接共享

适合：**1–3 人小团队验证概念**。

### 三个关键设计决定

1. **GDS 是 source 还是 artifact？** 决定 A vs B/C 的根本分水岭。混合团队往往要承认"局部 source / 局部 artifact"——这就回到组合 1。
2. **diff 是给 review 用还是给 merge 用？** review-only：A'/B/E 都行；merge：必须 A 或 D。
3. **谁拥有 cell 边界？** 接口契约（meta.yaml / pic.yml）越严格，越能把混合工作流分而治之。

---

## 关键发现摘要

1. **路线 A 是当前事实赢家**——gdsfactory 9.x（2026 年仍在 9.41 频繁迭代）+ KLayout backend 已成开源光子/模拟混合设计主流；纯代码路线在 SiEPIC、OpenFASOC、Caravel 都有真实 tapeout 验证。
2. **路线 A' 在 gdsfactory 内部其实已经是一等公民**（pic.yml）；外部独立 yaml dump 工具（python-gdsii / Anuvad）多数处于"能用但少更新"状态。
3. **路线 B + 路线 E 在工程上是同一根管线的两端**：textconv 给 `git diff` 看摘要，XOR/strmxor 给 `git difftool` / CI 看几何。建议成对部署。
4. **路线 C 在开源世界已实证**（Caravel + OpenLane），但只对"层次清晰、cell 边界稳定"的设计成立；模拟版图常常打破层次。
5. **路线 D 仍是研究方向**——Virtuoso CLE 证明可行但闭源；开源侧最近的进展是 2025 年 ISPRS 的 Geometry-Aware CRDT 论文，距离能 ship 的 IC 工具还有距离。
6. **混合工作流不存在单一最优解**：必须组合。最实际的起点是 **A + E（+C）**，最低门槛的起点是 **B + LFS**。
7. **几乎所有方案都假设 cell 接口稳定**——把 port、bbox、layer 用法变成显式契约（meta.yaml / pic.yml ports section）是混合工作流的真正关键，而不是任何单一工具。

---

## 建议的下一步（在本仓库中验证）

仅作为讨论起点，不是已决定的方案：

1. **先做最小验证（组合 4：A' + B）**——成本最低，2–3 天能跑起来。`.gitattributes` 配 textconv，写一个 GDS → normalized YAML 脚本，用真实手画的 cell 做 commit/diff demo，看 diff 可读性是否能接受。
2. **再上几何回归（加 E）**——把 strmxor 接成 difftool，验证"代码改动不破坏几何"这个回路。
3. **如果走得通，再考虑组合 1 的 C 维度**——把样例 design 拆成 per-cell 目录 + `meta.yaml` 接口契约。
4. **路线 D 暂列为长期研究项**，不在第一阶段做。

---

## 关键链接清单

### 路线 A
- gdsfactory: https://github.com/gdsfactory/gdsfactory
- gdsfactory docs: https://gdsfactory.github.io/gdsfactory/
- KFactory: https://github.com/gdsfactory/kfactory
- klive: https://github.com/gdsfactory/klive
- PHIDL: https://github.com/amccaugh/phidl
- gdstk: https://github.com/heitzmann/gdstk
- glayout (PyPI): https://pypi.org/project/glayout/
- OpenFASOC: https://github.com/idea-fasoc/OpenFASOC
- openPCells: https://github.com/patrickschulz/openPCells
- IPKISS / Luceda Academy: https://docs.lucedaphotonics.com/guides/pcell/index.html
- ALIGN (analog auto-layout): https://github.com/ALIGN-analoglayout/ALIGN-public
- MLCAD 2024 GLayout paper: https://dl.acm.org/doi/10.1145/3670474.3685971

### 路线 A'
- python-gdsii: https://github.com/eugmes/python-gdsii
- deparkes/gds2txt: https://github.com/deparkes/gds2txt
- gdsfactory pic.yml notebook: https://gdsfactory.github.io/gdsfactory/notebooks/10_yaml_component.html
- OASIS2ASCII (Artwork): https://www.artwork.com/gdsii/oasis2ascii/oa2ascii_function.htm
- OASIS-Utility (TOOL): https://www.tool.co.jp/en/products/oasis-utility/
- KLayout OASIS-to-text forum: https://www.klayout.de/forum/discussion/661/oasis-to-text-conversion
- laykit (Rust): https://github.com/giridharsalana/laykit

### 路线 B
- gitattributes docs: https://git-scm.com/docs/gitattributes
- Git Textconv wiki: https://git.wiki.kernel.org/index.php/Textconv
- diff-config: https://git-scm.com/docs/diff-config
- "Git Diff Drivers" (Andrew Nesbitt 2026): https://nesbitt.io/2026/03/30/git-diff-drivers.html
- syntevo textconv example repo: https://github.com/syntevosmartgit/textconv

### 路线 C
- KLayout split-hierarchy forum: http://www.klayout.de/forum/discussion/1661/splitting-gds-cell-hierarchies-into-separate-files
- Magic VLSI: https://github.com/RTimothyEdwards/magic
- Caravel SoC (efabless): https://github.com/efabless/caravel
- OpenLane: https://github.com/The-OpenROAD-Project/OpenLane
- OpenROAD-flow-scripts: https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts
- IC Manage GDP-XL: https://www.icmanage.com/design-ip-management-gdp-xl/
- F-Si OpenAccess critique: https://wiki.f-si.org/index.php/Need_for_a_free_alternative_to_OpenAccess_(by_Matthias)
- Xyalis GOTmerge: https://www.xyalis.com/eda-software/gotmerge-gds-oasis-merging-tool/

### 路线 D
- Cadence Virtuoso CLE: https://community.cadence.com/cadence_blogs_8/b/cic/posts/cle-concurrent-layout-editing-design-partition-merge-commit
- Automerge: https://automerge.org/
- Yjs: https://github.com/yjs/yjs
- Geometry-Aware CRDTs (MDPI 2025): https://www.mdpi.com/2220-9964/14/12/468
- ISPRS 2025 high-vertex co-editing: https://isprs-archives.copernicus.org/articles/XLVIII-4-W13-2025/171/2025/isprs-archives-XLVIII-4-W13-2025-171-2025.pdf
- Event Sourcing pattern (Microsoft): https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing
- CQRS+ES undo/redo demo: https://github.com/miapuffia/CQRS-event-sourcing-undo-redo

### 路线 E
- KLayout Diff manual: https://www.klayout.de/doc/manual/diff.html
- KLayout XOR vs DIFF forum: https://www.klayout.de/forum/discussion/100/xor-vs-diff-tool
- KLayout LayoutDiff Python gist (urish): https://gist.github.com/urish/ed306950fcc5374f7aeb4a881b942e84
- strmxor memory issue #1636: https://github.com/KLayout/klayout/issues/1636
- strmxor dbu issue #1743: https://github.com/KLayout/klayout/issues/1743
- KiCad-Diff (PCB analog): https://github.com/Gasman2014/KiCad-Diff
- plotkicadsch (KiCad git diff): https://jnavila.github.io/plotkicadsch/

### 真实项目案例
- SiEPIC openEBL 2025-02: https://github.com/SiEPIC/openEBL-2025-02
- SiEPIC openEBL 2024-10: https://github.com/SiEPIC/openEBL-2024-10
- SiEPIC-Tools: https://github.com/SiEPIC/SiEPIC-Tools
- Luxtelligence PDK: https://github.com/Luxtelligence/lxt_pdk_gf
- Mabrains generic PDK: https://github.com/mabrains/gdsfactory-generic-pdk

### 大文件存储
- Git LFS: https://git-lfs.com/
- git-annex: https://git-annex.branchable.com/
