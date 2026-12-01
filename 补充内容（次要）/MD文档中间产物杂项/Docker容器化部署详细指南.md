# Docker容器化部署详细指南

## 文档说明

本文档详细介绍如何使用Docker将你的项目打包成容器镜像并部署到服务器。即使你是Docker新手，按照本文档的步骤也能顺利完成部署。

**适用对象**：零基础小白、Docker新手  
**预计完成时间**：2-4小时  
**前置要求**：基本的命令行操作能力

---

## 一、什么是Docker？

### 1.1 简单理解

想象你搬家时，把整个房间（包括家具、电器、装修）都装进一个集装箱，搬到新地方后直接展开就是一个一模一样的房间。Docker就是这样一种"集装箱"技术，它把你的程序和运行环境打包在一起，在任何地方都能直接运行。

### 1.2 核心概念详解

| 概念 | 通俗解释 | 类比 | 详细说明 |
|------|----------|------|----------|
| 镜像(Image) | 程序的安装包 | 房间的设计图纸 | 只读模板，包含运行程序所需的一切：代码、运行时、库、环境变量、配置文件 |
| 容器(Container) | 运行中的程序 | 实际搭建的房间 | 镜像的运行实例，可以启动、停止、删除，每个容器相互隔离 |
| Dockerfile | 打包说明书 | 装修施工方案 | 文本文件，包含一系列指令，告诉Docker如何构建镜像 |
| Docker Compose | 多个容器的编排文件 | 整栋楼的设计图 | 用于定义和运行多容器Docker应用的工具 |
| 数据卷(Volume) | 持久化存储 | 仓库 | 用于持久化数据，即使容器删除数据也不会丢失 |
| 网络(Network) | 容器间通信 | 道路 | 让多个容器之间能够相互通信 |

### 1.3 为什么选择Docker？

**传统部署的问题**：
- "在我电脑上能跑，服务器上就不行"——环境不一致导致
- 每次部署都要重新配置环境——浪费时间和精力
- 不同项目之间环境冲突——比如A项目需要Python 3.8，B项目需要Python 3.10

**Docker的解决方案**：
- 环境完全一致，打包一次到处运行——彻底解决"在我这能跑"的问题
- 一键部署，无需重复配置——新服务器5分钟部署完成
- 环境隔离，互不影响——每个项目独立运行，互不干扰

---

## 二、环境准备

### 2.1 安装Docker Desktop（Windows/Mac）

**Windows系统安装步骤**：

1. **下载Docker Desktop**
   - 访问官网：https://www.docker.com/products/docker-desktop
   - 点击"Download for Windows"按钮
   - 下载完成后双击安装包

2. **安装过程**
   ```
   双击 Docker Desktop Installer.exe
   → 勾选 "Use WSL 2 instead of Hyper-V"（推荐）
   → 点击 "OK"
   → 等待安装完成（约5-10分钟）
   → 点击 "Close"
   ```

3. **启动Docker**
   - 在开始菜单找到"Docker Desktop"并点击
   - 等待Docker启动（任务栏会显示鲸鱼图标）
   - 鲸鱼图标停止闪烁表示启动完成

4. **验证安装**
   - 打开命令提示符（CMD）或PowerShell
   - 输入以下命令：
   ```bash
   docker --version
   ```
   - 如果显示版本号（如 `Docker version 24.0.7`），说明安装成功

**Mac系统安装步骤**：

1. **下载Docker Desktop**
   - 访问官网：https://www.docker.com/products/docker-desktop
   - 点击"Download for Mac"按钮
   - 选择芯片类型（Intel或Apple Silicon）

2. **安装过程**
   ```
   双击下载的 .dmg 文件
   → 将Docker图标拖到Applications文件夹
   → 双击Applications中的Docker图标启动
   ```

3. **验证安装**
   - 打开终端（Terminal）
   - 输入以下命令：
   ```bash
   docker --version
   ```

### 2.2 安装Docker（Linux服务器）

**Ubuntu/Debian系统**：

```bash
# 更新软件包索引
# 作用：获取最新的软件包列表，确保安装的是最新版本
sudo apt-get update

# 安装必要的依赖
# 作用：安装Docker所需的系统依赖包
# apt-transport-https：支持HTTPS协议的软件源
# ca-certificates：SSL证书
# curl：下载工具
# gnupg：加密工具，用于验证软件包签名
# lsb-release：获取系统版本信息
sudo apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# 添加Docker官方GPG密钥
# 作用：用于验证Docker软件包的真实性，防止被篡改
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# 设置稳定版仓库
# 作用：添加Docker官方软件源，以便从官方渠道安装Docker
# arch=$(dpkg --print-architecture)：自动获取系统架构（amd64/arm64等）
# signed-by：指定使用刚才下载的GPG密钥进行验证
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 更新软件包索引
# 作用：刷新软件源，识别新添加的Docker源
sudo apt-get update

# 安装Docker Engine
# 作用：安装Docker核心组件
# docker-ce：Docker Community Edition，社区版
# docker-ce-cli：Docker命令行工具
# containerd.io：容器运行时
sudo apt-get install -y docker-ce docker-ce-cli containerd.io

# 验证安装
# 作用：运行测试镜像，验证Docker是否正常工作
sudo docker run hello-world
```

**CentOS/RHEL系统**：

```bash
# 安装必要的依赖
# 作用：安装yum工具包，用于管理软件源
sudo yum install -y yum-utils

# 添加Docker仓库
# 作用：添加Docker官方软件源
sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo

# 安装Docker Engine
# 作用：安装Docker核心组件
sudo yum install -y docker-ce docker-ce-cli containerd.io

# 启动Docker
# 作用：启动Docker服务
sudo systemctl start docker

# 设置Docker开机自启
# 作用：服务器重启后Docker自动启动
sudo systemctl enable docker

# 验证安装
# 作用：运行测试镜像，验证Docker是否正常工作
sudo docker run hello-world
```

### 2.3 配置Docker镜像加速（国内用户必做）

由于网络原因，国内访问Docker官方镜像仓库较慢，需要配置镜像加速器。

**Windows/Mac配置**：

