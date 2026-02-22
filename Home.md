欢迎来到 DeepTodos wiki!

[README](https://github.com/[Li-Wend/DeepTodos](https://github.com/Li-Wend/DeepTodos?tab=readme-ov-file#readme)?tab=readme-ov-file#readme)

## 项目概述

DeepTodos是一个现代化的个人生产力工具，旨在通过系统化的任务管理和安全保障，帮助用户提升效率。

**核心功能与价值：**

* **智能任务管理：** 用户可以轻松创建待办事项，按项目或上下文进行分类，设定优先级（如高、中、低），并实时跟踪完成进度。这使日常工作生活条理清晰，重点突出。

* **安全的用户认证管理：** 新加入的用户注册与登录系统，是产品的核心升级。它确保了每个用户的任务数据独立、私密且安全。您可以随时随地登录自己的账户，访问完全个人化的任务清单，无需担心信息泄露。

通过将强大的任务管理能力与可靠的用户认证相结合，本应用致力于成为您值得信赖的个人效率助手。

***

## 技术架构

<details>

<summary><h3>后端技术架构(点击查看详情)</h3></summary>

核心框架

* uv - 项目管理

* venv - 虚拟环境

* Python 3.8+​ - 编程语言

* SQLAlchemy 2.0+ - 同步异步 ORM

* FastAPI​ - 现代、快速（高性能）的 Web 框架

* FastAPI-Users​ - 用户认证管理库

</details>

<details>

<summary><h3>前端技术架构(点击查看详情)</h3></summary>

核心框架

* nvm - 管理 Node 版本

* pnpm - 项目搭建与依赖管理

* Vite - 脚手架搭建

* Vue3 + Composition API - 现代、轻量、性能好

* Vue Router - 处理前端路由

> unplugin-vue-router - 基于文件的自动路由

> vite-plugin-vue-layouts - 全局布局设置

* Pinia - 状态管理

* Pixso - UI 设计与管理 - 自定义 UI 组件

* Typescript

* SCSS

</details>

***

## 开发指南

开发指南文档旨在为所有开发人员提供统一、标准的开发规范、环境配置、工作流程和最佳实践。确保团队成员能够快速上手，保持代码风格一致，提高协作效率和项目可维护性。

<details>

<summary><h3>开发环境设置(点击查看详情)</h3></summary>

TODO: Docker从头开始配置项目。如何使用Docker？现阶段不考虑使用 Docker 对项目进行管理。

TODO 如何保证其他人也是用相同的Python 版本  Python版本：3.13

**克隆项目**
```bash
git clone https://github.com/Jarod-father/DeepTodos.git
cd deeptodos
```

<details>

<summary><h4>后端开发环境设置(点击查看详情)</h4></summary>

* VS code Terminal 进入如下路径
```cmd
cd .\backend\deeptodos\
```

* 安装 uv

```bash
# 方法一
pip install uv
# 方法二
curl -LsSf https://astral.sh/uv/install.sh | sh
```

* 安装并激活虚拟环境

```bash
uv venv
```

* 安装 DeepTodos 后端所有依赖 (确保虚拟环境已经启动)

```bash
uv sync  # 这会根据 uv.lock 安装所有依赖
```

* 运行应用

```bash
uv run main.py
```

* 同步依赖变化的流程：
> 开发者A添加新依赖：
```bash
uv add <new package>
```
> 提交 pyproject.toml和 uv.lock
> 开发者B拉取更新后：
```bash
uv sync
```

</details>

<details>

<summary><h4>前端开发环境设置(点击查看详情)</h4></summary>

* VS code Terminal 进入如下路径

```cmd
cd .\frontend\deeptodos\
```

* 安装 nvm (nvm 的安装方法取决于您的操作系统)

> macOS / Linux_

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

> Windows

> 请安装独立的 nvm-windows版本。访问其 [GitHub 发布页面](https://github.com/coreybutler/nvm-windows/releases)，下载并运行 .exe安装程序。

> 安装后，重新打开终端，运行 nvm -v验证。

* 根据 .nvmrc 文件获取该项目推荐使用的 Node 版本 (22.18.0 (Currently using 64-bit executable))

```bash
nvm install 22.18.0 # 安装指定版本
nvm use 16.14.0 # 切换版本 [example]
nvm list # 查看已安装版本
```

* 安装 pnpm

```bash
npm install -g pnpm
```

* 初始化项目

```bash
pnpm init
```

* 安装依赖

```bash
pnpm install 
# 或
pnpm i
```

* 运行应用

```bash
pnpm dev
```

* 同步依赖变化的流程：

```bash
# 1. 添加新依赖
pnpm add <package-name>
# 2. 更新指定包
pnpm update <package-name>
# 3. 移除不需要的包
pnpm remove <package-name>
# 4. 执行安装，同步所有变更到 node_modules
pnpm install
```
</details>

</details>

### 前端 UI 设计规范

使用 Pixso 进行前端 UI 设计。为团队建立一种可持续的、高效的协作秩序。

Pixso 设计文件只有被指定的协作者才有访问权限。

[邀请您加入 Pixso 设计文件「DeepTodos 设计文件」](https://pixso.cn/app/design/i8mKsgtnWmgJ1KeYW4_NPA?file_type=10&icon_type=1&page-id=2%3A2&item-id=24%3A63)


***

## 学习笔记

[学习笔记](https://github.com/Jarod-father/DeepTodos/wiki/%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0)

***

## 问题解决方案

***

## API文档

后端 FastAPI 文档自动生成： 

访问API文档: http://localhost:8000/docs

***

日常设计工作日志记录: [设计日志摘要](https://github.com/Jarod-father/DeepTodos/wiki/%E8%AE%BE%E8%AE%A1%E6%97%A5%E5%BF%97%E6%91%98%E8%A6%81)