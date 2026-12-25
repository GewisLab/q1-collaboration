# 第一个 Issue：认领前必读

本仓库用于路线图、任务认领和资源支持讨论。实现代码请提交到 `GewisLab/q1-task-bench`，并通过 PR 链接回这里。

## 开始之前

1. 阅读 [路线图](ROADMAP.md) 与 [协作指南](docs/COLLABORATION.md)。
2. 确认任务范围、复现命令和验收标准。
3. 不要在公开 Issue 中分享密钥、账号或私有数据。
4. 精度结论必须包含版本、设备、输入和原始日志。

## 任务 Issue

请为每个独立任务建立一个 Issue，至少包含：

- 问题与目标；
- 当前行为 / 复现结果；
- 预期行为；
- 环境和输入；
- 建议的实现边界；
- 验收命令或测试。

代码主仓：https://github.com/GewisLab/q1-task-bench  
AtomGit 主仓：https://atomgit.com/GewisLab/q1-task-bench

## PR 约定

- 一个 PR 只做一件可验证的事；
- 通用能力优先提上游小 PR；
- Ascend 专属实现保留在 `q1-task-bench/ascend`；
- 不提交官方资产或大文件，除非仓库明确允许；
- 在 PR 中说明测试、未覆盖范围和性能影响。
