# Artifact Lifecycle Specification

## 1. Artifact 定义

Artifact 是 Research OS 中的最小可治理单元，用于承载所有研究产物。

包括但不限于：
- hypothesis（假设）
- dataset（数据集）
- experiment（实验）
- model（模型）
- report（报告）
- decision（决策）

---

## 2. Artifact 核心属性

每个 artifact 必须具备：

- 唯一 ID
- 类型（type）
- 版本（version / git commit）
- 状态（state）
- 依赖关系（dependencies）
- 创建时间

---

## 3. 生命周期状态机

### 3.1 状态定义

- Draft：草稿阶段
- Registered：已预注册
- Frozen：冻结（禁止修改）
- Executed：已执行
- Audited：已审计
- Approved：已批准进入决策
- Rejected：被否决
- Deprecated：废弃

---

## 4. 状态流转规则

### 4.1 正向流程

Draft → Registered → Frozen → Executed → Audited → Approved → Decision

### 4.2 非正常路径

- Rejected：任意阶段可进入
- Deprecated：任意阶段可进入

---

## 5. 冻结机制（Freeze Rule）

一旦进入 Frozen：

- 不允许修改 hypothesis
- 不允许修改 method
- 不允许修改 dataset scope

任何变更必须创建新 artifact。

---

## 6. 审计绑定

Audited 状态必须绑定：

- commit diff
- execution log
- dataset hash

审计结果必须可复现。

---

## 7. 命名规范

格式：

```
[type]_[domain]_[date]_[short_id]
```

示例：

```
hypothesis_etf_momentum_20260630_a1
```

---

## 8. 归档规则

- Deprecated artifact 必须移动至 archive view
- 不允许物理删除
- 必须保留 lineage

---

## 9. 依赖图

所有 artifact 必须显式声明依赖关系：

- dataset → experiment
- experiment → report
- report → decision

---

## 10. 系统一致性约束

Artifact lifecycle 必须与：

- research_governance
- roles_system
- CLAUDE.md

保持一致