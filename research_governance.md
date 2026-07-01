# Research Governance Specification

## 1. 研究治理目标

Research Governance 的目标是确保所有研究过程具备三种属性：

- 可审计（Auditable）
- 可复现（Reproducible）
- 可追溯（Traceable）

任何不满足上述属性的研究结果视为无效。

---

## 2. 研究问题定义

所有研究必须以结构化问题形式表达：

- 必须是可证伪（Falsifiable）
- 必须包含明确输入与输出
- 必须定义成功指标（Metrics）

禁止：模糊问题（如“是否有效？”无定义标准）

---

## 3. 预注册机制（Pre-registration）

所有研究必须在执行前完成预注册：

内容包括：
- 假设（Hypothesis）
- 数据范围
- 方法描述
- 排除条件
- 成功指标

预注册完成后进入冻结状态，禁止事后修改。

---

## 4. 假设管理

### 4.1 假设类型
- H0：零假设
- H1：研究假设
- Hc：竞争假设

### 4.2 假设生命周期

Draft → Registered → Locked → Tested → Evaluated → Archived

禁止跳阶段修改。

---

## 5. 证据等级体系

### Level 0
- 未记录实验
- 非可复现输出

### Level 1
- 单次实验结果

### Level 2
- 多次重复验证

### Level 3
- 跨数据集验证

### Level 4
- 生产环境验证

最终决策必须基于 Level ≥ 2。

---

## 6. 引用与依赖规范

所有研究必须记录：

- 数据来源
- 模型版本
- 参数版本
- 代码 commit

禁止隐式依赖。

---

## 7. 审查机制

### 7.1 Methodology Gate
- 检查可证伪性
- 检查过拟合风险
- 检查样本偏差

### 7.2 Audit Gate
- 检查执行一致性
- 检查数据一致性
- 检查假设一致性

---

## 8. 废弃机制（Deprecation）

当满足以下条件时必须废弃研究：

- 不可复现
- 数据失效
- 假设错误不可修复

废弃必须保留历史记录，不可删除。

---

## 9. 版本控制要求

所有研究必须绑定 Git commit：

- experiment_id → commit hash
- dataset version → tag
- report → immutable snapshot
