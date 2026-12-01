# Web应用部署详细指南

## 文档说明

本文档详细介绍如何将前后端分离的Web应用部署到服务器，让用户通过浏览器访问。即使你是Web部署新手，按照本文档的步骤也能顺利完成部署。

**适用对象**：零基础小白、Web部署新手  
**预计完成时间**：3-5小时  
**前置要求**：已完成的Web应用（前端+后端）

---

## 一、什么是Web应用部署？

### 1.1 简单理解

Web应用部署就像是开一家"网上商店"：
- **前端**（HTML/CSS/JavaScript）：商店的装修和展示柜
- **后端**（Python/Node.js/Java等）：商店的员工和管理系统
- **服务器**：商店的"店面"
- **域名**：商店的"地址"

用户通过浏览器访问你的"地址"，就能看到你的"商店"并使用它。

### 1.2 前后端分离架构

```
用户浏览器 → 前端服务器（Nginx） → 后端服务器（API） → 数据库
```

**前端**：
- 提供用户界面
- 处理用户交互
- 调用后端API获取数据

**后端**：
- 提供API接口
- 处理业务逻辑
- 管理数据库

### 1.3 常见技术栈

| 前端 | 后端 | 数据库 |
|------|------|--------|
| React | Node.js (Express) | MongoDB |
| Vue.js | Python (Flask/Django) | MySQL |
| Angular | Java (Spring Boot) | PostgreSQL |
| HTML/CSS/JS | Go (Gin) | Redis |

---

## 二、部署前准备

### 2.1 代码准备

**前端项目**：

```
frontend/
├── package.json        # 项目配置
├── src/                # 源代码
├── public/             # 静态资源
├── .env.production     # 生产环境配置
└── build/              # 构建输出（打包后生成）
```

**后端项目**：

```
backend/
├── package.json        # Node.js项目
├── requirements.txt    # Python项目
├── app.py              # Python入口文件
├── server.js           # Node.js入口文件
├── config/             # 配置文件
└── .env                # 环境变量
```

### 2.2 环境变量配置

**前端环境变量**（.env.production）：

```bash
# API接口地址
REACT_APP_API_URL=https://your-domain.com/api
VUE_APP_API_URL=https://your-domain.com/api

# 其他配置
REACT_APP_TITLE=My App
```

**后端环境变量**（.env）：

```bash
# 服务器配置
PORT=5000
NODE_ENV=production

# 数据库配置
DB_HOST=localhost
DB_PORT=5432
DB_NAME=mydb
DB_USER=myuser
DB_PASSWORD=mypassword

# JWT密钥
JWT_SECRET=your-secret-key

# 其他配置
CORS_ORIGIN=https://your-domain.com
```

### 2.3 构建前端项目

**React项目**：

```bash
# 进入前端目录
cd frontend

# 安装依赖
npm install

# 构建生产版本
npm run build

# 构建完成后，build目录包含所有静态文件
```

**Vue.js项目**：

```bash
# 进入前端目录
cd frontend

# 安装依赖
npm install

# 构建生产版本
npm run build

# 构建完成后，dist目录包含所有静态文件
```

---

## 三、服务器环境配置

### 3.1 安装必要软件

**Ubuntu系统**：

```bash
# 更新系统
sudo apt-get update
sudo apt-get upgrade -y

# 安装Nginx
sudo apt-get install -y nginx

# 安装Node.js（如果后端使用Node.js）
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# 安装Python（如果后端使用Python）
sudo apt-get install -y python3 python3-pip python3-venv

# 安装PM2（Node.js进程管理器）
sudo npm install -g pm2

# 安装Git
sudo apt-get install -y git
```

**CentOS系统**：

```bash
# 更新系统
sudo yum update -y

# 安装Nginx
sudo yum install -y epel-release
sudo yum install -y nginx

# 安装Node.js
curl -fsSL https://rpm.nodesource.com/setup_18.x | sudo bash -
sudo yum install -y nodejs

# 安装Python
sudo yum install -y python3 python3-pip

# 安装PM2
sudo npm install -g pm2

# 安装Git
sudo yum install -y git
```

### 3.2 配置防火墙

```bash
# Ubuntu
sudo ufw allow 22/tcp    # SSH
sudo ufw allow 80/tcp    # HTTP
sudo ufw allow 443/tcp   # HTTPS
sudo ufw enable

# CentOS
sudo firewall-cmd --permanent --add-port=22/tcp
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload
```

### 3.3 创建项目目录

