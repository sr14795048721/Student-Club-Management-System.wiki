# 社团管理系统开发者文档

## 项目概述

社团管理系统是一个基于Flask + SQLite的现代化Web应用程序，采用前后端分离架构，为学校社团提供全面的管理解决方案。

## 技术栈

### 后端
- **Python 3.8+**
- **Flask 2.0+** - Web框架
- **SQLite 3** - 数据库
- **Flask-CORS** - 跨域支持

### 前端
- **HTML5/CSS3/JavaScript** - 基础技术
- **Bootstrap 3.3.7** - UI框架
- **jQuery 3.6.0** - JavaScript库
- **Slick Carousel** - 轮播组件
- **Font Awesome 6.0** - 图标库
- **Animate.css** - 动画效果

## 项目结构

```
Student-Club-Management-System/
├── server.py                 # Flask后端主文件
├── index.html               # 首页HTML
├── requirements.txt         # Python依赖
├── README.md                # 项目说明
├── image/                   # 静态图片资源
├── news/                    # 新闻相关页面
├── page/                    # 前端页面文件
│   ├── api-client.js       # API客户端
│   ├── auth-check.js       # 认证检查
│   ├── backend.js          # 后端接口
│   └── user-data-api.js    # 用户数据API
├── user_data/              # 用户数据存储
└── log_system/             # 登录系统
```

## 数据库设计

### 用户表 (users)
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    password TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    role TEXT NOT NULL,  -- 'admin', 'teacher', 'student'
    phone TEXT,
    status TEXT DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 会话表 (sessions)
```sql
CREATE TABLE sessions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    token TEXT UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 新闻表 (news)
```sql
CREATE TABLE news (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    cover_image TEXT,
    author_id INTEGER NOT NULL,
    publish_date TEXT NOT NULL,
    views INTEGER DEFAULT 0,
    status TEXT DEFAULT 'published',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id) REFERENCES users(id)
);
```

### 页面访问表 (page_views)
```sql
CREATE TABLE page_views (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    page TEXT NOT NULL,
    visitor_id TEXT NOT NULL,
    ip_address TEXT,
    user_agent TEXT,
    visited_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## API接口文档

### 认证相关

#### POST /api/register
用户注册接口

**请求参数：**
```json
{
    "username": "string",
    "password": "string",
    "email": "string",
    "name": "string",
    "phone": "string"
}
```

**响应：**
```json
{
    "success": true,
    "message": "注册成功"
}
```

#### POST /api/login
用户登录接口

**请求参数：**
```json
{
    "username": "string",  // 用户名或邮箱
    "password": "string"
}
```

**响应：**
```json
{
    "success": true,
    "user": {
        "id": 1,
        "username": "admin",
        "name": "系统管理员",
        "role": "admin",
        "email": "admin@system.com"
    },
    "token": "session_token"
}
```

#### POST /api/logout
用户登出接口

**请求头：**
```
Authorization: session_token
```

**响应：**
```json
{
    "success": true,
    "message": "登出成功"
}
```

#### GET /api/check-session
检查会话状态

**请求头：**
```
Authorization: session_token
```

**响应：**
```json
{
    "user": {
        "id": 1,
        "username": "admin",
        "name": "系统管理员",
        "role": "admin",
        "email": "admin@system.com"
    }
}
```

### 用户管理

#### GET /api/users
获取用户列表（管理员权限）

**请求头：**
```
Authorization: session_token
```

**响应：**
```json
{
    "users": [
        {
            "id": 1,
            "username": "admin",
            "name": "系统管理员",
            "role": "admin",
            "email": "admin@system.com",
            "status": "active",
            "created_at": "2024-01-01T00:00:00"
        }
    ]
}
```

#### GET /api/user/{id}/data
获取用户数据

**请求头：**
```
Authorization: session_token
```

**响应：**
```json
{
    "profile": {...},
    "clubs": [...],
    "activities": [...]
}
```

#### POST /api/user/{id}/data
保存用户数据

**请求头：**
```
Authorization: session_token
```

**请求参数：**
```json
{
    "type": "profile|clubs|activities",
    "data": {...}
}
```

### 新闻管理

#### GET /api/news
获取新闻列表

**查询参数：**
- `page`: 页码（默认1）
- `limit`: 每页数量（默认10）

**响应：**
```json
{
    "news": [
        {
            "id": 1,
            "title": "新闻标题",
            "content": "新闻内容",
            "cover_image": "image_url",
            "author": "作者名",
            "publish_date": "2024-01-01",
            "views": 100,
            "created_at": "2024-01-01T00:00:00"
        }
    ],
    "total": 50,
    "page": 1,
    "pages": 5
}
```

#### POST /api/news
发布新闻（管理员权限）

**请求头：**
```
Authorization: session_token
```

**请求参数：**
```json
{
    "title": "新闻标题",
    "content": "新闻内容",
    "cover_image": "image_url",
    "publish_date": "2024-01-01"
}
```

#### PUT /api/news/{id}
更新新闻

#### DELETE /api/news/{id}
删除新闻

## 前端架构

### 文件组织
- `page/api-client.js` - API请求封装
- `page/auth-check.js` - 登录状态检查
- `page/backend.js` - 后端接口调用
- `page/user-data-api.js` - 用户数据管理

### 页面路由
- `/` - 首页
- `/login` - 登录页
- `/register` - 注册页
- `/page/user_system/admin/` - 管理员页面
- `/page/user_system/teacher/` - 教师页面
- `/page/user_system/student/` - 学生页面

## 部署指南

### 环境要求
- Python 3.8+
- pip

### 安装步骤
1. 克隆项目
```bash
git clone <repository-url>
cd Student-Club-Management-System
```

2. 安装依赖
```bash
pip install -r requirements.txt
```

3. 运行服务器
```bash
python server.py
```

4. 访问系统
```
http://localhost:5000
```

### 生产部署
- 使用WSGI服务器（如Gunicorn）
- 配置反向代理（如Nginx）
- 设置环境变量
- 数据库备份策略

## 开发指南

### 代码规范
- 使用PEP 8 Python代码规范
- 使用有意义的变量和函数名
- 添加必要的注释
- 编写单元测试

### 提交规范
- 使用清晰的提交信息
- 功能分支开发
- Code Review流程

### 测试
- 单元测试
- API测试
- 端到端测试

## 常见问题

### 数据库连接问题
检查SQLite数据库文件权限，确保应用程序有读写权限。

### 会话过期问题
检查服务器时间设置，确保会话过期时间配置正确。

### 跨域问题
确保Flask-CORS配置正确，允许必要的域名访问。

## 贡献指南

1. Fork项目
2. 创建功能分支
3. 提交更改
4. 发起Pull Request

## 许可证

本项目采用MIT许可证。