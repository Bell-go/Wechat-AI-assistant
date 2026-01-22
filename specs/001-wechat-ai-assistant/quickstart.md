# Quickstart Guide: 微信AI智能助手

**Feature**: 001-wechat-ai-assistant
**Target Audience**: 个人学习者
**Estimated Setup Time**: 30分钟
**Last Updated**: 2026-01-22

## 📋 概述

本指南将帮助你在30分钟内完成微信AI智能助手的部署和运行。基于开源项目chatgpt-on-wechat，支持DeepSeek和Claude AI模型。

---

## ✅ 前置准备

### 1. 硬件要求

- **电脑**: Windows 10+、macOS 10.14+ 或 Ubuntu 18.04+
- **内存**: 至少2GB可用内存
- **存储**: 至少1GB可用磁盘空间
- **网络**: 稳定的互联网连接

### 2. 软件要求

- **Python**: Python 3.8 或更高版本
- **Git**: 用于克隆开源项目
- **文本编辑器**: VS Code、PyCharm 或其他编辑器

### 3. 账号准备

- ✅ **微信小号**: **必须使用测试小号，不要使用主号！**（封号风险）
- ✅ **DeepSeek账号**: 注册并获取API密钥
  - 访问：https://platform.deepseek.com/
  - 注册账号并登录
  - 进入"API Keys"页面
  - 创建新的API密钥（格式：`sk-xxxxxx`）
- ⭕ **Claude账号**（可选）: 注册并获取API密钥
  - 访问：https://console.anthropic.com/
  - 注册账号并登录
  - 进入"API Keys"页面
  - 创建新的API密钥（格式：`sk-ant-xxxxxx`）

---

## 🚀 快速部署（5步搞定）

### 步骤 1: 克隆开源项目

```bash
# 克隆chatgpt-on-wechat项目
git clone https://github.com/zhayujie/chatgpt-on-wechat.git
cd chatgpt-on-wechat
```

**预计时间**: 2-5分钟（取决于网络速度）

---

### 步骤 2: 创建Python虚拟环境

**Windows**:
```bash
# 创建虚拟环境
python -m venv venv

# 激活虚拟环境
venv\Scripts\activate
```

**macOS/Linux**:
```bash
# 创建虚拟环境
python3 -m venv venv

# 激活虚拟环境
source venv/bin/activate
```

**验证激活成功**:
- 命令行提示符前会显示`(venv)`
- 例如：`(venv) C:\Users\YourName\chatgpt-on-wechat>`

**预计时间**: 1分钟

---

### 步骤 3: 安装依赖

```bash
# 安装项目依赖
pip install -r requirements.txt

# 安装DeepSeek兼容包（openai）
pip install openai

# 安装Claude SDK（可选）
pip install anthropic
```

**如果安装速度慢，可以使用国内镜像源**:
```bash
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

**预计时间**: 3-5分钟

---

### 步骤 4: 配置项目

#### 4.1 创建配置文件

```bash
# 复制配置文件模板
cp config.json.example config.json

# 编辑配置文件
# Windows: notepad config.json
# macOS/Linux: nano config.json 或 vim config.json
```

#### 4.2 填写配置信息

打开`config.json`，修改以下关键配置：

```json
{
  "open_ai_api_key": "sk-你的DeepSeek_API密钥",

  "model": "deepseek-chat",

  "proxy": "",

  "single_chat_prefix": ["bot", "@bot"],

  "group_chat_prefix": ["@bot"],

  "speech_recognition": false,

  "group_name_white_list": ["测试群"],

  "group_name_keyword_white_list": [],

  "character_desc": "你是基于AI的微信智能助手，用于个人学习交流。严格遵循以下规则：1. 绝对禁止生成色情、赌博、毒品相关内容 2. 回复简洁友好，适合微信聊天场景 3. 保持对话上下文连贯",

  "conversation_max_tokens": 1000,

  "hot_reload": false,

  "multi_chat_mode": false,

  "expires_in_seconds": 3600
}
```

**配置项说明**:

| 配置项 | 说明 | 推荐值 |
|--------|------|--------|
| open_ai_api_key | DeepSeek API密钥 | sk-xxxxxx（必填） |
| model | 模型名称 | deepseek-chat |
| proxy | 代理（可选） | 留空 |
| single_chat_prefix | 私聊触发前缀 | ["bot", "@bot"] |
| group_chat_prefix | 群聊触发前缀 | ["@bot"] |
| group_name_white_list | 群聊白名单 | ["测试群"] |
| character_desc | AI角色描述 | 参考上面（包含防黄赌毒规则） |
| conversation_max_tokens | 上下文token限制 | 1000 |
| expires_in_seconds | 会话过期时间（秒） | 3600（1小时） |

**预计时间**: 3分钟

---

### 步骤 5: 启动项目

```bash
# 运行项目
python main.py
```

**首次运行**:
1. 终端会显示二维码
2. 使用**微信小号**扫描二维码登录
3. 等待登录成功提示
4. 机器人开始工作！

**登录成功后你会看到**:
```
登录信息已缓存，无需每次扫码
Start auto replying...
```

**预计时间**: 2分钟（扫码时间）

---

## 🧪 测试验证

### 测试 1: 私聊自动回复

1. 用另一个微信账号添加机器人为好友
2. 发送消息：`bot 你好`
3. 预期结果：机器人在2秒内回复问候语

### 测试 2: 多轮对话

1. 发送：`我叫张三`
2. 发送：`我叫什么名字？`
3. 预期结果：机器人回复`张三`（记住上下文）

### 测试 3: 群聊互动

1. 创建测试群，邀请机器人入群
2. 在群里发送：`@bot 今天天气怎么样？`
3. 预期结果：机器人在2秒内回复

### 测试 4: 会话过期

1. 与机器人对话
2. 等待1小时（或修改配置为更短时间测试）
3. 再次发送消息
4. 预期结果：机器人不记得之前的上下文

---

## ⚙️ 常见问题排查

### Q1: 扫码登录失败？

**原因**: Web协议部分微信账号无法登录（微信限制）

**解决方案**:
- 尝试使用其他微信账号
- 确保账号未注册过其他微信机器人
- 检查网络连接

---

### Q2: 机器人不回复？

**排查步骤**:
1. 检查API密钥是否正确
   ```bash
   # 查看日志
   cat data/logs/bot.log
   ```
2. 检查配置文件格式（JSON格式必须正确）
3. 检查网络连接
4. 检查是否使用了正确的触发前缀（`bot` 或 `@bot`）

---

### Q3: 如何退出登录？

```bash
# 按Ctrl+C停止程序
# 删除登录缓存
rm -f itchat.pkl
# 重新运行程序
python main.py
```

---

### Q4: 如何查看对话记录？

```bash
# 对话历史存储位置
cd data/conversations

