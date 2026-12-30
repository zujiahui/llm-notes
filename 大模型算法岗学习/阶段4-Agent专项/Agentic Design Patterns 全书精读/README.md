---
title: Agentic Design Patterns 全书精读 - 目录
stage: 4
stage_name: Agentic Design Patterns 全书精读
tags:
  - 索引
  - agentic
  - 设计模式
  - 面试
---

# 《Agentic Design Patterns》全书精读 · 目录

> 书名：*Agentic Design Patterns: A Hands-On Guide to Building Intelligent Systems*（Antonio Gullí）
> 本地 PDF：`personal/Agentic Design Patterns A Hands-On Guide to Building Intelligent Systems (Antonio Gullí).pdf`（458 页）
> 本书提取 **21 个 Agentic 设计模式**，每个模式配 LangChain/LangGraph、CrewAI、Google ADK 三套框架的实战代码，是 Agent 设计模式的系统化手册。

## 全书主线（一个完整的故事）

> 核心论点：光有强大的 LLM 不够，可靠完成复杂目标需要**结构 + 设计**。设计模式是"agentic canvas（智能体画布）"上的成熟技法。

按"从简单到复杂"组织成四幕：

```
第一幕 基础模式   —— 让一个 LLM 会做事（Prompt Chaining → Routing → Parallelization）
第二幕 认知模式   —— 让 Agent 会思考（Reflection → Tool Use → Planning）
第三幕 协作模式   —— 让多个 Agent 会协作（Multi-Agent Collaboration）
第四幕 工程化能力 —— 让 Agent 能上生产（记忆、MCP、异常、HITL、RAG、A2A、护栏、评测…）
```

## 章节索引 + 去重映射

**原则**：与已有 `阶段4-Agent专项` 笔记重叠的，**引用 + 补增量**，不重复写；全新主题**新建**。

| 章 | 模式 | 类型 | 处理 | 状态 |
|---|---|---|---|---|
| 1 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/01-Prompt-Chaining提示链\|Prompt Chaining]] | 全新 | 新建 | ✅ 完成 |
| 2 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/02-Routing路由\|Routing]] | 全新 | 新建 | ✅ 完成 |
| 3 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/03-Parallelization并行化\|Parallelization]] | 全新 | 新建 | ✅ 完成 |
| 4 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/04-Reflection反思\|Reflection]] | 重叠 `4.1` | 引用+补增量 | ✅ 完成 |
| 5 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/05-ToolUse工具调用\|Tool Use]] | 重叠 `4.2` | 引用+补增量 | ✅ 完成 |
| 6 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/06-Planning规划\|Planning]] | 重叠 `4.5` | 引用+补增量 | ✅ 完成 |
| 7 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/07-MultiAgent协作\|Multi-Agent Collaboration]] | 重叠 `4.5` | 引用+补增量 | ✅ 完成 |
| 8 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/08-MemoryManagement记忆管理\|Memory Management]] | 重叠 `4.4`/`4.6` | 引用+补增量 | ✅ 完成 |
| 9 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/09-LearningAdaptation学习与适应\|Learning and Adaptation]] | 重叠 `4.8` RSI | 引用+补增量 | ✅ 完成 |
| 10 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/10-MCP模型上下文协议\|MCP]] | 重叠 `4.2` | 引用+补增量 | ✅ 完成 |
| 11 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/11-GoalSetting目标设定与监控\|Goal Setting and Monitoring]] | 全新 | 新建 | ✅ 完成 |
| 12 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/12-ExceptionHandling异常处理与恢复\|Exception Handling and Recovery]] | 重叠 `4.7` | 引用+补增量 | ✅ 完成 |
| 13 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/13-HumanInTheLoop人在环\|Human-in-the-Loop]] | 重叠 `AgentOS` | 引用+补增量 | ✅ 完成 |
| 14 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/14-RAG知识检索\|RAG]] | 重叠 `4.3` | 引用+补增量 | ✅ 完成 |
| 15 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/15-A2A智能体间通信\|A2A]] | 重叠 `4.2` | 引用+补增量 | ✅ 完成 |
| 16 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/16-ResourceAwareOptimization资源感知优化\|Resource-Aware Optimization]] | 全新 | 新建 | ✅ 完成 |
| 17 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/17-ReasoningTechniques推理技术\|Reasoning Techniques]] | 重叠 `4.1` | 引用+补增量 | ✅ 完成 |
| 18 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/18-Guardrails护栏与安全\|Guardrails / Safety]] | 重叠 `AgentOS` | 引用+补增量 | ✅ 完成 |
| 19 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/19-EvaluationMonitoring评估与监控\|Evaluation and Monitoring]] | 重叠 `AgentOS` 第8章 | 引用+补增量 | ✅ 完成 |
| 20 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/20-Prioritization优先级排序\|Prioritization]] | 全新 | 新建 | ✅ 完成 |
| 21 | [[大模型算法岗学习/阶段4-Agent专项/Agentic Design Patterns 全书精读/21-ExplorationDiscovery探索与发现\|Exploration and Discovery]] | 全新 | 新建 | ✅ 完成 |

**附录**（待处理，是否继续由用户决定）：
- 附录A 高级提示技术（CoT/ToT/ReAct/APE）→ 重叠 `4.1`，补增量
- 附录C Agent 框架对比（LangChain/LangGraph/ADK）→ 引用
- 附录E CLI Agent（Claude Code/Gemini CLI/Aider/Copilot）→ 补全 `4.2` CLI 部分
- 附录F 推理引擎内幕（各模型"思考过程"）→ 全新，可选

## 关键概念速查

- **Agentic System**：感知环境 → 决策 → 执行动作的计算实体
- **五步循环**：Get Mission → Scan Scene → Think It Through → Take Action → Learn
- **Agent 复杂度四级**：Level 0 推理引擎 → Level 1 连接 → Level 2 战略 → Level 3 协作多智能体
- **Context Engineering**：战略性选择/打包/管理每个步骤最相关的信息，防注意力过载


---

## 阅读导航与关联

- [[大模型算法岗学习/学习笔记总览|学习笔记总览]]
- [[大模型算法岗学习/阶段4-Agent专项/4.1-Agent与ReAct|Agent 与 ReAct 主线]]
