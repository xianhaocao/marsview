# Marsview 项目架构文档

## 1. 项目架构图

```mermaid
flowchart TD
    subgraph 前端应用
        Admin["管理后台 (packages/admin)"]
        Editor["编辑器 (packages/editor)"]
    end

    subgraph 核心功能模块
        CompConfig["组件配置"]
        StyleConfig["样式配置"]
        EventConfig["事件配置"]
        ApiConfig["API 配置"]
        PageManage["页面管理"]
        ProjectManage["项目管理"]
        UserManage["用户管理"]
    end

    subgraph 技术栈
        React["React 18"]
        TS["TypeScript"]
        Antd["Ant Design 5"]
        Vite["Vite"]
        Zustand["Zustand"]
        ReactRouter["React Router DOM"]
        ReactDnD["React DnD"]
        Axios["Axios"]
        Ahooks["Ahooks"]
    end

    subgraph 架构层次
        ViewLayer["展示层 (React 组件)"]
        BusinessLayer["业务逻辑层 (页面组件)"]
        ConfigLayer["配置层 (配置面板)"]
        StateLayer["状态管理层 (Zustand)"]
        ApiLayer["API 层 (Axios)"]
        ToolLayer["工具层 (公共工具)"]
    end

    %% 前端应用与核心功能模块的关系
    Admin --> PageManage
    Admin --> ProjectManage
    Admin --> UserManage
    Editor --> CompConfig
    Editor --> StyleConfig
    Editor --> EventConfig
    Editor --> ApiConfig
    Editor --> PageManage

    %% 核心功能模块与架构层次的关系
    CompConfig --> ViewLayer
    CompConfig --> ConfigLayer
    StyleConfig --> ViewLayer
    StyleConfig --> ConfigLayer
    EventConfig --> ViewLayer
    EventConfig --> ConfigLayer
    ApiConfig --> ViewLayer
    ApiConfig --> ConfigLayer
    ApiConfig --> ApiLayer
    PageManage --> BusinessLayer
    PageManage --> StateLayer
    ProjectManage --> BusinessLayer
    ProjectManage --> StateLayer
    UserManage --> BusinessLayer
    UserManage --> StateLayer

    %% 技术栈与架构层次的关系
    React --> ViewLayer
    TS --> ViewLayer
    TS --> BusinessLayer
    TS --> ConfigLayer
    TS --> StateLayer
    TS --> ApiLayer
    TS --> ToolLayer
    Antd --> ViewLayer
    Vite --> ViewLayer
    Zustand --> StateLayer
    ReactRouter --> BusinessLayer
    ReactDnD --> ViewLayer
    Axios --> ApiLayer
    Ahooks --> BusinessLayer
    Ahooks --> ViewLayer

    %% 架构层次之间的关系
    ViewLayer --> BusinessLayer
    BusinessLayer --> ConfigLayer
    ConfigLayer --> StateLayer
    StateLayer --> ApiLayer
    ApiLayer --> ToolLayer
    BusinessLayer --> StateLayer
    ViewLayer --> StateLayer
```

## 2. 项目结构

### 2.1 目录结构

```
marsview/
├── packages/
│   ├── admin/           # 管理后台
│   │   ├── src/         # 源码目录
│   │   │   ├── api/     # API 接口
│   │   │   ├── components/ # 公共组件
│   │   │   ├── config/  # 配置文件
│   │   │   ├── layout/  # 布局组件
│   │   │   ├── pages/   # 页面组件
│   │   │   ├── router/  # 路由配置
│   │   │   ├── stores/  # 状态管理
│   │   │   ├── types/   # 类型定义
│   │   │   ├── utils/   # 工具函数
│   │   │   ├── App.tsx  # 应用入口组件
│   │   │   └── main.tsx # 应用入口文件
│   │   ├── public/      # 静态资源
│   │   ├── package.json # 包配置
│   │   └── vite.config.ts # Vite 配置
│   ├── editor/          # 编辑器
│   │   ├── src/         # 源码目录
│   │   │   ├── api/     # API 接口
│   │   │   ├── components/ # 公共组件
│   │   │   ├── config/  # 配置文件
│   │   │   ├── layout/  # 布局组件
│   │   │   ├── App.tsx  # 应用入口组件
│   │   │   └── main.tsx # 应用入口文件
│   │   ├── public/      # 静态资源
│   │   ├── package.json # 包配置
│   │   └── vite.config.ts # Vite 配置
├── docs/                # 文档目录
│   └── architecture.md  # 架构文档
├── package.json         # 根包配置
└── README.md            # 项目说明
```

### 2.2 核心模块说明

#### 2.2.1 编辑器模块 (packages/editor)

**核心功能：**
- 可视化拖拽编辑
- 组件配置
- 样式配置
- 事件配置
- API 配置
- 页面管理
- 项目管理

**主要组件：**
- `components/ApiConfig` - API 配置面板
- `components/EventConfig` - 事件配置面板
- `components/StyleConfig` - 样式配置面板
- `components/SetterRender` - 属性设置渲染器
- `components/Toolbar` - 工具栏
- `components/VariableBind` - 变量绑定组件

