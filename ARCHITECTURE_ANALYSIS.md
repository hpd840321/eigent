# Eigent 项目架构与功能梳理

## 项目概述

**Eigent** 是一个开源的多智能体工作流桌面应用程序，基于 CAMEL-AI 构建，旨在帮助用户构建、管理和部署定制化的 AI 工作团队，将复杂的工作流程转化为自动化任务。

### 核心特性
- ✅ 多智能体协作 (Multi-Agent Workforce)
- ✅ 本地部署支持
- ✅ MCP (Model Context Protocol) 工具集成
- ✅ 人工介入 (Human-in-the-Loop)
- ✅ 100% 开源

---

## 技术栈

### 前端
- **框架**: React 18 + TypeScript
- **桌面框架**: Electron 33
- **构建工具**: Vite 5
- **UI组件库**: 
  - Tailwind CSS (样式)
  - Radix UI (组件)
  - Lucide React (图标)
  - Framer Motion (动画)
- **状态管理**: Zustand 5
- **路由**: React Router DOM 7
- **流程编辑器**: React Flow (XYFlow)
- **其他**: 
  - Monaco Editor (代码编辑器)
  - XTerm.js (终端)
  - React Markdown (Markdown 渲染)

### 后端

#### Backend (Python)
- **框架**: FastAPI
- **包管理器**: uv
- **异步服务器**: Uvicorn
- **多智能体框架**: CAMEL-AI
- **日志**: traceroot
- **认证**: OAuth 2.0, Passlib

#### Server (Python - 本地部署版)
- **框架**: FastAPI
- **数据库**: PostgreSQL
- **ORM**: SQLAlchemy (Alembic 迁移)
- **认证**: OAuth 2.0
- **国际化**: Babel

---

## 项目结构

```
eigent/
├── backend/              # Python 后端 (任务执行引擎)
│   ├── app/
│   │   ├── controller/   # API 控制器
│   │   ├── service/      # 业务逻辑服务
│   │   ├── component/    # 组件模块
│   │   ├── model/        # 数据模型
│   │   ├── utils/        # 工具函数 (包括 Workforce)
│   │   └── router.py     # 路由注册
│   └── main.py           # 后端入口
│
├── server/               # 本地部署服务 (PostgreSQL + FastAPI)
│   ├── app/
│   │   ├── controller/   # API 控制器 (用户、配置、历史等)
│   │   ├── model/        # 数据库模型
│   │   ├── component/    # 组件模块
│   │   └── middleware/   # 中间件
│   ├── alembic/          # 数据库迁移
│   └── main.py           # 服务入口
│
├── src/                  # React 前端源码
│   ├── components/       # UI 组件
│   ├── pages/            # 页面组件
│   ├── store/            # Zustand 状态管理
│   ├── api/              # API 调用封装
│   ├── hooks/            # React Hooks
│   ├── lib/              # 工具库
│   ├── routers/          # 路由配置
│   └── App.tsx           # 应用入口
│
├── electron/             # Electron 主进程代码
│   ├── main/             # 主进程逻辑
│   └── preload/          # 预加载脚本
│
└── docs/                 # 项目文档
```

---

## 核心功能模块

### 1. 多智能体工作流系统 (Workforce)

#### 架构设计
- **层次化设计**: Workforce → Worker Nodes → Agents
- **协调机制**: Coordinator Agent (项目经理) + Task Planner Agent (策略负责人)
- **共享任务通道**: 所有任务发布到共享通道，Worker Nodes 监听并接受分配

#### 预定义智能体类型
1. **Developer Agent** (开发智能体)
   - 工具集: TerminalToolkit, NoteTakingToolkit, WebDeployToolkit, HumanToolkit
   - 功能: 编写和执行代码、运行终端命令

2. **Browser Agent** (浏览器智能体)
   - 工具集: SearchToolkit, HybridBrowserToolkit, HumanToolkit, NoteTakingToolkit
   - 功能: 搜索网络、提取网页内容、模拟浏览器操作

