# 项目架构文档

## 1. 系统概述

Marsview 是一款开源的低代码平台，面向中后台管理系统。支持可视化配置、逻辑编排、事件流交互、数据源配置等功能。

## 2. 项目结构

项目采用 monorepo 结构，使用 pnpm 作为包管理器，包含以下主要包：

- **admin**: 管理后台，用于项目管理和用户管理
- **editor**: 低代码编辑器，核心功能模块
- **docs**: 项目文档

## 3. 技术栈

| 类别 | 技术/库 | 版本 | 用途 |
|------|---------|------|------|
| 框架 | React | ^18.3.1 | 前端框架 |
| UI 库 | Ant Design | ^5.21.1 | 界面组件库 |
| 状态管理 | Zustand | ^4.4.7 | 轻量级状态管理 |
| 路由 | React Router DOM | ^6.21.2 | 前端路由 |
| 网络请求 | Axios | ^0.27.2 | HTTP 客户端 |
| 构建工具 | Vite | ^5.0.8 | 项目构建和开发服务器 |
| 样式处理 | Less | ^4.2.0 | CSS 预处理器 |
| 类型系统 | TypeScript | latest | 静态类型检查 |
| 工具库 | Lodash ES | ^4.17.21 | 实用工具函数 |
| 图表库 | Ant Design Plots | ^1.2.6 | 数据可视化 |
| 富文本编辑器 | React Quill | ^2.0.0 | 富文本编辑功能 |

## 4. 系统架构

### 4.1 整体架构

```mermaid
flowchart TD
    subgraph 前端应用层
        Admin[管理后台
packages/admin] --> Editor[低代码编辑器
packages/editor]
        Editor --> Docs[项目文档
packages/docs]
    end

    subgraph 核心功能层
        Editor --> Components[组件库
components/]
        Editor --> Layout[布局系统
layout/]
        Editor --> Config[配置管理
config/]
        Editor --> Api[API 管理
api/]
        Editor --> Events[事件系统
event/]
        Editor --> Style[样式系统
style/]
    end

    subgraph 基础设施层
        Components --> React[React
^18.3.1]
        Components --> Antd[Ant Design
^5.21.1]
        Layout --> ReactRouter[React Router
^6.21.2]
        Config --> Zustand[Zustand
^4.4.7]
        Api --> Axios[Axios
^0.27.2]
        Events --> Ahooks[Ahooks
^3.7.8]
        Style --> Less[Less
^4.2.0]
    end

    subgraph 部署与构建
        Build[构建系统
Vite ^5.0.8] --> Deploy[部署脚本
deploy.js]
        Admin --> Build
        Editor --> Build
        Docs --> Build
    end
```

### 4.2 编辑器架构

```mermaid
flowchart TD
    subgraph 编辑器核心
        App[App.tsx
主应用入口] --> Layout[EditLayout.tsx
编辑布局]
        Layout --> Header[Header.tsx
顶部工具栏]
        Layout --> Sidebar[Menu/
侧边面板]
        Layout --> Canvas[Canvas/
编辑画布]
        Layout --> ConfigPanel[ConfigPanel/
右侧配置面板]
    end

    subgraph 侧边面板
        Sidebar --> ComponentPanel[ComponentPanel/
组件库面板]
        Sidebar --> ApiList[ApiList/
API 管理面板]
        Sidebar --> VariableList[VariableList/
变量管理面板]
        Sidebar --> PageList[PageList/
页面管理面板]
        Sidebar --> MemberList[MemberList/
成员管理面板]
    end

    subgraph 配置面板
        ConfigPanel --> StyleConfig[StyleConfig/
样式配置]
        ConfigPanel --> EventConfig[EventConfig/
事件配置]
        ConfigPanel --> ApiConfig[ApiConfig/
API 配置]
    end

    subgraph 事件系统
        EventConfig --> ActionModal[ActionModal/
动作配置]
        ActionModal --> RequestAction[RequestAction/
请求动作]
        ActionModal --> ScriptAction[RunScriptAction/
脚本动作]
        ActionModal --> FormAction[FormAction/
表单动作]
        ActionModal --> NavigationAction[JumpLinkAction/
导航动作]
    end

    subgraph API 管理
        ApiList --> ApiConfig
        ApiConfig --> BaseSetting[BaseSetting/
基础设置]
        ApiConfig --> HttpSetting[HttpSetting/
HTTP 设置]
        ApiConfig --> InterceptorModal[InterceptorModal/
拦截器设置]
    end
```

