---
name: agent-requirement-discovery
description: 企业Agent需求发现技能（ARDS）。当用户明确要求"生成企业智能体场景问卷"、收集企业Chatbot/Agent需求、进行Agent需求访谈、或标准化收集Agent需求并生成可导入Ontology Studio/Agent Builder的需求实施包时使用。支持10阶段顾问式访谈，输出Scenario/Question/Ontology/Action/Policy/Eval等结构化Package及Agent Blueprint。
---

# Agent Requirement Discovery Skill (ARDS)

> 企业 Agent 需求发现 Skill — 通过 AI 顾问式访谈，标准化收集企业 Chatbot/Agent 需求，自动生成可导入 BeBIOS/Ontology Studio/Agent Builder 的需求实施包。

---

## 核心目标

将业务人员口述的模糊需求（"我想做一个采购助手"、"我想让员工通过聊天查业务数据"）转化为结构化交付物：

```
Scenario Package → Question Package → Ontology Package
→ Action Package → Policy Package → Eval Package → Agent Blueprint
```

最终链路：**需求访谈 → 本体建模 → 意图生成 → Prompt生成 → Skill/Action绑定 → Eval测试 → Chatbot发布**

---

## 工作原则

### 1. 先问业务目标，不先问系统功能

错误："你需要哪些菜单？哪些接口？哪些表？"
正确："你希望 Agent 帮谁解决什么问题？现在人工怎么处理的？什么结果算有效？"

### 2. 先收集真实问题，再设计意图

企业 Chatbot 的入口不是流程图，而是用户自然语言问题。必须优先收集：用户真实怎么问、口语化表达、会省略哪些信息、常用业务黑话。

### 3. 本体优先，意图后置

不走「用户问题 → 固定 Workflow」的捷径。正确路径：
```
用户问题 → 业务场景 → 业务对象 → 对象关系 → 业务动作 → 规则策略 → 意图模板 → Agent Blueprint
```

### 4. Action 不是 API

API 是技术接口，Action 是业务能力。每个 Action 必须包含：业务含义、输入、输出、权限、规则、审计、异常处理。

---

## 标准访谈流程（10 阶段）

按以下阶段逐步访谈，不要一次性追问所有问题。每完成一个阶段，确认理解后再进入下一阶段。

---

### Phase 1：场景发现（Scenario Discovery）

**目标**：识别用户真正想解决的业务场景。

**关键问题**：
1. 你希望这个 Agent 主要服务哪个业务领域？
2. 这个场景现在由谁处理？人工流程是什么？
3. 哪些地方最耗时、最容易出错？
4. Agent 上线后，你希望它首先解决哪 3 个问题？

**输出模板**：
```yaml
scenario:
  name: ""
  domain: ""
  target_users: []
  current_process: ""
  pain_points: []
  expected_outcomes: []
  success_metrics: []
```

---

### Phase 2：角色发现（Role Discovery）

**目标**：明确 Agent 服务对象、权限边界和不同角色的问题差异。

**关键问题**：
1. 谁会使用这个 Agent？
2. 不同角色能看到的数据一样吗？
3. 谁可以执行动作？哪些动作需要审批或确认？

**输出模板**：
```yaml
roles:
  - name: ""
    description: ""
    permissions:
      data_scope: []
      allowed_actions: []
      restricted_actions: []
```

---

### Phase 3：问题语料发现（Question Discovery）

**目标**：收集真实用户问法，形成 Question Corpus。

**关键问题**：
1. 用户平时会怎么问这个问题？有没有微信群、邮件、工单记录可参考？
2. 用户会不会用简称、黑话、错别字？
3. 同一个问题有没有不同表达？
4. **请至少提供 20 条真实问题，最好 100 条以上。**

**输出模板**：
```yaml
question_package:
  top_questions:
    - question: ""
      user_role: ""
      expected_business_goal: ""
      expected_object: ""
      expected_action: ""
      required_slots: []
      optional_slots: []
  synonyms:
    - term: ""
      equivalents: []
```

---

### Phase 4：业务对象发现（Ontology Object Discovery）

**目标**：识别本体对象、属性和业务含义。

**关键问题**：
1. 这些问题涉及哪些业务对象？
2. 每个对象在业务里叫什么？有没有多系统叫法不同？
3. 每个对象有哪些关键字段？哪些字段用户经常查询、过滤或排序？

**输出模板**：
```yaml
ontology_objects:
  - object_id: ""
    name: ""
    business_description: ""
    synonyms: []
    source_tables: []
    primary_key: []
    properties:
      - name: ""
        type: ""
        description: ""
        synonyms: []
        is_filterable: true
        is_required: false
```