1. 点击任务栏Docker图标 → Settings（设置）
2. 选择"Docker Engine"
3. 在配置文件中添加：
```json
{
  "registry-mirrors": [
    "https://docker.mirrors.ustc.edu.cn",
    "https://hub-mirror.c.163.com",
    "https://mirror.ccs.tencentyun.com"
  ]
}
```
4. 点击"Apply & Restart"

**Linux配置**：

```bash
# 创建或编辑daemon.json文件
# 作用：Docker守护进程配置文件，用于配置Docker的各种参数
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": [
    "https://docker.mirrors.ustc.edu.cn",
    "https://hub-mirror.c.163.com",
    "https://mirror.ccs.tencentyun.com"
  ]
}
EOF

# 重启Docker服务
# 作用：使配置生效
sudo systemctl daemon-reload
sudo systemctl restart docker

# 验证配置
# 作用：查看Docker信息，确认镜像加速器已生效
docker info
```

---

## 三、Docker基础命令详解

### 3.1 镜像相关命令

```bash
# 搜索镜像
# 作用：在Docker Hub上搜索镜像
# 参数说明：镜像名称 - 要搜索的关键词
docker search 镜像名称
# 示例：docker search nginx
# 输出：会显示镜像名称、描述、星级、是否官方等信息

# 拉取镜像
# 作用：从Docker Hub下载镜像到本地
# 参数说明：
#   镜像名称 - 要下载的镜像名
#   标签 - 镜像版本，不指定则默认为latest
docker pull 镜像名称:标签
# 示例1：docker pull nginx:latest        # 下载最新版nginx
# 示例2：docker pull nginx:1.24          # 下载指定版本nginx
# 示例3：docker pull python:3.12-slim    # 下载Python 3.12精简版
# 示例4：docker pull node:18-alpine      # 下载Node.js 18轻量版

# 查看本地镜像
# 作用：列出本地已下载的所有镜像
# 输出：镜像名称、标签、ID、创建时间、大小
docker images

# 删除镜像
# 作用：删除本地镜像
# 参数说明：镜像名称或ID - 要删除的镜像
docker rmi 镜像名称或ID
# 示例1：docker rmi nginx                # 按名称删除
# 示例2：docker rmi abc123def456         # 按ID删除
# 示例3：docker rmi nginx:1.24           # 删除指定版本

# 删除所有未使用的镜像
# 作用：清理本地未使用的镜像，释放磁盘空间
docker image prune -a
```

### 3.2 容器相关命令

```bash
# 运行容器（最常用）
# 作用：基于镜像创建并启动容器
# 参数说明：
#   -d：后台运行（detach模式）
#   -p 主机端口:容器端口：端口映射（主机端口访问时转发到容器端口）
#   --name 容器名称：给容器起名字（便于后续管理）
#   -v 主机目录:容器目录：目录映射（数据持久化）
#   -e 环境变量=值：设置环境变量
#   --restart=always：容器自动重启（服务器重启后也会自动启动）
docker run [选项] 镜像名称

# 示例1：最简单的运行
docker run nginx
# 说明：前台运行nginx，按Ctrl+C停止

# 示例2：后台运行
docker run -d nginx
# 说明：后台运行nginx，返回容器ID

# 示例3：后台运行并映射端口
docker run -d -p 80:80 nginx
# 说明：将主机的80端口映射到容器的80端口
# 访问：http://localhost:80

# 示例4：后台运行、映射端口、设置容器名
docker run -d -p 80:80 --name my-nginx nginx
# 说明：给容器起名叫my-nginx，便于后续管理

# 示例5：完整示例
docker run -d \
  --name my-app \
  -p 8080:5000 \
  -v /host/data:/app/data \
  -e DATABASE_URL=postgresql://user:pass@db:5432/mydb \
  --restart=always \
  my-python-app:1.0
# 说明：
#   -d：后台运行
#   --name my-app：容器名称为my-app
#   -p 8080:5000：主机8080端口映射到容器5000端口
#   -v /host/data:/app/data：主机/host/data目录映射到容器/app/data目录
#   -e DATABASE_URL=...：设置数据库连接环境变量
#   --restart=always：容器自动重启
#   my-python-app:1.0：使用的镜像

# 查看运行中的容器
# 作用：列出当前正在运行的容器
# 输出：容器ID、镜像、命令、创建时间、状态、端口、名称
docker ps

# 查看所有容器（包括已停止的）
# 作用：列出所有容器，包括已停止的
docker ps -a

# 停止容器
# 作用：停止运行中的容器
docker stop 容器名称或ID
# 示例1：docker stop my-app        # 按名称停止
# 示例2：docker stop abc123def456  # 按ID停止

# 启动已停止的容器
# 作用：启动已停止的容器
docker start 容器名称或ID

# 重启容器
# 作用：重启容器（先停止再启动）
docker restart 容器名称或ID

# 删除容器
# 作用：删除已停止的容器
# 注意：运行中的容器无法直接删除，需要先停止
docker rm 容器名称或ID
# 强制删除：docker rm -f 容器名称或ID

# 删除所有已停止的容器
# 作用：清理所有已停止的容器
docker container prune

# 查看容器日志
# 作用：查看容器的输出日志
docker logs 容器名称或ID
# 示例：docker logs my-app

# 实时查看容器日志
# 作用：实时跟踪容器的输出日志（类似tail -f）
docker logs -f 容器名称或ID

# 查看容器日志（带时间戳，最后100行）
docker logs --tail 100 -t 容器名称或ID

# 进入容器内部
# 作用：进入容器的命令行，可以像操作Linux系统一样操作容器
# 参数说明：
#   -i：交互模式
#   -t：分配伪终端
#   /bin/bash：启动bash shell
docker exec -it 容器名称或ID /bin/bash
# 示例：docker exec -it my-app /bin/bash
# 退出：输入 exit 或按 Ctrl+D

# 查看容器详细信息
# 作用：查看容器的详细配置信息
docker inspect 容器名称或ID

# 查看容器资源使用情况
# 作用：实时查看容器的CPU、内存、网络等资源使用情况
docker stats 容器名称或ID
```

### 3.3 常用命令速查表

