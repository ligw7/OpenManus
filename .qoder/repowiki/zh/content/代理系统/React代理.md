# React代理

<cite>
**本文引用的文件**
- [app/agent/react.py](file://app/agent/react.py)
- [app/agent/base.py](file://app/agent/base.py)
- [app/agent/toolcall.py](file://app/agent/toolcall.py)
- [app/agent/manus.py](file://app/agent/manus.py)
- [app/schema.py](file://app/schema.py)
- [app/prompt/toolcall.py](file://app/prompt/toolcall.py)
- [app/prompt/planning.py](file://app/prompt/planning.py)
- [app/tool/planning.py](file://app/tool/planning.py)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py)
- [config/config.example.toml](file://config/config.example.toml)
- [README.md](file://README.md)
- [main.py](file://main.py)
- [run_mcp.py](file://run_mcp.py)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统性阐述基于ReAct（推理-行动-观察）范式的代理设计与实现，聚焦于思维-行动-观察循环在代码层面的落地方式：如何通过推理过程制定行动计划，如何执行工具调用，以及如何从观察结果中学习与调整策略。文档还覆盖消息格式、状态转换、决策逻辑、使用示例、调试技巧与性能优化，并与同类代理类型进行对比分析。

## 项目结构
本项目采用“分层+功能模块”组织方式：
- agent层：抽象基类与具体代理实现（如ReActAgent、ToolCallAgent、Manus）
- tool层：工具集合与具体工具（如planning、Python执行、浏览器工具等）
- prompt层：系统提示词与下一步提示词模板
- schema层：消息、工具调用、状态等数据模型
- 配置与入口：配置文件、主程序入口、MCP运行器

```mermaid
graph TB
subgraph "代理层"
Base["BaseAgent<br/>基础抽象"]
React["ReActAgent<br/>ReAct抽象"]
ToolCall["ToolCallAgent<br/>工具调用代理"]
Manus["Manus<br/>通用代理"]
end
subgraph "工具层"
TColl["ToolCollection<br/>工具集合"]
Plan["PlanningTool<br/>规划工具"]
end
subgraph "提示词层"
Sys["SYSTEM_PROMPT<br/>系统提示"]
Next["NEXT_STEP_PROMPT<br/>下一步提示"]
end
subgraph "数据模型层"
Msg["Message<br/>消息"]
TC["ToolCall<br/>工具调用"]
State["AgentState<br/>代理状态"]
end
Base --> React
React --> ToolCall
ToolCall --> Manus
ToolCall --> TColl
TColl --> Plan
Sys --> ToolCall
Next --> ToolCall
Msg --> ToolCall
TC --> ToolCall
State --> Base
```

图示来源
- [app/agent/base.py](file://app/agent/base.py#L13-L197)
- [app/agent/react.py](file://app/agent/react.py#L11-L38)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L18-L251)
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)
- [app/tool/planning.py](file://app/tool/planning.py#L14-L364)
- [app/prompt/toolcall.py](file://app/prompt/toolcall.py#L1-L6)
- [app/prompt/planning.py](file://app/prompt/planning.py#L1-L28)
- [app/schema.py](file://app/schema.py#L32-L188)

章节来源
- [app/agent/base.py](file://app/agent/base.py#L13-L197)
- [app/agent/react.py](file://app/agent/react.py#L11-L38)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L18-L251)
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)
- [app/tool/planning.py](file://app/tool/planning.py#L14-L364)
- [app/prompt/toolcall.py](file://app/prompt/toolcall.py#L1-L6)
- [app/prompt/planning.py](file://app/prompt/planning.py#L1-L28)
- [app/schema.py](file://app/schema.py#L32-L188)

## 核心组件
- ReActAgent：定义ReAct范式的核心接口与步进执行流程，强调think/act分离与step封装。
- ToolCallAgent：在ReAct基础上引入工具调用能力，负责LLM推理选择工具、执行工具、记录观察结果。
- Manus：通用代理，继承ToolCallAgent，扩展MCP工具接入、浏览器上下文辅助等。
- BaseAgent：提供统一的状态管理、内存管理、执行循环与卡顿检测/处理。
- 数据模型：Message、ToolCall、AgentState等，支撑消息传递与状态机。
- 提示词：SYSTEM_PROMPT/NEXT_STEP_PROMPT驱动代理的推理与下一步决策。

章节来源
- [app/agent/react.py](file://app/agent/react.py#L11-L38)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L18-L251)
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)
- [app/agent/base.py](file://app/agent/base.py#L13-L197)
- [app/schema.py](file://app/schema.py#L32-L188)
- [app/prompt/toolcall.py](file://app/prompt/toolcall.py#L1-L6)

## 架构总览
ReAct代理遵循“思考-行动-观察-反思”的迭代闭环。BaseAgent提供统一的执行循环与状态机；ReActAgent定义think/act接口；ToolCallAgent将LLM推理与工具调用结合；Manus在此基础上扩展MCP与浏览器能力。

```mermaid
sequenceDiagram
participant U as "用户"
participant A as "BaseAgent.run"
participant R as "ReActAgent.step"
participant T as "ToolCallAgent.think"
participant L as "LLM.ask_tool"
participant C as "ToolCollection"
participant W as "具体工具"
participant O as "ToolCallAgent.act"
U->>A : "输入请求"
A->>R : "进入执行循环"
R->>T : "推理：生成内容/工具调用"
T->>L : "携带system提示与工具参数"
L-->>T : "返回内容+工具调用列表"
T->>A : "写入assistant消息/工具调用"
R->>O : "执行工具调用"
O->>C : "查找并执行工具"
C->>W : "调用工具"
W-->>C : "返回结果/图像"
C-->>O : "返回工具结果"
O->>A : "写入tool消息"
A-->>U : "逐步输出结果"
```

图示来源
- [app/agent/base.py](file://app/agent/base.py#L116-L154)
- [app/agent/react.py](file://app/agent/react.py#L33-L38)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L39-L130)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L131-L165)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L25-L36)

## 详细组件分析

### ReActAgent：抽象与步进
- 角色与职责：定义ReAct范式接口，封装单步执行（先think后act），并暴露可扩展的抽象方法。
- 关键点：
  - think：根据当前记忆与提示生成下一步决策（是否需要行动）。
  - act：执行已决定的行动（通常为工具调用）。
  - step：统一的单步执行流程，便于上层控制。

```mermaid
classDiagram
class BaseAgent {
+name : str
+system_prompt : str
+next_step_prompt : str
+llm : LLM
+memory : Memory
+state : AgentState
+max_steps : int
+current_step : int
+run(request) str
+step() str
+update_memory(...)
+is_stuck() bool
+handle_stuck_state() void
}
class ReActAgent {
+think() bool*
+act() str*
+step() str
}
BaseAgent <|-- ReActAgent
```

图示来源
- [app/agent/base.py](file://app/agent/base.py#L13-L197)
- [app/agent/react.py](file://app/agent/react.py#L11-L38)

章节来源
- [app/agent/react.py](file://app/agent/react.py#L11-L38)
- [app/agent/base.py](file://app/agent/base.py#L13-L197)

### ToolCallAgent：推理-工具-观察
- 角色与职责：在ReAct基础上，将LLM推理与工具调用衔接，形成“思考-行动-观察”闭环。
- 关键流程：
  - think阶段：
    - 将next_step_prompt作为用户消息加入记忆。
    - 调用LLM的ask_tool接口，传入system提示与可用工具参数。
    - 解析响应中的content与tool_calls，按tool_choice策略决定是否继续行动。
    - 写入assistant消息（含tool_calls或纯文本）。
  - act阶段：
    - 逐个执行tool_calls，记录每个工具的观察结果为tool消息。
    - 支持max_observe限制观察长度。
  - 错误处理：
    - 捕获TokenLimitExceeded并终止。
    - 工具参数JSON解析失败、工具不存在、工具执行异常均被记录并返回错误信息。
  - 特殊工具：
    - special_tool_names用于标识终止类工具，触发FINISHED状态。

```mermaid
flowchart TD
Start(["开始 think"]) --> AddNext["添加 next_step_prompt 为用户消息"]
AddNext --> AskLLM["调用 ask_tool 获取 content 与 tool_calls"]
AskLLM --> HasCalls{"存在 tool_calls ?"}
HasCalls --> |否| ContentMode{"tool_choice 模式"}
ContentMode --> |none| WriteAssistant["写入assistant(content)"]
ContentMode --> |required| KeepThinking["保留继续思考"]
ContentMode --> |auto| CheckContent{"content 是否为空?"}
CheckContent --> |是| EndNoOp["结束：无动作"]
CheckContent --> |否| WriteAssistant2["写入assistant(content)"]
HasCalls --> |是| WriteAssistant3["写入assistant(tool_calls)"]
WriteAssistant --> End(["结束 think"])
ActStart(["开始 act"]) --> HasCalls2{"tool_calls 是否为空?"}
HasCalls2 --> |是| RequiredCheck{"tool_choice 是否 required?"}
RequiredCheck --> |是| RaiseErr["抛出缺少工具调用错误"]
RequiredCheck --> |否| ReturnLast["返回最后一条assistant内容"]
HasCalls2 --> |否| ExecLoop["逐个执行工具调用"]
ExecLoop --> RecordTool["记录 tool 消息到 memory"]
RecordTool --> NextTool{"还有下一个工具?"}
NextTool --> |是| ExecLoop
NextTool --> |否| ActEnd(["结束 act"])
```

图示来源
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L39-L130)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L131-L165)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L166-L209)

章节来源
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L18-L251)

### Manus：通用代理与扩展
- 角色与职责：在ToolCallAgent基础上，集成MCP工具、浏览器上下文辅助、人类询问等能力。
- 关键点：
  - 初始化时连接MCP服务器并动态注入工具。
  - 在think前根据最近消息判断浏览器是否在使用，动态替换next_step_prompt以增强上下文。
  - 统一清理资源，断开MCP连接并关闭浏览器。

```mermaid
sequenceDiagram
participant M as "Manus"
participant BC as "BrowserContextHelper"
participant TCA as "ToolCallAgent.think"
participant L as "LLM.ask_tool"
participant MC as "MCP工具集合"
M->>M : "初始化MCP服务器"
M->>BC : "检查最近消息是否包含浏览器工具"
BC-->>M : "返回是否在使用浏览器"
M->>TCA : "调用父类 think"
TCA->>L : "ask_tool 推理"
L-->>TCA : "返回内容/工具调用"
TCA-->>M : "写入assistant消息"
M->>MC : "动态使用MCP工具"
```

图示来源
- [app/agent/manus.py](file://app/agent/manus.py#L67-L113)
- [app/agent/manus.py](file://app/agent/manus.py#L140-L166)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L39-L130)

章节来源
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)

### 数据模型与消息格式
- Message：承载角色、内容、工具调用、工具调用ID、base64图像等字段，支持多种构造方式（system/user/assistant/tool/from_tool_calls）。
- ToolCall：描述一次函数/工具调用，包含id、type、function（name/arguments）。
- AgentState：IDLE/RUNNING/FINISHED/ERROR，配合BaseAgent的状态上下文管理。
- Memory：维护消息列表、最大容量、近期消息获取与截断。

```mermaid
classDiagram
class Message {
+role
+content
+tool_calls
+name
+tool_call_id
+base64_image
+to_dict()
+user_message(...)
+system_message(...)
+assistant_message(...)
+tool_message(...)
+from_tool_calls(...)
}
class ToolCall {
+id
+type
+function : Function
}
class Function {
+name
+arguments
}
class Memory {
+messages : List[Message]
+max_messages
+add_message(msg)
+add_messages(msgs)
+clear()
+get_recent_messages(n)
+to_dict_list()
}
ToolCall --> Function
Memory --> Message
```

图示来源
- [app/schema.py](file://app/schema.py#L54-L188)

章节来源
- [app/schema.py](file://app/schema.py#L32-L188)

### 提示词与系统设计
- ToolCall提示词：SYSTEM_PROMPT定义“能执行工具调用”的角色；NEXT_STEP_PROMPT提供下一步决策引导。
- Planning提示词：强调结构化计划、步骤跟踪与及时完成。
- Planning工具：提供创建/更新/列出/获取/设置活动计划/标记步骤/删除计划等命令，支持状态统计与格式化输出。

章节来源
- [app/prompt/toolcall.py](file://app/prompt/toolcall.py#L1-L6)
- [app/prompt/planning.py](file://app/prompt/planning.py#L1-L28)
- [app/tool/planning.py](file://app/tool/planning.py#L14-L364)

## 依赖关系分析
- 组件耦合：
  - ReActAgent依赖BaseAgent提供的状态机与执行循环。
  - ToolCallAgent依赖LLM的ask_tool能力、ToolCollection工具集合、Message/ToolCall数据模型。
  - Manus在ToolCallAgent之上扩展MCP与浏览器能力，耦合度更高但保持接口一致性。
- 外部依赖：
  - LLM：负责推理与工具选择。
  - 工具集合：ToolCollection统一管理工具注册、执行与错误包装。
  - 配置：config.example.toml提供LLM与MCP等配置入口。

```mermaid
graph LR
React["ReActAgent"] --> Base["BaseAgent"]
ToolCall["ToolCallAgent"] --> React
ToolCall --> LLM["LLM.ask_tool"]
ToolCall --> Coll["ToolCollection"]
ToolCall --> Schema["Message/ToolCall"]
Manus["Manus"] --> ToolCall
Manus --> MCP["MCP客户端"]
Coll --> Tools["具体工具"]
```

图示来源
- [app/agent/react.py](file://app/agent/react.py#L11-L38)
- [app/agent/base.py](file://app/agent/base.py#L13-L197)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L18-L251)
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)
- [app/schema.py](file://app/schema.py#L32-L188)

章节来源
- [app/agent/react.py](file://app/agent/react.py#L11-L38)
- [app/agent/base.py](file://app/agent/base.py#L13-L197)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L18-L251)
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)
- [app/schema.py](file://app/schema.py#L32-L188)

## 性能考量
- 步数上限与卡顿检测：BaseAgent提供duplicate_threshold与is_stuck/handle_stuck_state，避免重复无效循环。
- 记忆截断：Memory默认保留固定数量消息，防止上下文过长导致延迟与成本上升。
- 工具执行批量化：ToolCollection支持顺序执行与批量执行，便于在工具链较长时优化。
- 观察长度限制：ToolCallAgent的max_observe可限制工具输出长度，降低后续LLM输入负担。
- LLM调用策略：合理设置tool_choice（none/auto/required）与system提示，减少不必要的工具调用。

章节来源
- [app/agent/base.py](file://app/agent/base.py#L170-L187)
- [app/schema.py](file://app/schema.py#L159-L188)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L36-L37)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L147-L149)

## 故障排查指南
- 常见问题与定位：
  - Token限制：当ask_tool抛出TokenLimitExceeded时，ToolCallAgent会记录错误并终止，检查LLM配置与消息长度。
  - 工具参数解析失败：JSON解析错误时会返回错误信息，检查工具参数格式。
  - 工具不存在：Unknown tool时需确认ToolCollection中是否注册该工具。
  - 缺少工具调用：tool_choice为required但未提供tool_calls时会抛错。
- 日志与调试：
  - 使用logger记录思考、行动与错误信息，便于回溯。
  - 在BaseAgent.run中每步打印current_step，便于定位卡顿位置。
- 清理与资源回收：
  - Manus在cleanup中断开MCP连接并关闭浏览器，确保环境干净。

章节来源
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L57-L74)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L199-L208)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L134-L136)
- [app/agent/base.py](file://app/agent/base.py#L116-L154)
- [app/agent/manus.py](file://app/agent/manus.py#L131-L139)

## 结论
ReAct代理通过清晰的“思考-行动-观察”闭环实现了可控、可扩展的智能体行为。ReActAgent提供抽象接口，ToolCallAgent将LLM推理与工具调用无缝衔接，Manus进一步扩展了MCP与浏览器能力。借助完善的提示词、数据模型与状态机，该框架既适合教学演示，也具备工程化落地的潜力。

## 附录

### 使用示例与入口
- 快速启动：README提供了安装与运行说明，可通过main.py直接运行通用代理。
- MCP版本：run_mcp.py提供MCP代理的连接与交互入口，支持stdio与sse两种连接方式。
- 配置：config.example.toml展示了LLM与MCP的基本配置项。

章节来源
- [README.md](file://README.md#L119-L138)
- [main.py](file://main.py#L8-L36)
- [run_mcp.py](file://run_mcp.py#L91-L116)
- [config/config.example.toml](file://config/config.example.toml#L1-L114)

### 与其他代理类型的对比
- 与ToolCallAgent对比：
  - ToolCallAgent专注于工具调用与观察记录，适合任务型代理。
  - Manus在ToolCallAgent基础上增加MCP与浏览器能力，适合更复杂的多源工具场景。
- 与PlanningAgent对比：
  - PlanningAgent侧重结构化计划与步骤跟踪，适合需要明确里程碑的任务。
  - ReActAgent更偏向动态探索与即时决策，适合开放性任务。
- 与BrowserAgent/MCPAgent/SWEAgent对比：
  - 浏览器/软件工程等专用代理在领域内能力更强，但ReActAgent通过工具抽象实现跨域适配。
  - MCPAgent强调远程工具协议，Manus通过MCP客户端动态注入工具，兼顾本地与远程工具。

章节来源
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L18-L251)
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)
- [app/prompt/planning.py](file://app/prompt/planning.py#L1-L28)
- [app/tool/planning.py](file://app/tool/planning.py#L14-L364)