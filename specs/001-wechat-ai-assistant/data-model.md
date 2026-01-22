# Data Model: 微信AI智能助手

**Feature**: 001-wechat-ai-assistant
**Date**: 2026-01-22
**Phase**: Phase 1 - 数据模型设计

## 概述

本文档定义微信AI智能助手的核心数据实体、属性、关系和验证规则。基于JSON文件存储，按私聊和群聊会话隔离数据。

---

## 核心实体

### 1. Conversation（对话）

表示用户或群聊与机器人之间的完整对话会话。

**文件位置**: `data/conversations/{session_id}.json`

**数据结构**:
```json
{
  "session_id": "private_wxid_abc123",
  "type": "private",
  "participant_id": "wxid_abc123",
  "participant_name": "张三",
  "created_at": "2026-01-22T10:00:00",
  "updated_at": "2026-01-22T15:30:00",
  "last_activity": "2026-01-22T15:30:00",
  "messages": [
    {
      "message_id": "msg_001",
      "role": "user",
      "content": "你好",
      "timestamp": "2026-01-22T15:28:00",
      "tokens": 2,
      "sender": "wxid_abc123"
    }
  ],
  "message_count": 5,
  "total_tokens": 120,
  "metadata": {
    "daily_message_count": 10,
    "daily_cost": 0.05
  }
}
```

**字段说明**:

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| session_id | string | ✅ | 会话唯一标识，格式：`{type}_{participant_id}` |
| type | string | ✅ | 会话类型：`private`（私聊）或`group`（群聊） |
| participant_id | string | ✅ | 参与者ID（私聊为微信ID，群聊为群ID） |
| participant_name | string | ❌ | 参与者昵称（可选，便于查看） |
| created_at | datetime | ✅ | 会话创建时间（第一条消息时间） |
| updated_at | datetime | ✅ | 最后更新时间（最后消息时间） |
| last_activity | datetime | ✅ | 最后活动时间（用于会话过期判断） |
| messages | array | ✅ | 消息列表（见Message实体） |
| message_count | int | ✅ | 消息总数 |
| total_tokens | int | ✅ | 累计token消耗 |
| metadata | object | ❌ | 元数据（每日统计等） |

**验证规则**:
- `session_id` 必须唯一
- `type` 必须是 `private` 或 `group`
- `message_count` = `messages.length`
- `messages` 列表按时间升序排列

**生命周期**:
1. **创建**: 收到第一条消息时创建会话文件
2. **更新**: 每次收发消息时更新 `updated_at`、`messages`、`message_count`、`total_tokens`
3. **过期**: 超过1小时（3600秒）无活动，会话过期（下次消息重新创建上下文）
4. **清理**: 30天未活动的会话文件自动删除（启动时和每日凌晨3点）

---

### 2. Message（消息）

表示对话中的单次消息交换。

**数据结构**（嵌入在Conversation.messages中）:
```json
{
  "message_id": "msg_002",
  "role": "assistant",
  "content": "你好！我是AI助手，有什么可以帮助你的？",
  "timestamp": "2026-01-22T15:28:02",
  "tokens": 15,
  "sender": "bot",
  "model": "deepseek-chat",
  "is_sensitive": false
}
```

**字段说明**:

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| message_id | string | ✅ | 消息唯一标识，格式：`msg_{timestamp}_{random}` |
| role | string | ✅ | 消息角色：`user`（用户）或`assistant`（AI助手） |
| content | string | ✅ | 消息内容（文本） |
| timestamp | datetime | ✅ | 消息时间戳（ISO 8601格式） |
| tokens | int | ✅ | 消息token数（估算值） |
| sender | string | ❌ | 发送者ID（群聊消息必需，私聊可省略） |
| model | string | ❌ | AI模型名称（仅assistant消息） |
| is_sensitive | boolean | ❌ | 是否包含敏感内容（默认false） |

**验证规则**:
- `role` 必须是 `user` 或 `assistant`
- `content` 非空
- `timestamp` 格式正确（ISO 8601）
- `tokens` >= 0
- 群聊消息必须有 `sender` 字段
- `assistant` 消息建议有 `model` 字段

**Token估算**:
```python
def estimate_tokens(text: str) -> int:
    """
    估算中文字符的token数
    中文约1字符 = 0.3 token
    英文约1单词 = 1 token
    """
    chinese_chars = len([c for c in text if '\u4e00' <= c <= '\u9fff'])
    other_chars = len(text) - chinese_chars
    return int(chinese_chars * 0.3 + other_chars * 0.25)
```