| 操作 | 命令 | 说明 |
|------|------|------|
| 拉取镜像 | `docker pull 镜像名` | 下载镜像到本地 |
| 运行容器 | `docker run -d -p 80:80 镜像名` | 后台运行并映射端口 |
| 查看容器 | `docker ps` | 查看运行中的容器 |
| 停止容器 | `docker stop 容器ID` | 停止指定容器 |
| 删除容器 | `docker rm 容器ID` | 删除指定容器 |
| 查看日志 | `docker logs 容器ID` | 查看容器运行日志 |
| 进入容器 | `docker exec -it 容器ID /bin/bash` | 进入容器内部 |
| 查看资源 | `docker stats 容器ID` | 查看资源使用情况 |

---

## 四、Dockerfile详解

### 4.1 Dockerfile是什么？

Dockerfile是一个文本文件，包含一系列指令，告诉Docker如何构建镜像。就像是"装修施工方案"，告诉工人（Docker）如何一步步装修房子（构建镜像）。

### 4.2 Dockerfile常用指令详解

| 指令 | 作用 | 语法 | 说明 |
|------|------|------|------|
| `FROM` | 指定基础镜像 | `FROM 镜像名:标签` | 必须是第一条指令，指定从哪个镜像开始构建 |
| `WORKDIR` | 设置工作目录 | `WORKDIR 路径` | 后续指令的工作目录，不存在会自动创建 |
| `COPY` | 复制文件 | `COPY 源路径 目标路径` | 将本地文件复制到镜像中 |
| `ADD` | 复制文件（高级） | `ADD 源路径 目标路径` | 类似COPY，但支持URL和自动解压tar包 |
| `RUN` | 执行命令 | `RUN 命令` | 构建时执行的命令，通常用于安装软件 |
| `CMD` | 启动命令 | `CMD ["命令", "参数"]` | 容器启动时执行的命令，只能有一个 |
| `ENTRYPOINT` | 入口点 | `ENTRYPOINT ["命令"]` | 类似CMD，但不会被docker run的参数覆盖 |
| `ENV` | 设置环境变量 | `ENV key=value` | 设置环境变量，后续指令和容器运行时可用 |
| `EXPOSE` | 声明端口 | `EXPOSE 端口` | 声明容器使用的端口（仅声明，不实际映射） |
| `ARG` | 构建参数 | `ARG name=default` | 构建时的变量，只在构建过程中有效 |
| `VOLUME` | 声明数据卷 | `VOLUME ["路径"]` | 声明数据卷挂载点 |
| `USER` | 指定用户 | `USER 用户名` | 指定后续指令和容器运行时的用户 |
| `HEALTHCHECK` | 健康检查 | `HEALTHCHECK CMD 命令` | 定义容器健康检查命令 |

### 4.3 基础镜像选择指南

**Python镜像选择**：

| 镜像 | 大小 | 说明 | 适用场景 |
|------|------|------|----------|
| `python:3.12` | ~1GB | 完整版，包含所有工具 | 开发环境、需要编译的包 |
| `python:3.12-slim` | ~150MB | 精简版，只包含必要组件 | **生产环境推荐** |
| `python:3.12-alpine` | ~50MB | 超轻量版，基于Alpine Linux | 对镜像大小有极致要求 |

```dockerfile
# 选择1：完整版（适合开发）
FROM python:3.12

# 选择2：精简版（生产环境推荐）
FROM python:3.12-slim

# 选择3：超轻量版（镜像最小）
FROM python:3.12-alpine
# 注意：alpine版可能需要安装额外依赖，如：
# RUN apk add --no-cache gcc musl-dev
```

**Node.js镜像选择**：

| 镜像 | 大小 | 说明 | 适用场景 |
|------|------|------|----------|
| `node:18` | ~1GB | 完整版 | 开发环境 |
| `node:18-slim` | ~200MB | 精简版 | **生产环境推荐** |
| `node:18-alpine` | ~170MB | 轻量版 | 对镜像大小有要求 |

```dockerfile
# 选择1：完整版
FROM node:18

# 选择2：精简版（推荐）
FROM node:18-slim

# 选择3：轻量版
FROM node:18-alpine
```

**其他语言镜像**：

```dockerfile
# Java
FROM openjdk:17-jdk-slim        # Java 17精简版
FROM openjdk:21-jdk-slim        # Java 21精简版

# Go
FROM golang:1.21-alpine         # Go 1.21轻量版

# Rust
FROM rust:1.74-slim             # Rust 1.74精简版

# PHP
FROM php:8.3-apache             # PHP 8.3 + Apache

# Ruby
FROM ruby:3.3-slim              # Ruby 3.3精简版
```

---

## 五、实战：打包Python项目

### 5.1 项目结构示例

假设你的Python项目结构如下：

```
my-project/
├── app.py              # 主程序文件
├── requirements.txt    # 依赖包列表
├── config.py           # 配置文件
├── .env                # 环境变量（不打包进镜像）
└── data/               # 数据目录
    └── data.csv
```

### 5.2 创建Dockerfile

在项目根目录创建一个名为 `Dockerfile` 的文件（没有后缀名）：