```bash
# 创建项目目录
sudo mkdir -p /var/www/myapp
sudo chown -R $USER:$USER /var/www/myapp

# 创建前端和后端目录
mkdir -p /var/www/myapp/frontend
mkdir -p /var/www/myapp/backend
```

---

## 四、部署前端项目

### 4.1 上传前端文件

**方法一：使用Git**

```bash
# 进入前端目录
cd /var/www/myapp/frontend

# 克隆项目
git clone https://github.com/your-username/your-frontend-repo.git .

# 安装依赖
npm install

# 构建项目
npm run build
```

**方法二：使用SCP**

```bash
# 本地电脑执行
scp -r ./build/* user@your-server:/var/www/myapp/frontend/
```

**方法三：使用FileZilla**
- 连接服务器
- 将本地build目录内容上传到服务器frontend目录

### 4.2 配置Nginx

```bash
# 创建Nginx配置文件
sudo vim /etc/nginx/conf.d/myapp.conf
```

**配置内容**：

```nginx
server {
    listen 80;
    server_name your-domain.com;  # 你的域名

    # 前端静态文件
    root /var/www/myapp/frontend;
    index index.html;

    # 前端路由支持（SPA应用必需）
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API代理到后端
    location /api {
        proxy_pass http://127.0.0.1:5000;  # 后端地址
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    # 静态资源缓存
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # 错误页面
    error_page 404 /index.html;
    
    # 日志
    access_log /var/log/nginx/myapp_access.log;
    error_log /var/log/nginx/myapp_error.log;
}
```

### 4.3 测试并重启Nginx

```bash
# 测试配置
sudo nginx -t

# 如果显示"syntax is ok"和"test is successful"，说明配置正确

# 重启Nginx
sudo systemctl restart nginx

# 设置开机自启
sudo systemctl enable nginx

# 查看状态
sudo systemctl status nginx
```

---

## 五、部署后端项目

### 5.1 Node.js后端部署

**上传代码**：

```bash
# 进入后端目录
cd /var/www/myapp/backend

# 克隆项目
git clone https://github.com/your-username/your-backend-repo.git .

# 安装依赖
npm install

# 配置环境变量
cp .env.example .env
vim .env  # 编辑环境变量
```

**使用PM2启动**：

```bash
# 启动应用
pm2 start server.js --name "my-backend"

# 查看状态
pm2 status

# 查看日志
pm2 logs my-backend

# 设置开机自启
pm2 startup
pm2 save
```

**PM2配置文件**（ecosystem.config.js）：

```javascript
module.exports = {
  apps: [{
    name: 'my-backend',
    script: 'server.js',
    instances: 'max',  // 使用所有CPU核心
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'development',
      PORT: 5000
    },
    env_production: {
      NODE_ENV: 'production',
      PORT: 5000
    }
  }]
};
```

**使用配置文件启动**：

```bash
pm2 start ecosystem.config.js --env production
```

### 5.2 Python后端部署

**上传代码**：

```bash
# 进入后端目录
cd /var/www/myapp/backend

# 克隆项目
git clone https://github.com/your-username/your-backend-repo.git .

# 创建虚拟环境
python3 -m venv venv

# 激活虚拟环境
source venv/bin/activate

# 安装依赖
pip install -r requirements.txt

# 配置环境变量
cp .env.example .env
vim .env  # 编辑环境变量
```

**使用Gunicorn启动**：

```bash
# 测试运行
gunicorn -w 4 -b 0.0.0.0:5000 app:app

# 创建systemd服务
sudo vim /etc/systemd/system/myapp-backend.service
```

**systemd服务配置**：

```ini
[Unit]
Description=My App Backend
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/var/www/myapp/backend
Environment="PATH=/var/www/myapp/backend/venv/bin"
ExecStart=/var/www/myapp/backend/venv/bin/gunicorn -w 4 -b 0.0.0.0:5000 app:app
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

**启动服务**：

```bash
# 重新加载systemd配置
sudo systemctl daemon-reload

# 启动服务
sudo systemctl start myapp-backend

# 设置开机自启
sudo systemctl enable myapp-backend

# 查看状态
sudo systemctl status myapp-backend

# 查看日志
sudo journalctl -u myapp-backend -f
```

---

## 六、配置HTTPS

### 6.1 申请SSL证书

**使用Let's Encrypt（免费）**：

```bash
# 安装Certbot
# Ubuntu
sudo apt-get install -y certbot python3-certbot-nginx

# CentOS
sudo yum install -y certbot python3-certbot-nginx

# 申请证书
sudo certbot --nginx -d your-domain.com -d www.your-domain.com

