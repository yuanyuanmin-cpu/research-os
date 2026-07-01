# Evidence Format Specification (Research OS)

## 1. 目标

Evidence Format Specification 定义 Research OS 中所有“证据（evidence）”的标准结构，使所有实验结果、日志、指标与审计输入具备统一机器可读格式。

其核心目标是：

- 消除非结构化研究输出
- 建立统一审计输入格式
- 支持自动化验证与回放（replayability）

---

## 2. 证据系统定义

在 Research OS 中，Evidence 是连接以下三者的桥梁：

- Execution（执行）
- Audit（审计）
- Decision（决策）

所有 evidence 必须来源于 Execution Protocol 输出。

---

## 3. Evidence 基本结构

所有 evidence 必须为 JSON-like 结构（或等价结构化格式）：

```json
{
  "evidence_id": "string",
  "experiment_id": "string",
  "artifact_ref": "string",
  "timestamp": "ISO-8601",
  "execution_commit": "git_hash",

  "dataset": {
    "name": "string",
    "version": "string",
    "hash": "string"
  },

  "parameters": {
    "immutable": true,
    "content": {}
  },

  "metrics": {
    "primary": {},
    "secondary": {}
  },

  "logs": {
    "runtime": {},
    "events": []
  },

  "status": "success | failure",
  "failure_type": "F1 | F2 | F3 | F4 | null"
}
```

---

## 4. 不可变性约束

Evidence 一旦生成必须满足：

- 不可修改（immutable）
- 不可重排序（order-stable logs）
- 不可选择性删除字段

任何变更必须生成新的 evidence_id。

---

## 5. Metrics 规范

### 5.1 Primary Metrics
必须用于最终决策：

- Sharpe ratio / accuracy / loss / uplift 等

### 5.2 Secondary Metrics
用于辅助分析：

- volatility
- drawdown
- error rate

禁止将 secondary metrics 误用为决策依据。

---

## 6. Log 规范

Logs 必须满足：

- event-based
- timestamped
- deterministic ordering

示例：

```json
{
  "events": [
    {"t": "...", "event": "start"},
    {"t": "...", "event": "load_data"},
    {"t": "...", "event": "compute_metrics"}
  ]
}
```

---

## 7. Hash 与可追溯性

所有 evidence 必须绑定：

- dataset hash
- execution commit hash
- parameter snapshot hash

用于保证 replay consistency。

---

## 8. 失败证据规范

失败不是缺失，而是 evidence 的一种合法状态：

- status = failure
- 必须包含 failure_type
- 必须保留 logs

禁止“静默失败”。

---

## 9. 审计输入接口

Audit system 只能依赖 evidence，不得依赖：

- 自然语言解释
- 非结构化输出
- 临时变量

---

## 10. 与系统关系

Evidence Format 依赖：

- execution_protocol
- artifact_lifecycle

并为以下模块提供输入：

- audit system
- decision system
- governance layer