```dockerfile
# ============================================================
# Dockerfile - Python项目打包配置
# ============================================================

# ------------------------------------------------------------
# 第1步：指定基础镜像
# ------------------------------------------------------------
# FROM 指令：指定构建镜像的基础
# python:3.12-slim：使用Python 3.12精简版作为基础镜像
#   - 3.12：Python版本号
#   - slim：精简版，体积小，只包含运行Python所需的最小组件
#
# 其他写法：
#   FROM python:3.9-slim      # Python 3.9精简版
#   FROM python:3.10-slim     # Python 3.10精简版
#   FROM python:3.11-slim     # Python 3.11精简版
#   FROM python:3.12          # Python 3.12完整版（体积较大）
#   FROM python:3.12-alpine   # Python 3.12超轻量版（最小体积）
FROM python:3.12-slim

# ------------------------------------------------------------
# 第2步：设置工作目录
# ------------------------------------------------------------
# WORKDIR 指令：设置容器内的工作目录
# /app：工作目录路径
# 作用：后续所有命令都会在这个目录下执行
# 如果目录不存在，会自动创建
WORKDIR /app

# ------------------------------------------------------------
# 第3步：复制依赖文件
# ------------------------------------------------------------
# COPY 指令：将本地文件复制到镜像中
# requirements.txt：本地的依赖文件
# .：目标路径，即当前工作目录 /app
# 为什么要单独复制依赖文件？
#   - 利用Docker的缓存机制
#   - 如果依赖文件没变化，下次构建时会使用缓存，加快构建速度
COPY requirements.txt .

# ------------------------------------------------------------
# 第4步：安装依赖
# ------------------------------------------------------------
# RUN 指令：在构建时执行命令
# pip install：Python包管理器安装命令
# --no-cache-dir：不缓存下载的包，减小镜像体积
# -r requirements.txt：从requirements.txt文件安装依赖
# -i https://pypi.tuna.tsinghua.edu.cn/simple：使用清华镜像源（国内加速）
#
# 其他国内镜像源：
#   -i https://mirrors.aliyun.com/pypi/simple/      # 阿里云
#   -i https://pypi.tuna.tsinghua.edu.cn/simple     # 清华
#   -i https://pypi.mirrors.ustc.edu.cn/simple      # 中科大
#   -i https://pypi.douban.com/simple                # 豆瓣
RUN pip install --no-cache-dir -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple

# ------------------------------------------------------------
# 第5步：复制项目文件
# ------------------------------------------------------------
# COPY . .：将当前目录的所有文件复制到镜像的 /app 目录
# 注意：.dockerignore 文件中排除的文件不会被复制
COPY . .

# ------------------------------------------------------------
# 第6步：暴露端口
# ------------------------------------------------------------
# EXPOSE 指令：声明容器使用的端口
# 5000：你的应用监听的端口号
# 注意：这只是声明，实际运行时需要用 -p 参数映射端口
# 例如：docker run -p 8080:5000 my-app
EXPOSE 5000

# ------------------------------------------------------------
# 第7步：设置环境变量
# ------------------------------------------------------------
# ENV 指令：设置环境变量
# PYTHONUNBUFFERED=1：禁用Python输出缓冲
# 作用：确保Python的输出实时显示在日志中，而不是缓冲后一起输出
# 这在容器化环境中很重要，方便查看日志
ENV PYTHONUNBUFFERED=1

# 可以设置多个环境变量
ENV APP_ENV=production
ENV APP_PORT=5000

# ------------------------------------------------------------
# 第8步：设置启动命令
# ------------------------------------------------------------
# CMD 指令：容器启动时执行的命令
# ["python", "app.py"]：使用exec格式，直接执行python app.py
#
# exec格式 vs shell格式：
#   exec格式：CMD ["python", "app.py"]        # 推荐，信号处理更好
#   shell格式：CMD python app.py              # 不推荐
#
# 其他启动方式：
#   CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "5000"]  # FastAPI
#   CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:5000", "app:app"]  # Flask with Gunicorn
CMD ["python", "app.py"]
```

### 5.3 更多Dockerfile示例

**示例1：Flask应用 + Gunicorn**

```dockerfile
# Flask应用生产环境配置
FROM python:3.12-slim

WORKDIR /app

# 安装系统依赖（如果需要）
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple

COPY . .

EXPOSE 5000

# 使用Gunicorn作为WSGI服务器
# -w 4：启动4个工作进程
# -b 0.0.0.0:5000：绑定到所有网络接口的5000端口
# app:app：从app模块导入app对象
CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:5000", "app:app"]
```

**示例2：FastAPI应用**

```dockerfile
# FastAPI应用配置
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple

COPY . .

EXPOSE 8000

# 使用uvicorn作为ASGI服务器
# main:app：从main模块导入app对象
# --host 0.0.0.0：监听所有网络接口
# --port 8000：监听8000端口
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**示例3：Django应用**

```dockerfile
# Django应用配置
FROM python:3.12-slim

WORKDIR /app

# 安装系统依赖
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq-dev \
    gcc \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple

COPY . .

# 收集静态文件
RUN python manage.py collectstatic --noinput

EXPOSE 8000

# 使用Gunicorn运行Django
CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:8000", "myproject.wsgi:application"]
```

**示例4：多阶段构建（减小镜像体积）**

```dockerfile
# ============================================================
# 多阶段构建示例
# ============================================================
# 第一阶段：构建阶段
FROM python:3.12 AS builder

WORKDIR /app

# 安装编译依赖
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    g++ \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

# ------------------------------------------------------------
# 第二阶段：生产阶段
FROM python:3.12-slim

WORKDIR /app

# 从构建阶段复制安装好的包
COPY --from=builder /root/.local /root/.local

# 确保使用用户安装的包
ENV PATH=/root/.local/bin:$PATH

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

### 5.4 创建.dockerignore文件

在项目根目录创建 `.dockerignore` 文件，排除不需要打包的文件：

```
# ============================================================
# .dockerignore - 排除不需要打包到镜像中的文件
# ============================================================
# 作用：减少构建上下文大小，加快构建速度，减小镜像体积

# ------------------------------------------------------------
# Python相关
# ------------------------------------------------------------
__pycache__          # Python字节码缓存目录
*.pyc                # Python编译文件
*.pyo                # Python优化编译文件
*.pyd                # Python动态链接库
.Python              # Python安装文件
env                  # 虚拟环境目录
venv                 # 虚拟环境目录
.venv                # 虚拟环境目录
pip-log.txt          # pip日志文件
pip-delete-this-directory.txt

# ------------------------------------------------------------
# IDE相关
# ------------------------------------------------------------
.vscode              # VS Code配置
.idea                # PyCharm配置
*.swp                # Vim交换文件
*.swo                # Vim交换文件
*.swn                # Vim交换文件

# ------------------------------------------------------------
# 版本控制
# ------------------------------------------------------------
.git                 # Git仓库目录
.gitignore           # Git忽略文件

# ------------------------------------------------------------
# 系统文件
# ------------------------------------------------------------
.DS_Store            # macOS系统文件
Thumbs.db            # Windows缩略图缓存
desktop.ini          # Windows桌面配置

# ------------------------------------------------------------
# 敏感文件（不要打包进镜像！）
# ------------------------------------------------------------
.env                 # 环境变量文件（可能包含密码）
.env.*               # 所有环境变量文件
*.pem                # 证书文件
*.key                # 私钥文件

# ------------------------------------------------------------
# 文档和测试
# ------------------------------------------------------------
*.md                 # Markdown文档
docs                 # 文档目录
tests                # 测试目录
test_*               # 测试文件
*_test.py            # 测试文件

# ------------------------------------------------------------
# Docker相关
# ------------------------------------------------------------
Dockerfile           # Dockerfile本身
docker-compose.yml   # Docker Compose配置
.dockerignore        # 本文件

# ------------------------------------------------------------
# 其他
# ------------------------------------------------------------
node_modules         # Node.js依赖（如果有前端）
dist                 # 构建输出目录
build                # 构建输出目录
*.log                # 日志文件
```