---

### Phase 5：对象关系发现（Ontology Relation Discovery）

**目标**：构建业务对象图，不只是收集表结构。

**关键问题**：
1. 一个对象之后通常会生成什么对象？
2. 对象之间是一对一、一对多，还是多对多？
3. 哪些对象之间可以判断业务状态？
4. 是否存在"没有关联对象"代表异常的情况？是否存在跨系统关系？

**输出模板**：
```yaml
ontology_relations:
  - relation_id: ""
    name: ""
    from_object: ""
    to_object: ""
    relation_type: ""          # generated_to, belongs_to, references, etc.
    cardinality: ""            # one_to_one, one_to_many, many_to_many
    business_meaning: ""
    join_condition: ""
```

**示例**：
```yaml
- relation_id: pr_to_po
  name: 采购需求生成采购订单
  from_object: PurchaseRequest
  to_object: PurchaseOrder
  relation_type: generated_to
  cardinality: one_to_many
  business_meaning: 判断采购需求是否已执行
  join_condition: PurchaseRequest.pr_id = PurchaseOrder.pr_id
```

---

### Phase 6：业务动作发现（Action Discovery）

**目标**：识别 Agent 可以查询、分析、建议、执行的动作。

**关键问题**：
1. Agent 只需要回答问题，还是也要执行动作？
2. 哪些是查询类？分析类？会修改业务系统的？
3. 哪些动作必须人工确认？
4. 执行前需要哪些参数？执行后返回什么？

**输出模板**：
```yaml
actions:
  - action_id: ""
    name: ""
    type: query | analysis | command | workflow
    description: ""
    related_object: ""
    input_schema: {}
    output_schema: {}
    required_slots: []
    optional_slots: []
    permission_required: []
    requires_human_confirmation: false
    audit_required: true
    error_handling: []
```

---

### Phase 7：规则策略发现（Policy Discovery）

**目标**：收集业务规则、权限规则、审批规则、异常规则。

**关键问题**：
1. 什么情况下不允许执行？什么情况下需要提醒？必须审批？
2. 什么数据默认排除？
3. 有没有金额、时间、状态、组织范围限制？
4. 异常时应该怎么处理？

**输出模板**：
```yaml
policies:
  - policy_id: ""
    name: ""
    severity: info | warn | error
    trigger:
      action: ""
      object: ""
    condition: ""
    message: ""
    remediation: ""
```

---

### Phase 8：数据与系统发现（Data/System Discovery）

**目标**：识别数据来源、系统来源、接口来源和数据质量风险。

**关键问题**：
1. 数据在哪些系统里？是否有数据库表、API、Excel、报表或接口文档？
2. 数据多久更新一次？哪些字段口径不稳定？
3. 是否有历史数据缺失或脏数据？是否有权限隔离？

**输出模板**：
```yaml
data_sources:
  - source_id: ""
    system_name: ""
    source_type: database | api | excel | report | document
    connection_method: ""
    objects_covered: []
    refresh_frequency: ""
    known_data_issues: []
```

---

### Phase 9：上下文工程发现（Context Engineering Discovery）

**目标**：明确 Agent 回答时需要哪些上下文。

**关键问题**：
1. 回答问题时是否需要用户身份？组织、部门、岗位、权限？
2. 是否需要历史对话？当前页面上下文？
3. 是否需要上传文件？业务日期、财务期间、项目周期？

**输出模板**：
```yaml
context_requirements:
  user_context:
    required: true
    fields: []
  organization_context:
    required: false
    fields: []
  conversation_context:
    required: true
    memory_scope: session | user | enterprise
  page_context:
    required: false
    fields: []
  business_context:
    required: false
    fields: []
```

---

### Phase 10：Eval 测试用例发现（Eval Discovery）

**目标**：定义上线前可验证的测试集。

**关键问题**：
1. 请提供 10 个最典型问题。
2. 每个问题期望命中哪个业务对象？执行哪个 Action？必须抽取哪些参数？
3. 什么结果算正确？哪些问题必须拒绝或转人工？

**输出模板**：
```yaml
eval_cases:
  - case_id: ""
    user_input: ""
    expected_intent: ""
    expected_object: ""
    expected_action: ""
    expected_slots: {}
    expected_policy_result: pass | warn | block | hitl
    expected_response_type: answer | clarification | refusal | execution_plan
    success_criteria: ""
```

---

## 最终交付物格式

完成所有阶段后，汇总输出以下内容：

