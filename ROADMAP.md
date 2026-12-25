# 路线图 / Roadmap

## 阶段一：算子可信度

- [ ] 统一 Tensor、设备、dtype、shape、contiguous、有限值和空批次校验。
- [ ] 固定 Q1 拓扑契约：free root、地址布局、关节轴归一化。
- [ ] 黄金 native 模型与原始 XML 参考分开报告。
- [ ] 从 20/100/500 步轨迹抽取非 reset 状态对账。
- [ ] 缓存版本化和非法输入测试。

验收：同一参考模型、同一输入、逐元素门禁通过；错误输入明确失败。

## 阶段二：无接触混合物理

- [ ] FK → RNEA → explicit integration → obs/reward。
- [ ] 20/100/500 步短轨迹和随机状态测试。
- [ ] 分离纯 kernel、API、分配和传输成本。

验收：无接触场景轨迹误差可控，不静默回退，结果可复现。

## 阶段三：Q1 专用接触与约束

- [ ] 固定脚底碰撞体的接触检测。
- [ ] 固定规模接触 buffer 与多接触测试。
- [ ] pyramidal friction、PGS/Newton、warmstart。
- [ ] 关节限位、执行器与 implicitfast 语义。

验收：单脚、多脚和终止场景稳定；报告收敛率、接触数和长轨迹误差。

## 阶段四：端到端双端验收

- [ ] 同一正式 checkpoint、同动作、多 seed。
- [ ] qpos/qvel/obs/reward/done 与训练吞吐。
- [ ] 通用工具以小 PR 向上游贡献。

验收：在明确容差内一致，不宣称逐位一致或通用物理引擎。