### 5.5 构建Docker镜像

```bash
# 进入项目目录
cd /path/to/my-project

# 构建镜像
docker build -t my-python-app:1.0 .

# 参数详解：
# docker build：构建镜像的命令
# -t my-python-app:1.0：给镜像起名字和标签
#   -t：tag，标签
#   my-python-app：镜像名称
#   1.0：镜像标签（版本号）
# .：构建上下文，表示当前目录（Dockerfile所在目录）
#
# 其他写法：
# docker build -t my-python-app:latest .            # 使用latest标签
# docker build -t my-python-app:v1.0.0 .            # 使用语义化版本
# docker build -t my-python-app:1.0 -f Dockerfile .  # 指定Dockerfile
# docker build -t my-python-app:1.0 --no-cache .    # 不使用缓存，全新构建
```

**构建过程详解**：

```
[+] Building 12.5s (10/10) FINISHED
 => [internal] load build definition from Dockerfile           0.0s
 => [internal] load .dockerignore                              0.0s
 => [internal] load metadata for docker.io/library/python:3.12-slim  1.2s
 => [1/5] FROM docker.io/library/python:3.12-slim@sha256:...   0.0s
 => [internal] load build context                              0.1s
 => [2/5] WORKDIR /app                                         0.0s
 => [3/5] COPY requirements.txt .                              0.0s
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt   8.5s
 => [5/5] COPY . .                                             0.1s
 => exporting to image                                         2.5s
 => => naming to docker.io/library/my-python-app:1.0           0.0s

# 详细解释：
# [1/5] FROM：拉取基础镜像python:3.12-slim
# [2/5] WORKDIR：创建并设置工作目录/app
# [3/5] COPY：复制requirements.txt到容器的/app目录
# [4/5] RUN：执行pip install安装依赖（最耗时的步骤）
# [5/5] COPY：复制所有项目文件到容器的/app目录
# exporting：导出镜像并打标签
```

### 5.6 运行Docker容器

```bash
# 运行容器
docker run -d -p 5000:5000 --name my-app my-python-app:1.0

# 参数详解：
# docker run：运行容器的命令
# -d：后台运行（detach模式）
#   不加-d会在前台运行，按Ctrl+C会停止容器
# -p 5000:5000：端口映射
#   格式：主机端口:容器端口
#   访问主机的5000端口时，会转发到容器的5000端口
#   例如：http://localhost:5000
# --name my-app：给容器起名叫my-app
#   方便后续管理，如 docker stop my-app
# my-python-app:1.0：使用的镜像（名称:标签）
#
# 其他常用参数：
# -v /host/path:/container/path：目录映射（数据持久化）
# -e KEY=VALUE：设置环境变量
# --restart=always：容器自动重启
# --network my-network：加入指定网络
# --memory 512m：限制内存使用
# --cpus 1：限制CPU使用
```

### 5.7 验证部署

```bash
# 查看容器状态
# 作用：确认容器是否正常运行
docker ps
# 输出示例：
# CONTAINER ID   IMAGE              STATUS          PORTS                    NAMES
# abc123def456   my-python-app:1.0  Up 5 minutes    0.0.0.0:5000->5000/tcp   my-app

# 查看容器日志
# 作用：查看应用的输出日志
docker logs my-app
# 实时查看日志：
docker logs -f my-app
# 查看最后100行日志：
docker logs --tail 100 my-app

# 测试访问
# 在浏览器中打开：http://localhost:5000
# 或者使用curl测试：
curl http://localhost:5000

# 查看容器资源使用
# 作用：实时查看容器的CPU、内存使用情况
docker stats my-app

# 进入容器内部调试
# 作用：进入容器的命令行，进行调试
docker exec -it my-app /bin/bash
# 退出：输入 exit 或按 Ctrl+D
```

---

## 六、实战：打包Node.js项目

### 6.1 项目结构示例

```
my-node-app/
├── package.json        # 项目配置
├── package-lock.json   # 依赖锁定文件（重要！确保版本一致）
├── src/
│   └── index.js        # 主程序
├── public/             # 静态资源
│   └── index.html
└── .env                # 环境变量（不打包进镜像）
```

### 6.2 创建Dockerfile