**布局结构：**
- `layout/EditLayout.tsx` - 编辑器主布局
- 左侧：组件面板
- 中间：画布区域
- 右侧：配置面板
- 顶部：工具栏

#### 2.2.2 管理后台模块 (packages/admin)

**核心功能：**
- 项目管理
- 页面管理
- 用户管理
- 权限控制

**主要页面：**
- `pages/console` - 控制台首页
- `pages/project` - 项目管理
- `pages/page` - 页面管理
- `pages/login` - 登录页面

**布局结构：**
- `layout/layout.tsx` - 管理后台主布局
- 左侧：导航菜单
- 顶部：头部信息
- 中间：内容区域

## 3. 技术栈

| 类别 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 框架 | React | 18.3.1 | 前端 UI 框架 |
| 语言 | TypeScript | latest | 类型安全 |
| UI 库 | Ant Design | 5.21.1 | 组件库 |
| 构建工具 | Vite | 5.0.8 | 项目构建与开发服务器 |
| 状态管理 | Zustand | 4.4.7 | 轻量级状态管理 |
| 路由 | React Router DOM | 6.21.2 | 前端路由 |
| HTTP 客户端 | Axios | 0.27.2 | API 请求 |
| 拖拽 | React DnD | - | 拖拽功能 |
| 工具库 | Ahooks | 3.7.8 | React Hooks 工具库 |
| 工具库 | Lodash ES | 4.17.21 | 实用工具函数 |
| 样式 | Less | 4.2.0 | CSS 预处理器 |
| 图标 | Ant Design Icons | 5.2.6 | 图标库 |
| 图表 | Ant Design Plots | 1.2.6 | 图表库 |
| 编辑器 | Monaco Editor | - | 代码编辑器 |

## 4. 架构设计

### 4.1 架构原则

1. **模块化设计**：功能模块解耦，便于维护和扩展
2. **组件化开发**：复用性高的组件独立封装
3. **配置驱动**：通过配置而非硬编码实现功能
4. **状态集中管理**：使用 Zustand 集中管理应用状态
5. **类型安全**：全面使用 TypeScript 确保类型安全
6. **响应式设计**：适配不同屏幕尺寸

### 4.2 核心流程

#### 4.2.1 编辑器工作流

1. **项目创建**：用户创建新项目
2. **页面创建**：在项目中创建新页面
3. **组件拖拽**：从组件面板拖拽组件到画布
4. **组件配置**：在右侧配置面板设置组件属性
5. **样式配置**：设置组件样式
6. **事件配置**：配置组件事件和动作
7. **API 配置**：配置 API 接口和参数
8. **页面预览**：预览页面效果
9. **页面发布**：发布页面到生产环境

#### 4.2.2 管理后台工作流

1. **用户登录**：用户登录管理后台
2. **项目管理**：查看、创建、编辑、删除项目
3. **页面管理**：在项目中管理页面
4. **用户管理**：管理用户权限和角色

### 4.3 状态管理

使用 Zustand 进行状态管理，主要包括：

- **项目状态**：当前项目信息、页面列表
- **页面状态**：当前页面配置、组件树
- **编辑器状态**：选中组件、配置面板状态
- **用户状态**：用户信息、登录状态、权限

### 4.4 API 设计

API 接口主要包括：

- **项目相关**：创建、获取、更新、删除项目
- **页面相关**：创建、获取、更新、删除页面
- **用户相关**：登录、注册、获取用户信息
- **API 配置**：保存、获取 API 配置
- **事件配置**：保存、获取事件配置

## 5. 扩展性设计

### 5.1 组件扩展

- **自定义组件**：支持添加自定义组件
- **组件配置**：组件属性可配置化
- **组件模板**：支持组件模板复用

### 5.2 功能扩展

- **插件系统**：支持插件扩展功能
- **主题定制**：支持主题定制
- **国际化**：支持多语言

### 5.3 集成扩展

- **第三方 API**：支持集成第三方 API
- **第三方组件**：支持集成第三方组件
- **后端服务**：支持对接不同后端服务

## 6. 部署与集成

### 6.1 部署方式

- **编辑器**：静态网站部署
- **管理后台**：静态网站部署
- **后端服务**：独立部署

### 6.2 集成方案

- **Docker 容器化**：支持 Docker 部署
- **CI/CD**：支持持续集成和持续部署
- **监控告警**：支持应用监控和告警

## 7. 总结

Marsview 是一款基于 React 和 Ant Design 的中后台低代码平台，采用模块化、组件化、配置驱动的设计理念，提供了可视化拖拽编辑、组件配置、样式配置、事件配置、API 配置等核心功能。

项目架构清晰，层次分明，使用现代前端技术栈，具有良好的扩展性和可维护性。通过编辑器和管理后台的配合，用户可以快速构建和管理中后台应用，提高开发效率，降低开发成本。

未来可以通过插件系统、主题定制、国际化等功能进一步增强平台能力，支持更多场景的应用开发需求。