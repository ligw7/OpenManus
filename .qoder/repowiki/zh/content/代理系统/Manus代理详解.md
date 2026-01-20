# Manus代理详解

<cite>
**本文引用的文件**
- [app/agent/manus.py](file://app/agent/manus.py)
- [app/agent/toolcall.py](file://app/agent/toolcall.py)
- [app/agent/mcp.py](file://app/agent/mcp.py)
- [app/agent/browser.py](file://app/agent/browser.py)
- [app/agent/base.py](file://app/agent/base.py)
- [app/tool/mcp.py](file://app/tool/mcp.py)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py)
- [app/config.py](file://app/config.py)
- [app/prompt/manus.py](file://app/prompt/manus.py)
- [app/tool/base.py](file://app/tool/base.py)
- [app/tool/python_execute.py](file://app/tool/python_execute.py)
- [app/tool/browser_use_tool.py](file://app/tool/browser_use_tool.py)
- [app/tool/ask_human.py](file://app/tool/ask_human.py)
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
本文件面向Manus代理的技术文档，系统阐述其作为通用智能代理的设计理念与核心能力：以ToolCallAgent为基础的工具调用机制、MCP服务器连接与管理、浏览器上下文助手集成、以及在复杂任务（如浏览器使用、人类交互、代码执行）中的工作流。文档覆盖初始化流程、MCP连接策略（SSE与STDIO）、工具集合管理、状态跟踪机制，并提供配置示例、使用模式与最佳实践，同时包含错误处理、资源清理与性能优化建议。

## 项目结构
OpenManus采用分层模块化组织，围绕“代理-工具-配置-提示词”四个维度构建。Manus代理位于app/agent目录，继承自ToolCallAgent，通过ToolCollection统一管理本地与远程工具；MCP客户端封装于app/tool/mcp.py中，支持SSE与STDIO两种传输；浏览器相关逻辑集中在app/agent/browser.py与app/tool/browser_use_tool.py中；全局配置由app/config.py加载并注入到各组件。

```mermaid
graph TB
subgraph "代理层"
Base["BaseAgent<br/>基础状态机与记忆"]
React["ReActAgent<br/>思考-行动循环"]
ToolCall["ToolCallAgent<br/>工具调用抽象"]
Manus["Manus<br/>通用代理"]
MCPAgent["MCPAgent<br/>MCP专用代理"]
BrowserAgent["BrowserAgent<br/>浏览器代理"]
end
subgraph "工具层"
TC["ToolCollection<br/>工具集合"]
MCTool["MCPClientTool<br/>远程工具代理"]
PyExec["PythonExecute<br/>代码执行"]
BrowserTool["BrowserUseTool<br/>浏览器控制"]
AskHuman["AskHuman<br/>人类交互"]
end
subgraph "配置与提示"
Cfg["Config<br/>全局配置"]
PromptManus["Prompt: Manus"]
end
Base --> React --> ToolCall --> Manus
ToolCall --> MCPAgent
ToolCall --> BrowserAgent
Manus --> TC
TC --> MCTool
TC --> PyExec
TC --> BrowserTool
TC --> AskHuman
Manus --> PromptManus
Cfg --> Manus
Cfg --> MCPAgent
Cfg --> BrowserAgent
```

图表来源
- [app/agent/base.py](file://app/agent/base.py#L13-L197)
- [app/agent/react.py](file://app/agent/react.py#L11-L39)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L18-L251)
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)
- [app/agent/mcp.py](file://app/agent/mcp.py#L13-L186)
- [app/agent/browser.py](file://app/agent/browser.py#L87-L130)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)
- [app/tool/mcp.py](file://app/tool/mcp.py#L14-L195)
- [app/tool/python_execute.py](file://app/tool/python_execute.py#L9-L76)
- [app/tool/browser_use_tool.py](file://app/tool/browser_use_tool.py#L39-L568)
- [app/tool/ask_human.py](file://app/tool/ask_human.py#L4-L22)
- [app/config.py](file://app/config.py#L197-L373)
- [app/prompt/manus.py](file://app/prompt/manus.py#L1-L11)

章节来源
- [app/agent/base.py](file://app/agent/base.py#L13-L197)
- [app/agent/react.py](file://app/agent/react.py#L11-L39)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L18-L251)
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)
- [app/agent/mcp.py](file://app/agent/mcp.py#L13-L186)
- [app/agent/browser.py](file://app/agent/browser.py#L19-L130)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)
- [app/tool/mcp.py](file://app/tool/mcp.py#L14-L195)
- [app/tool/python_execute.py](file://app/tool/python_execute.py#L9-L76)
- [app/tool/browser_use_tool.py](file://app/tool/browser_use_tool.py#L39-L568)
- [app/tool/ask_human.py](file://app/tool/ask_human.py#L4-L22)
- [app/config.py](file://app/config.py#L197-L373)
- [app/prompt/manus.py](file://app/prompt/manus.py#L1-L11)

## 核心组件
- Manus代理：通用智能代理，继承ToolCallAgent，内置系统提示与下一步提示，维护可用工具集合、MCP客户端、浏览器上下文助手，并提供生命周期管理与思考-行动循环增强。
- ToolCallAgent：抽象出工具调用的思考与行动阶段，负责与LLM交互、解析工具调用、执行工具、记录观察结果与特殊工具终止逻辑。
- MCP客户端：封装MCPClients，支持SSE与STDIO两种连接方式，动态发现与注册远程工具，提供断开与清理。
- 浏览器上下文助手：在Manus思考阶段根据最近消息判断是否处于浏览器使用场景，动态注入浏览器状态信息与截图，提升决策质量。
- 工具集合：ToolCollection统一管理工具参数、执行与冲突处理，支持批量添加与去重。
- 配置系统：Config单例加载TOML与JSON配置，解析LLM、浏览器、MCP、沙箱等设置，供代理与工具按需使用。

章节来源
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L18-L251)
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L195)
- [app/agent/browser.py](file://app/agent/browser.py#L19-L130)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)
- [app/config.py](file://app/config.py#L197-L373)

## 架构总览
Manus代理以ReAct范式驱动：先思考（think）选择工具或生成回复，再行动（act）执行工具并将结果写入记忆。Manus在每次思考前检查MCP连接状态并按需初始化；若检测到浏览器使用场景，则通过BrowserContextHelper注入当前页面状态与截图，辅助LLM做出更准确的下一步决策。

```mermaid
sequenceDiagram
participant U as "用户"
participant M as "Manus代理"
participant T as "ToolCallAgent"
participant L as "LLM"
participant TC as "ToolCollection"
participant B as "BrowserContextHelper"
U->>M : "请求"
M->>M : "检查初始化"
M->>M : "检测最近消息是否涉及浏览器"
alt 浏览器使用
M->>B : "格式化下一步提示"
B-->>M : "返回带状态的提示"
end
M->>T : "think()"
T->>L : "ask_tool(含工具参数)"
L-->>T : "响应(内容+工具调用)"
T->>TC : "执行工具"
TC-->>T : "工具结果"
T-->>M : "返回是否需要行动"
M->>T : "act()"
T-->>M : "最终结果"
M-->>U : "输出"
```

图表来源
- [app/agent/manus.py](file://app/agent/manus.py#L140-L166)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L39-L130)
- [app/agent/browser.py](file://app/agent/browser.py#L47-L79)

## 详细组件分析

### Manus代理类
- 继承关系：Manus -> ToolCallAgent -> ReActAgent -> BaseAgent
- 关键字段与行为
  - 名称与描述、系统提示与下一步提示、最大步数与观察长度
  - MCP客户端集合与已连接服务器映射
  - 可用工具集合（本地工具：Python执行、浏览器控制、文本编辑、人类交互、终止）
  - 特殊工具名称列表（默认终止）
  - 浏览器上下文助手实例
  - 初始化工厂方法与生命周期管理（创建、清理）

- 初始化流程
  - 同步初始化浏览器上下文助手
  - 异步工厂方法create：实例化后连接MCP服务器，标记初始化完成

- 连接策略
  - initialize_mcp_servers：遍历配置中的MCP服务器，按类型建立连接
  - connect_mcp_server：支持SSE与STDIO，注册新工具至可用工具集合
  - disconnect_mcp_server：断开指定或全部服务器，重建工具集合

- 思考增强
  - think：首次运行时自动初始化MCP；检测最近消息是否包含浏览器工具调用；若有则通过BrowserContextHelper动态注入浏览器状态与截图，随后调用父类think，最后恢复原始提示

- 资源清理
  - cleanup：关闭浏览器上下文助手、断开所有MCP服务器、重置初始化标志

```mermaid
classDiagram
class BaseAgent {
+name : str
+memory
+state
+run()
+step()
}
class ReActAgent {
+think()
+act()
+step()
}
class ToolCallAgent {
+available_tools
+tool_choices
+think()
+act()
+execute_tool()
+cleanup()
}
class Manus {
+mcp_clients
+available_tools
+browser_context_helper
+connected_servers
+create()
+initialize_mcp_servers()
+connect_mcp_server()
+disconnect_mcp_server()
+think()
+cleanup()
}
class BrowserContextHelper {
+format_next_step_prompt()
+get_browser_state()
+cleanup_browser()
}
class MCPClients {
+connect_sse()
+connect_stdio()
+disconnect()
+list_tools()
}
class ToolCollection {
+add_tools()
+execute()
+to_params()
}
BaseAgent <|-- ReActAgent
ReActAgent <|-- ToolCallAgent
ToolCallAgent <|-- Manus
Manus --> BrowserContextHelper : "使用"
Manus --> MCPClients : "管理"
Manus --> ToolCollection : "维护"
```

图表来源
- [app/agent/base.py](file://app/agent/base.py#L13-L197)
- [app/agent/react.py](file://app/agent/react.py#L11-L39)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L18-L251)
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)
- [app/agent/browser.py](file://app/agent/browser.py#L19-L85)
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L195)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)

章节来源
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)
- [app/agent/browser.py](file://app/agent/browser.py#L19-L85)

### ToolCallAgent：工具调用抽象
- 思考阶段（think）
  - 将next_step_prompt加入消息历史
  - 调用LLM.ask_tool，传入系统提示、消息历史与工具参数
  - 解析响应：记录工具调用与内容；根据tool_choice决定后续流程
  - 处理Token限制异常：记录并结束代理

- 行动阶段（act）
  - 逐个执行工具调用，截断观察结果（max_observe），记录工具消息
  - 对特殊工具进行终止判定

- 工具执行（execute_tool）
  - 参数校验与JSON解析
  - 通过ToolCollection执行工具，处理返回的ToolResult与base64图像
  - 错误捕获与统一错误消息格式

- 清理（cleanup）
  - 遍历可用工具，异步调用其cleanup协程

章节来源
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L39-L251)

### MCP客户端与工具代理
- MCPClients
  - 支持SSE与STDIO两种连接
  - 初始化会话并列出工具，为每个远程工具创建MCPClientTool实例，命名规范化
  - 提供list_tools与disconnect接口

- MCPClientTool
  - 作为远程工具代理，转发调用到ClientSession
  - 返回ToolResult，支持错误传播

- Manus与MCPAgent的差异
  - Manus：在运行期动态连接/断开MCP服务器，工具集合随连接变化而更新
  - MCPAgent：专注于仅MCP工具的代理，周期性刷新工具清单并处理多媒体响应

章节来源
- [app/tool/mcp.py](file://app/tool/mcp.py#L14-L195)
- [app/agent/mcp.py](file://app/agent/mcp.py#L13-L186)

### 浏览器上下文助手
- BrowserContextHelper
  - 获取浏览器状态：优先从BrowserUseTool或SandboxBrowserTool读取，解析JSON输出
  - 注入截图：若存在base64图像，写入记忆作为用户消息
  - 动态格式化下一步提示：包含URL、标题、标签页数量、上下可见像素等

- BrowserAgent
  - 专用于浏览器控制的代理，复用BrowserContextHelper进行提示增强

章节来源
- [app/agent/browser.py](file://app/agent/browser.py#L19-L130)
- [app/tool/browser_use_tool.py](file://app/tool/browser_use_tool.py#L479-L568)

### 工具集合与工具基类
- ToolCollection
  - 维护工具元组与字典映射，支持批量添加、去重与参数导出
  - 执行工具时捕获ToolError并返回ToolFailure

- BaseTool/ToolResult
  - 规范化工具接口与结果结构，支持成功/失败与base64图像承载

- 典型工具
  - PythonExecute：安全执行Python代码，带超时与输出捕获
  - AskHuman：阻塞等待人类输入
  - BrowserUseTool：强大的浏览器自动化工具集

章节来源
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)
- [app/tool/base.py](file://app/tool/base.py#L38-L182)
- [app/tool/python_execute.py](file://app/tool/python_execute.py#L9-L76)
- [app/tool/ask_human.py](file://app/tool/ask_human.py#L4-L22)
- [app/tool/browser_use_tool.py](file://app/tool/browser_use_tool.py#L39-L568)

## 依赖关系分析
- 组件耦合
  - Manus对ToolCollection、MCPClients、BrowserContextHelper强依赖
  - ToolCallAgent对LLM、Memory、ToolCollection强依赖
  - MCP客户端对mcp库的ClientSession与传输层封装
  - 浏览器工具依赖browser_use库与配置系统

- 外部依赖与集成点
  - LLM：通过ask_tool接口暴露函数调用能力
  - MCP协议：SSE/STDIO两种传输，动态工具发现与调用
  - 浏览器：通过browser_use或沙箱浏览器工具实现自动化

```mermaid
graph LR
Manus["Manus"] --> TC["ToolCollection"]
Manus --> MCL["MCPClients"]
Manus --> BCH["BrowserContextHelper"]
ToolCall["ToolCallAgent"] --> LLM["LLM"]
ToolCall --> TC
MCL --> Session["ClientSession(mcp)"]
BCH --> BT["BrowserUseTool/SandboxBrowserTool"]
BT --> BrowserLib["browser_use"]
```

图表来源
- [app/agent/manus.py](file://app/agent/manus.py#L18-L166)
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L18-L251)
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L195)
- [app/agent/browser.py](file://app/agent/browser.py#L19-L85)
- [app/tool/browser_use_tool.py](file://app/tool/browser_use_tool.py#L39-L568)

## 性能考量
- 工具调用节流
  - 使用max_observe限制单次工具输出长度，避免消息过长导致成本上升
- 连接与会话管理
  - SSE/STDIO连接均通过AsyncExitStack确保正确清理；断开后重建工具映射，避免悬挂会话
- 浏览器状态获取
  - 截图与状态序列化可能带来I/O开销；仅在浏览器使用场景下注入截图，减少不必要的图像传输
- 并发与锁
  - 浏览器工具内部使用锁保证并发安全；建议在高并发场景下限制同时执行的浏览器动作
- LLM调用
  - 在think阶段统一传入工具参数，减少重复schema传输；合理设置tool_choice以降低无效工具调用

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- Token限制错误
  - 现象：RetryError携带TokenLimitExceeded
  - 处理：ToolCallAgent在think中捕获并记录，设置代理状态为FINISHED
  - 建议：缩短工具输出（max_observe）、优化提示词、拆分任务

- MCP连接失败
  - 现象：连接日志报错
  - 处理：Manus在初始化时记录错误但不中断；可手动调用disconnect_mcp_server清理后重连
  - 建议：检查SSE URL或STDIO命令/参数，确认网络与权限

- 工具执行异常
  - 现象：execute_tool返回错误消息或抛出异常
  - 处理：捕获JSON解析错误与通用异常，记录详细日志
  - 建议：核对工具参数schema，必要时在工具内部增加健壮性

- 浏览器状态为空
  - 现象：get_browser_state返回None或错误
  - 处理：BrowserContextHelper记录警告并跳过截图注入
  - 建议：确认浏览器工具已正确初始化与清理

章节来源
- [app/agent/toolcall.py](file://app/agent/toolcall.py#L57-L73)
- [app/agent/manus.py](file://app/agent/manus.py#L67-L90)
- [app/agent/browser.py](file://app/agent/browser.py#L24-L45)

## 结论
Manus代理通过清晰的分层设计与工具抽象，实现了对本地与远程工具的统一调度。其MCP连接策略灵活（SSE/STDIO）、浏览器上下文增强显著提升了复杂任务的可控性与成功率。配合完善的错误处理与资源清理机制，Manus能够在多样化场景中稳定运行并持续演进。

[本节为总结性内容，不直接分析具体文件]

## 附录

### 配置示例与最佳实践
- 配置文件位置与加载
  - TOML主配置：config/config.toml或config/config.example.toml
  - MCP服务器配置：config/mcp.json（由Config自动加载）
- 常用配置要点
  - LLM设置：模型名、基础URL、API密钥、温度、最大令牌数
  - 浏览器设置：无头模式、禁用安全、代理、CDP/WSS连接、最大内容长度
  - MCP设置：服务器引用、多服务器配置（SSE/STDIO）
- 最佳实践
  - 将MCP服务器配置集中管理，按环境区分server_id
  - 为浏览器动作设置合理的等待与滚动策略，避免过早截图
  - 使用Terminate工具显式结束任务，避免无限循环
  - 在生产环境启用日志级别与监控，及时发现连接与工具异常

章节来源
- [app/config.py](file://app/config.py#L217-L373)

### 使用模式
- 通用任务编排
  - Manus.create()异步初始化，自动连接MCP服务器
  - 在think阶段根据浏览器使用场景动态注入上下文
  - 通过ToolCollection统一管理工具，支持扩展新工具
- MCP专用任务
  - 使用MCPAgent，仅依赖远程工具，周期性刷新工具清单
- 浏览器专项任务
  - 使用BrowserAgent，专注网页导航与内容提取

章节来源
- [app/agent/manus.py](file://app/agent/manus.py#L59-L90)
- [app/agent/mcp.py](file://app/agent/mcp.py#L40-L86)
- [app/agent/browser.py](file://app/agent/browser.py#L87-L130)