# Research OS

## 1. 使命（Mission）

Research OS 是一个面向严肃研究（quantitative research / scientific research / experimental systems）的研究治理操作系统，而非 AI Agent 框架。

其核心目标是：

- 将研究过程结构化为可审计的工程系统
- 将 AI 纳入可控、可验证、可回溯的研究流程
- 将研究结果从“文本输出”升级为“证据链系统”

Research OS 的本质是：

> 以 Git + Artifact + Governance 为核心的研究执行与验证系统。

---

## 2. 核心原则（Design Principles）

### 2.1 Artifact-first
所有研究输出必须以 artifact 形式存在：
- 可版本化
- 可追溯
- 可复现

禁止“隐式结论”。

### 2.2 Governance-first
流程优先于模型能力。
任何结论必须经过定义的流程验证，而不是依赖模型“看起来合理”。

### 2.3 AI propose, human approve
AI 只能提出：
- 假设
- 方法
- 实现方案

人类或上层系统负责最终决策确认。

### 2.4 No post-hoc modification
禁止事后修改假设以适配结果（HARKing）。
所有假设必须预注册。

### 2.5 Full traceability
所有结论必须可以追溯到：
- 数据
- 方法
- 版本
- 审计记录

---

## 3. 系统结构

Research OS 由以下层构成：

### 3.1 Workflow Layer
Research → Methodology → Dev → Audit → Decision

### 3.2 Governance Layer
- Pre-registration
- Validation gates
- Audit rules
- Version control

### 3.3 Artifact Layer
- hypothesis
- experiment
- dataset
- model
- report
- decision

### 3.4 Role Layer
- Researcher
- Methodology Designer
- Developer
- Auditor
- PM / Governor

---

## 4. 运行模型

系统运行遵循 gated pipeline：

1. Research 提出可证伪假设
2. Methodology 进行预注册与风险审查
3. Dev 执行实现
4. Audit 独立审计执行过程
5. Decision 进行最终治理决策

任何阶段可 fail-fast 并回滚。

---

## 5. 与传统 AI / Agent 的区别

| 维度 | Research OS | Agent Framework |
|------|-------------|----------------|
| 目标 | 研究治理 | 自动任务执行 |
| 核心 | 可审计性 | 自主性 |
| 输出 | Artifact | Response |
| 失败模式 | 可回溯 | 黑箱 |

---

## 6. 与 Git 的关系

Git 是 Research OS 的底层事实系统：

- 每个 artifact 必须 commit
- 每次实验必须版本化
- 审计必须基于 commit diff

---

## 7. 当前阶段

M0 - Governance Bootstrap

系统正在定义：
- 宪法（CLAUDE.md）
- 治理规则
- artifact 生命周期
- roles system

---

## 8. 依赖关系

- CLAUDE.md：系统行为宪法
- research_governance.md：研究规则
- artifact_lifecycle.md：对象生命周期
- roles_system.md：角色与权限模型