---

### 3. Configuration（配置）

系统配置文件，定义AI模型、行为规则、存储路径等。

**文件位置**: `config/config.json`

**完整配置结构**:
```json
{
  "ai_model": {
    "provider": "deepseek",
    "deepseek_api_key": "sk-abc123",
    "claude_api_key": "sk-ant-def456",
    "model": "deepseek-chat",
    "temperature": 0.7,
    "max_tokens": 1000,
    "system_prompt": "你是基于AI的微信智能助手"
  },
  "wechat": {
    "login_timeout": 60,
    "heartbeat_interval": 300,
    "auto_relogin": true
  },
  "auto_reply": {
    "enabled": true,
    "delay_min": 1.0,
    "delay_max": 3.0,
    "work_hours": {
      "enabled": false,
      "start": "08:00",
      "end": "22:00"
    }
  },
  "rate_limit": {
    "max_messages_per_minute": 20,
    "burst_size": 20
  },
  "conversation": {
    "context_max_tokens": 1000,
    "context_rounds": 5,
    "session_expire_seconds": 3600,
    "retention_days": 30
  },
  "groups": {
    "whitelist": [
      "测试群",
      "AI学习群"
    ],
    "blacklist": [],
    "trigger_keywords": []
  },
  "users": {
    "ignore_list": [
      "wxid_blocked_user"
    ]
  },
  "safety": {
    "content_filter_enabled": true,
    "sensitive_keywords_file": "config/sensitive_keywords.txt",
    "audit_log_enabled": true
  },
  "storage": {
    "conversations_dir": "data/conversations",
    "logs_dir": "data/logs",
    "stats_dir": "data/stats"
  },
  "logging": {
    "level": "INFO",
    "file": "data/logs/bot.log",
    "max_bytes": 10485760,
    "backup_count": 5
  }
}
```

**配置段说明**:

#### ai_model（AI模型配置）
| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| provider | string | ✅ | - | 模型提供商：`deepseek`或`claude` |
| deepseek_api_key | string | ✅ | - | DeepSeek API密钥 |
| claude_api_key | string | ❌ | - | Claude API密钥（可选） |
| model | string | ✅ | - | 模型名称（如`deepseek-chat`） |
| temperature | float | ❌ | 0.7 | 温度参数（0.0-1.0） |
| max_tokens | int | ❌ | 1000 | 最大token数 |
| system_prompt | string | ❌ | 默认提示词 | 系统提示词 |

#### wechat（微信配置）
| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| login_timeout | int | ❌ | 60 | 登录超时（秒） |
| heartbeat_interval | int | ❌ | 300 | 心跳间隔（秒） |
| auto_relogin | boolean | ❌ | true | 自动重新登录 |

#### auto_reply（自动回复配置）
| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| enabled | boolean | ✅ | - | 是否启用自动回复 |
| delay_min | float | ❌ | 1.0 | 最小延迟（秒） |
| delay_max | float | ❌ | 3.0 | 最大延迟（秒） |
| work_hours.enabled | boolean | ❌ | false | 是否启用工作时间限制 |
| work_hours.start | string | ❌ | "08:00" | 工作开始时间（HH:MM） |
| work_hours.end | string | ❌ | "22:00" | 工作结束时间（HH:MM） |

#### rate_limit（频率限制配置）
| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| max_messages_per_minute | int | ✅ | 20 | 每分钟最大消息数 |
| burst_size | int | ❌ | 20 | 令牌桶容量 |

#### conversation（对话配置）
| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| context_max_tokens | int | ✅ | 1000 | 上下文窗口token限制 |
| context_rounds | int | ❌ | 5 | 保留对话轮数 |
| session_expire_seconds | int | ✅ | 3600 | 会话过期时间（秒） |
| retention_days | int | ✅ | 30 | 对话保留天数 |

#### groups（群聊配置）
| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| whitelist | array | ❌ | [] | 群聊白名单（群名） |
| blacklist | array | ❌ | [] | 群聊黑名单（群名） |
| trigger_keywords | array | ❌ | [] | 触发关键词（可选） |

#### users（用户配置）
| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| ignore_list | array | ❌ | [] | 忽略用户列表（微信ID） |

