# API参考文档

## 概述

社团管理系统提供RESTful API接口，支持用户管理、新闻管理、活动管理等功能。所有API请求都需要进行身份认证。

## 认证方式

### Bearer Token认证
在请求头中包含Authorization字段：
```
Authorization: your_session_token
```

### 会话管理
- 登录后获取token
- token有效期2小时
- token过期需要重新登录

## 响应格式

### 成功响应
```json
{
    "success": true,
    "data": {...},
    "message": "操作成功"
}
```

### 错误响应
```json
{
    "success": false,
    "error": "ERROR_CODE",
    "message": "错误描述",
    "code": 400
}
```

## 用户管理API

### 注册用户
```
POST /api/register
```

**请求体：**
```json
{
    "username": "string (必需)",
    "password": "string (必需)",
    "email": "string (必需)",
    "name": "string (可选)",
    "phone": "string (可选)"
}
```

**响应：**
```json
{
    "success": true,
    "message": "注册成功"
}
```

**错误码：**
- `400`: 缺少必要字段
- `400`: 用户名或邮箱已存在

### 用户登录
```
POST /api/login
```

**请求体：**
```json
{
    "username": "string (用户名或邮箱)",
    "password": "string"
}
```

**响应：**
```json
{
    "success": true,
    "user": {
        "id": "integer",
        "username": "string",
        "name": "string",
        "role": "string",
        "email": "string"
    },
    "token": "string"
}
```

**错误码：**
- `401`: 用户名或密码错误
- `403`: 账户已被禁用

### 用户登出
```
POST /api/logout
```

**请求头：**
```
Authorization: token
```

**响应：**
```json
{
    "success": true,
    "message": "登出成功"
}
```

### 检查会话
```
GET /api/check-session
```

**请求头：**
```
Authorization: token
```

**响应：**
```json
{
    "user": {
        "id": "integer",
        "username": "string",
        "name": "string",
        "role": "string",
        "email": "string"
    }
}
```

**错误码：**
- `401`: 会话超时或已过期

### 获取用户列表
```
GET /api/users
```

**权限：** 管理员

**查询参数：**
- `role`: 过滤用户角色
- `status`: 过滤用户状态
- `page`: 页码 (默认1)
- `limit`: 每页数量 (默认20)

**响应：**
```json
{
    "users": [
        {
            "id": "integer",
            "username": "string",
            "name": "string",
            "role": "string",
            "email": "string",
            "phone": "string",
            "status": "string",
            "created_at": "string"
        }
    ],
    "total": "integer",
    "page": "integer",
    "pages": "integer"
}
```

### 更新用户信息
```
PUT /api/users/{user_id}
```

**权限：** 管理员或本人

**请求体：**
```json
{
    "name": "string",
    "email": "string",
    "phone": "string",
    "status": "string"
}
```

### 删除用户
```
DELETE /api/users/{user_id}
```

**权限：** 管理员

## 新闻管理API

### 获取新闻列表
```
GET /api/news
```

**查询参数：**
- `page`: 页码 (默认1)
- `limit`: 每页数量 (默认10)
- `status`: 新闻状态 (published/draft)
- `author_id`: 作者ID

**响应：**
```json
{
    "news": [
        {
            "id": "integer",
            "title": "string",
            "content": "string",
            "cover_image": "string",
            "author": "string",
            "author_id": "integer",
            "publish_date": "string",
            "views": "integer",
            "status": "string",
            "created_at": "string",
            "updated_at": "string"
        }
    ],
    "total": "integer",
    "page": "integer",
    "pages": "integer"
}
```

### 获取新闻详情
```
GET /api/news/{news_id}
```

**响应：**
```json
{
    "id": "integer",
    "title": "string",
    "content": "string",
    "cover_image": "string",
    "author": "string",
    "author_id": "integer",
    "publish_date": "string",
    "views": "integer",
    "status": "string",
    "created_at": "string",
    "updated_at": "string"
}
```

### 发布新闻
```
POST /api/news
```

**权限：** 管理员

**请求体：**
```json
{
    "title": "string (必需)",
    "content": "string (必需)",
    "cover_image": "string (可选)",
    "publish_date": "string (可选，格式: YYYY-MM-DD)"
}
```

### 更新新闻
```
PUT /api/news/{news_id}
```

**权限：** 管理员或作者

**请求体：**
```json
{
    "title": "string",
    "content": "string",
    "cover_image": "string",
    "publish_date": "string",
    "status": "string"
}
```

### 删除新闻
```
DELETE /api/news/{news_id}
```