```dockerfile
# ============================================================
# Dockerfile - Node.js项目打包配置
# ============================================================

# ------------------------------------------------------------
# 第1步：指定基础镜像
# ------------------------------------------------------------
# node:18-alpine：使用Node.js 18轻量版
#   - 18：Node.js LTS版本（长期支持版）
#   - alpine：基于Alpine Linux，体积最小
#
# 其他写法：
#   FROM node:18              # Node.js 18完整版
#   FROM node:18-slim         # Node.js 18精简版
#   FROM node:20-alpine       # Node.js 20轻量版
#   FROM node:20-slim         # Node.js 20精简版
FROM node:18-alpine

# ------------------------------------------------------------
# 第2步：设置工作目录
# ------------------------------------------------------------
WORKDIR /app

# ------------------------------------------------------------
# 第3步：复制依赖文件
# ------------------------------------------------------------
# package*.json：使用通配符同时复制package.json和package-lock.json
# package-lock.json很重要：锁定依赖版本，确保在任何环境安装的依赖版本一致
COPY package*.json ./

# ------------------------------------------------------------
# 第4步：安装依赖
# ------------------------------------------------------------
# npm install：安装依赖
# --registry=https://registry.npmmirror.com：使用淘宝镜像源（国内加速）
#
# 其他镜像源：
#   --registry=https://registry.np.taobao.org      # 淘宝旧版
#   --registry=https://npmmirror.com                # 淘宝新版
#   --registry=https://mirrors.cloud.tencent.com/npm  # 腾讯
RUN npm install --registry=https://registry.npmmirror.com

# ------------------------------------------------------------
# 第5步：复制项目文件
# ------------------------------------------------------------
COPY . .

# ------------------------------------------------------------
# 第6步：构建项目（如果有构建步骤）
# ------------------------------------------------------------
# 如果你的项目需要构建（如TypeScript编译、Webpack打包等）
# RUN npm run build

# ------------------------------------------------------------
# 第7步：暴露端口
# ------------------------------------------------------------
EXPOSE 3000

# ------------------------------------------------------------
# 第8步：设置启动命令
# ------------------------------------------------------------
# npm start：执行package.json中定义的start脚本
#
# 其他写法：
#   CMD ["node", "src/index.js"]              # 直接运行node
#   CMD ["node", "dist/index.js"]             # 运行编译后的文件
#   CMD ["npx", "ts-node", "src/index.ts"]    # 运行TypeScript
CMD ["npm", "start"]
```

### 6.3 创建.dockerignore文件

```
# Node.js相关
node_modules
npm-debug.log
yarn-error.log
yarn.lock

# 构建输出
dist
build
.next
.nuxt

# IDE相关
.vscode
.idea

# 版本控制
.git
.gitignore

# 系统文件
.DS_Store
Thumbs.db

# 敏感文件
.env
.env.*

# 文档和测试
*.md
docs
tests
__tests__
*.test.js
*.spec.js

# Docker相关
Dockerfile
docker-compose.yml
.dockerignore
```

### 6.4 构建并运行

```bash
# 构建镜像
docker build -t my-node-app:1.0 .

# 运行容器
docker run -d -p 3000:3000 --name my-node my-node-app:1.0

# 验证
docker ps
docker logs my-node
# 浏览器访问：http://localhost:3000
```

---

## 七、实战：打包前后端分离项目

### 7.1 项目结构

```
my-fullstack-app/
├── frontend/           # 前端项目（React/Vue）
│   ├── Dockerfile
│   ├── nginx.conf      # Nginx配置
│   ├── package.json
│   └── src/
├── backend/            # 后端项目（Python/Node）
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app.py
└── docker-compose.yml  # Docker Compose配置文件
```

### 7.2 前端Dockerfile（多阶段构建）

```dockerfile
# ============================================================
# 前端Dockerfile - 多阶段构建
# ============================================================
# 多阶段构建的作用：
#   1. 第一阶段：安装依赖、构建项目（包含node_modules，体积大）
#   2. 第二阶段：只复制构建结果到生产镜像（体积小）

# ------------------------------------------------------------
# 第一阶段：构建阶段
# ------------------------------------------------------------
FROM node:18-alpine AS builder
# AS builder：给这个阶段起名叫builder，后面可以引用

WORKDIR /app

# 先复制依赖文件
COPY package*.json ./

# 安装依赖
RUN npm install --registry=https://registry.npmmirror.com

# 复制所有文件
COPY . .

# 构建项目
# React: npm run build
# Vue: npm run build
# Angular: ng build --prod
RUN npm run build

# ------------------------------------------------------------
# 第二阶段：生产阶段
# ------------------------------------------------------------
FROM nginx:alpine
# nginx:alpine：使用Nginx轻量版作为生产服务器

# 从构建阶段复制构建结果
# --from=builder：从builder阶段复制
# /app/build：构建阶段的构建输出目录（React）
# /usr/share/nginx/html：Nginx的默认网站目录
COPY --from=builder /app/build /usr/share/nginx/html

# Vue项目的构建输出目录是dist，需要改为：
# COPY --from=builder /app/dist /usr/share/nginx/html

# 复制Nginx配置文件
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

# 启动Nginx
# nginx -g 'daemon off;'：前台运行Nginx（容器必须前台运行）
CMD ["nginx", "-g", "daemon off;"]
```

**nginx.conf配置示例**：

```nginx
server {
    listen 80;
    server_name localhost;

    # 前端静态文件目录
    root /usr/share/nginx/html;
    index index.html;

    # SPA路由支持
    # 作用：所有不存在的路径都返回index.html
    # 这样React/Vue的路由才能正常工作
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API代理
    # 作用：将/api开头的请求转发到后端服务
    location /api {
        proxy_pass http://backend:5000;  # backend是docker-compose中的服务名
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_cache_bypass $http_upgrade;
    }

    # 静态资源缓存
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

### 7.3 后端Dockerfile

```dockerfile
# ============================================================
# 后端Dockerfile - Python项目
# ============================================================

FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple

COPY . .

EXPOSE 5000

CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:5000", "app:app"]
```

### 7.4 docker-compose.yml配置

```yaml
# ============================================================
# docker-compose.yml - 多容器编排配置
# ============================================================
# Docker Compose用于定义和运行多容器应用
# 使用方法：
#   启动：docker-compose up -d
#   停止：docker-compose down
#   查看状态：docker-compose ps
#   查看日志：docker-compose logs -f

# 版本号（可选，新版Docker Compose不需要）
version: '3.8'