3. **Document Agent** (文档智能体)
   - 工具集: FileToolkit, PPTXToolkit, MarkItDownToolkit, ExcelToolkit, GoogleDriveMCPToolkit
   - 功能: 创建和管理多种文档格式

4. **Multi-Modal Agent** (多模态智能体)
   - 功能: 处理图像和音频

#### 关键组件
- **`backend/app/utils/workforce.py`**: Workforce 核心实现 (继承自 CAMEL BaseWorkforce)
- **`backend/app/service/chat_service.py`**: 构建和协调 Workforce
- **`backend/app/service/task.py`**: 任务生命周期管理

### 2. 任务管理系统

#### 任务生命周期
1. **创建**: 用户发起聊天/任务
2. **分解**: Task Planner 将复杂任务分解为子任务
3. **分配**: Coordinator Agent 根据智能体能力分配任务
4. **执行**: Worker Nodes 并行执行任务
5. **监控**: 实时状态更新和进度跟踪
6. **完成**: 任务汇总和结果输出

#### 任务控制操作
- `start`: 启动任务
- `pause`: 暂停任务 (用户接管)
- `resume`: 恢复任务
- `stop`: 停止任务
- `update_task`: 更新任务
- `add_task`: 添加新任务
- `remove_task`: 移除任务
- `skip_task`: 跳过任务

#### 状态管理
- **前端**: `src/store/chatStore.ts` - 管理任务状态、消息、智能体分配
- **后端**: `backend/app/service/task.py` - TaskLock 管理任务锁和队列

### 3. 聊天系统

#### 通信机制
- **协议**: Server-Sent Events (SSE) - 单向流式传输
- **端点**: `POST /chat` - 发起聊天会话
- **超时**: 10 分钟无数据自动关闭连接

#### 消息流
1. 用户输入 → 前端发送 Chat 请求
2. 后端接收 → 创建/获取 TaskLock
3. 任务处理 → 通过 Workforce 执行
4. 实时更新 → SSE 推送事件到前端
5. 前端渲染 → 更新 UI 显示进度和结果

#### 事件类型
- `confirmed`: 任务确认
- `task_state`: 任务状态更新
- `decompose_progress`: 任务分解进度 (流式)
- `create_agent`: 创建智能体
- `activate_agent`: 激活智能体
- `deactivate_agent`: 停用智能体
- `assign_task`: 分配任务
- `write_file`: 文件写入
- `ask`: 请求用户输入 (Human-in-the-Loop)
- `notice`: 通知消息
- `terminal`: 终端输出
- `end`: 任务结束

#### 核心文件
- **后端**: `backend/app/controller/chat_controller.py` - 聊天 API 入口
- **后端**: `backend/app/service/chat_service.py` - 聊天业务逻辑
- **前端**: `src/components/ChatBox/` - 聊天界面组件

### 4. MCP (Model Context Protocol) 集成

#### 功能
- 集成第三方工具和服务
- 支持本地和远程 MCP 服务器
- 工具安装和管理
- 动态工具配置

#### 关键组件
- **后端**: `backend/app/controller/tool_controller.py` - MCP 工具管理 API
- **前端**: `src/components/IntegrationList/` - MCP 工具列表界面
- **Electron**: `electron/main/utils/mcpConfig.ts` - MCP 配置管理

### 5. 用户认证与授权

#### 认证方式
- **云端模式**: OAuth 2.0 (Stack Auth)
- **本地模式**: 邮箱 + 密码 (PostgreSQL)

#### 状态管理
- **前端**: `src/store/authStore.ts` - 用户认证状态
- **后端**: `server/app/controller/user/` - 用户管理 API

### 6. 模型管理

#### 支持的模型提供商
- Gemini (Google)
- OpenAI
- Anthropic (Claude)
- OpenRouter
- Qwen (通义千问)
- DeepSeek
- Minimax
- Z.ai
- AWS Bedrock
- Azure OpenAI
- OpenAI Compatible (自定义端点)