**权限：** 管理员或作者

## 用户数据API

### 获取用户数据
```
GET /api/user/{user_id}/data
```

**权限：** 本人或管理员

**查询参数：**
- `type`: 数据类型 (profile/clubs/activities)

**响应：**
```json
{
    "profile": {...},
    "clubs": [...],
    "activities": [...]
}
```

### 保存用户数据
```
POST /api/user/{user_id}/data
```

**权限：** 本人或管理员

**请求体：**
```json
{
    "type": "string (必需)",
    "data": "object (必需)"
}
```

## 统计数据API

### 获取系统统计
```
GET /api/statistics
```

**权限：** 管理员

**响应：**
```json
{
    "users": {
        "total": "integer",
        "active": "integer",
        "by_role": {...}
    },
    "news": {
        "total": "integer",
        "published": "integer",
        "total_views": "integer"
    },
    "activities": {
        "total": "integer",
        "upcoming": "integer"
    }
}
```

## 文件上传API

### 上传图片
```
POST /api/upload/image
```

**权限：** 登录用户

**请求：**
- Content-Type: multipart/form-data
- 文件字段: image

**支持格式：** jpg, png, gif

**响应：**
```json
{
    "success": true,
    "url": "string",
    "filename": "string"
}
```

## 错误码说明

| 错误码 | HTTP状态码 | 说明 |
|--------|------------|------|
| SESSION_TIMEOUT | 401 | 会话超时 |
| SESSION_EXPIRED | 401 | 会话已过期 |
| INVALID_TOKEN | 401 | 无效的token |
| PERMISSION_DENIED | 403 | 权限不足 |
| USER_NOT_FOUND | 404 | 用户不存在 |
| NEWS_NOT_FOUND | 404 | 新闻不存在 |
| VALIDATION_ERROR | 400 | 数据验证错误 |
| DUPLICATE_ERROR | 400 | 数据重复 |
| SERVER_ERROR | 500 | 服务器内部错误 |

## SDK示例

### JavaScript SDK
```javascript
class ClubSystemAPI {
    constructor(baseURL = '/api') {
        this.baseURL = baseURL;
        this.token = localStorage.getItem('token');
    }

    async request(endpoint, options = {}) {
        const url = `${this.baseURL}${endpoint}`;
        const config = {
            headers: {
                'Content-Type': 'application/json',
                ...options.headers
            },
            ...options
        };

        if (this.token) {
            config.headers.Authorization = this.token;
        }

        const response = await fetch(url, config);
        const data = await response.json();

        if (!response.ok) {
            throw new Error(data.message || 'API request failed');
        }

        return data;
    }

    // 用户相关方法
    async login(username, password) {
        const data = await this.request('/login', {
            method: 'POST',
            body: JSON.stringify({ username, password })
        });
        this.token = data.token;
        localStorage.setItem('token', this.token);
        return data;
    }

    async getCurrentUser() {
        return this.request('/check-session');
    }

    // 新闻相关方法
    async getNews(page = 1, limit = 10) {
        return this.request(`/news?page=${page}&limit=${limit}`);
    }

    async createNews(newsData) {
        return this.request('/news', {
            method: 'POST',
            body: JSON.stringify(newsData)
        });
    }
}
```

### Python SDK
```python
import requests
from typing import Optional, Dict, Any

class ClubSystemClient:
    def __init__(self, base_url: str = "http://localhost:5000/api"):
        self.base_url = base_url
        self.session = requests.Session()
        self.token: Optional[str] = None

    def set_token(self, token: str):
        self.token = token
        self.session.headers.update({"Authorization": token})

    def _request(self, method: str, endpoint: str, **kwargs) -> Dict[str, Any]:
        url = f"{self.base_url}{endpoint}"
        response = self.session.request(method, url, **kwargs)
        response.raise_for_status()
        return response.json()

    # 认证方法
    def login(self, username: str, password: str) -> Dict[str, Any]:
        data = self._request("POST", "/login", json={
            "username": username,
            "password": password
        })
        self.set_token(data["token"])
        return data

    def check_session(self) -> Dict[str, Any]:
        return self._request("GET", "/check-session")

    # 新闻方法
    def get_news(self, page: int = 1, limit: int = 10) -> Dict[str, Any]:
        return self._request("GET", f"/news?page={page}&limit={limit}")

    def create_news(self, title: str, content: str, **kwargs) -> Dict[str, Any]:
        data = {"title": title, "content": content, **kwargs}
        return self._request("POST", "/news", json=data)
```