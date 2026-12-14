# Erdős #811 的彩虹六环问题 · Rainbow six-cycles

**上游仓库**　[CGandGameEngineLearner/goldbach-proofs](https://github.com/CGandGameEngineLearner/goldbach-proofs) · [原始证明](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/555dbd733cae9d68b1e7a3f973b1db120729a4dd/lean/Conjectures/Erdos/P811V2.lean) · [本仓 Lean 入口](Conjectures/Erdos/P811V2.lean)

**上游首杀时间　2026-12-14 08:45:46（北京时间，UTC+8）**

[@woainiaki13](https://github.com/woainiaki13) 的证明首次通过上游任务 `L-erdos-p811-v2` 的核验并合入 `main`。首杀时间按 GitHub 记录的首次合入时刻计算。全球首证优先权尚未确认。

| 上游事件 | 北京时间（UTC+8） | 证据 |
|---|---|---|
| 生成验收提交（Git 作者时间） | 2026-12-14 08:45:35 | [`555dbd733c`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/555dbd733cae9d68b1e7a3f973b1db120729a4dd) |
| 首次合入主分支 | **2026-12-14 08:45:46** | [PR #10880](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10880) |

[![Lean proof and axioms](https://github.com/OurGoldbachProofs/erdos-811-rainbow-cycle/actions/workflows/lean.yml/badge.svg)](https://github.com/OurGoldbachProofs/erdos-811-rainbow-cycle/actions/runs/49195301727) · [主仓验收](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/555dbd733cae9d68b1e7a3f973b1db120729a4dd) · [公理检查](Audit.lean)

对所有充分大的 $n$，若完全图 $K_{6n+1}$ 的每个顶点都恰好关联每种颜色的 $n$ 条边，则存在六个不同的顶点组成一个六环，六条边的颜色两两不同。

**Theorem.** For every sufficiently large $n$, every six-colouring of the edges of $K_{6n+1}$ in which each vertex sees exactly $n$ edges of each colour contains a rainbow six-cycle.

## 原题与证明

[Erdős #811](https://www.erdosproblems.com/811) 要求刻画所有具有平衡彩虹性质的图。Erdős 在 1991 和 1996 年特别提出 $C_6$ 和 $K_4$。这里肯定回答 $C_6$ 一支，未给出一般分类或所有小阶的结论。[团图方向](https://www.erdosproblems.com/forum/thread/811)和[两个不交三角形](https://itsdavis.com/solved-conjectures/results/erdos-tuza-rainbow-triangles/proof/)是不同的子问题。

[Support](Conjectures/Erdos/P811V2/Support.lean) 汇总证书得到 `P811.trace_bound`。[Conclusion](Conjectures/Erdos/P811V2/Conclusion.lean) 将迹估计用于 `eventual_rainbow`，再将环的相邻边写法转成任意两条不同无向边的颜色比较。

## 核验与引用 · Verification and citation

| 记录 | 证据 |
|---|---|
| 任务 | `L-erdos-p811-v2` · [gpt-6](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/555dbd733cae9d68b1e7a3f973b1db120729a4dd) |
| 验收提交的 Git 作者时间 | 2026-12-14 08:45:35 +0800 |
| 主仓 verify_proof | `job_0047a1934ebeec857960cca6` · [555dbd733cae9d68b1e7a3f973b1db120729a4dd](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/555dbd733cae9d68b1e7a3f973b1db120729a4dd) |
| 独立构建 | [Linux CI 日志与状态](https://github.com/OurGoldbachProofs/erdos-811-rainbow-cycle/actions/runs/49195301727) · [检查脚本](.github/workflows/lean.yml) |

除锁定的 Mathlib 及其依赖外，项目模块均来自该题。 [来源清单](SOURCES.md) 逐文件链接原始版本。合入时间取自 GitHub merged_at，未以此推断首次公开推送或独立 CI 完成时间。

```sh
git clone https://github.com/OurGoldbachProofs/erdos-811-rainbow-cycle.git
cd erdos-811-rainbow-cycle
lean --version
lake exe cache get
lake build
lake env lean Audit.lean
```

Lean 4.36.0 · [Mathlib 锁定版本](lake-manifest.json)。独立 CI 复用 Mathlib 缓存，从源码编译项目，再对主定理和关键输入运行 `#check` 与 `#print axioms`，只接受 `propext`、`Classical.choice`、`Quot.sound`。构建与公理检查均成功后才算独立复核通过。

引用建议：@woainiaki13 等主仓贡献者，*Erdős #811 的彩虹六环问题 · Rainbow six-cycles*，OurGoldbachProofs 整理，2026，证明版本 `555dbd733cae9d68b1e7a3f973b1db120729a4dd`。[Apache-2.0](LICENSE)。
