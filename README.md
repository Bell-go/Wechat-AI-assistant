# 微信AI智能助手

基于chatgpt-on-wechat的AI智能助手，支持智谱AI GLM-4.7模型，用于个人学习交流。

## 功能特性

- ✅ **AI智能对话** - 集成智谱AI GLM-4.7大模型
- ✅ **上下文记忆** - 支持4K tokens上下文窗口
- ✅ **Web聊天界面** - 可通过浏览器访问
- ✅ **多模型支持** - 兼容OpenAI协议的模型
- ✅ **频率限制** - 自动控制消息频率，防止封号
- ✅ **内容安全** - 内置防黄赌毒系统提示词

## 技术栈

- **语言**: Python 3.8+
- **基础框架**: chatgpt-on-wechat
- **AI模型**: 智谱AI GLM-4.7 (OpenAI兼容协议)
- **协议**: OpenAI API (通过智谱AI Coding端点)

## 快速开始

### 1. 环境准备

```bash
# 克隆项目
git clone https://github.com/Bell-go/Wechat-AI-assistant.git
cd Wechat-AI-assistant/bot

# 创建虚拟环境
python -m venv venv

# 激活虚拟环境
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# 安装依赖
pip install -r requirements.txt
pip install tiktoken
```

### 2. 配置

编辑 `bot/config.json`:

```json
{
  "channel_type": "web",
  "model": "glm-4.7",
  "bot_type": "chatGPT",
  "open_ai_api_key": "您的智谱API_Key",
  "open_ai_api_base": "https://open.bigmodel.cn/api/coding/paas/v4",
  "conversation_max_tokens": 4096,
  "temperature": 0.7
}
```

### 3. 运行

```bash
python app.py
```

然后访问：`http://localhost:9899/chat`

## 配置说明

### 关键配置项

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `channel_type` | 通道类型 (web/wx/wcf) | web |
| `model` | AI模型名称 | glm-4.7 |
| `bot_type` | 机器人类型 | chatGPT |
| `open_ai_api_key` | API密钥 | - |
| `open_ai_api_base` | API端点 | - |
| `conversation_max_tokens` | 上下文token数 | 4096 |
| `temperature` | AI温度 (0-1) | 0.7 |
| `rate_limit_chatgpt` | 每分钟消息数 | 20 |

### 触发词配置

- **私聊触发前缀**: `bot`, `@bot`
- **群聊触发前缀**: `@bot`
- **群聊白名单**: `测试群`

## 成本估算

智谱AI GLM-4.7定价：
- 输入: ¥0.5/百万tokens
- 输出: ¥2/百万tokens
- **预估**: 100条对话/天 ≈ ¥0.5-2

## 项目结构

```
bot/
├── config.json          # 配置文件
├── config-template.json # 配置模板
├── app.py              # 主程序入口
├── config.py           # 配置加载
├── requirements.txt    # Python依赖
├── channel/            # 通道层
├── bot/                # AI模型层
├── common/             # 通用工具
└── plugins/            # 插件系统
```

## 开发计划

- [x] Phase 1: 项目初始化和环境搭建
- [x] Phase 2: 基础设施配置
- [x] Phase 3: AI模型集成（智谱AI GLM-4.7）
- [ ] Phase 4: 真实微信接入
- [ ] Phase 5: 群聊智能互动
- [ ] Phase 6: 对话历史管理
- [ ] Phase 7: 高级功能

## 注意事项

### ⚠️ 防封号建议

1. **必须使用微信小号**（非主号）
2. 控制消息频率（<20条/分钟）
3. 避免敏感内容（已内置系统提示词）
4. 不用于商业用途

## 参考文档

- [chatgpt-on-wechat](https://github.com/zhayujie/chatgpt-on-wechat)
- [智谱AI开放平台](https://open.bigmodel.cn/)
- [项目规格说明](specs/001-wechat-ai-assistant/spec.md)

## License

本项目基于 chatgpt-on-wechat 开源项目进行二次开发。

---

**版本**: v0.1.0-alpha
**更新日期**: 2026-01-23
