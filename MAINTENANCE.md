# 仓库维护说明

## 主仓与镜像

- AtomGit `GewisLab/q1-collaboration` 是唯一代码主仓。
- GitHub `GewisLab/q1-collaboration` 是公开镜像，用于 Issue、Discussion 和社区可见性。
- 开发提交先推 AtomGit；GitHub 由 `.github/workflows/mirror.yml` 每 6 小时或手动触发同步。
- GitHub 镜像会把 `README.en.md` 复制为默认 `README.md`，中文原文保存为 `README.zh.md`。

## 日常提交

```bash
git push atomgit main
gh workflow run mirror.yml --repo GewisLab/q1-collaboration
```

不要直接把 GitHub 镜像当作开发主仓。手动同步后检查：

```bash
gh run list --repo GewisLab/q1-collaboration --workflow mirror.yml --limit 3
```

## Issue 维护

GitHub 与 AtomGit 的 Issue 不会自动同步，需要分别维护：

- 社区协作者和资源支持：GitHub Issue + 对应 AtomGit Issue；
- 官方技术讨论：AtomGit `QyroTech/primebot_rl_mjlab`；
- 实现代码：`GewisLab/q1-task-bench`；
- PR 先确认上游意愿，再按小模块提交。

当前公开入口：

- 协作支持：https://github.com/GewisLab/q1-collaboration/issues/1
- 输入契约任务：https://github.com/GewisLab/q1-collaboration/issues/2
- 非 reset 对账：https://github.com/GewisLab/q1-collaboration/issues/3
- 性能口径：https://github.com/GewisLab/q1-collaboration/issues/4
- 官方 Ascend 后端讨论：https://atomgit.com/QyroTech/primebot_rl_mjlab/issues/1
- 官方 benchmark schema 提案：https://atomgit.com/QyroTech/primebot_rl_mjlab/issues/2

## 发布边界

- 不在公开 Issue 中分享密钥、token 或私有数据。
- 不把 Warp CPU 重放称为 NPU 物理对齐。
- 不把算子级结果称为端到端验收。
- 机构算力或赞助通过正式渠道沟通。
- GitHub 联系方式使用 [@hackerjackL](https://github.com/hackerjackL)。
