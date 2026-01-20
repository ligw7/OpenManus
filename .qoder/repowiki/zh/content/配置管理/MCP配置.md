# MCP配置

<cite>
**本文档引用的文件**
- [app/config.py](file://app/config.py)
- [config/mcp.example.json](file://config/mcp.example.json)
- [config/config.example.toml](file://config/config.example.toml)
- [app/agent/mcp.py](file://app/agent/mcp.py)
- [app/tool/mcp.py](file://app/tool/mcp.py)
- [app/mcp/server.py](file://app/mcp/server.py)
- [run_mcp.py](file://run_mcp.py)
- [run_mcp_server.py](file://run_mcp_server.py)
- [app/agent/manus.py](file://app/agent/manus.py)
- [app/agent/sandbox_agent.py](file://app/agent/sandbox_agent.py)
- [app/tool/base.py](file://app/tool/base.py)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向OpenManus的MCP（Model Context Protocol）配置系统，系统性阐述MCPSettings与MCPServerConfig两个配置模型的结构与用法，覆盖服务器模块引用server_reference、服务器配置字典servers等关键字段；详解MCPServerConfig的两种连接类型：SSE（服务器推送事件）与stdio（标准输入输出）；给出mcp.json配置文件的完整示例与字段说明；解释服务器发现机制、工具注册流程与连接管理策略；并提供MCP服务器的启动配置、认证与网络配置建议，以及常见集成场景与故障排除指引。

## 项目结构
围绕MCP配置与运行的关键文件组织如下：
- 配置模型与加载：app/config.py中定义MCPSettings与MCPServerConfig，并负责从JSON加载mcpServers配置
- 运行入口与连接：run_mcp.py负责解析命令行参数并初始化MCPAgent；run_mcp_server.py用于启动本地MCP服务器
- 客户端代理与工具集合：app/agent/mcp.py定义MCPAgent；app/tool/mcp.py定义MCPClients与MCPClientTool，负责SSE/stdio连接、工具发现与调用
- 服务器侧实现：app/mcp/server.py定义MCPServer，注册内置工具并通过FastMCP对外提供服务
- 示例配置：config/config.example.toml提供[mcp]段落示例；config/mcp.example.json提供mcpServers示例

```mermaid
graph TB
subgraph "配置层"
CFG["app/config.py<br/>MCPSettings/MCPServerConfig<br/>加载mcp.json"]
TOML["config/config.example.toml<br/>[mcp]段"]
JSON["config/mcp.example.json<br/>mcpServers"]
end
subgraph "客户端"
RUNNER["run_mcp.py<br/>MCPRunner初始化MCPAgent"]
AGENT["app/agent/mcp.py<br/>MCPAgent"]
CLIENTS["app/tool/mcp.py<br/>MCPClients/SSE/stdio连接"]
end
subgraph "服务器"
SRUN["run_mcp_server.py<br/>启动MCPServer"]
SERVER["app/mcp/server.py<br/>MCPServer/FastMCP"]
end
TOML --> CFG
JSON --> CFG
CFG --> RUNNER
RUNNER --> AGENT
AGENT --> CLIENTS
CLIENTS --> SERVER
SRUN --> SERVER
```

**图表来源**
- [app/config.py](file://app/config.py#L127-L172)
- [config/config.example.toml](file://config/config.example.toml#L106-L109)
- [config/mcp.example.json](file://config/mcp.example.json#L1-L9)
- [run_mcp.py](file://run_mcp.py#L11-L36)
- [app/agent/mcp.py](file://app/agent/mcp.py#L13-L86)
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L127)
- [run_mcp_server.py](file://run_mcp_server.py#L1-L12)
- [app/mcp/server.py](file://app/mcp/server.py#L24-L161)

**章节来源**
- [app/config.py](file://app/config.py#L127-L172)
- [config/config.example.toml](file://config/config.example.toml#L106-L109)
- [config/mcp.example.json](file://config/mcp.example.json#L1-L9)
- [run_mcp.py](file://run_mcp.py#L11-L36)
- [app/agent/mcp.py](file://app/agent/mcp.py#L13-L86)
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L127)
- [run_mcp_server.py](file://run_mcp_server.py#L1-L12)
- [app/mcp/server.py](file://app/mcp/server.py#L24-L161)

## 核心组件
- MCPSettings（MCP配置）
  - server_reference：字符串，指向MCP服务器模块引用，默认值为"app.mcp.server"
  - servers：字典，键为服务器标识，值为MCPServerConfig对象
- MCPServerConfig（单个服务器配置）
  - type：字符串，连接类型，取值"sse"或"stdio"
  - url：可选字符串，SSE连接时的服务器地址
  - command：可选字符串，stdio连接时的命令（如Python解释器路径）
  - args：字符串列表，stdio连接时的参数列表

上述字段均通过Pydantic模型进行校验与序列化，确保配置的一致性与可读性。

**章节来源**
- [app/config.py](file://app/config.py#L127-L146)

## 架构总览
下图展示从配置到客户端连接再到服务器工具调用的整体流程：

```mermaid
sequenceDiagram
participant User as "用户"
participant Runner as "MCPRunner(run_mcp.py)"
participant Agent as "MCPAgent(app/agent/mcp.py)"
participant Clients as "MCPClients(app/tool/mcp.py)"
participant Server as "MCPServer(app/mcp/server.py)"
User->>Runner : 启动并传入连接参数
Runner->>Agent : initialize(connection_type, server_url/command,args)
alt SSE
Agent->>Clients : connect_sse(server_url)
else stdio
Agent->>Clients : connect_stdio(command,args)
end
Clients->>Server : 建立SSE/stdio会话
Clients->>Server : initialize() + list_tools()
Server-->>Clients : 返回可用工具清单
Clients-->>Agent : 注册工具映射
User->>Agent : 发送请求
Agent->>Clients : 调用对应工具
Clients->>Server : call_tool(...)
Server-->>Clients : 工具执行结果
Clients-->>Agent : 统一结果封装
Agent-->>User : 返回响应
```

**图表来源**
- [run_mcp.py](file://run_mcp.py#L19-L36)
- [app/agent/mcp.py](file://app/agent/mcp.py#L40-L86)
- [app/tool/mcp.py](file://app/tool/mcp.py#L50-L127)
- [app/mcp/server.py](file://app/mcp/server.py#L150-L161)

## 详细组件分析

### 配置模型与加载
- MCPSettings
  - 字段server_reference默认指向"app.mcp.server"，用于在stdio模式下定位服务器模块
  - 字段servers为字典，键为服务器ID，值为MCPServerConfig
  - 提供load_server_config类方法，从config/mcp.json的mcpServers节点加载配置
- MCPServerConfig
  - type限定为"sse"或"stdio"
  - SSE模式需提供url
  - stdio模式需提供command，args为可选参数列表

```mermaid
classDiagram
class MCPSettings {
+string server_reference
+Dict~string, MCPServerConfig~ servers
+load_server_config() Dict~string, MCPServerConfig~
}
class MCPServerConfig {
+string type
+string url
+string command
+string[] args
}
MCPSettings --> MCPServerConfig : "包含多个"
```

**图表来源**
- [app/config.py](file://app/config.py#L127-L172)

**章节来源**
- [app/config.py](file://app/config.py#L127-L172)

### mcp.json配置文件示例与字段说明
- 文件位置：config/mcp.example.json
- 关键节点：mcpServers
  - 键：服务器ID（如"server1"）
  - 子字段：
    - type：连接类型，"sse"或"stdio"
    - url：当type为"sse"时必填
    - command：当type为"stdio"时必填
    - args：当type为"stdio"时可选，作为command的参数列表

示例文件展示了单个SSE服务器的最小配置，演示了type与url字段的使用。

**章节来源**
- [config/mcp.example.json](file://config/mcp.example.json#L1-L9)

### 配置加载流程（从mcp.json到AppConfig）
- 配置加载顺序
  - 从config/config.example.toml读取[mcp]段，得到server_reference
  - 通过MCPSettings.load_server_config从config/mcp.json读取mcpServers
  - 将mcpServers合并进MCPSettings.servers
  - 最终注入AppConfig.mcp_config

```mermaid
flowchart TD
Start(["开始"]) --> LoadTOML["读取config/config.example.toml<br/>解析[mcp]段"]
LoadTOML --> LoadJSON["读取config/mcp.json<br/>解析mcpServers"]
LoadJSON --> Merge["合并为MCPSettings.servers"]
Merge --> Inject["注入AppConfig.mcp_config"]
Inject --> End(["结束"])
```

**图表来源**
- [config/config.example.toml](file://config/config.example.toml#L106-L109)
- [app/config.py](file://app/config.py#L299-L307)

**章节来源**
- [config/config.example.toml](file://config/config.example.toml#L106-L109)
- [app/config.py](file://app/config.py#L299-L307)

### 客户端连接与工具发现
- 连接类型
  - SSE：通过connect_sse建立SSE流，创建ClientSession，随后initialize与list_tools
  - stdio：通过connect_stdio创建StdioServerParameters，建立ClientSession，随后initialize与list_tools
- 工具发现与命名
  - list_tools返回工具清单，每个工具被包装为MCPClientTool
  - 工具名采用"mcp_{server_id}_{original_name}"格式，并进行字符清洗，避免非法字符与长度限制
- 多服务器支持
  - MCPClients维护sessions字典，按server_id区分不同会话
  - 支持disconnect(server_id)断开指定服务器，或disconnect()断开全部

```mermaid
classDiagram
class MCPClientTool {
+string name
+string description
+dict parameters
+execute(**kwargs) ToolResult
}
class MCPClients {
+Dict~string, ClientSession~ sessions
+Dict~string, AsyncExitStack~ exit_stacks
+connect_sse(server_url, server_id)
+connect_stdio(command, args, server_id)
+list_tools() ListToolsResult
+disconnect(server_id)
}
MCPClients --> MCPClientTool : "创建并注册"
```

**图表来源**
- [app/tool/mcp.py](file://app/tool/mcp.py#L14-L146)

**章节来源**
- [app/tool/mcp.py](file://app/tool/mcp.py#L50-L127)

### 服务器端工具注册与运行
- MCPServer
  - 初始化时注册内置工具（bash、browser、editor、terminate）
  - register_tool将工具转换为异步方法，构建docstring与签名，注入参数schema
  - run根据transport选择stdio模式启动FastMCP
- 运行入口
  - run_mcp_server.py直接调用MCPServer.run(transport="stdio")

```mermaid
sequenceDiagram
participant SRUN as "run_mcp_server.py"
participant S as "MCPServer(app/mcp/server.py)"
participant F as "FastMCP"
SRUN->>S : 创建实例
S->>S : register_all_tools()
S->>F : run(transport="stdio")
Note over S,F : 服务器启动并暴露工具接口
```

**图表来源**
- [run_mcp_server.py](file://run_mcp_server.py#L1-L12)
- [app/mcp/server.py](file://app/mcp/server.py#L150-L161)

**章节来源**
- [app/mcp/server.py](file://app/mcp/server.py#L24-L161)
- [run_mcp_server.py](file://run_mcp_server.py#L1-L12)

### 客户端代理与工具调用
- MCPAgent
  - initialize根据connection_type选择SSE或stdio连接
  - 连接成功后list_tools并将工具映射写入内存，定期刷新工具清单
  - 特殊工具（如terminate）触发终止逻辑
- 工具结果处理
  - ToolResult统一承载输出、错误、图片等信息
  - 对多模态响应（如base64_image）进行提示补充

```mermaid
flowchart TD
Init(["MCPAgent.initialize"]) --> ConnType{"连接类型"}
ConnType --> |sse| SSE["connect_sse(server_url)"]
ConnType --> |stdio| STDIO["connect_stdio(command,args)"]
SSE --> List["list_tools()"]
STDIO --> List
List --> Map["构建工具映射"]
Map --> Think["周期性刷新工具清单"]
Think --> Call["调用工具并返回ToolResult"]
```

**图表来源**
- [app/agent/mcp.py](file://app/agent/mcp.py#L40-L133)
- [app/tool/base.py](file://app/tool/base.py#L38-L76)

**章节来源**
- [app/agent/mcp.py](file://app/agent/mcp.py#L40-L133)
- [app/tool/base.py](file://app/tool/base.py#L38-L76)

### 服务器发现机制与工具注册流程
- 服务器发现
  - 通过AppConfig.mcp_config.servers遍历配置项
  - SSE：使用url；stdio：使用command与args
- 工具注册
  - 客户端侧：MCPClients._initialize_and_list_tools调用list_tools并生成MCPClientTool
  - 服务器侧：MCPServer.register_tool将工具函数注册为远程可调用方法

```mermaid
sequenceDiagram
participant Agent as "Agent"
participant Config as "AppConfig.mcp_config.servers"
participant Clients as "MCPClients"
participant Server as "MCPServer"
Agent->>Config : 遍历servers
alt type == "sse"
Agent->>Clients : connect_sse(url)
else type == "stdio"
Agent->>Clients : connect_stdio(command,args)
end
Clients->>Server : initialize() + list_tools()
Server-->>Clients : 工具清单
Clients-->>Agent : 注册工具映射
```

**图表来源**
- [app/agent/manus.py](file://app/agent/manus.py#L67-L89)
- [app/agent/sandbox_agent.py](file://app/agent/sandbox_agent.py#L113-L135)
- [app/tool/mcp.py](file://app/tool/mcp.py#L97-L127)
- [app/mcp/server.py](file://app/mcp/server.py#L145-L148)

**章节来源**
- [app/agent/manus.py](file://app/agent/manus.py#L67-L89)
- [app/agent/sandbox_agent.py](file://app/agent/sandbox_agent.py#L113-L135)
- [app/tool/mcp.py](file://app/tool/mcp.py#L97-L127)
- [app/mcp/server.py](file://app/mcp/server.py#L145-L148)

### 连接管理策略
- 断开与清理
  - disconnect(server_id)：关闭对应AsyncExitStack，清理sessions与tool_map
  - disconnect()：按排序顺序逐个断开，清空所有工具
- 生命周期
  - 连接前先断开旧连接，避免资源泄漏
  - 退出时确保清理浏览器等外部资源

**章节来源**
- [app/tool/mcp.py](file://app/tool/mcp.py#L155-L195)

## 依赖关系分析
- 配置依赖
  - config/config.example.toml提供[mcp]段，包含server_reference
  - config/mcp.example.json提供mcpServers，供MCPSettings.load_server_config加载
- 运行时依赖
  - run_mcp.py依赖AppConfig.mcp_config.server_reference与servers
  - app/agent/mcp.py依赖MCPClients完成SSE/stdio连接与工具管理
  - app/mcp/server.py依赖FastMCP与内置工具注册

```mermaid
graph LR
TOML["config/config.example.toml"] --> CFG["app/config.py"]
JSON["config/mcp.example.json"] --> CFG
CFG --> RUN["run_mcp.py"]
RUN --> AG["app/agent/mcp.py"]
AG --> CL["app/tool/mcp.py"]
SRUN["run_mcp_server.py"] --> SVR["app/mcp/server.py"]
CL --> SVR
```

**图表来源**
- [config/config.example.toml](file://config/config.example.toml#L106-L109)
- [config/mcp.example.json](file://config/mcp.example.json#L1-L9)
- [app/config.py](file://app/config.py#L299-L307)
- [run_mcp.py](file://run_mcp.py#L14-L36)
- [app/agent/mcp.py](file://app/agent/mcp.py#L27-L86)
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L127)
- [run_mcp_server.py](file://run_mcp_server.py#L1-L12)
- [app/mcp/server.py](file://app/mcp/server.py#L24-L161)

**章节来源**
- [app/config.py](file://app/config.py#L299-L307)
- [run_mcp.py](file://run_mcp.py#L14-L36)
- [app/agent/mcp.py](file://app/agent/mcp.py#L27-L86)
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L127)
- [run_mcp_server.py](file://run_mcp_server.py#L1-L12)
- [app/mcp/server.py](file://app/mcp/server.py#L24-L161)

## 性能考量
- 工具刷新频率
  - MCPAgent按固定步数间隔刷新工具清单，避免频繁list_tools带来的网络开销
- 连接复用
  - MCPClients按server_id维护sessions，避免重复握手
- 清理策略
  - 断开连接时使用AsyncExitStack确保资源释放，减少内存泄漏风险

[本节为通用指导，不直接分析具体文件]

## 故障排除指南
- 常见问题与排查
  - SSE连接失败：检查server_url是否可达，确认服务器已启动且支持SSE
  - stdio连接失败：检查command与args是否正确，确保server_reference模块可导入
  - 工具不可见：确认服务器已注册工具，客户端list_tools成功返回
  - 断开异常：关注disconnect过程中可能的取消作用域错误，按日志提示处理
- 日志与调试
  - 使用logger输出连接状态、工具清单与执行结果，便于定位问题
  - 在run_mcp.py与app/agent/mcp.py中增加异常捕获与错误码输出

**章节来源**
- [app/tool/mcp.py](file://app/tool/mcp.py#L155-L195)
- [run_mcp.py](file://run_mcp.py#L106-L112)
- [app/agent/mcp.py](file://app/agent/mcp.py#L172-L186)

## 结论
OpenManus的MCP配置系统通过清晰的配置模型与加载流程，实现了对SSE与stdio两种连接方式的统一支持。客户端侧通过MCPClients完成多服务器连接与工具发现，服务器侧通过MCPServer集中注册工具并暴露远程调用接口。结合示例配置与运行脚本，用户可以快速搭建MCP集成环境，并在出现异常时依据日志与断点进行定位与修复。

[本节为总结性内容，不直接分析具体文件]

## 附录

### mcp.json配置字段说明
- mcpServers：服务器配置集合
  - server_id：服务器标识（如"server1"）
    - type：连接类型，"sse"或"stdio"
    - url：SSE连接时的服务器地址
    - command：stdio连接时的命令
    - args：stdio连接时的参数列表

**章节来源**
- [config/mcp.example.json](file://config/mcp.example.json#L1-L9)

### [mcp]段落示例（来自config/config.example.toml）
- server_reference：服务器模块引用，默认值为"app.mcp.server"

**章节来源**
- [config/config.example.toml](file://config/config.example.toml#L106-L109)

### 运行与启动要点
- 启动MCP服务器
  - 使用run_mcp_server.py，内部调用MCPServer.run(transport="stdio")
- 启动MCP客户端
  - 使用run_mcp.py，支持--connection选择"stdio"或"sse"，--server-url指定SSE地址
  - stdio模式下，通过--server-reference（来自AppConfig.mcp_config.server_reference）定位服务器模块

**章节来源**
- [run_mcp_server.py](file://run_mcp_server.py#L1-L12)
- [run_mcp.py](file://run_mcp.py#L69-L89)
- [app/config.py](file://app/config.py#L352-L354)