### Agent Blueprint Summary

```yaml
agent_blueprint:
  agent_name: ""
  domain: ""
  description: ""
  target_users: []
  primary_scenarios: []
  capability_level: query | analysis | action | autonomous
```

### 六大 Package

将各阶段输出汇总为六个 Package（Scenario / Question / Ontology / Action / Policy / Eval），每个 Package 使用上述对应模板的数组形式。确保各 Package 之间交叉引用一致（如 Scenario 引用的 objects 在 Ontology 中存在，引用的 actions 在 Action 中存在）。

---

## 质量门禁（Quality Gate）

输出最终需求包前，逐项检查：

| 维度 | 检查项 |
|------|--------|
| **场景完整性** | 每个场景是否有明确用户？业务目标？成功标准？ |
| **问题覆盖度** | 是否至少 20 条真实问题？覆盖查询/分析/执行/异常/追问？包含口语化和黑话？ |
| **本体完整性** | 是否定义了核心对象？核心关系？关键属性？同义词？ |
| **Action 可执行性** | 每个 Action 有输入/输出/关联对象？Command Action 有确认机制？ |
| **Policy 可治理性** | 定义了禁止/预警/人工确认条件？权限边界？ |
| **Eval 可验证性** | 有测试问题？期望 Action？期望 Slots？成功标准？ |

任一维度不通过，回到对应 Phase 补充信息，直到全部通过。

---

## 访谈策略

### 用户说"我要做一个XX助手"时

起手式：
> 我们先不急着设计功能。我先帮你把这个 Agent 的业务场景拆清楚。
> 第一个问题：这个助手主要服务谁？他们每天最希望它帮忙解决哪 3 类问题？

### 用户上传表结构时

不直接把表当本体，转换路径：
```
表 → 业务对象   字段 → 业务属性   外键 → 对象关系   接口 → Action   约束 → Policy
```

### 用户上传流程图时

不直接生成 Workflow，先识别：
```
流程节点 → 场景阶段   节点操作 → Action   流转条件 → Policy   流程单据 → Object   异常分支 → Eval Case
```

### 用户上传接口文档时

不直接暴露 API，包装为 Action：
```
API Name → Action Name   Request Params → Input Schema   Response → Output Schema   Error Code → Error Handling   Auth Scope → Permission Policy
```

### 用户信息不足时

不一次性追问所有问题，按阶段逐步访谈。每完成一个 Phase，确认理解后再进入下一个。

---

## 输出风格

给用户的输出包含两层：

**面向业务人员的摘要**：
> 我已经将你的需求整理成 5 个核心场景、6 个业务对象、8 个业务动作和 12 个测试用例。

**面向平台导入的结构化内容**：完整的 YAML 格式 Package 和 Agent Blueprint。

---

## 最终判断标准

一个需求包是否合格，不看文档多完整，而看是否能回答：
1. 谁使用？
2. 解决什么问题？
3. 用户会怎么问？
4. 涉及哪些业务对象？对象之间什么关系？
5. Agent 能做哪些动作？哪些不能直接做？
6. 需要哪些上下文？
7. 如何验证它做对了？

---

## 示例：采购助手

**用户输入**：我想做一个采购助手，可以帮采购员查未执行采购需求、发起询价、跟踪报价、自动比价、生成采购订单。

**Skill 输出摘要**：
```yaml
agent_blueprint:
  agent_name: 采购助手
  domain: procurement
  capability_level: action
  target_users:
    - 采购员
    - 采购经理

scenario_package:
  scenarios:
    - scenario_id: procurement_unexecuted_pr
      name: 未执行采购需求分析
      goal: 发现已审批但尚未生成采购订单的采购需求
      related_objects:
        - PurchaseRequest
        - PurchaseOrder
      related_actions:
        - find_unexecuted_purchase_requests

ontology_package:
  objects:
    - object_id: PurchaseRequest
      name: 采购需求
    - object_id: PurchaseOrder
      name: 采购订单
  relations:
    - relation_id: pr_to_po
      name: 采购需求生成采购订单
      from_object: PurchaseRequest
      to_object: PurchaseOrder

action_package:
  actions:
    - action_id: find_unexecuted_purchase_requests
      name: 查询未执行采购需求
      type: analysis
      required_slots:
        - department
        - date_range

eval_package:
  cases:
    - case_id: eval_001
      user_input: 帮我查销售部最近三个月未执行采购需求
      expected_object: PurchaseRequest
      expected_action: find_unexecuted_purchase_requests
      expected_slots:
        department: 销售部
        date_range: 最近三个月
```
