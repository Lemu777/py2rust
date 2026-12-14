---
name: py2rust
description: Python→Rust 转译管线。行为基线先行（无基线不动手）→依赖图逐块转译→蜂群独立校对聚合语义差异→红蓝对拍测试（棘轮回归至收敛）。核心武器是三件裁判脚本：baseline.py 捕获 Python 黄金快照、to_results.py 收 Rust harness 行协议、diffcheck.py 递归对拍判异。跑通≠等价：一切以双实现对拍为准。触发词：转译、翻译成 Rust、移植、rewrite、port、Python 转 Rust、重写为 Rust。
display_name: py2rust
visibility: public
author: Lemu777
homepage: https://github.com/Lemu777/py2rust
repository: https://github.com/Lemu777/py2rust
version: 0.1.0
---

# py2rust：行为等价的 Python→Rust 转译管线

**第一性原理**：转译的目标不是"编译通过"，而是**行为等价可证**。Python 侧先跑出黄金快照当裁判，Rust 侧任何"看起来对"都无效，只有对拍 PASS 才算数。跑通≠等价。

## 五阶段管线（顺序不可换）

### 阶段 0 · 体检与计划
1. 读全 Python 项目，列模块清单与依赖图，按**叶子优先**排序（不被其他模块依赖的先转，接口模块最后合拢）。
2. 逐函数标注高风险语义（对照 [references/semantics.md](references/semantics.md)）：整数除模、str 索引、异常路径、None 语义、dict 迭代序、可变默认参数、全局状态。
3. 每个函数做**域声明**：Python 任意精度 int 在 Rust 里是什么（i64/i128/f64/bigdecimal）？输入域不超界是约定还是校验？写进计划（模板 [templates/translate-plan.md](templates/translate-plan.md)）。
4. 无法直译的重构先声明（monkey-patching、动态改类、inspect 反射）——先改 Python 到可转译形态，再走管线。

### 阶段 1 · 行为基线（无基线，不动手）
```bash
python3 scripts/baseline.py <module.py> <cases.json> <baseline.json>
```
- cases.json 覆盖每个公开函数 ≥3 例：正常 / 边界（空、0、负、单元素）/ 异常路径（至少 1 例触发 raise）。
- **契约**：用例返回值须为 JSON 兼容类型（str/int/float/bool/None/list/dict[str,·]）；tuple 转 list。
- 基线即裁判。转译中途任何人对"应该输出什么"产生分歧，查基线，不查记忆。

### 阶段 2 · 逐块转译
- 按计划顺序每次转一个函数；签名显式化（`Option`/`Result`/所有权在签名上可见）。
- 每转完一块跑 `cargo clippy --release --all-targets`——零告警才进下一块。
- 对照 semantics.md 逐条自查标记过的高风险点；每处语义决策写行内注释（如"Python max 平局取第一个，故不用 max_by_key"）。
- 同步写 Rust 单测：每个陷阱类至少 1 条（单测防的是转译回归，对拍防的是语义漂移，两道防线不可互替）。

### 阶段 3 · 蜂群校对
协议全文见 [references/swarm-redblue.md](references/swarm-redblue.md)。要点：
- 每个转译块派 **N≥3 个独立校对者**，各自只拿到：Python 源 + Rust 源 + semantics.md。**不给彼此的结论，不给作者解释**——独立性是命门。
- 聚合去重后逐条判定：真差异 / 误报 / 域声明内。真差异全修，修复后**全量回归**（棘轮：已判定的差异不得复发）。

### 阶段 4 · 红蓝对拍（收敛判据：红队连续 2 轮零新差异）
1. 红队基于基线**扩 cases.json**：负数、i64 边界、空容器、Unicode/emoji、空白输入、除零、重复调用（可变默认参数）、乱序键。每个新用例先跑 baseline.py 更新基线。
2. Rust harness（行协议模板见阶段 5）补调用表，产出结果行；`to_results.py` 转 results.json。
3. `diffcheck.py` 对拍。有差异 → 蓝（转译者）修 → **全量重跑基线+对拍+单测** → 记入差异台账（ledger）。
4. 换红队角度再来一轮，直到连续 2 轮零新差异。

### 阶段 5 · 交付核验（全绿才算完）
```bash
cargo test --release                     # 单测全过
cargo clippy --release --all-targets     # 零告警
cargo fmt --check                        # 格式干净
python3 scripts/diffcheck.py <baseline.json> <results.json>   # 对拍 PASS
```
harness 行协议（Rust 侧输出 → Python 侧收行）：
```
# 每行: <case-name>\tok\t<json-value>   或   <case-name>\terr\t<Type>: <message>
./target/release/harness > results.txt
python3 scripts/to_results.py <module_name> < results.txt > results.json
```
- 值渲染：float 用 `{:?}`（最短往返，与 Python repr 一致）；手写 JSON 转义或引入 serde_json 均可，契约以 to_results.py 为准。
- README 必须披露**有意保留的行为差异**（如整数域约束、浮点求和顺序），差异台账随仓库交付。

## 脚本索引
| 脚本 | 用途 | 退出码 |
|---|---|---|
| [scripts/baseline.py](scripts/baseline.py) | 捕获 Python 黄金快照 | 0 ok / 2 用法错 |
| [scripts/to_results.py](scripts/to_results.py) | harness 行协议 → results.json | 0 ok / 2 格式错 |
| [scripts/diffcheck.py](scripts/diffcheck.py) | 递归对拍裁判（int 严格、float 容差、异常比类型名） | 0 全同 / 1 有差异 / 2 用法错 |

完整可跑样例：[examples/demo/](examples/demo/) —— 9 函数 36 用例，含负数 floor 除模、Unicode 码点/字节、异常映射、max 平局、空白整数解析五类陷阱，`DIFFCHECK: PASS (36 cases identical)`。
