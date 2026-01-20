# 远程工具系统（MCP）

<cite>
**本文引用的文件**
- [app/mcp/server.py](file://app/mcp/server.py)
- [app/tool/mcp.py](file://app/tool/mcp.py)
- [app/agent/mcp.py](file://app/agent/mcp.py)
- [run_mcp.py](file://run_mcp.py)
- [run_mcp_server.py](file://run_mcp_server.py)
- [app/tool/base.py](file://app/tool/base.py)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py)
- [app/tool/bash.py](file://app/tool/bash.py)
- [app/tool/browser_use_tool.py](file://app/tool/browser_use_tool.py)
- [app/tool/str_replace_editor.py](file://app/tool/str_replace_editor.py)
- [app/tool/terminate.py](file://app/tool/terminate.py)
- [app/prompt/mcp.py](file://app/prompt/mcp.py)
- [app/config.py](file://app/config.py)
- [config/mcp.example.json](file://config/mcp.example.json)
- [app/agent/toolcall.py](file://app/agent/toolcall.py)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可扩展性](#性能与可扩展性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：MCP 工具开发指南](#附录mcp-工具开发指南)

## 简介
本文件面向 OpenManus 的远程工具系统（MCP），系统基于 Model Context Protocol（模型上下文协议）实现“远程工具发现—连接建立—工具调用—结果处理”的完整链路。文档覆盖以下内容：
- 协议工作原理与实现机制
- MCP 客户端（代理侧）的连接管理、工具注册与异步调用处理
- MCP 服务器端（工具侧）的配置、启动与工具暴露机制
- 自定义 MCP 工具的创建、协议实现与集成方法

## 项目结构
围绕 MCP 的核心模块分布如下：
- 服务器端：app/mcp/server.py 提供 FastMCP 封装，自动注册内置工具并通过装饰器暴露为远程工具
- 客户端（代理侧）：app/agent/mcp.py 通过 MCPClients 连接远端服务器，动态发现并映射工具；app/tool/mcp.py 提供 MCPClientTool/MCPClients 实现客户端工具集合
- 工具实现：app/tool 下包含多种内置工具（如 bash、browser_use、str_replace_editor、terminate 等），均遵循统一的 BaseTool 接口
- 配置与运行：app/config.py 定义 MCP 配置结构与加载逻辑；run_mcp.py 与 run_mcp_server.py 分别提供交互式运行与服务器启动入口

```mermaid
graph TB
subgraph "服务器端"
Srv["MCPServer<br/>app/mcp/server.py"]
Tools["内置工具集合<br/>bash/browser/editor/terminate"]
end
subgraph "客户端代理侧"
Agent["MCPAgent<br/>app/agent/mcp.py"]
Clients["MCPClients<br/>app/tool/mcp.py"]
ClientTool["MCPClientTool<br/>app/tool/mcp.py"]
end
subgraph "工具实现"
Base["BaseTool/ToolResult<br/>app/tool/base.py"]
Coll["ToolCollection<br/>app/tool/tool_collection.py"]
Bash["Bash<br/>app/tool/bash.py"]
Browser["BrowserUseTool<br/>app/tool/browser_use_tool.py"]
Editor["StrReplaceEditor<br/>app/tool/str_replace_editor.py"]
Term["Terminate<br/>app/tool/terminate.py"]
end
subgraph "运行与配置"
RunCli["run_mcp.py"]
RunSrv["run_mcp_server.py"]
Cfg["app/config.py"]
CfgJson["config/mcp.example.json"]
end
Srv --> Tools
Agent --> Clients
Clients --> ClientTool
ClientTool --> |"远程调用"| Srv
Agent --> |"使用本地工具"| Coll
Coll --> Base
Bash --> Base
Browser --> Base
Editor --> Base
Term --> Base
RunCli --> Agent
RunSrv --> Srv
Cfg --> RunCli
Cfg --> RunSrv
CfgJson --> Cfg
```

图表来源
- [app/mcp/server.py](file://app/mcp/server.py#L24-L181)
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L195)
- [app/agent/mcp.py](file://app/agent/mcp.py#L13-L186)
- [app/tool/base.py](file://app/tool/base.py#L78-L182)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)
- [app/tool/bash.py](file://app/tool/bash.py#L116-L159)
- [app/tool/browser_use_tool.py](file://app/tool/browser_use_tool.py#L39-L568)
- [app/tool/str_replace_editor.py](file://app/tool/str_replace_editor.py#L60-L433)
- [app/tool/terminate.py](file://app/tool/terminate.py#L8-L26)
- [run_mcp.py](file://run_mcp.py#L11-L117)
- [run_mcp_server.py](file://run_mcp_server.py#L1-L12)
- [app/config.py](file://app/config.py#L127-L172)
- [config/mcp.example.json](file://config/mcp.example.json#L1-L9)

章节来源
- [app/mcp/server.py](file://app/mcp/server.py#L1-L181)
- [app/tool/mcp.py](file://app/tool/mcp.py#L1-L195)
- [app/agent/mcp.py](file://app/agent/mcp.py#L1-L186)
- [run_mcp.py](file://run_mcp.py#L1-L117)
- [run_mcp_server.py](file://run_mcp_server.py#L1-L12)
- [app/config.py](file://app/config.py#L127-L172)
- [config/mcp.example.json](file://config/mcp.example.json#L1-L9)

## 核心组件
- 服务器端 MCPServer
  - 基于 FastMCP 包装，内置 bash、browser、editor、terminate 四类工具
  - 通过装饰器注册工具，构建参数签名与文档字符串，统一返回值序列化
  - 支持 atexit 清理浏览器工具资源
- 客户端 MCPClients
  - 支持 SSE 与 stdio 两种传输方式
  - 连接后执行 initialize/list_tools，按服务端工具动态生成 MCPClientTool 并注入 ToolCollection
  - 提供断开连接与工具名清洗（避免非法字符）
- 代理 MCPAgent
  - 统一初始化连接（SSE 或 stdio），周期性刷新工具列表
  - 将可用工具注入记忆体，结合提示词引导工具选择与多模态响应处理
- 工具基类与集合
  - BaseTool/ToolResult 提供统一的工具接口与结果封装
  - ToolCollection 提供工具注册、执行与批量执行能力

章节来源
- [app/mcp/server.py](file://app/mcp/server.py#L24-L181)
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L195)
- [app/agent/mcp.py](file://app/agent/mcp.py#L13-L186)
- [app/tool/base.py](file://app/tool/base.py#L78-L182)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)

## 架构总览
下图展示从用户请求到工具执行与结果反馈的端到端流程。

```mermaid
sequenceDiagram
participant U as "用户"
participant Runner as "run_mcp.py"
participant Agent as "MCPAgent"
participant Clients as "MCPClients"
participant Sess as "ClientSession"
participant Srv as "MCPServer"
participant Tool as "远程工具"
U->>Runner : 启动交互或单次任务
Runner->>Agent : initialize(connection_type, server_url/command)
Agent->>Clients : connect_sse/connect_stdio
Clients->>Sess : 初始化会话并 list_tools
Sess-->>Clients : 返回工具清单
Clients->>Agent : 注入可用工具映射
U->>Agent : 输入请求
Agent->>Sess : 调用 call_tool(name, args)
Sess->>Srv : 发送工具调用请求
Srv->>Tool : 执行远程工具
Tool-->>Srv : 返回结果
Srv-->>Sess : 序列化结果
Sess-->>Agent : 结果对象
Agent-->>Runner : 输出最终响应
```

图表来源
- [run_mcp.py](file://run_mcp.py#L11-L117)
- [app/agent/mcp.py](file://app/agent/mcp.py#L40-L86)
- [app/tool/mcp.py](file://app/tool/mcp.py#L50-L127)
- [app/mcp/server.py](file://app/mcp/server.py#L44-L76)

## 详细组件分析

### 服务器端：MCPServer（工具暴露与注册）
- 工具注册
  - register_tool 将 BaseTool 转换为异步方法，设置 __doc__/__signature__，并存储参数模式
  - 对工具执行结果进行统一序列化（支持模型 dump、字典与原始类型）
- 文档与签名构建
  - _build_docstring 依据工具函数元数据生成参数说明
  - _build_signature 将 JSON Schema 类型映射为 Python 参数注解
- 生命周期
  - run 在启动前注册全部工具，并在退出时清理浏览器相关资源
- 内置工具
  - bash、browser、editor、terminate 在 __init__ 中预注册

```mermaid
classDiagram
class MCPServer {
+server
+tools
+register_tool(tool, method_name)
+register_all_tools()
+run(transport)
+cleanup()
-_build_docstring(tool_function)
-_build_signature(tool_function)
}
class BaseTool {
+name
+description
+parameters
+to_param()
+execute(**kwargs)
}
MCPServer --> BaseTool : "注册并暴露为远程工具"
```

图表来源
- [app/mcp/server.py](file://app/mcp/server.py#L24-L181)
- [app/tool/base.py](file://app/tool/base.py#L78-L138)

章节来源
- [app/mcp/server.py](file://app/mcp/server.py#L24-L181)
- [app/tool/base.py](file://app/tool/base.py#L78-L138)

### 客户端：MCPClients（连接与工具映射）
- 连接管理
  - connect_sse/connect_stdio 建立会话，使用 AsyncExitStack 确保资源释放
  - 支持同一进程内多服务器连接（以 server_id 区分）
- 工具发现与映射
  - _initialize_and_list_tools 调用 list_tools，为每个远端工具创建 MCPClientTool
  - 工具命名规则：mcp_{server_id}_{original_name}，并进行字符清洗
- 断开与清理
  - disconnect 支持按 server_id 或全部断开，清理工具映射与会话

```mermaid
flowchart TD
Start(["开始"]) --> Conn{"选择传输方式"}
Conn --> |SSE| Sse["connect_sse(server_url)"]
Conn --> |stdio| Stdio["connect_stdio(command, args)"]
Sse --> Init["initialize() + list_tools()"]
Stdio --> Init
Init --> Map["为每个工具创建 MCPClientTool 并注入 ToolCollection"]
Map --> Ready(["就绪"])
Ready --> Disconn{"断开？"}
Disconn --> |是| Clean["disconnect(server_id/all)"]
Disconn --> |否| Ready
```

图表来源
- [app/tool/mcp.py](file://app/tool/mcp.py#L50-L127)
- [app/tool/mcp.py](file://app/tool/mcp.py#L155-L195)

章节来源
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L195)

### 代理：MCPAgent（工具选择与多模态处理）
- 初始化与连接
  - initialize 支持 SSE 与 stdio，校验必要参数
  - 将可用工具注入内存，添加系统提示
- 工具刷新
  - _refresh_tools 周期性对比工具清单，记录新增/移除/变更
- 特殊工具处理
  - _handle_special_tool 处理多媒体响应（如 base64 图像）
  - _should_finish_execution 判断是否终止（如 terminate 工具）

```mermaid
sequenceDiagram
participant Agent as "MCPAgent"
participant Clients as "MCPClients"
participant Sess as "ClientSession"
Agent->>Clients : initialize()
Clients->>Sess : connect_sse/connect_stdio
Sess-->>Clients : initialize + list_tools
Clients-->>Agent : 可用工具映射
Agent->>Clients : list_tools() 周期刷新
Clients-->>Agent : 工具变化通知
Agent->>Sess : call_tool(...)
Sess-->>Agent : ToolResult
Agent->>Agent : _handle_special_tool(base64_image)
```

图表来源
- [app/agent/mcp.py](file://app/agent/mcp.py#L40-L133)
- [app/tool/mcp.py](file://app/tool/mcp.py#L147-L153)

章节来源
- [app/agent/mcp.py](file://app/agent/mcp.py#L13-L186)
- [app/prompt/mcp.py](file://app/prompt/mcp.py#L1-L44)

### 工具基类与集合
- BaseTool/ToolResult
  - 统一的工具接口与结果封装，支持成功/失败响应与多字段组合
- ToolCollection
  - 工具注册、执行与批量执行，提供名称到实例的映射

```mermaid
classDiagram
class BaseTool {
+name
+description
+parameters
+to_param()
+execute(**kwargs)
}
class ToolResult {
+output
+error
+base64_image
+system
}
class ToolCollection {
+tools
+tool_map
+execute(name, tool_input)
+add_tool(tool)
+add_tools(*tools)
}
ToolCollection --> BaseTool : "管理"
BaseTool --> ToolResult : "返回"
```

图表来源
- [app/tool/base.py](file://app/tool/base.py#L38-L182)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)

章节来源
- [app/tool/base.py](file://app/tool/base.py#L38-L182)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)

### 内置工具示例
- Bash
  - 通过子进程执行命令，支持超时、中断与后台运行
- BrowserUseTool
  - 基于 browser_use 的浏览器自动化，支持导航、交互、滚动、内容提取、标签页管理等
- StrReplaceEditor
  - 文件/目录查看、创建、替换、插入、撤销编辑，支持沙箱或本地操作
- Terminate
  - 结束当前交互，返回状态

章节来源
- [app/tool/bash.py](file://app/tool/bash.py#L116-L159)
- [app/tool/browser_use_tool.py](file://app/tool/browser_use_tool.py#L39-L568)
- [app/tool/str_replace_editor.py](file://app/tool/str_replace_editor.py#L60-L433)
- [app/tool/terminate.py](file://app/tool/terminate.py#L8-L26)

## 依赖关系分析
- 模块耦合
  - 服务器端仅依赖 FastMCP 与 BaseTool；客户端依赖 mcp 客户端库与 ToolCollection
  - 代理层通过 ToolCallAgent 抽象出工具调用流程，MCPAgent 仅负责连接与工具刷新
- 外部依赖
  - mcp 客户端库（sse/stdio）、browser_use 浏览器自动化框架
- 循环依赖
  - 未见直接循环导入；工具与代理通过抽象接口解耦

```mermaid
graph LR
Agent["MCPAgent"] --> Clients["MCPClients"]
Clients --> Session["ClientSession"]
Clients --> Coll["ToolCollection"]
Coll --> Base["BaseTool"]
Base --> Result["ToolResult"]
Srv["MCPServer"] --> Base
Srv --> FastMCP["FastMCP"]
```

图表来源
- [app/agent/mcp.py](file://app/agent/mcp.py#L13-L186)
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L195)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)
- [app/tool/base.py](file://app/tool/base.py#L78-L182)
- [app/mcp/server.py](file://app/mcp/server.py#L14-L29)

章节来源
- [app/agent/mcp.py](file://app/agent/mcp.py#L13-L186)
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L195)
- [app/tool/tool_collection.py](file://app/tool/tool_collection.py#L9-L72)
- [app/tool/base.py](file://app/tool/base.py#L78-L182)
- [app/mcp/server.py](file://app/mcp/server.py#L14-L29)

## 性能与可扩展性
- 异步与并发
  - 服务器端工具执行与客户端会话均为异步，适合高并发场景
- 工具刷新策略
  - MCPAgent 周期性刷新工具清单，避免长时间无感知的工具变更
- 结果序列化
  - 服务器端对复杂对象进行 JSON 序列化，确保跨进程/网络传输一致性
- 可扩展性
  - 新增工具只需继承 BaseTool 并在服务器端注册，即可被客户端动态发现

[本节为通用建议，不直接分析具体文件]

## 故障排查指南
- 连接问题
  - SSE：确认 server_url 正确且服务器已启动；检查网络与防火墙
  - stdio：确认 command 与 args 正确，服务器入口模块引用正确
- 工具不可用
  - 检查服务器日志中工具注册是否成功；确认客户端 list_tools 是否返回对应工具
- 多模态响应
  - 若工具返回 base64 图像，代理会自动提示并引导下一步
- 资源清理
  - 断开连接时注意异常（如取消作用域错误），客户端会进行容错处理

章节来源
- [app/tool/mcp.py](file://app/tool/mcp.py#L155-L195)
- [app/agent/mcp.py](file://app/agent/mcp.py#L172-L186)

## 结论
OpenManus 的 MCP 系统通过清晰的客户端-服务器分离、统一的工具抽象与异步通信机制，实现了灵活的远程工具发现与调用。服务器端聚焦工具暴露与生命周期管理，客户端负责连接、工具映射与多模态处理，整体具备良好的可扩展性与可维护性。

[本节为总结，不直接分析具体文件]

## 附录：MCP 工具开发指南

### 1. 创建自定义 MCP 工具
- 继承 BaseTool，定义 name、description、parameters（JSON Schema）
- 实现异步 execute 方法，返回 ToolResult 或字符串
- 如需 CLI 输出，可返回 CLIResult

章节来源
- [app/tool/base.py](file://app/tool/base.py#L78-L138)

### 2. 在服务器端注册工具
- 将自定义工具实例加入 MCPServer 的 tools 字典
- 调用 register_tool 或 register_all_tools 完成注册
- 服务器启动后，客户端将自动发现并映射该工具

章节来源
- [app/mcp/server.py](file://app/mcp/server.py#L37-L76)
- [app/mcp/server.py](file://app/mcp/server.py#L145-L148)

### 3. 客户端使用远程工具
- 使用 MCPClients.connect_sse 或 connect_stdio 建立连接
- 通过 list_tools 获取工具清单，工具将被转换为 MCPClientTool 并注入 ToolCollection
- 在代理层通过工具名称调用，参数由 JSON Schema 驱动

章节来源
- [app/tool/mcp.py](file://app/tool/mcp.py#L50-L127)
- [app/tool/mcp.py](file://app/tool/mcp.py#L147-L153)

### 4. 配置与部署
- JSON 配置文件格式参考 config/mcp.example.json
- 通过 app/config.py 的 MCPSettings 加载配置，支持多服务器
- 启动服务器入口：run_mcp_server.py；启动客户端交互：run_mcp.py

章节来源
- [config/mcp.example.json](file://config/mcp.example.json#L1-L9)
- [app/config.py](file://app/config.py#L127-L172)
- [run_mcp_server.py](file://run_mcp_server.py#L1-L12)
- [run_mcp.py](file://run_mcp.py#L1-L117)

### 5. 协议与提示词
- 系统提示词与工具调用提示词位于 app/prompt/mcp.py，指导代理正确使用工具与处理多模态输出

章节来源
- [app/prompt/mcp.py](file://app/prompt/mcp.py#L1-L44)