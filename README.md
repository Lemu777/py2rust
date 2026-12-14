# py2rust

Python→Rust 转译管线：**行为等价可证**，而非语法直译。跑通≠等价。

## 管线

```
体检计划 → 行为基线 → 逐块转译 → 蜂群校对 → 红蓝对拍 → 交付核验
 (阶段0)    (阶段1)     (阶段2)     (阶段3)     (阶段4)     (阶段5)
                          ↑__________棘轮回归__________|
```

- **阶段 1 无基线不动手**：`baseline.py` 先在 Python 侧捕获黄金快照，它是对拍裁判。
- **阶段 3 蜂群校对**：N≥3 独立校对者互相隔离，聚合去重后判定真差异/误报/域声明内。
- **阶段 4 红蓝对拍**：红队按八角度扩用例 → 双实现对拍 → 蓝队修 → 棘轮回归，连续 2 轮零新差异收敛。

## 三件裁判脚本

| 脚本 | 作用 |
|---|---|
| [scripts/baseline.py](scripts/baseline.py) | 跑 Python 用例集，产出 golden snapshot（JSON 值级，含异常路径） |
| [scripts/to_results.py](scripts/to_results.py) | Rust harness 行协议 → results.json |
| [scripts/diffcheck.py](scripts/diffcheck.py) | 递归对拍：int 严格 / float 容差 / 异常比类型名 / dict 无序比键集合 |

## 可跑样例（examples/demo/）

Python 原件 [sample.py](examples/demo/sample.py)（9 函数，故意埋五类高频陷阱）→ Rust 版 [rust/src/lib.rs](examples/demo/rust/src/lib.rs)。36 用例双实现对拍 `DIFFCHECK: PASS`；`cargo test` 5/5；`cargo clippy --all-targets` 零告警。

埋的陷阱（转译时最常错的地方）：

| 陷阱 | 用例证据 |
|---|---|
| `//` `%` floor 语义 vs C 截断（异号差 1） | `-7//2=-4` `7%-2=-1` |
| `len(str)` 码点 vs UTF-8 字节 | `"中文 测试 data 🚀🚀"` → 13 / 27 |
| `max(key=len)` 平局取第一个（Rust max_by_key 取最后） | `"hello rust world"` → `hello` |
| `int()` 吃空白 vs Rust parse | `int(" 42 ")=42` |
| 异常 → Result 映射（panic 即缺陷） | 5 条异常用例类型名全对齐 |

## 本仓库自验证（裁判自身也过审）

- 裁判三态：全同 PASS / 篡改一个 int 即 FAIL / 异常类型不匹配即 FAIL（exit 0/1/1）。
- 单测抓过一次测试断言笔误（n_bytes 手算错），实现对拍互证后修正——测试与实现独立出错都要能暴露。

## 用法（skill 形态）

把本仓库放入你的 agent skill 目录（SKILL.md 为入口）。五个阶段、脚本、模板、协议手册见 [SKILL.md](SKILL.md)、[references/semantics.md](references/semantics.md)（语义陷阱对照表）、[references/swarm-redblue.md](references/swarm-redblue.md)（蜂群与红蓝协议）。

## License

MIT