#### safety（安全配置）
| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| content_filter_enabled | boolean | ✅ | true | 是否启用内容过滤 |
| sensitive_keywords_file | string | ❌ | - | 敏感词文件路径 |
| audit_log_enabled | boolean | ✅ | true | 是否启用审计日志 |

#### storage（存储配置）
| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| conversations_dir | string | ✅ | - | 对话存储目录 |
| logs_dir | string | ✅ | - | 日志目录 |
| stats_dir | string | ✅ | - | 统计数据目录 |

#### logging（日志配置）
| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| level | string | ❌ | "INFO" | 日志级别：`INFO`或`ERROR` |
| file | string | ✅ | - | 日志文件路径 |
| max_bytes | int | ❌ | 10485760 | 单文件最大字节数（10MB） |
| backup_count | int | ❌ | 5 | 保留备份文件数 |

**配置加载**:
```python
import json
from pathlib import Path

def load_config(config_path: str = "config/config.json") -> dict:
    """加载配置文件"""
    with open(config_path, 'r', encoding='utf-8') as f:
        config = json.load(f)

    # 验证必填字段
    required_fields = [
        'ai_model.provider',
        'ai_model.deepseek_api_key',
        'auto_reply.enabled',
        'rate_limit.max_messages_per_minute',
        'conversation.session_expire_seconds',
        'conversation.retention_days',
        'storage.conversations_dir',
        'storage.logs_dir'
    ]

    for field in required_fields:
        keys = field.split('.')
        value = config
        for key in keys:
            value = value.get(key)
            if value is None:
                raise ValueError(f"Missing required config field: {field}")

    return config
```

---

### 4. DailyStats（每日统计）

每日使用统计，用于成本监控和分析。

**文件位置**: `data/stats/daily_stats_YYYY-MM-DD.json`

**数据结构**:
```json
{
  "date": "2026-01-22",
  "total_messages": 85,
  "private_messages": 62,
  "group_messages": 23,
  "total_tokens": 12450,
  "total_cost": 0.12,
  "sensitive_content_count": 3,
  "api_calls": {
    "deepseek": 80,
    "claude": 5
  },
  "errors": {
    "rate_limit_errors": 2,
    "api_errors": 1,
    "login_errors": 0
  },
  "top_users": [
    {
      "user_id": "wxid_user1",
      "message_count": 25
    },
    {
      "user_id": "wxid_user2",
      "message_count": 18
    }
  ],
  "top_groups": [
    {
      "group_id": "wxid_group1",
      "message_count": 15
    }
  ]
}
```

**字段说明**:

| 字段 | 类型 | 说明 |
|------|------|------|
| date | string | 统计日期（YYYY-MM-DD） |
| total_messages | int | 总消息数 |
| private_messages | int | 私聊消息数 |
| group_messages | int | 群聊消息数 |
| total_tokens | int | 总token消耗 |
| total_cost | float | 总成本（人民币元） |
| sensitive_content_count | int | 敏感内容检测次数 |
| api_calls | object | 各AI模型调用次数 |
| errors | object | 错误统计 |
| top_users | array | 活跃用户TOP5 |
| top_groups | array | 活跃群聊TOP5 |

**生成时机**:
- 每日凌晨3点生成前一日的统计
- 程序启动时生成最新统计（如果不存在）

---

### 5. SensitiveKeywords（敏感词库）

敏感关键词列表，用于内容安全过滤。

**文件位置**: `config/sensitive_keywords.txt`

**文件格式**:
```text
# 敏感词库（每行一个关键词）
# 分类：色情、赌博、毒品

# 色情类
色情
淫秽
裸聊
性交

# 赌博类
赌博
博彩
赌球
六合彩
老虎机

# 毒品类
毒品
大麻
海洛因
冰毒
摇头丸
```

**加载规则**:
- 每行一个关键词
- `#` 开头的行为注释
- 空行忽略
- 关键词区分大小写（建议统一小写）

**匹配逻辑**:
```python
def load_sensitive_keywords(file_path: str) -> set:
    """加载敏感词库"""
    keywords = set()
    with open(file_path, 'r', encoding='utf-8') as f:
        for line in f:
            line = line.strip()
            # 跳过注释和空行
            if not line or line.startswith('#'):
                continue
            keywords.add(line)
    return keywords

def contains_sensitive_content(content: str, keywords: set) -> bool:
    """检查内容是否包含敏感词"""
    for keyword in keywords:
        if keyword in content:
            return True
    return False
```

