# q1-collaboration

Q1 协作中心：路线图、任务认领、协作者与测试资源支持。

代码与精度证据仍在 [q1-task-bench](https://github.com/GewisLab/q1-task-bench)。本仓库只负责协作，不复制训练代码、模型权重或官方资产。

- 主仓（提交）：[AtomGit / GewisLab/q1-collaboration](https://atomgit.com/GewisLab/q1-collaboration)
- 镜像（Issue / Discussion）：[GitHub / GewisLab/q1-collaboration](https://github.com/GewisLab/q1-collaboration)
- 维护者：GewisLab · [@hackerjackL](https://github.com/hackerjackL)

## 我们在做什么

围绕启元 Q1，构建可复现的 GPU/NPU 对标和固定 Q1 混合动力学：

- 统一 benchmark 与可重放精度日志；
- NPU policy、PPO、ONNX 和刚体动力学算子；
- 从算子对账逐步推进到混合物理和端到端验收；
- 通用能力以小 PR 贡献给官方栈。

当前边界：算子级结果不等于完整 NPU 物理；Warp CPU 重放不等于 NPU 动力学；Mass Matrix 仍慢于 MuJoCo CPU。

## 任务认领

| 任务 | 类型 | 状态 |
|---|---|---|
| 动力学算子输入契约与非法输入测试 | CPU / Python | 可开始 |
| 从黄金轨迹抽取非 reset 状态做算子对账 | CPU / MuJoCo | 可开始 |
| 分离 kernel、API、分配与传输性能口径 | Python / Profiling | 可开始 |
| 无接触混合物理步：FK → RNEA → integration → obs/reward | NPU / Physics | 讨论中 |
| GPU/NPU 同 checkpoint、同动作、多 seed 复评 | GPU + NPU | 需要测试资源 |
| 设备抽象、benchmark schema、parity 工具上游小 PR | 上游协作 | 讨论中 |

请在 Issue 中说明希望参与的任务、可投入时间和所需硬件。代码审查、复现实验和文档同样重要。

## 如何参与

1. 先开 Issue，描述问题、复现步骤、环境与预期结果。
2. 小改动通过 PR 合入；AtomGit 是代码主仓，GitHub 用于公开讨论和镜像。
3. 精度结论必须附版本、输入、命令和原始日志。
4. 不在公开 Issue 中分享 API key、token 或账号密码。
5. 机构算力或赞助请通过正式合作渠道沟通。

## 算力与模型 API 支持

我们欢迎短期 GPU/NPU 测试时间、CPU runner、模型 API credits，以及机构科研合作。支持用于代码审计、数值分析、文档和实验验证。具体需求与交付以 Issue 或正式合作说明为准。

详见 [协作与支持指南](docs/COLLABORATION.md)、[路线图](ROADMAP.md) 和 [维护说明](MAINTENANCE.md)。

## 许可

本仓库原创文档采用 [Apache-2.0](LICENSE)。引用项目遵守各自许可；官方 Q1 资产不在本仓库重新分发。
