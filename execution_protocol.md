# Execution Protocol (Research OS)

## 1. 目标

Execution Protocol 定义 Research OS 中“实验如何被执行”的标准流程，使所有研究能够从 artifact 进入可运行系统，并保证结果可审计与可复现。

该协议是 Research OS 从“治理系统”进入“运行系统”的关键层。

---

## 2. 执行模型总览

所有实验执行必须遵循以下链路：

Artifact (Frozen) → Execution Plan → Run → Log Capture → Audit Input

任何跳步执行视为无效。

---

## 3. 执行前置条件（Pre-execution Gate）

执行必须满足：

### 3.1 Artifact 状态
- hypothesis = Frozen
- method = Frozen
- dataset = Versioned

### 3.2 Pre-registration 完成
必须存在：
- 明确假设
- 明确指标
- 明确排除条件

### 3.3 审计准备
必须预留：
- log schema
- metric schema
- failure mode definition

---

## 4. Execution Plan 标准结构

每个执行任务必须生成 Execution Plan：

- experiment_id
- artifact reference
- dataset version
- execution environment
- parameters (immutable)
- expected outputs
- failure conditions

Execution Plan 一旦生成即冻结。

---

## 5. 执行过程规范

### 5.1 不可变性原则
执行过程中禁止：
- 修改参数
- 修改数据范围
- 修改评价指标

### 5.2 日志强制记录
必须记录：
- input snapshot
- output snapshot
- runtime environment
- random seed（如适用）

---

## 6. 结果结构化输出

所有 execution result 必须输出为结构化 artifact：

- metrics.json
- logs.json
- summary.md

禁止非结构化输出作为最终结果。

---

## 7. 失败处理机制

失败必须分类：

- F1: 环境错误
- F2: 数据错误
- F3: 假设错误
- F4: 实现错误

不同失败类型进入不同修复路径，不允许统一模糊处理。

---

## 8. Execution → Audit 接口

Execution 输出必须提供：

- commit hash
- execution log hash
- dataset hash
- parameter snapshot

Audit 只能基于这些信息进行验证。

---

## 9. 禁止行为

- 禁止在执行阶段调整假设
- 禁止隐藏失败结果
- 禁止选择性报告指标

---

## 10. 与系统其他模块关系

- 依赖 artifact_lifecycle（状态约束）
- 依赖 research_governance（预注册规则）
- 向 audit system 提供输入