## 5. 核心功能模块

### 5.1 低代码编辑器

低代码编辑器是系统的核心功能，提供可视化的方式来构建中后台管理系统页面。主要功能包括：

- **组件拖拽**：从组件库中拖拽组件到画布
- **属性配置**：通过右侧配置面板设置组件属性
- **样式配置**：可视化配置组件样式
- **事件绑定**：为组件绑定事件和动作
- **API 集成**：配置和管理 API 接口
- **变量管理**：定义和使用变量

### 5.2 项目管理

项目管理模块位于 admin 包中，提供以下功能：

- **项目创建和管理**：创建、编辑、删除项目
- **用户管理**：管理项目成员和权限
- **项目发布**：发布项目到生产环境

### 5.3 API 管理

API 管理模块允许用户配置和管理 API 接口，支持：

- **API 定义**：设置 API 基本信息、请求方式、URL 等
- **参数配置**：配置请求参数和响应处理
- **拦截器设置**：设置请求和响应拦截器
- **API 测试**：测试 API 接口是否正常工作

### 5.4 事件系统

事件系统允许用户为组件绑定事件和动作，支持：

- **事件触发**：如点击、鼠标悬停、表单提交等
- **动作执行**：如请求 API、运行脚本、显示消息等
- **条件判断**：基于条件执行不同的动作
- **变量赋值**：设置和更新变量值

## 6. 数据流

### 6.1 编辑器数据流

1. **组件拖拽**：用户从组件库拖拽组件到画布
2. **状态更新**：Zustand 状态管理库更新组件树状态
3. **属性配置**：用户在配置面板修改组件属性
4. **状态同步**：配置变更同步到状态管理库
5. **画布渲染**：基于最新状态重新渲染画布

### 6.2 API 数据流

1. **API 配置**：用户配置 API 接口信息
2. **请求触发**：通过事件系统或组件动作触发 API 请求
3. **请求处理**：Axios 发送请求并处理响应
4. **数据更新**：响应数据更新到状态管理库
5. **UI 更新**：基于最新数据更新 UI 组件

## 7. 部署流程

1. **构建**：使用 Vite 构建项目
   - `pnpm build:editor`：构建编辑器
   - `pnpm build:admin`：构建管理后台
   - `pnpm build:docs`：构建文档

2. **部署**：使用部署脚本部署到服务器
   - `pnpm deploy:editor`：部署编辑器
   - `pnpm deploy:admin`：部署管理后台
   - `pnpm deploy:docs`：部署文档
   - `pnpm deploy`：部署所有包

## 8. 开发流程

1. **安装依赖**：`pnpm install`
2. **启动开发服务器**：
   - `pnpm start:editor`：启动编辑器开发服务器
   - `pnpm start:admin`：启动管理后台开发服务器
   - `pnpm start:docs`：启动文档开发服务器
3. **代码格式化**：`pnpm prettier`
4. **版本发布**：
   - `pnpm release:patch`：发布补丁版本
   - `pnpm release:minor`：发布次版本
   - `pnpm release:major`：发布主版本

## 9. 技术亮点

1. **模块化设计**：采用 monorepo 结构，将不同功能模块分离到独立的包中
2. **可视化编辑**：提供直观的可视化编辑界面，降低开发门槛
3. **灵活的事件系统**：支持多种事件类型和动作，满足复杂业务需求
4. **强大的 API 管理**：提供完整的 API 配置和管理功能
5. **响应式设计**：适配不同屏幕尺寸
6. **TypeScript 支持**：使用 TypeScript 提供类型安全
7. **轻量级状态管理**：使用 Zustand 实现高效的状态管理
8. **现代化构建工具**：使用 Vite 提供快速的开发体验和构建性能

## 10. 未来规划

1. **插件系统**：支持自定义插件扩展平台功能
2. **主题系统**：提供更多内置主题和自定义主题能力
3. **国际化支持**：添加多语言支持
4. **移动端适配**：优化移动端编辑体验
5. **更多组件**：扩展组件库，增加更多实用组件
6. **代码生成**：支持将低代码配置生成可维护的代码
7. **AI 辅助**：集成 AI 能力，辅助开发和配置