#### 配置管理
- **前端**: `src/lib/llm.ts` - 模型配置常量
- **后端**: `backend/app/controller/model_controller.py` - 模型验证和管理

### 7. 工作空间系统

#### 工作空间类型
1. **ChatBox**: 聊天界面
2. **BrowserAgentWorkSpace**: 浏览器智能体工作空间 (显示网页截图)
3. **TerminalAgentWorkSpace**: 终端智能体工作空间 (显示终端输出)
4. **DocumentWorkSpace**: 文档工作空间 (文件管理)
5. **Workflow**: 工作流可视化 (React Flow)

#### 核心组件
- **`src/pages/Home.tsx`**: 主页面，协调各种工作空间
- **`src/components/WorkFlow/`**: 工作流可视化组件
- **`src/components/BrowserAgentWorkSpace/`**: 浏览器工作空间
- **`src/components/TerminalAgentWrokSpace/`**: 终端工作空间

### 8. Electron 主进程功能

#### 主要职责
1. **后端进程管理**
   - 启动/停止 Python 后端服务
   - 端口管理和进程监控
   - PID 文件管理

2. **WebView 管理**
   - 创建和管理多个 WebView 实例 (浏览器智能体使用)
   - WebView 截图捕获
   - CDP (Chrome DevTools Protocol) 集成

3. **文件系统访问**
   - 文件读取/写入
   - 目录浏览
   - 文件保存路径管理

4. **环境管理**
   - 环境变量配置 (`.env` 文件)
   - MCP 配置管理
   - 浏览器配置文件管理

5. **自动更新**
   - Electron 应用更新检查
   - 版本更新通知

#### 核心文件
- **`electron/main/index.ts`**: 主进程入口和 IPC 处理
- **`electron/main/init.ts`**: 后端进程启动逻辑
- **`electron/main/webview.ts`**: WebView 管理器
- **`electron/main/fileReader.ts`**: 文件操作
- **`electron/preload/index.ts`**: 预加载脚本 (桥接主进程和渲染进程)

---

## 数据流架构

### 前端 → 后端通信

```
┌─────────────┐         ┌──────────────┐         ┌──────────────┐
│  React UI   │  HTTP   │  FastAPI     │         │  CAMEL       │
│             │ ──────> │  Backend     │ ──────> │  Workforce   │
│  (Zustand)  │  POST   │  (Controller)│         │  (Agents)    │
└─────────────┘         └──────────────┘         └──────────────┘
     │                        │                          │
     │                        │                          │
     │ <──────────────────────┼──────────────────────────┘
     │      SSE Stream        │
     │   (Real-time Events)   │
     └────────────────────────┘
```

### 任务执行流程

```
1. 用户输入
   ↓
2. 前端发送 POST /chat
   ↓
3. 后端创建 TaskLock
   ↓
4. 构建/复用 Workforce
   ↓
5. Task Planner 分解任务
   ↓
6. Coordinator 分配任务
   ↓
7. Worker Nodes 并行执行
   ↓
8. SSE 推送实时事件
   ↓
9. 前端更新 UI
   ↓
10. 任务完成，生成摘要
```

---

## 状态管理架构

### 前端状态管理 (Zustand)

#### 主要 Store

1. **`authStore`** (`src/store/authStore.ts`)
   - 用户认证信息
   - 应用设置 (外观、语言、模型类型)
   - 初始化状态
   - Worker 列表

2. **`chatStore`** (`src/store/chatStore.ts`)
   - 当前活跃任务 ID
   - 任务列表和状态
   - 消息列表
   - 智能体分配信息
   - SSE 连接管理

3. **`projectStore`** (`src/store/projectStore.ts`)
   - 项目列表
   - 当前活跃项目 ID

