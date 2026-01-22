# 配置说明文档

## 当前配置（GLM-4.7 + OpenAI协议）

```json
{
  "channel_type": "web",              // 通道类型：web=网页聊天，wx=微信(需配置)，wcf=微信Windows
  "model": "glm-4.7",                 // 模型名称（智桥AI）
  "bot_type": "chatGPT",              // 强制使用OpenAI协议
  "open_ai_api_key": "xxx",           // 智桥API Key
  "open_ai_api_base": "https://open.bigmodel.cn/api/coding/paas/v4",  // 智桥Coding API端点

  // 触发词配置
  "single_chat_prefix": ["bot", "@bot"],           // 私聊触发前缀
  "single_chat_reply_prefix": "[bot] ",            // 私聊回复前缀
  "group_chat_prefix": ["@bot"],                    // 群聊触发前缀

  // 群聊白名单
  "group_name_white_list": ["测试群"],              // 允许机器人回复的群名

  // 对话配置
  "conversation_max_tokens": 1000,                  // 上下文最大token数
  "expires_in_seconds": 3600,                       // 会话过期时间（秒，1小时）
  "temperature": 0.7,                               // AI温度（0-1，越高越随机）

  // 系统提示词
  "character_desc": "你是基于AI的微信智能助手，用于个人学习交流。严格遵循以下规则：1. 绝对禁止生成色情、赌博、毒品相关内容 2. 回复简洁友好，适合微信聊天场景 3. 保持对话上下文连贯",

  // 频率限制（防封号）
  "rate_limit_chatgpt": 20,                         // 每分钟最大消息数
}
```

## 配置优化建议

### 1. 降低温度参数（更稳定的回复）
```json
"temperature": 0.5  // 从0.7降到0.5，回复更稳定
```

### 2. 增加上下文窗口（更好的对话记忆）
```json
"conversation_max_tokens": 2000  // 从1000增加到2000
```

### 3. 调整会话过期时间
```json
"expires_in_seconds": 7200  // 从1小时增加到2小时
```

### 4. 添加更多触发词
```json
"single_chat_prefix": ["bot", "@bot", "AI", "助手"]
```

## 成本估算（智桥AI GLM-4.7）

- **输入**: ¥0.5/百万tokens
- **输出**: ¥2/百万tokens
- **示例**: 1000 tokens对话 ≈ ¥0.002-0.01

**每日预算**: 100条对话 ≈ ¥0.5-2

## 测试命令

运行后访问：http://localhost:9899/chat

测试消息：
- "你好"
- "写一个Python冒泡排序"
- "解释什么是递归"
- "今天天气怎么样"（测试上下文）