# 服务定义
services:
  # --------------------------------------------------------
  # 前端服务
  # --------------------------------------------------------
  frontend:
    # 构建配置
    build:
      context: ./frontend    # 构建上下文（Dockerfile所在目录）
      dockerfile: Dockerfile # Dockerfile文件名
    # 端口映射：主机80端口 -> 容器80端口
    ports:
      - "80:80"
    # 依赖关系：frontend依赖backend
    # 作用：backend会先启动，frontend再启动
    depends_on:
      - backend
    # 加入自定义网络
    networks:
      - app-network
    # 重启策略：除非手动停止，否则总是重启
    restart: unless-stopped

  # --------------------------------------------------------
  # 后端服务
  # --------------------------------------------------------
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "5000:5000"
    # 环境变量
    environment:
      - DATABASE_URL=postgresql://user:password@db:5432/mydb
      - FLASK_ENV=production
      - SECRET_KEY=your-secret-key-here
    depends_on:
      - db
    networks:
      - app-network
    # 数据卷映射：持久化数据
    volumes:
      - ./backend/uploads:/app/uploads
    restart: unless-stopped

  # --------------------------------------------------------
  # 数据库服务
  # --------------------------------------------------------
  db:
    # 使用官方镜像，不需要自己构建
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=user         # 数据库用户名
      - POSTGRES_PASSWORD=password # 数据库密码
      - POSTGRES_DB=mydb           # 数据库名称
    # 数据卷：持久化数据库数据
    # 作用：即使容器删除，数据也不会丢失
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql  # 初始化SQL脚本
    networks:
      - app-network
    restart: unless-stopped

  # --------------------------------------------------------
  # Redis缓存服务（可选）
  # --------------------------------------------------------
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - app-network
    restart: unless-stopped

# ------------------------------------------------------------
# 网络配置
# ------------------------------------------------------------
# 自定义网络让所有服务能够相互通信
networks:
  app-network:
    driver: bridge  # 桥接网络

# ------------------------------------------------------------
# 数据卷定义
# ------------------------------------------------------------
# 命名数据卷用于持久化存储
volumes:
  postgres_data:  # PostgreSQL数据
  redis_data:     # Redis数据
```

### 7.5 使用Docker Compose

```bash
# ------------------------------------------------------------
# 启动所有服务
# ------------------------------------------------------------
docker-compose up -d
# 参数说明：
#   up：创建并启动所有服务
#   -d：后台运行（detach模式）
#
# 其他写法：
#   docker compose up -d           # 新版Docker Compose（没有横杠）
#   docker-compose up              # 前台运行（可以看到日志）
#   docker-compose up --build      # 重新构建镜像后启动
#   docker-compose up -d --force-recreate  # 强制重新创建容器

# ------------------------------------------------------------
# 查看服务状态
# ------------------------------------------------------------
docker-compose ps
# 输出示例：
#        Name                     Command               State           Ports
# ----------------------------------------------------------------------------------
# my-fullstack-app_backend_1    gunicorn -w 4 -b 0.0.0 ...   Up      0.0.0.0:5000->5000/tcp
# my-fullstack-app_db_1         docker-entrypoint.sh postgres  Up      5432/tcp
# my-fullstack-app_frontend_1   nginx -g daemon off;           Up      0.0.0.0:80->80/tcp

# ------------------------------------------------------------
# 查看日志
# ------------------------------------------------------------
docker-compose logs -f
# 参数说明：
#   logs：查看日志
#   -f：实时跟踪（follow）
#
# 查看特定服务日志：
#   docker-compose logs -f backend    # 只看后端日志
#   docker-compose logs -f frontend   # 只看前端日志
#   docker-compose logs --tail 100    # 查看最后100行

# ------------------------------------------------------------
# 停止所有服务
# ------------------------------------------------------------
docker-compose down
# 作用：停止并删除所有容器、网络
#
# 其他选项：
#   docker-compose down -v           # 同时删除数据卷（慎用！会丢失数据）
#   docker-compose down --rmi all    # 同时删除镜像

# ------------------------------------------------------------
# 其他常用命令
# ------------------------------------------------------------
# 重启服务
docker-compose restart

# 重启特定服务
docker-compose restart backend

# 查看服务资源使用
docker-compose top

# 进入容器
docker-compose exec backend bash
docker-compose exec db psql -U user -d mydb

# 重新构建镜像
docker-compose build
docker-compose build --no-cache backend  # 不使用缓存构建后端
```

---

## 八、Docker镜像推送到仓库

### 8.1 注册Docker Hub账号

1. 访问 https://hub.docker.com
2. 点击"Sign Up"注册账号
3. 验证邮箱

### 8.2 登录Docker Hub

```bash
# 登录
# 作用：认证你的Docker Hub账号，获得推送权限
docker login

# 输入用户名和密码
Username: your-username
Password: ********
```

### 8.3 推送镜像

```bash
# 给镜像打标签
# 作用：将本地镜像标记为Docker Hub上的镜像
# 格式：docker tag 本地镜像名:标签 用户名/远程镜像名:标签
docker tag my-python-app:1.0 your-username/my-python-app:1.0

# 推送镜像
# 作用：将镜像上传到Docker Hub
docker push your-username/my-python-app:1.0

# 推送latest标签
docker tag my-python-app:1.0 your-username/my-python-app:latest
docker push your-username/my-python-app:latest

# 一步完成：构建时直接指定用户名
docker build -t your-username/my-python-app:1.0 .
docker push your-username/my-python-app:1.0
```

### 8.4 使用阿里云容器镜像服务（国内推荐）

1. **注册阿里云账号**
   - 访问 https://www.aliyun.com
   - 注册并完成实名认证

2. **创建容器镜像仓库**
   - 登录阿里云控制台
   - 搜索"容器镜像服务"
   - 创建命名空间和仓库

3. **登录阿里云镜像仓库**

```bash
# 登录
# 作用：认证阿里云镜像仓库
docker login --username=your-username registry.cn-hangzhou.aliyuncs.com

# 输入密码
Password: ********
```

4. **推送镜像**

```bash
# 打标签
# 格式：docker tag 本地镜像 阿里云仓库地址/命名空间/镜像名:标签
docker tag my-python-app:1.0 registry.cn-hangzhou.aliyuncs.com/your-namespace/my-python-app:1.0

# 推送
docker push registry.cn-hangzhou.aliyuncs.com/your-namespace/my-python-app:1.0
```

---

## 九、在服务器上部署

### 9.1 从仓库拉取并运行

```bash
# 拉取镜像
# 作用：从Docker Hub下载镜像到服务器
docker pull your-username/my-python-app:1.0

# 运行容器
docker run -d \
  --name my-app \
  -p 80:5000 \
  --restart=always \
  your-username/my-python-app:1.0

