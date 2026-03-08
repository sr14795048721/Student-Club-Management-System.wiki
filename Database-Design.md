# 数据库设计文档

## 概述

社团管理系统使用SQLite数据库存储所有数据。数据库文件为`society_system.db`，位于项目根目录。

## 数据库架构

### 核心表关系

```
users (用户表)
├── sessions (会话表) - 1:N
├── news (新闻表) - 1:N (作为作者)
├── user_data (用户数据) - 1:1
└── page_views (页面访问) - 1:N

news (新闻表)
└── page_views (页面访问) - 1:N
```

## 表结构详解

### users (用户表)

存储系统所有用户信息。

| 字段名 | 类型 | 约束 | 说明 |
|--------|------|------|------|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT | 用户ID |
| username | TEXT | UNIQUE NOT NULL | 用户名 |
| password | TEXT | NOT NULL | 密码哈希 |
| email | TEXT | UNIQUE NOT NULL | 邮箱地址 |
| name | TEXT | NOT NULL | 真实姓名 |
| role | TEXT | NOT NULL | 用户角色 (admin/teacher/student) |
| phone | TEXT | - | 手机号码 |
| status | TEXT | DEFAULT 'active' | 账户状态 (active/inactive) |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 |

**索引：**
- username (唯一索引)
- email (唯一索引)
- role (普通索引)

**约束：**
- role 必须是 'admin', 'teacher', 'student' 中的一个
- status 必须是 'active', 'inactive' 中的一个

### sessions (会话表)

存储用户登录会话信息。

| 字段名 | 类型 | 约束 | 说明 |
|--------|------|------|------|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT | 会话ID |
| user_id | INTEGER | NOT NULL | 用户ID |
| token | TEXT | UNIQUE NOT NULL | 会话令牌 |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| expires_at | TIMESTAMP | NOT NULL | 过期时间 |

**索引：**
- token (唯一索引)
- user_id (普通索引)
- expires_at (普通索引)

**外键：**
- user_id -> users.id (CASCADE DELETE)

### news (新闻表)

存储新闻资讯信息。

| 字段名 | 类型 | 约束 | 说明 |
|--------|------|------|------|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT | 新闻ID |
| title | TEXT | NOT NULL | 新闻标题 |
| content | TEXT | NOT NULL | 新闻内容 |
| cover_image | TEXT | - | 封面图片路径 |
| author_id | INTEGER | NOT NULL | 作者ID |
| publish_date | TEXT | NOT NULL | 发布时间 |
| views | INTEGER | DEFAULT 0 | 浏览量 |
| status | TEXT | DEFAULT 'published' | 状态 (published/draft) |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 更新时间 |

**索引：**
- author_id (普通索引)
- publish_date (普通索引)
- status (普通索引)

**外键：**
- author_id -> users.id (CASCADE DELETE)

### page_views (页面访问表)

记录页面访问统计信息。

| 字段名 | 类型 | 约束 | 说明 |
|--------|------|------|------|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT | 访问ID |
| page | TEXT | NOT NULL | 页面路径 |
| visitor_id | TEXT | NOT NULL | 访客标识 |
| ip_address | TEXT | - | IP地址 |
| user_agent | TEXT | - | 用户代理 |
| visited_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 访问时间 |

**索引：**
- page (普通索引)
- visitor_id (普通索引)
- visited_at (普通索引)

## 数据关系

### 一对多关系
- users -> sessions: 一个用户可以有多个会话
- users -> news: 一个用户可以发布多条新闻
- news -> page_views: 一条新闻可以被多次访问

### 一对一关系
- users -> user_data: 一个用户有一份个人数据

## 数据完整性

### 外键约束
- sessions.user_id -> users.id
- news.author_id -> users.id

### 数据验证
- 用户名和邮箱唯一性
- 会话令牌唯一性
- 角色和状态枚举值检查

## 索引策略

### 主要查询模式
1. 用户登录：username/email + password
2. 会话验证：token + expires_at
3. 新闻列表：publish_date + status
4. 用户列表：role + status
5. 统计查询：created_at, visited_at

### 索引设计
- 唯一索引：username, email, token
- 复合索引：(role, status), (publish_date, status)
- 时间索引：created_at, updated_at, visited_at, expires_at

## 数据迁移

### 版本控制
数据库结构变更通过迁移脚本管理：

```python
def migrate_v1_to_v2():
    """添加新字段示例"""
    conn = sqlite3.connect(DB_PATH)
    c = conn.cursor()

    # 添加新字段
    c.execute("ALTER TABLE users ADD COLUMN avatar TEXT")

    # 创建新表
    c.execute('''CREATE TABLE IF NOT EXISTS activities (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        title TEXT NOT NULL,
        description TEXT,
        start_date TEXT,
        end_date TEXT,
        organizer_id INTEGER,
        FOREIGN KEY (organizer_id) REFERENCES users(id)
    )''')

    conn.commit()
    conn.close()
```

## 备份策略

### 自动备份
- 每日备份数据库文件
- 保留最近7天的备份
- 备份文件命名：`society_system_YYYYMMDD.db`

### 备份脚本
```bash
#!/bin/bash
# 数据库备份脚本
DB_FILE="society_system.db"
BACKUP_DIR="backups"
DATE=$(date +%Y%m%d)

mkdir -p $BACKUP_DIR
cp $DB_FILE $BACKUP_DIR/society_system_$DATE.db

# 清理旧备份
find $BACKUP_DIR -name "society_system_*.db" -mtime +7 -delete
```

## 性能优化

### 查询优化
1. 使用适当的索引
2. 避免SELECT *
3. 使用分页查询
4. 合理使用JOIN

### 示例优化查询
```sql
-- 优化前
SELECT * FROM news ORDER BY created_at DESC LIMIT 10;

-- 优化后（假设有publish_date索引）
SELECT id, title, cover_image, author_id, publish_date, views
FROM news
WHERE status = 'published'
ORDER BY publish_date DESC
LIMIT 10;
```

## 监控和维护

### 数据库大小监控
```sql
-- 查看表大小
SELECT name, SUM(pgsize) as size
FROM dbstat
GROUP BY name
ORDER BY size DESC;
```

### 定期维护
- 清理过期会话
- 删除无效数据
- 重新索引
- 压缩数据库

### 清理脚本
```sql
-- 清理过期会话
DELETE FROM sessions WHERE expires_at < datetime('now');

-- 清理旧的页面访问记录（保留最近30天）
DELETE FROM page_views WHERE visited_at < datetime('now', '-30 days');

-- 重新索引
REINDEX;
VACUUM;
```

## 安全考虑

### 数据加密
- 密码使用werkzeug.security生成哈希
- 敏感数据不以明文存储

### 访问控制
- 数据库文件权限限制
- 防止SQL注入（使用参数化查询）
- 定期安全审计

## 扩展性设计

### 分表策略
当数据量增大时，可以考虑：
- 新闻表按年份分表
- 访问日志按月分表
- 用户数据分库

### 读写分离
未来可以升级到PostgreSQL或MySQL，支持读写分离架构。

## 故障恢复

### 数据恢复流程
1. 停止应用服务
2. 从备份恢复数据库文件
3. 验证数据完整性
4. 重启应用服务

### 应急预案
- 多份备份存储
- 异地备份
- 定期恢复测试