4. **`sidebarStore`** (`src/store/sidebarStore.ts`)
   - 侧边栏显示状态

### 后端状态管理

1. **`TaskLock`** (`backend/app/service/task.py`)
   - 任务级别的锁机制
   - 异步队列管理
   - 任务状态跟踪

2. **`task_locks`** (全局字典)
   - 存储所有活跃任务的 TaskLock
   - 按 project_id 索引

---

## API 接口架构

### Backend API (`/api`)

#### 控制器模块

1. **`chat_controller.py`**
   - `POST /chat` - 发起聊天/任务
   - `POST /chat/{id}/improve` - 改进任务
   - `POST /chat/{id}/supplement` - 补充信息
   - `POST /chat/{id}/install-mcp` - 安装 MCP
   - `POST /chat/{id}/add-task` - 添加任务
   - `DELETE /chat/{project_id}/remove-task/{task_id}` - 移除任务

2. **`task_controller.py`**
   - `POST /task/{id}/start` - 启动任务
   - `PUT /task/{id}` - 更新任务
   - `PUT /task/{id}/take-control` - 暂停/恢复任务
   - `POST /task/{id}/add-agent` - 添加智能体
   - `DELETE /task/stop-all` - 停止所有任务

3. **`model_controller.py`**
   - 模型验证和配置

4. **`tool_controller.py`**
   - MCP 工具管理

5. **`health_controller.py`**
   - 健康检查

### Server API (`/api`) - 本地部署版

#### 控制器模块

1. **`user/`** - 用户管理
   - `POST /register` - 注册
   - `POST /login` - 登录
   - `GET/PUT /user` - 用户信息

2. **`provider/`** - 模型提供商管理
   - `GET /providers` - 获取提供商列表
   - `POST /provider` - 创建提供商
   - `PUT /provider/{id}` - 更新提供商
   - `DELETE /provider/{id}` - 删除提供商
   - `POST /provider/prefer` - 设置首选提供商

3. **`config/`** - 配置中心
   - `GET /configs` - 获取配置列表
   - `POST /configs` - 创建配置
   - `PUT /configs/{id}` - 更新配置
   - `DELETE /configs/{id}` - 删除配置

4. **`chat/`** - 聊天历史
   - `history_controller.py` - 历史记录
   - `snapshot_controller.py` - 快照
   - `share_controller.py` - 分享
   - `step_controller.py` - 步骤记录

5. **`mcp/`** - MCP 管理
   - `mcp_controller.py` - MCP 服务器管理
   - `category_controller.py` - MCP 分类
   - `proxy_controller.py` - MCP 代理

6. **`oauth/`** - OAuth 认证

---

## 关键设计模式

### 1. 队列模式 (Queue Pattern)
- **TaskLock** 使用异步队列 (`asyncio.Queue`) 管理任务操作
- 确保任务操作的顺序执行和线程安全

### 2. 观察者模式 (Observer Pattern)
- **SSE** 实现前后端实时通信
- 后端推送事件，前端监听并更新 UI

### 3. 策略模式 (Strategy Pattern)
- **Workforce** 根据不同任务类型选择合适的智能体
- **Toolkit** 系统允许智能体动态配置工具集

### 4. 工厂模式 (Factory Pattern)
- **Agent 构建函数** (`backend/app/utils/agent.py`) 根据配置创建不同类型的智能体
- **Workforce 构建** (`construct_workforce`) 根据配置组装 Workforce

### 5. 适配器模式 (Adapter Pattern)
- **`useChatStoreAdapter`** 适配不同项目的 ChatStore
- **API 封装层** (`src/api/http.ts`) 统一 HTTP 请求接口

---

## 部署架构

### 云端模式
- 前端连接到 Eigent 云端服务
- 用户数据存储在云端
- 需要账户注册

### 本地部署模式
- **Docker Compose** 部署 PostgreSQL + FastAPI Server
- 数据完全存储在本地
- 前端可连接到本地服务器或云端服务

