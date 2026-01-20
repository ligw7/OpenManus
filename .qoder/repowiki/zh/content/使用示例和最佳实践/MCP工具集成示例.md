# MCP工具集成示例

<cite>
**本文档引用的文件**
- [run_mcp.py](file://run_mcp.py)
- [run_mcp_server.py](file://run_mcp_server.py)
- [app/mcp/server.py](file://app/mcp/server.py)
- [app/agent/mcp.py](file://app/agent/mcp.py)
- [app/tool/mcp.py](file://app/tool/mcp.py)
- [app/config.py](file://app/config.py)
- [config/mcp.example.json](file://config/mcp.example.json)
- [config/config.example.toml](file://config/config.example.toml)
- [app/tool/base.py](file://app/tool/base.py)
- [app/prompt/mcp.py](file://app/prompt/mcp.py)
- [app/tool/bash.py](file://app/tool/bash.py)
- [app/tool/browser_use_tool.py](file://app/tool/browser_use_tool.py)
- [app/tool/str_replace_editor.py](file://app/tool/str_replace_editor.py)
- [app/tool/terminate.py](file://app/tool/terminate.py)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概览](#架构概览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介

OpenManus是一个基于模型上下文协议（MCP）的智能代理系统，提供了完整的MCP工具集成解决方案。本文档详细介绍了如何使用run_mcp.py和run_mcp_server.py启动MCP工具服务，展示了远程工具的发现、连接和调用过程。

MCP（Model Context Protocol）是一种标准化的协议，允许AI代理与各种工具和服务进行交互。在OpenManus中，MCP工具集成为代理提供了强大的外部能力扩展，包括浏览器自动化、文件操作、命令执行等功能。

## 项目结构

OpenManus项目采用模块化设计，MCP相关功能分布在以下关键目录中：

```mermaid
graph TB
subgraph "MCP核心模块"
A[run_mcp.py<br/>客户端入口]
B[run_mcp_server.py<br/>服务器入口]
C[app/mcp/server.py<br/>MCP服务器实现]
D[app/agent/mcp.py<br/>MCP代理]
end
subgraph "工具模块"
E[app/tool/mcp.py<br/>MCP客户端工具]
F[app/tool/base.py<br/>基础工具类]
G[app/tool/bash.py<br/>Bash工具]
H[app/tool/browser_use_tool.py<br/>浏览器工具]
I[app/tool/str_replace_editor.py<br/>文件编辑器]
J[app/tool/terminate.py<br/>终止工具]
end
subgraph "配置模块"
K[app/config.py<br/>配置管理]
L[config/mcp.example.json<br/>MCP配置示例]
M[config/config.example.toml<br/>主配置示例]
end
A --> D
B --> C
D --> E
E --> F
C --> G
C --> H
C --> I
C --> J
K --> L
K --> M
```

**图表来源**
- [run_mcp.py](file://run_mcp.py#L1-L117)
- [run_mcp_server.py](file://run_mcp_server.py#L1-L12)
- [app/mcp/server.py](file://app/mcp/server.py#L1-L181)

**章节来源**
- [run_mcp.py](file://run_mcp.py#L1-L117)
- [run_mcp_server.py](file://run_mcp_server.py#L1-L12)
- [app/mcp/server.py](file://app/mcp/server.py#L1-L181)

## 核心组件

### MCP服务器组件

MCP服务器是整个系统的中枢，负责工具注册、管理和对外提供服务。

**主要特性：**
- 工具自动注册机制
- 参数验证和文档生成
- 多种传输协议支持
- 资源清理和生命周期管理

**章节来源**
- [app/mcp/server.py](file://app/mcp/server.py#L24-L181)

### MCP代理组件

MCP代理负责与外部MCP服务器建立连接，动态发现和使用工具。

**主要特性：**
- 支持SSE和stdio两种连接方式
- 动态工具列表刷新
- 特殊工具处理机制
- 错误恢复和重连逻辑

**章节来源**
- [app/agent/mcp.py](file://app/agent/mcp.py#L13-L186)

### MCP客户端工具集合

提供统一的工具管理接口，支持多服务器连接和工具映射。

**主要特性：**
- 多服务器连接管理
- 工具名称规范化
- 异步会话管理
- 自动工具发现

**章节来源**
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L195)

## 架构概览

OpenManus的MCP架构采用分层设计，确保了良好的可扩展性和维护性：

```mermaid
graph TB
subgraph "客户端层"
Client[用户界面]
Runner[MCPRunner<br/>运行器]
Agent[MCPAgent<br/>代理]
end
subgraph "通信层"
Transport[传输协议<br/>SSE/stdio]
Session[ClientSession<br/>会话管理]
end
subgraph "工具层"
ToolCollection[ToolCollection<br/>工具集合]
BaseTool[BaseTool<br/>基础工具]
Tools[Bash/Browser/Editor/Terminate<br/>具体工具]
end
subgraph "配置层"
Config[Config<br/>配置管理]
MCPConfig[MCPSettings<br/>MCP配置]
end
Client --> Runner
Runner --> Agent
Agent --> Transport
Transport --> Session
Session --> ToolCollection
ToolCollection --> BaseTool
BaseTool --> Tools
Config --> MCPConfig
MCPConfig --> Agent
```

**图表来源**
- [run_mcp.py](file://run_mcp.py#L11-L117)
- [app/agent/mcp.py](file://app/agent/mcp.py#L13-L186)
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L195)

## 详细组件分析

### MCP服务器实现

MCP服务器通过FastMCP框架实现了标准的MCP协议，提供了完整的工具注册和管理功能。

#### 工具注册机制

```mermaid
sequenceDiagram
participant Server as MCP服务器
participant Tool as 工具实例
participant Param as 参数元数据
participant Method as 注册方法
Server->>Tool : 创建工具实例
Tool->>Param : 生成函数参数元数据
Param->>Method : 构建异步执行方法
Method->>Server : 注册到FastMCP
Server->>Server : 存储工具映射
Server->>Server : 设置方法元数据
```

**图表来源**
- [app/mcp/server.py](file://app/mcp/server.py#L37-L76)

#### 参数验证和文档生成

服务器能够从工具的参数模式中自动生成：
- 函数签名构建
- 文档字符串生成
- 参数类型映射
- 必需参数检查

**章节来源**
- [app/mcp/server.py](file://app/mcp/server.py#L78-L136)

### MCP代理工作流程

MCP代理实现了完整的工具发现和调用流程：

```mermaid
flowchart TD
Start([开始连接]) --> CheckType{检查连接类型}
CheckType --> |SSE| SSEConnect[SSE连接]
CheckType --> |stdio| StdioConnect[stdio连接]
SSEConnect --> InitSession[初始化会话]
StdioConnect --> InitSession
InitSession --> ListTools[列出可用工具]
ListTools --> CreateProxy[创建工具代理]
CreateProxy --> StoreTools[存储工具映射]
StoreTools --> MonitorTools[监控工具变化]
MonitorTools --> UserRequest[接收用户请求]
UserRequest --> ExecuteTool[执行工具调用]
ExecuteTool --> HandleResult[处理执行结果]
HandleResult --> MonitorTools
MonitorTools --> |工具移除| End([结束会话])
HandleResult --> End
```

**图表来源**
- [app/agent/mcp.py](file://app/agent/mcp.py#L40-L152)

**章节来源**
- [app/agent/mcp.py](file://app/agent/mcp.py#L40-L152)

### MCP客户端工具集合

MCPClients提供了强大的多服务器连接管理能力：

#### 连接管理流程

```mermaid
sequenceDiagram
participant Manager as 连接管理器
participant Server as MCP服务器
participant Session as 会话对象
participant ToolMap as 工具映射
Manager->>Server : 建立连接
Server->>Session : 创建ClientSession
Session->>Manager : 初始化完成
Manager->>Session : 调用initialize()
Session->>Server : 发送initialize请求
Server-->>Session : 返回initialize响应
Manager->>Session : 调用list_tools()
Session->>Server : 发送listTools请求
Server-->>Session : 返回工具列表
Session->>ToolMap : 创建工具代理
ToolMap->>Manager : 更新工具映射
```

**图表来源**
- [app/tool/mcp.py](file://app/tool/mcp.py#L97-L126)

**章节来源**
- [app/tool/mcp.py](file://app/tool/mcp.py#L37-L195)

### 配置管理系统

OpenManus提供了灵活的配置管理机制，支持多种配置文件格式：

#### 配置加载流程

```mermaid
flowchart LR
ConfigFile[配置文件] --> Parser[配置解析器]
Parser --> TOML[TOML解析]
Parser --> JSON[JSON解析]
TOML --> AppConfig[AppConfig]
JSON --> MCPConfig[MCP配置]
AppConfig --> RuntimeConfig[运行时配置]
MCPConfig --> RuntimeConfig
RuntimeConfig --> Server[MCPServer]
RuntimeConfig --> Agent[MCPAgent]
```

**图表来源**
- [app/config.py](file://app/config.py#L148-L172)

**章节来源**
- [app/config.py](file://app/config.py#L127-L172)

## 依赖关系分析

MCP系统的依赖关系体现了清晰的分层架构：

```mermaid
graph TB
subgraph "外部依赖"
FastMCP[FastMCP<br/>MCP协议实现]
MCPClient[MCP Client<br/>客户端库]
BrowserUse[BrowserUse<br/>浏览器自动化]
end
subgraph "内部模块"
BaseTool[BaseTool<br/>基础工具类]
ToolCollection[ToolCollection<br/>工具集合]
MCPServer[MCPServer<br/>MCP服务器]
MCPAgent[MCPAgent<br/>MCP代理]
end
subgraph "应用层"
Logger[Logger<br/>日志系统]
Config[Config<br/>配置管理]
Exceptions[Exceptions<br/>异常处理]
end
FastMCP --> MCPServer
MCPClient --> MCPAgent
BrowserUse --> BrowserTool
BaseTool --> ToolCollection
ToolCollection --> MCPServer
ToolCollection --> MCPAgent
Logger --> BaseTool
Logger --> MCPServer
Logger --> MCPAgent
Config --> MCPServer
Config --> MCPAgent
Exceptions --> BaseTool
```

**图表来源**
- [app/mcp/server.py](file://app/mcp/server.py#L14-L21)
- [app/tool/mcp.py](file://app/tool/mcp.py#L4-L11)

**章节来源**
- [app/mcp/server.py](file://app/mcp/server.py#L1-L181)
- [app/tool/mcp.py](file://app/tool/mcp.py#L1-L195)

## 性能考虑

### 连接优化策略

1. **连接池管理**：MCPClients实现了连接复用机制，避免频繁建立连接
2. **工具缓存**：代理会缓存工具元数据，减少重复查询
3. **异步处理**：所有I/O操作都采用异步模式，提高并发性能

### 内存管理

1. **资源清理**：服务器和代理都实现了完整的资源清理机制
2. **会话管理**：使用AsyncExitStack确保会话正确关闭
3. **工具生命周期**：浏览器工具等特殊资源有专门的清理逻辑

## 故障排除指南

### 常见问题及解决方案

#### 连接问题

**问题**：无法连接到MCP服务器
**诊断步骤**：
1. 检查服务器URL或命令是否正确
2. 验证网络连接状态
3. 确认服务器端口是否开放

**解决方案**：
- 对于SSE连接，检查服务器URL格式
- 对于stdio连接，确认命令路径正确

#### 工具调用失败

**问题**：工具调用返回错误
**诊断步骤**：
1. 检查工具参数是否符合schema要求
2. 验证工具是否仍处于可用状态
3. 查看服务器日志获取详细错误信息

**解决方案**：
- 重新初始化工具会话
- 检查工具依赖的服务状态
- 验证参数类型和必需字段

#### 超时处理

**问题**：操作超时
**处理机制**：
- 服务器端设置了合理的超时时间
- 客户端实现了重试机制
- 提供了中断和恢复选项

**章节来源**
- [app/tool/bash.py](file://app/tool/bash.py#L82-L98)
- [app/tool/mcp.py](file://app/tool/mcp.py#L155-L195)

## 结论

OpenManus的MCP工具集成提供了完整、可靠的MCP协议实现，具有以下优势：

1. **标准化协议**：完全遵循MCP协议规范
2. **灵活部署**：支持多种传输协议和部署方式
3. **强大工具集**：内置丰富的实用工具
4. **易于扩展**：提供了清晰的工具开发接口
5. **生产就绪**：具备完善的错误处理和监控机制

该实现为AI代理系统提供了强大的外部能力扩展平台，可以轻松集成各种第三方工具和服务。

## 附录

### MCP服务器配置示例

#### 基本配置

```toml
[mcp]
server_reference = "app.mcp.server"
```

#### 多服务器配置

```json
{
    "mcpServers": {
        "server1": {
            "type": "sse",
            "url": "http://localhost:8000/sse"
        },
        "server2": {
            "type": "stdio",
            "command": "python3",
            "args": ["-m", "app.mcp.server"]
        }
    }
}
```

### 工具开发指南

#### 自定义工具实现步骤

1. **继承BaseTool类**：实现抽象的execute方法
2. **定义参数模式**：在parameters属性中定义JSON Schema
3. **实现执行逻辑**：在execute方法中实现具体功能
4. **处理结果**：返回ToolResult或抛出ToolError异常

#### 工具接口定义要点

- **名称规范**：使用小写字母和下划线命名
- **描述文档**：提供清晰的工具用途说明
- **参数验证**：严格验证输入参数的有效性
- **错误处理**：提供有意义的错误信息
- **资源管理**：确保正确释放系统资源

**章节来源**
- [app/tool/base.py](file://app/tool/base.py#L78-L182)
- [app/tool/bash.py](file://app/tool/bash.py#L116-L153)