# 参数详解：
# -d：后台运行
# --name my-app：容器名称
# -p 80:5000：端口映射（主机80端口映射到容器5000端口）
# --restart=always：容器自动重启（服务器重启后也会自动启动）
# your-username/my-python-app:1.0：使用的镜像
```

### 9.2 查看部署状态

```bash
# 查看容器状态
docker ps

# 查看日志
docker logs -f my-app

# 查看资源使用情况
docker stats my-app
```

### 9.3 更新部署

```bash
# 拉取新镜像
docker pull your-username/my-python-app:2.0

# 停止旧容器
docker stop my-app

# 删除旧容器
docker rm my-app

# 运行新容器
docker run -d \
  --name my-app \
  -p 80:5000 \
  --restart=always \
  your-username/my-python-app:2.0
```

---

## 十、常见问题解答

### Q1: Docker构建失败怎么办？

**常见原因及解决方案**：

1. **网络问题**
   ```bash
   # 使用国内镜像源
   RUN pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
   ```

2. **依赖安装失败**
   ```bash
   # 检查requirements.txt格式
   # 确保没有Windows换行符
   dos2unix requirements.txt
   ```

3. **文件复制失败**
   ```bash
   # 检查.dockerignore文件
   # 确保文件路径正确
   ```

### Q2: 容器无法访问怎么办？

**排查步骤**：

```bash
# 1. 检查容器是否运行
docker ps

# 2. 检查容器日志
docker logs my-app

# 3. 检查端口映射
docker port my-app

# 4. 检查防火墙
# Windows: 检查Windows防火墙设置
# Linux: 
sudo firewall-cmd --list-ports
sudo firewall-cmd --add-port=80/tcp --permanent
sudo firewall-cmd --reload
```

### Q3: 如何备份Docker数据？

```bash
# 备份数据卷
docker run --rm \
  -v my-volume:/source:ro \
  -v $(pwd):/backup \
  alpine \
  tar czf /backup/my-volume-backup.tar.gz -C /source .

# 恢复数据卷
docker run --rm \
  -v my-volume:/target \
  -v $(pwd):/backup \
  alpine \
  tar xzf /backup/my-volume-backup.tar.gz -C /target
```

### Q4: Docker占用空间太大怎么办？

```bash
# 清理未使用的资源
docker system prune -a

# 查看Docker磁盘使用情况
docker system df

# 清理构建缓存
docker builder prune
```

### Q5: 如何设置容器开机自启？

```bash
# 运行时设置
docker run -d --restart=always my-image

# 修改已运行的容器
docker update --restart=always my-container
```

---

## 十一、Docker最佳实践

### 11.1 Dockerfile编写规范

1. **使用多阶段构建减小镜像体积**
   ```dockerfile
   # 构建阶段
   FROM golang:1.21 AS builder
   WORKDIR /app
   COPY . .
   RUN go build -o myapp
   
   # 生产阶段
   FROM alpine:latest
   COPY --from=builder /app/myapp /myapp
   CMD ["/myapp"]
   ```

2. **合并RUN指令减少层数**
   ```dockerfile
   # 不推荐
   RUN apt-get update
   RUN apt-get install -y curl
   RUN apt-get install -y wget
   
   # 推荐
   RUN apt-get update && \
       apt-get install -y \
       curl \
       wget && \
       rm -rf /var/lib/apt/lists/*
   ```

3. **使用.dockerignore排除无关文件**
   ```
   .git
   node_modules
   *.md
   .env
   ```

### 11.2 安全建议

1. **不要使用root用户运行**
   ```dockerfile
   RUN addgroup -S appgroup && adduser -S appuser -G appgroup
   USER appuser
   ```

2. **不要在镜像中存储敏感信息**
   ```bash
   # 使用环境变量
   docker run -e DATABASE_URL=xxx my-image
   
   # 或使用Docker Secrets（Docker Swarm）
   ```

3. **定期更新基础镜像**
   ```bash
   docker pull python:3.12-slim
   ```

### 11.3 性能优化

1. **合理使用缓存**
   - 将不常变化的指令放在前面
   - 将依赖安装和代码复制分开

2. **使用.dockerignore**
   - 排除不需要的文件
   - 减少构建上下文大小

3. **选择合适的基础镜像**
   - 使用slim或alpine版本
   - 避免使用latest标签

---

## 十二、学习资源推荐

### 12.1 官方文档

- [Docker官方文档](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/)
- [Docker Compose文档](https://docs.docker.com/compose/)

### 12.2 推荐教程

- [Docker入门教程（菜鸟教程）](https://www.runoob.com/docker/docker-tutorial.html)
- [Docker从入门到实践](https://yeasy.gitbook.io/docker_practice/)

### 12.3 常用镜像

| 镜像 | 用途 | 拉取命令 |
|------|------|----------|
| nginx | Web服务器 | `docker pull nginx` |
| mysql | 数据库 | `docker pull mysql` |
| redis | 缓存 | `docker pull redis` |
| postgres | 数据库 | `docker pull postgres` |
| node | Node.js运行环境 | `docker pull node` |
| python | Python运行环境 | `docker pull python` |

---

## 十三、快速参考卡片

### 常用命令速查

```bash
# 镜像操作
docker build -t 镜像名 .          # 构建镜像
docker pull 镜像名                # 拉取镜像
docker push 镜像名                # 推送镜像
docker images                     # 查看镜像
docker rmi 镜像名                 # 删除镜像

# 容器操作
docker run -d -p 80:80 镜像名     # 运行容器
docker ps                         # 查看运行中的容器
docker stop 容器名                # 停止容器
docker start 容器名               # 启动容器
docker rm 容器名                  # 删除容器
docker logs 容器名                # 查看日志
docker exec -it 容器名 /bin/bash  # 进入容器

# Docker Compose操作
docker-compose up -d              # 启动所有服务
docker-compose down               # 停止所有服务
docker-compose ps                 # 查看服务状态
docker-compose logs -f            # 查看日志

# 清理操作
docker system prune -a            # 清理所有未使用资源
docker container prune            # 清理已停止容器
docker image prune -a             # 清理未使用镜像
```

---

**文档版本**：v2.0  
**最后更新**：2024年  
**维护者**：项目团队