### 开发模式
- **Electron** 自动启动本地 Python 后端
- 前端通过 Vite Dev Server 开发
- 后端通过 Uvicorn 运行

---

## 安全机制

### 1. 认证与授权
- OAuth 2.0 认证
- JWT Token 管理
- 本地模式使用邮箱+密码

### 2. 环境隔离
- 每个用户/项目有独立的环境路径
- 环境变量隔离
- 文件保存路径隔离

### 3. 进程隔离
- Electron WebView 使用独立进程
- 后端服务独立进程运行
- 进程间通过 IPC/HTTP 通信

---

## 性能优化

### 1. 前端优化
- **代码分割**: React.lazy() 懒加载页面组件
- **状态持久化**: Zustand persist 中间件
- **虚拟滚动**: 长列表优化
- **WebView 截图**: 定期捕获而非实时渲染

### 2. 后端优化
- **异步处理**: FastAPI + asyncio
- **流式传输**: SSE 减少延迟
- **任务队列**: 避免阻塞主线程
- **连接复用**: 复用 Workforce 实例

### 3. 资源管理
- **TaskLock 清理**: 任务完成后自动清理
- **进程管理**: PID 文件跟踪，优雅关闭
- **内存管理**: 使用 weakref 避免循环引用

---

## 错误处理

### 异常层次
1. **`ProgramException`**: 程序级异常
2. **`UserException`**: 用户级异常 (可友好提示)
3. **HTTP Exception**: FastAPI 标准异常

### 错误处理流程
- 后端捕获异常 → 记录日志 → 返回友好错误信息
- 前端捕获异常 → 显示 Toast 提示 → 记录到控制台
- SSE 连接错误 → 自动重连机制

---

## 国际化 (i18n)

### 支持语言
- 英语 (en_US)
- 简体中文 (zh_CN)
- 日语 (ja)
- 葡萄牙语 (pt-BR)

### 实现
- **前端**: react-i18next
- **后端**: Babel (Python gettext)
- **配置文件**: `src/i18n/locales/`, `backend/lang/`, `server/lang/`

---

## 测试架构

### 测试类型
1. **单元测试**: `test/unit/` (Vitest)
2. **集成测试**: `test/integration/` (Playwright)
3. **后端测试**: `backend/tests/` (pytest)

### 测试工具
- **前端**: Vitest, React Testing Library, Playwright
- **后端**: pytest

---

## 日志系统

### 日志框架
- **traceroot**: Python 后端日志框架
- **electron-log**: Electron 主进程日志
- **console**: 前端开发日志

### 日志级别
- INFO: 正常流程信息
- WARNING: 警告信息
- ERROR: 错误信息
- DEBUG: 调试信息

---

## 未来规划 (Roadmap)

根据项目文档，主要发展方向：

1. **上下文工程**
   - 提示缓存
   - 系统提示优化
   - 上下文压缩

2. **多模态增强**
   - 更准确的图像理解
   - 高级视频生成

3. **多智能体系统**
   - 支持固定工作流
   - 支持多轮对话

4. **工具包改进**
   - Browser Toolkit: BrowseCamp 集成
   - Document Toolkit: 支持动态文件编辑
   - Terminal Toolkit: Terminal-Bench 集成

5. **环境与强化学习**
   - 环境设计
   - 数据生成
   - RL 框架集成 (VERL, TRL, OpenRLHF)

---

## 总结

Eigent 是一个功能完整、架构清晰的多智能体工作流平台。其核心优势在于：

1. **模块化设计**: 前后端分离，组件化开发
2. **可扩展性**: MCP 工具集成，支持自定义智能体
3. **实时通信**: SSE 流式传输，实时反馈
4. **灵活性**: 支持云端和本地部署
5. **用户体验**: 人工介入机制，友好的错误处理

项目采用现代化的技术栈，遵循最佳实践，具有良好的可维护性和扩展性。