# 按照提示操作
# 1. 输入邮箱
# 2. 同意服务条款
# 3. 选择重定向方式（推荐选择2，强制HTTPS）
```

### 6.2 配置Nginx HTTPS

**更新Nginx配置**：

```nginx
server {
    listen 80;
    server_name your-domain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com;

    # SSL证书
    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;

    # SSL配置
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # 安全头
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    add_header Content-Security-Policy "default-src * data: 'unsafe-eval' 'unsafe-inline'" always;

    # 前端静态文件
    root /var/www/myapp/frontend;
    index index.html;

    # 前端路由支持
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API代理
    location /api {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    # 静态资源缓存
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

### 6.3 自动续期证书

```bash
# 测试续期
sudo certbot renew --dry-run

# 设置定时任务
sudo crontab -e

# 添加（每天凌晨2点检查并续期）
0 2 * * * certbot renew --quiet
```

---

## 七、配置域名

### 7.1 购买域名

**推荐域名注册商**：
- 阿里云：https://www.aliyun.com
- 腾讯云：https://cloud.tencent.com
- GoDaddy：https://www.godaddy.com

### 7.2 配置域名解析

1. 登录域名管理平台
2. 添加解析记录：

| 记录类型 | 主机记录 | 解析线路 | 记录值 | TTL |
|----------|----------|----------|--------|-----|
| A | @ | 默认 | 你的服务器IP | 10分钟 |
| A | www | 默认 | 你的服务器IP | 10分钟 |
| CNAME | api | 默认 | your-domain.com | 10分钟 |

3. 等待解析生效（通常几分钟到几小时）

### 7.3 验证域名解析

```bash
# 在本地测试
ping your-domain.com

# 在服务器上测试
nslookup your-domain.com
```

---

## 八、数据库配置

### 8.1 安装数据库

**安装MySQL**：

```bash
# Ubuntu
sudo apt-get install -y mysql-server

# CentOS
sudo yum install -y mysql-server

# 安全配置
sudo mysql_secure_installation

# 创建数据库和用户
sudo mysql -u root -p
```

**MySQL创建数据库**：

```sql
-- 创建数据库
CREATE DATABASE mydb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- 创建用户
CREATE USER 'myuser'@'localhost' IDENTIFIED BY 'mypassword';

-- 授权
GRANT ALL PRIVILEGES ON mydb.* TO 'myuser'@'localhost';

-- 刷新权限
FLUSH PRIVILEGES;

-- 退出
EXIT;
```

**安装PostgreSQL**：

```bash
# Ubuntu
sudo apt-get install -y postgresql postgresql-contrib

# CentOS
sudo yum install -y postgresql-server postgresql
sudo postgresql-setup --initdb

# 启动服务
sudo systemctl start postgresql
sudo systemctl enable postgresql

# 创建数据库和用户
sudo -u postgres psql
```

**PostgreSQL创建数据库**：

```sql
-- 创建用户
CREATE USER myuser WITH PASSWORD 'mypassword';

-- 创建数据库
CREATE DATABASE mydb OWNER myuser;

-- 授权
GRANT ALL PRIVILEGES ON DATABASE mydb TO myuser;

-- 退出
\q
```

### 8.2 导入数据

**MySQL导入**：

```bash
# 导入SQL文件
mysql -u myuser -p mydb < backup.sql
```

**PostgreSQL导入**：

```bash
# 导入SQL文件
psql -U myuser -d mydb -f backup.sql
```

### 8.3 配置远程访问（可选）

**MySQL远程访问**：

```bash
# 编辑配置文件
sudo vim /etc/mysql/mysql.conf.d/mysqld.cnf

# 修改bind-address
bind-address = 0.0.0.0

# 重启MySQL
sudo systemctl restart mysql

# 授权远程访问
sudo mysql -u root -p
```

```sql
GRANT ALL PRIVILEGES ON mydb.* TO 'myuser'@'%' IDENTIFIED BY 'mypassword';
FLUSH PRIVILEGES;
```

**PostgreSQL远程访问**：

```bash
# 编辑配置文件
sudo vim /etc/postgresql/*/main/postgresql.conf

# 修改listen_addresses
listen_addresses = '*'

# 编辑pg_hba.conf
sudo vim /etc/postgresql/*/main/pg_hba.conf

# 添加
host    all    all    0.0.0.0/0    md5

# 重启PostgreSQL
sudo systemctl restart postgresql
```

---

## 九、项目更新和维护

### 9.1 更新前端

```bash
# 进入前端目录
cd /var/www/myapp/frontend

# 拉取最新代码
git pull origin main

# 安装依赖
npm install

# 构建项目
npm run build

# 重启Nginx（如果需要）
sudo systemctl restart nginx
```

### 9.2 更新后端

**Node.js后端**：

```bash
# 进入后端目录
cd /var/www/myapp/backend

# 拉取最新代码
git pull origin main

# 安装依赖
npm install

# 重启应用
pm2 restart my-backend
```

**Python后端**：

```bash
# 进入后端目录
cd /var/www/myapp/backend

# 激活虚拟环境
source venv/bin/activate

# 拉取最新代码
git pull origin main

# 安装依赖
pip install -r requirements.txt

# 重启服务
sudo systemctl restart myapp-backend
```

### 9.3 自动化部署脚本

**deploy.sh**：

```bash
#!/bin/bash
# 自动化部署脚本

set -e  # 遇到错误立即退出

echo "开始部署..."

# 更新前端
echo "更新前端..."
cd /var/www/myapp/frontend
git pull origin main
npm install
npm run build

# 更新后端
echo "更新后端..."
cd /var/www/myapp/backend
git pull origin main

# 如果是Node.js项目
if [ -f "package.json" ]; then
    npm install
    pm2 restart my-backend
fi

# 如果是Python项目
if [ -f "requirements.txt" ]; then
    source venv/bin/activate
    pip install -r requirements.txt
    sudo systemctl restart myapp-backend
fi

# 重启Nginx
echo "重启Nginx..."
sudo systemctl restart nginx

echo "部署完成!"
```

**使用脚本**：

```bash
# 添加执行权限
chmod +x deploy.sh

# 运行部署
./deploy.sh
```

---

## 十、监控和日志

### 10.1 查看Nginx日志

```bash
# 访问日志
sudo tail -f /var/log/nginx/access.log

# 错误日志
sudo tail -f /var/log/nginx/error.log

# 自定义日志
sudo tail -f /var/log/nginx/myapp_access.log
```

### 10.2 查看应用日志

**Node.js（PM2）**：

```bash
# 查看所有日志
pm2 logs

# 查看特定应用日志
pm2 logs my-backend

# 实时查看
pm2 logs my-backend --lines 100
```

**Python（systemd）**：

```bash
# 查看服务日志
sudo journalctl -u myapp-backend

# 实时查看
sudo journalctl -u myapp-backend -f

# 查看最近100行
sudo journalctl -u myapp-backend -n 100
```

### 10.3 监控服务器

```bash
# 查看CPU和内存
top
htop

# 查看磁盘
df -h

# 查看内存
free -h

# 查看网络连接
netstat -tulpn
ss -tulpn

# 查看Nginx状态
sudo systemctl status nginx
```

### 10.4 设置日志轮转

**Nginx日志轮转**：

```bash
sudo vim /etc/logrotate.d/nginx
```

```
/var/log/nginx/*.log {
    daily
    missingok
    rotate 14
    compress
    delaycompress
    notifempty
    create 0640 www-data adm
    sharedscripts
    postrotate
        [ -f /var/run/nginx.pid ] && kill -USR1 `cat /var/run/nginx.pid`
    endscript
}
```

**应用日志轮转**：

```bash
sudo vim /etc/logrotate.d/myapp
```

```
/var/www/myapp/logs/*.log {
    daily
    missingok
    rotate 14
    compress
    delaycompress
    notifempty
    create 0640 www-data www-data
}
```

---

## 十一、常见问题解答

### Q1: 前端页面显示404怎么办？

**排查步骤**：

1. **检查文件是否存在**
   ```bash
   ls -la /var/www/myapp/frontend/
   ```

2. **检查Nginx配置**
   ```bash
   sudo nginx -t
   ```

3. **检查权限**
   ```bash
   sudo chown -R www-data:www-data /var/www/myapp/frontend/
   sudo chmod -R 755 /var/www/myapp/frontend/
   ```

4. **检查Nginx日志**
   ```bash
   sudo tail -f /var/log/nginx/error.log
   ```

### Q2: API请求返回502怎么办？

**排查步骤**：

1. **检查后端是否运行**
   ```bash
   # Node.js
   pm2 status
   
   # Python
   sudo systemctl status myapp-backend
   ```

2. **检查端口是否监听**
   ```bash
   netstat -tulpn | grep :5000
   ```

3. **检查Nginx配置**
   ```bash
   sudo nginx -t
   ```

4. **查看后端日志**
   ```bash
   # Node.js
   pm2 logs my-backend
   
   # Python
   sudo journalctl -u myapp-backend -f
   ```

### Q3: 跨域问题（CORS）怎么办？

**后端配置CORS**：

**Node.js (Express)**：

```javascript
const cors = require('cors');

app.use(cors({
    origin: 'https://your-domain.com',
    credentials: true
}));
```

**Python (Flask)**：

```python
from flask_cors import CORS

CORS(app, resources={r"/api/*": {"origins": "https://your-domain.com"}})
```

**Python (Django)**：

```python
# settings.py
INSTALLED_APPS = [
    ...
    'corsheaders',
    ...
]

MIDDLEWARE = [
    ...
    'corsheaders.middleware.CorsMiddleware',
    ...
]

CORS_ALLOWED_ORIGINS = [
    "https://your-domain.com",
]
```

### Q4: 如何优化性能？

**Nginx优化**：

```nginx
# 启用Gzip压缩
gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_proxied any;
gzip_comp_level 6;
gzip_types text/plain text/css text/xml text/javascript application/json application/javascript application/xml+rss application/atom+xml image/svg+xml;

# 启用缓存
location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
    expires 30d;
    add_header Cache-Control "public, immutable";
}
```

**数据库优化**：

```sql
-- 添加索引
CREATE INDEX idx_column_name ON table_name(column_name);

-- 优化查询
EXPLAIN SELECT * FROM table_name WHERE condition;
```

---

## 十二、安全建议

### 12.1 服务器安全

1. **更新系统**
   ```bash
   sudo apt-get update && sudo apt-get upgrade -y
   ```

2. **配置防火墙**
   - 只开放必要端口
   - 限制SSH访问IP

3. **使用密钥登录**
   ```bash
   # 生成密钥
   ssh-keygen -t rsa -b 4096
   
   # 上传公钥
   ssh-copy-id user@server
   ```

4. **禁用root登录**
   ```bash
   sudo vim /etc/ssh/sshd_config
   PermitRootLogin no
   sudo systemctl restart sshd
   ```

### 12.2 应用安全

1. **使用HTTPS**
   - 强制HTTPS重定向
   - 配置HSTS

2. **输入验证**
   - 验证所有用户输入
   - 防止SQL注入
   - 防止XSS攻击

3. **环境变量**
   - 不要在代码中硬编码敏感信息
   - 使用.env文件存储密钥

4. **定期备份**
   - 备份数据库
   - 备份项目文件
   - 测试恢复流程

---

## 十三、学习资源推荐

### 13.1 官方文档

- [Nginx文档](https://nginx.org/en/docs/)
- [Node.js文档](https://nodejs.org/en/docs/)
- [Python文档](https://docs.python.org/3/)
- [PM2文档](https://pm2.keymetrics.io/)

### 13.2 推荐教程

- [Web应用部署指南](https://www.digitalocean.com/community/tutorials)
- [Nginx配置指南](https://www.nginx.com/resources/wiki/)
- [Linux服务器管理](https://www.linux.org/)

### 13.3 常用工具

| 工具 | 用途 | 链接 |
|------|------|------|
| Nginx | Web服务器 | https://nginx.org |
| PM2 | Node.js进程管理 | https://pm2.keymetrics.io |
| Let's Encrypt | 免费SSL证书 | https://letsencrypt.org |
| Certbot | 证书管理 | https://certbot.eff.org |

---

## 十四、快速参考卡片

### 常用命令速查

```bash
# Nginx
sudo systemctl start nginx          # 启动
sudo systemctl stop nginx           # 停止
sudo systemctl restart nginx        # 重启
sudo systemctl status nginx         # 状态
sudo nginx -t                       # 测试配置

# PM2
pm2 start app.js                    # 启动
pm2 stop app                        # 停止
pm2 restart app                     # 重启
pm2 status                          # 状态
pm2 logs app                        # 日志
pm2 monit                           # 监控

# systemd
sudo systemctl start service        # 启动
sudo systemctl stop service         # 停止
sudo systemctl restart service      # 重启
sudo systemctl status service       # 状态
sudo journalctl -u service -f       # 日志

# 文件权限
sudo chown -R www-data:www-data /path  # 修改所有者
sudo chmod -R 755 /path                # 修改权限

# 网络
netstat -tulpn                      # 查看端口
curl -I https://domain.com          # 测试HTTP
ping domain.com                     # 测试网络
```

---

**文档版本**：v1.0  
**最后更新**：2024年  
**维护者**：项目团队