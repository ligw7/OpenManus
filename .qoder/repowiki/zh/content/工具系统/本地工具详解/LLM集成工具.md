# LLM集成工具

<cite>
**本文档引用的文件**
- [app/tool/create_chat_completion.py](file://app/tool/create_chat_completion.py)
- [app/llm.py](file://app/llm.py)
- [app/tool/base.py](file://app/tool/base.py)
- [app/config.py](file://app/config.py)
- [config/config.example.toml](file://config/config.example.toml)
- [config/config.example-model-anthropic.toml](file://config/config.example-model-anthropic.toml)
- [config/config.example-model-azure.toml](file://config/config.example-model-azure.toml)
- [app/schema.py](file://app/schema.py)
- [app/exceptions.py](file://app/exceptions.py)
- [app/agent/base.py](file://app/agent/base.py)
- [app/agent/manus.py](file://app/agent/manus.py)
- [examples/use_case/readme.md](file://examples/use_case/readme.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向OpenManus的LLM集成工具，重点围绕CreateChatCompletion工具展开，系统阐述其在多LLM平台（OpenAI、Anthropic、Azure等）上的适配方式，以及与LLM核心类LLM的协作机制。内容涵盖模型参数配置、请求构建、响应处理、错误重试、类型化输出、性能优化与成本控制等主题，并提供可直接落地的应用场景示例与最佳实践。

## 项目结构
OpenManus采用模块化设计，LLM相关能力集中在app/llm.py中，工具层通过app/tool/下的具体工具实现与LLM交互；配置通过app/config.py加载，消息格式与工具选择策略由app/schema.py定义；异常体系由app/exceptions.py统一管理。

```mermaid
graph TB
subgraph "工具层"
TCC["CreateChatCompletion<br/>类型化聊天补全工具"]
BT["BaseTool<br/>工具基类"]
end
subgraph "LLM核心"
LLM["LLM<br/>统一LLM客户端封装"]
TK["TokenCounter<br/>令牌计数器"]
end
subgraph "配置与模式"
CFG["LLMSettings<br/>配置模型"]
SCH["Message/ToolChoice<br/>消息与工具选择枚举"]
EXC["TokenLimitExceeded<br/>令牌限制异常"]
end
subgraph "代理与应用"
ABT["BaseAgent<br/>代理基类"]
MAN["Manus<br/>通用代理"]
end
TCC --> BT
TCC --> LLM
LLM --> CFG
LLM --> TK
LLM --> SCH
LLM --> EXC
ABT --> LLM
MAN --> ABT
```

**图表来源**
- [app/tool/create_chat_completion.py](file://app/tool/create_chat_completion.py#L8-L170)
- [app/llm.py](file://app/llm.py#L174-L767)
- [app/tool/base.py](file://app/tool/base.py#L78-L182)
- [app/config.py](file://app/config.py#L19-L373)
- [app/schema.py](file://app/schema.py#L1-L188)
- [app/exceptions.py](file://app/exceptions.py#L1-L14)
- [app/agent/base.py](file://app/agent/base.py#L13-L197)
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)

**章节来源**
- [app/tool/create_chat_completion.py](file://app/tool/create_chat_completion.py#L1-L170)
- [app/llm.py](file://app/llm.py#L1-L767)
- [app/tool/base.py](file://app/tool/base.py#L1-L182)
- [app/config.py](file://app/config.py#L1-L373)
- [app/schema.py](file://app/schema.py#L1-L188)
- [app/exceptions.py](file://app/exceptions.py#L1-L14)
- [app/agent/base.py](file://app/agent/base.py#L1-L197)
- [app/agent/manus.py](file://app/agent/manus.py#L1-L166)

## 核心组件
- CreateChatCompletion：基于响应类型动态生成JSON Schema参数，并在执行时进行类型转换，确保输出符合预期类型或Pydantic模型。
- LLM：统一LLM客户端封装，支持OpenAI、Azure OpenAI与AWS Bedrock，内置令牌计数、消息格式化、流式/非流式请求、指数退避重试等能力。
- BaseTool：工具抽象基类，提供标准的工具元数据、参数Schema、结果封装与失败处理。
- 配置系统：LLMSettings定义模型、API密钥、基础URL、温度、最大令牌数、API类型与版本等；支持多配置分组。
- 消息与工具选择：Message与ToolChoice等模式，规范消息角色、工具调用格式与工具选择策略。
- 异常体系：TokenLimitExceeded用于令牌超限场景，避免无意义重试。

**章节来源**
- [app/tool/create_chat_completion.py](file://app/tool/create_chat_completion.py#L8-L170)
- [app/llm.py](file://app/llm.py#L174-L767)
- [app/tool/base.py](file://app/tool/base.py#L78-L182)
- [app/config.py](file://app/config.py#L19-L373)
- [app/schema.py](file://app/schema.py#L1-L188)
- [app/exceptions.py](file://app/exceptions.py#L1-L14)

## 架构总览
下图展示从工具到LLM再到各平台的调用链路，以及配置与消息格式的参与点。

```mermaid
sequenceDiagram
participant Tool as "CreateChatCompletion"
participant LLM as "LLM"
participant Provider as "LLM提供商(OpenAI/Azure/Bedrock)"
participant Retry as "tenacity重试"
Tool->>LLM : 调用ask/ask_tool/ask_with_images
LLM->>LLM : 格式化消息/计算令牌
LLM->>Retry : 发起请求(带指数退避)
Retry->>Provider : chat.completions.create(...)
Provider-->>Retry : 返回响应(含usage)
Retry-->>LLM : 响应结果
LLM->>LLM : 更新令牌统计/校验响应
LLM-->>Tool : 返回文本或消息对象
Tool->>Tool : 类型转换(按response_type)
```

**图表来源**
- [app/tool/create_chat_completion.py](file://app/tool/create_chat_completion.py#L130-L170)
- [app/llm.py](file://app/llm.py#L354-L480)
- [app/llm.py](file://app/llm.py#L481-L767)

## 组件详解

### CreateChatCompletion：类型化聊天补全工具
- 功能要点
  - 动态参数Schema：根据response_type生成JSON Schema，支持字符串、Pydantic模型、列表、字典、联合类型等。
  - 执行与类型转换：在执行阶段将LLM返回的字段按目标类型转换，增强输出一致性。
  - 多字段返回：当required包含多个字段时，返回字典聚合结果。
- 关键流程
  - 参数构建：_build_parameters → _create_type_schema → _create_union_schema/_get_type_info
  - 执行：execute → 类型转换/模型构造/原样返回

```mermaid
flowchart TD
Start(["进入execute"]) --> GetReq["解析required参数"]
GetReq --> ChooseField{"是否为单字段?"}
ChooseField --> |是| PickOne["取对应字段值"]
ChooseField --> |否| PickMulti["返回多字段字典"]
PickOne --> ConvertType{"是否需要类型转换?"}
PickMulti --> ConvertType
ConvertType --> |字符串| RetStr["返回字符串"]
ConvertType --> |Pydantic模型| RetModel["构造模型实例"]
ConvertType --> |列表/字典| RetListDict["保持原格式"]
ConvertType --> |其他| TryCast["尝试类型转换"]
TryCast --> CastOK{"转换成功?"}
CastOK --> |是| RetCast["返回转换结果"]
CastOK --> |否| RetRaw["返回原始值"]
RetStr --> End(["结束"])
RetModel --> End
RetListDict --> End
RetCast --> End
RetRaw --> End
```

**图表来源**
- [app/tool/create_chat_completion.py](file://app/tool/create_chat_completion.py#L130-L170)

**章节来源**
- [app/tool/create_chat_completion.py](file://app/tool/create_chat_completion.py#L8-L170)

### LLM：统一LLM客户端封装
- 平台适配
  - OpenAI：AsyncOpenAI
  - Azure OpenAI：AsyncAzureOpenAI（需api_version）
  - AWS Bedrock：BedrockClient
- 请求与响应
  - ask：普通聊天补全，支持流式/非流式，自动注入max_tokens/temperature或max_completion_tokens（推理模型）。
  - ask_tool：函数/工具调用，固定非流式，返回ChatCompletionMessage。
  - ask_with_images：多模态输入，支持图片URL或图像数据，自动格式化为OpenAI多模态内容。
- 错误重试
  - 使用tenacity指数退避重试，最多6次；对认证、速率限制、API错误进行分类处理。
- 令牌计数与成本控制
  - TokenCounter：文本、图片（低/高细节）、工具调用、消息格式开销均计入。
  - 支持全局max_input_tokens限制，超过则抛出TokenLimitExceeded。
- 消息格式化
  - format_messages：统一消息格式，支持base64图像转多模态内容，校验角色合法性。

```mermaid
classDiagram
class LLM {
+string model
+int max_tokens
+float temperature
+string api_type
+string api_key
+string base_url
+string api_version
+count_tokens(text) int
+count_message_tokens(messages) int
+format_messages(messages, supports_images) dict[]
+ask(messages, system_msgs, stream, temperature) str
+ask_tool(messages, system_msgs, tools, tool_choice, timeout) ChatCompletionMessage
+ask_with_images(messages, images, system_msgs, stream, temperature) str
}
class TokenCounter {
+count_text(text) int
+count_image(image_item) int
+count_content(content) int
+count_tool_calls(tool_calls) int
+count_message_tokens(messages) int
}
LLM --> TokenCounter : "使用"
```

**图表来源**
- [app/llm.py](file://app/llm.py#L174-L767)

**章节来源**
- [app/llm.py](file://app/llm.py#L174-L767)

### BaseTool：工具基类与结果封装
- 提供工具元数据（name/description/parameters）、标准化调用接口（__call__/execute）与结果封装（success_response/fail_response）。
- ToolResult：统一承载输出、错误、图片与系统信息，支持布尔判断与合并。

**章节来源**
- [app/tool/base.py](file://app/tool/base.py#L38-L182)

### 配置系统：LLMSettings与多配置分组
- LLMSettings：定义模型名、基础URL、API密钥、最大响应令牌、最大输入令牌、温度、API类型、API版本等。
- 配置加载：支持config.toml或config.example.toml，允许为default与其他命名配置分别设置覆盖项。
- 多平台示例配置：
  - Anthropic：通过base_url指向Anthropic API，model为Claude系列。
  - Azure OpenAI：api_type=azure，base_url为部署路径，api_version为Azure版本号。
  - AWS Bedrock：api_type=aws，使用BedrockClient。

**章节来源**
- [app/config.py](file://app/config.py#L19-L373)
- [config/config.example.toml](file://config/config.example.toml#L1-L114)
- [config/config.example-model-anthropic.toml](file://config/config.example-model-anthropic.toml#L1-L17)
- [config/config.example-model-azure.toml](file://config/config.example-model-azure.toml#L1-L19)

### 消息与工具选择：Message与ToolChoice
- Message：统一消息结构，支持role/content/tool_calls/name/tool_call_id/base64_image，并提供便捷构造方法。
- ToolChoice：none/auto/required，配合ask_tool使用以控制工具调用策略。

**章节来源**
- [app/schema.py](file://app/schema.py#L41-L188)

### 异常体系：TokenLimitExceeded
- 当累计输入令牌超过max_input_tokens时抛出，避免无意义重试，便于上层快速终止或降采样。

**章节来源**
- [app/exceptions.py](file://app/exceptions.py#L1-L14)

### 代理与应用：BaseAgent与Manus
- BaseAgent：提供状态机、记忆体、执行循环与重复检测；默认注入LLM实例。
- Manus：通用代理，组合本地与MCP工具，支持浏览器、代码执行、文件编辑等工具集。

**章节来源**
- [app/agent/base.py](file://app/agent/base.py#L13-L197)
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)

## 依赖关系分析
- 工具层依赖LLM：CreateChatCompletion通过LLM完成实际的LLM调用。
- LLM依赖配置与模式：LLMSettings决定客户端类型与参数；Message/ToolChoice保证消息与工具调用格式一致。
- 代理层依赖LLM：BaseAgent默认注入LLM，Manus在此基础上扩展工具集合。
- 异常隔离：TokenLimitExceeded避免重试，提升稳定性。

```mermaid
graph LR
TCC["CreateChatCompletion"] --> LLM["LLM"]
LLM --> CFG["LLMSettings"]
LLM --> SCH["Message/ToolChoice"]
ABT["BaseAgent"] --> LLM
MAN["Manus"] --> ABT
LLM --> EXC["TokenLimitExceeded"]
```

**图表来源**
- [app/tool/create_chat_completion.py](file://app/tool/create_chat_completion.py#L8-L170)
- [app/llm.py](file://app/llm.py#L174-L767)
- [app/config.py](file://app/config.py#L19-L373)
- [app/schema.py](file://app/schema.py#L1-L188)
- [app/exceptions.py](file://app/exceptions.py#L1-L14)
- [app/agent/base.py](file://app/agent/base.py#L13-L197)
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)

**章节来源**
- [app/tool/create_chat_completion.py](file://app/tool/create_chat_completion.py#L8-L170)
- [app/llm.py](file://app/llm.py#L174-L767)
- [app/config.py](file://app/config.py#L19-L373)
- [app/schema.py](file://app/schema.py#L1-L188)
- [app/exceptions.py](file://app/exceptions.py#L1-L14)
- [app/agent/base.py](file://app/agent/base.py#L13-L197)
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)

## 性能考量
- 令牌计数与预估
  - 使用TokenCounter估算输入/输出令牌，结合max_input_tokens进行总量控制，避免超限导致的昂贵重试。
  - 流式响应时先更新输入令牌，再估算输出令牌，平衡准确性与性能。
- 指数退避重试
  - 对认证、速率限制、API错误进行指数退避重试，降低瞬时峰值压力。
- 模型特性适配
  - 推理模型（如o1/o3系列）使用max_completion_tokens而非max_tokens，减少不必要的上下文截断。
- 多模态优化
  - 高细节图片按瓦片计算令牌，合理控制图片分辨率与数量，避免令牌爆炸。

**章节来源**
- [app/llm.py](file://app/llm.py#L45-L172)
- [app/llm.py](file://app/llm.py#L354-L480)
- [app/llm.py](file://app/llm.py#L481-L767)

## 故障排查指南
- 认证失败
  - 现象：抛出认证错误日志。
  - 处理：检查api_key与base_url配置，确认平台密钥有效。
- 速率限制
  - 现象：速率限制错误日志。
  - 处理：适当增加重试次数或降低并发；调整温度与max_tokens以减少令牌消耗。
- 令牌超限
  - 现象：抛出TokenLimitExceeded，不进行重试。
  - 处理：缩短提示词、减少历史消息、启用更短的模型或降低max_input_tokens。
- 响应为空
  - 现象：空响应或无效响应。
  - 处理：检查消息格式、工具调用schema与平台兼容性；必要时切换为非流式请求验证问题。

**章节来源**
- [app/llm.py](file://app/llm.py#L462-L480)
- [app/llm.py](file://app/llm.py#L619-L636)
- [app/llm.py](file://app/llm.py#L749-L767)
- [app/exceptions.py](file://app/exceptions.py#L12-L14)

## 结论
OpenManus的LLM集成工具通过CreateChatCompletion与LLM的协同，实现了跨平台（OpenAI、Azure OpenAI、AWS Bedrock）的一致调用体验。借助类型化输出、令牌计数与指数退避重试，系统在可用性、稳定性与成本控制方面取得良好平衡。建议在生产环境中结合配置分组与令牌上限策略，针对不同任务场景选择合适的模型与参数。

## 附录

### 实际使用示例（场景化）
- 日本旅行计划
  - 场景：基于用户输入生成7日行程、HTML手册与地图说明。
  - 参考：examples/use_case/readme.md中的提示词与效果预览。
- 内容创作
  - 场景：根据指令生成文案、报告或故事，可结合工具调用进行检索或可视化。
- 推理计算
  - 场景：利用推理模型进行复杂问题求解，注意使用max_completion_tokens并控制上下文长度。

**章节来源**
- [examples/use_case/readme.md](file://examples/use_case/readme.md#L1-L17)

### 最佳实践
- 配置管理
  - 使用多配置分组（default与其他命名配置），按环境/模型区分API密钥与URL。
- 输出类型化
  - 使用CreateChatCompletion的response_type参数，确保输出结构化且可解析。
- 成本控制
  - 合理设置max_tokens与max_input_tokens，优先使用较小模型完成简单任务。
- 稳定性
  - 开启指数退避重试，避免硬失败；对令牌超限进行快速失败与降级处理。
- 多模态
  - 控制图片数量与分辨率，优先使用低细节图片；仅在必要时启用高细节计算。