# 部署指南

## 环境要求

### 系统要求
- **操作系统**: Windows 10/11, Linux (Ubuntu 18.04+), macOS 10.14+
- **Python**: 3.8 或更高版本
- **内存**: 至少 512MB RAM
- **磁盘空间**: 至少 1GB 可用空间

### 网络要求
- **端口**: 5000 (可配置)
- **防火墙**: 允许 5000 端口访问
- **域名**: 可选，支持反向代理

## 快速部署

### 1. 下载项目
```bash
# 克隆仓库
git clone <repository-url>
cd Student-Club-Management-System

# 或者下载ZIP包并解压
unzip Student-Club-Management-System.zip
cd Student-Club-Management-System
```

### 2. 安装Python环境
```bash
# 检查Python版本
python --version
# 应该显示 Python 3.8.0 或更高版本

# 如果没有Python，请安装：
# Windows: 从 python.org 下载安装
# Ubuntu: sudo apt install python3 python3-pip
# macOS: brew install python3
```

### 3. 安装依赖
```bash
# 安装项目依赖
pip install -r requirements.txt

# 验证安装
pip list | grep -E "(Flask|werkzeug)"
```

### 4. 初始化数据库
```bash
# 运行服务器（会自动创建数据库）
python server.py
```

### 5. 访问系统
打开浏览器访问：`http://localhost:5000`

## 生产环境部署

### 使用Gunicorn (推荐)

#### 1. 安装Gunicorn
```bash
pip install gunicorn
```

#### 2. 创建WSGI入口文件
创建 `wsgi.py`:
```python
from server import app

if __name__ == "__main__":
    app.run()
```

#### 3. 启动Gunicorn
```bash
# 开发环境
gunicorn --bind 0.0.0.0:5000 wsgi:app

# 生产环境 (4个worker进程)
gunicorn --bind 0.0.0.0:5000 --workers 4 wsgi:app
```

### 使用Nginx反向代理

#### 1. 安装Nginx
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install nginx

# CentOS/RHEL
sudo yum install nginx

