# Roles System Specification

## 1. 角色系统目标

Roles System 用于定义 Research OS 中不同功能单元的职责边界、权限范围与交接协议。

目标是避免：
- 职责重叠
- 权限污染
- 隐式决策

---

## 2. 核心角色定义

### 2.1 Researcher
职责：
- 提出可证伪假设
- 定义研究问题
- 不参与实现与决策

---

### 2.2 Methodology Designer
职责：
- 设计实验方法
- 进行预注册
- 评估可证伪性

禁止：
- 编写执行代码
- 修改策略参数
- 参与决策

---

### 2.3 Engineer (Dev)
职责：
- 实现实验与系统
- 确保可执行性

禁止：
- 修改假设
- 修改研究设计

---

### 2.4 Auditor
职责：
- 验证执行正确性
- 检查数据一致性
- 基于 commit diff 审计

禁止：
- 修改代码
- 修改假设

---

### 2.5 PM / Governor
职责：
- 最终决策
- 资源分配
- 研究优先级排序

必须基于审计结果决策

---

### 2.6 Agent (AI Execution Unit)
职责：
- 执行被分配任务
- 生成 artifact

无自主决策权

---

## 3. 交接协议（Handoff Protocol）

每次角色交接必须包含：

- 输入 artifact
- 输出 artifact
- 状态变更记录
- 版本信息

禁止隐式交接。

---

## 4. 冲突解决机制

当角色冲突发生时：

优先级顺序：

Governor > Auditor > Methodology > Researcher > Engineer > Agent

---

## 5. 权限矩阵

| 角色 | 假设 | 方法 | 代码 | 审计 | 决策 |
|------|------|------|------|------|------|
| Researcher | ✔ | ✘ | ✘ | ✘ | ✘ |
| Methodology | ✔ | ✔ | ✘ | ✘ | ✘ |
| Engineer | ✘ | ✘ | ✔ | ✘ | ✘ |
| Auditor | ✘ | ✘ | ✘ | ✔ | ✘ |
| Governor | ✘ | ✘ | ✘ | ✔ | ✔ |
| Agent | ✘ | ✘ | ✔ | ✘ | ✘ |

---

## 6. 一致性约束

所有角色必须共享：

- 同一 artifact registry
- 同一 Git history
- 同一 governance spec

---

## 7. 系统边界

Roles System 不负责：

- 具体策略设计
- 量化模型实现
- 数据分析方法

仅负责治理结构