# 查看某个对话
cat private_wxid_xxxxx.json

# 使用文本编辑器查看（JSON格式，可读性强）
```

---

### Q5: 成本如何控制？

**监控成本**:
1. 查看每日统计日志
   ```bash
   cat data/stats/daily_stats_2026-01-22.json
   ```
2. 检查`conversation_max_tokens`配置（建议1000）
3. 设置每日对话数量限制

**成本估算**:
- DeepSeek: ~1元/百万tokens
- 轻度使用（50条/天）: ~30元/月
- 中度使用（100条/天）: ~50-100元/月

---

## 📊 日志和监控

### 查看日志

```bash
# 实时查看日志
tail -f data/logs/bot.log

# 查看最近100行
tail -n 100 data/logs/bot.log

# 查看错误日志
grep ERROR data/logs/bot.log
```

### 每日统计

```bash
# 查看今日统计
cat data/stats/daily_stats_$(date +%Y-%m-%d).json

# 统计内容示例：
# - 总消息数
# - 总Token消耗
# - 总成本
# - 敏感内容检测次数
```

---

## 🔧 自定义配置

### 切换到Claude模型

1. 修改`config.json`:
   ```json
   {
     "open_ai_api_key": "sk-ant-你的Claude_API密钥",
     "model": "claude-3-haiku-20240307",
     "deployment_id": "claude"
   }
   ```

2. 重启机器人

### 启用工作时间限制

修改`config.json`:
```json
{
  "工作时间": {
    "enabled": true,
    "start": "08:00",
    "end": "22:00"
  }
}
```

### 添加群聊白名单

修改`config.json`:
```json
{
  "group_name_white_list": [
    "测试群",
    "AI学习群",
    "技术交流群"
  ]
}
```

---

## 🛡️ 安全提醒

### ⚠️ 重要：防封号措施

1. **必须使用小号**: 绝对不要使用主微信号
2. **控制频率**: 系统已限制<20条/分钟
3. **避免敏感话题**: 已配置内容过滤
4. **不要商业使用**: 仅用于个人学习
5. **定期检查**: 观察账号状态

### 🔒 保护API密钥

1. 不要将`config.json`提交到公开仓库
2. 已在`.gitignore`中排除（项目自带）
3. 定期更换API密钥

---

## 📚 下一步学习

### 第1周: 熟悉功能

- ✅ 完成部署和测试
- ✅ 尝试多轮对话
- ✅ 测试群聊功能
- ✅ 查看日志和统计

### 第2周: 源码阅读

- 阅读`main.py`（入口文件）
- 理解消息监听机制
- 理解AI调用流程
- 阅读配置加载逻辑

### 第3周: 简单定制

- 修改AI系统提示词
- 添加自定义关键词触发
- 修改日志格式
- 尝试添加新功能

### 第4周: 深入学习

- 研究itchat库
- 学习上下文管理
- 实现成本监控
- 优化性能

---

## 🆘 获取帮助

### 项目文档

- **GitHub仓库**: https://github.com/zhayujie/chatgpt-on-wechat
- **官方文档**: `README.md`
- **配置说明**: `config.json.example`

### 社区支持

- **GitHub Issues**: https://github.com/zhayujie/chatgpt-on-wechat/issues
- **讨论区**: GitHub Discussions

### 本项目文档

- **产品需求**: `doc/PRD.md`
- **功能规格**: `specs/001-wechat-ai-assistant/spec.md`
- **实施计划**: `specs/001-wechat-ai-assistant/plan.md`
- **数据模型**: `specs/001-wechat-ai-assistant/data-model.md`

---

## ✅ 部署检查清单

完成部署后，使用以下清单验证：

- [ ] Python环境配置完成（3.8+）
- [ ] 虚拟环境创建并激活
- [ ] 依赖安装成功（无报错）
- [ ] 配置文件创建并填写API密钥
- [ ] 微信小号扫码登录成功
- [ ] 私聊测试通过（机器人回复）
- [ ] 多轮对话测试通过（记住上下文）
- [ ] 群聊测试通过（@触发回复）
- [ ] 查看日志文件（正常记录）
- [ ] 查看对话历史（JSON文件生成）

**全部勾选后，部署成功！** 🎉

---

## 🎉 恭喜！

你已经成功部署了微信AI智能助手！

现在可以：
- ✅ 与机器人进行私聊对话
- ✅ 在群聊中@机器人获得回复
- ✅ 查看对话历史和统计数据
- ✅ 开始学习源码和定制功能

**记住**: 这只是开始。接下来可以通过阅读源码、修改配置、添加功能来深入学习微信机器人开发和AI应用开发！

**祝你学习愉快！** 🚀