# macOS
brew install nginx
```

#### 2. 配置Nginx
创建 `/etc/nginx/sites-available/club-system`:
```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /static {
        alias /path/to/your/project/static;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

#### 3. 启用配置
```bash
# 创建符号链接
sudo ln -s /etc/nginx/sites-available/club-system /etc/nginx/sites-enabled/

# 测试配置
sudo nginx -t

# 重启Nginx
sudo systemctl restart nginx
```

### 使用Docker部署

#### 1. 创建Dockerfile
```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "server.py"]
```

#### 2. 创建docker-compose.yml
```yaml
version: '3.8'

services:
  club-system:
    build: .
    ports:
      - "5000:5000"
    volumes:
      - ./user_data:/app/user_data
      - ./society_system.db:/app/society_system.db
    environment:
      - FLASK_ENV=production
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - club-system
    restart: unless-stopped
```

#### 3. 构建和运行
```bash
# 构建镜像
docker-compose build

# 启动服务
docker-compose up -d

# 查看日志
docker-compose logs -f
```

## 配置管理

### 环境变量
创建 `.env` 文件：
```bash
# Flask配置
FLASK_ENV=production
FLASK_DEBUG=False

# 数据库配置
DATABASE_URL=sqlite:///society_system.db

# 服务器配置
HOST=0.0.0.0
PORT=5000

# 安全配置
SECRET_KEY=your-secret-key-here

# 邮件配置 (可选)
MAIL_SERVER=smtp.example.com
MAIL_PORT=587
MAIL_USERNAME=your-email@example.com
MAIL_PASSWORD=your-password
```

### 配置文件
修改 `server.py` 中的配置：
```python
import os

# 从环境变量读取配置
class Config:
    SECRET_KEY = os.environ.get('SECRET_KEY') or 'dev-secret-key'
    DATABASE_URL = os.environ.get('DATABASE_URL') or 'sqlite:///society_system.db'
    HOST = os.environ.get('HOST') or '127.0.0.1'
    PORT = int(os.environ.get('PORT') or 5000)
    DEBUG = os.environ.get('FLASK_DEBUG') or False
```

## 安全配置

### 1. HTTPS配置
```nginx
server {
    listen 443 ssl http2;
    server_name your-domain.com;

    ssl_certificate /path/to/your/certificate.crt;
    ssl_certificate_key /path/to/your/private.key;

    # SSL配置
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;

    location / {
        proxy_pass http://127.0.0.1:5000;
        # ... 其他配置
    }
}
```

### 2. 防火墙配置
```bash
# 只允许SSH和HTTP/HTTPS
sudo ufw allow ssh
sudo ufw allow 80
sudo ufw allow 443
sudo ufw --force enable
```

### 3. 文件权限
```bash
# 设置正确的文件权限
chown -R www-data:www-data /path/to/your/app
chmod -R 755 /path/to/your/app
chmod 600 /path/to/your/app/.env
```

## 监控和日志

### 应用日志
```python
import logging
from logging.handlers import RotatingFileHandler

# 配置日志
handler = RotatingFileHandler('app.log', maxBytes=10000000, backupCount=5)
handler.setLevel(logging.INFO)
app.logger.addHandler(handler)
app.logger.setLevel(logging.INFO)
```

### 系统监控
```bash
# 安装监控工具
pip install gunicorn psutil

# 查看进程状态
ps aux | grep gunicorn

# 查看系统资源
top -p $(pgrep gunicorn | tr '\n' ',' | sed 's/,$//')
```

### 日志轮转
```bash
# 使用logrotate
cat > /etc/logrotate.d/club-system << EOF
/path/to/your/app/app.log {
    daily
    rotate 30
    compress
    missingok
    notifempty
    create 644 www-data www-data
    postrotate
        systemctl reload club-system
    endscript
}
EOF
```

## 备份策略

### 数据库备份
```bash
#!/bin/bash
# backup.sh

BACKUP_DIR="/path/to/backups"
DATE=$(date +%Y%m%d_%H%M%S)
DB_FILE="/path/to/your/app/society_system.db"

# 创建备份目录
mkdir -p $BACKUP_DIR

# 备份数据库
cp $DB_FILE $BACKUP_DIR/society_system_$DATE.db

# 备份用户数据
tar -czf $BACKUP_DIR/user_data_$DATE.tar.gz /path/to/your/app/user_data

# 清理30天前的备份
find $BACKUP_DIR -name "*.db" -mtime +30 -delete
find $BACKUP_DIR -name "*.tar.gz" -mtime +30 -delete

echo "Backup completed: $DATE"
```

### 定时备份
```bash
# 添加到crontab (每日凌晨2点备份)
0 2 * * * /path/to/backup.sh
```

## 性能优化

### Gunicorn调优
```bash
# 根据CPU核心数调整worker数量
# workers = (CPU核心数 * 2) + 1

gunicorn --bind 0.0.0.0:5000 \
         --workers 5 \
         --worker-class gthread \
         --threads 2 \
         --max-requests 1000 \
         --max-requests-jitter 50 \
         wsgi:app
```

### Nginx调优
```nginx
# 优化配置
worker_processes auto;
worker_connections 1024;

# 静态文件缓存
location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}

# Gzip压缩
gzip on;
gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
```

### 数据库优化
```sql
-- 创建索引
CREATE INDEX idx_news_publish_date ON news(publish_date);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_sessions_token ON sessions(token);

-- 定期维护
VACUUM;
REINDEX;
```

## 故障排除

### 常见问题

#### 端口被占用
```bash
# 查看端口占用
netstat -tulpn | grep :5000

# 杀死进程
kill -9 <PID>
```

#### 数据库锁定
```bash
# 检查数据库连接
lsof society_system.db

# 修复数据库
sqlite3 society_system.db ".recover"
```

#### 内存不足
```bash
# 查看内存使用
free -h

# 增加交换空间
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

### 日志分析
```bash
# 查看错误日志
tail -f app.log | grep ERROR

# 统计HTTP状态码
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -nr
```

## 更新部署

### 零停机更新
```bash
# 1. 备份当前版本
cp -r /path/to/app /path/to/app_backup

# 2. 下载新版本
git pull origin main

# 3. 安装新依赖
pip install -r requirements.txt

# 4. 重启服务
sudo systemctl reload club-system

# 5. 验证服务
curl http://localhost:5000/api/health

# 6. 清理备份 (确认无误后)
rm -rf /path/to/app_backup
```

## 扩展部署

### 负载均衡
```nginx
upstream club_backend {
    server 127.0.0.1:5000;
    server 127.0.0.1:5001;
    server 127.0.0.1:5002;
}

server {
    listen 80;
    location / {
        proxy_pass http://club_backend;
    }
}
```

### CDN集成
- 静态资源部署到CDN
- 配置CORS
- 更新资源URL

### 监控集成
- 集成Prometheus/Grafana
- 设置告警规则
- 性能监控面板