---

## 数据关系图

```
Configuration（配置文件）
    ├── 控制 → Conversation（对话会话）
    │   ├── 包含 → Message[]（消息列表）
    │   └── 生成 → DailyStats（每日统计）
    │
    ├── 加载 → SensitiveKeywords（敏感词库）
    │
    └── 定义 → 存储路径
        ├── conversations_dir → Conversation files
        ├── logs_dir → log files
        └── stats_dir → DailyStats files
```

---

## 数据流

### 1. 消息处理流程

```
用户发送消息
    ↓
[RateLimiter] 检查频率限制
    ↓ (通过)
[SessionManager] 获取或创建会话
    ↓
加载Conversation.json
    ↓
[ContextManager] 构建上下文（滑动窗口）
    ↓
调用AI API（DeepSeek/Claude）
    ↓
[ContentFilter] 检查回复内容
    ↓ (记录日志)
添加到Conversation.messages
    ↓
更新Conversation.total_tokens, message_count
    ↓
保存Conversation.json
    ↓
[RateLimiter] 随机延迟（1-3秒）
    ↓
发送回复
```

### 2. 会话清理流程

```
启动时 / 每日凌晨3点
    ↓
扫描data/conversations/
    ↓
检查每个会话的last_activity
    ↓
如果 (当前时间 - last_activity) > 30天
    ↓
删除会话文件
    ↓
记录清理日志
```

### 3. 每日统计生成流程

```
每日凌晨3点
    ↓
遍历所有Conversation文件
    ↓
汇总：
    - 消息总数
    - Token消耗
    - 成本计算
    - 敏感内容检测次数
    - 错误统计
    ↓
生成DailyStats_YYYY-MM-DD.json
    ↓
记录统计日志（INFO级别）
```

---

## 数据完整性保证

### 1. 文件锁（防止并发写入）

```python
import fcntl
import json

def save_conversation_safe(conversation: dict, file_path: str):
    """安全保存对话（使用文件锁）"""
    with open(file_path, 'w') as f:
        fcntl.flock(f.fileno(), fcntl.LOCK_EX)  # 排他锁
        json.dump(conversation, f, ensure_ascii=False, indent=2)
        fcntl.flock(f.fileno(), fcntl.LOCK_UN)  # 释放锁
```

### 2. 原子写入（先写临时文件再重命名）

```python
import os
import tempfile

def save_atomic(data: dict, file_path: str):
    """原子写入"""
    # 写入临时文件
    temp_fd, temp_path = tempfile.mkstemp(
        dir=os.path.dirname(file_path)
    )
    with os.fdopen(temp_fd, 'w') as f:
        json.dump(data, f, ensure_ascii=False, indent=2)

    # 原子重命名
    os.rename(temp_path, file_path)
```

### 3. 数据备份（每日备份对话文件）

```python
import shutil
from datetime import datetime

def backup_conversations():
    """备份对话文件"""
    backup_dir = f"data/backups/conversations_{datetime.now().strftime('%Y%m%d')}"
    os.makedirs(backup_dir, exist_ok=True)
    shutil.copytree("data/conversations", backup_dir)
```

---

## 数据迁移策略

### 1. 配置文件版本管理

```json
{
  "config_version": "1.0",
  "ai_model": {
    "provider": "deepseek"
  }
}
```

### 2. 数据格式升级

```python
def migrate_conversation_v1_to_v2(old_data: dict) -> dict:
    """迁移对话数据格式v1 → v2"""
    new_data = {
        "session_id": old_data["session_id"],
        "type": old_data.get("type", "private"),  # 新增字段
        # ... 迁移其他字段
    }
    return new_data
```

---

## 附录：数据字典

| 实体 | 中文名 | 存储位置 | 生命周期 |
|------|--------|---------|---------|
| Conversation | 对话会话 | data/conversations/*.json | 30天 |
| Message | 消息 | 嵌入Conversation中 | 永久（随会话删除） |
| Configuration | 配置 | config/config.json | 永久（手动修改） |
| DailyStats | 每日统计 | data/stats/daily_stats_*.json | 永久 |
| SensitiveKeywords | 敏感词库 | config/sensitive_keywords.txt | 永久（手动更新） |

---

**下一步**: 生成AI模型接口契约（contracts/ai-api-interface.md）和快速启动指南（quickstart.md）
