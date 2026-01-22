# Research: 微信AI智能助手

**Feature**: 001-wechat-ai-assistant
**Date**: 2026-01-22
**Phase**: Phase 0 - 技术决策研究

## 研究目标

基于PRD和Constitution要求，研究并确定关键技术选型和实施方案，为Phase 1设计提供技术依据。

---

## Decision 1: 微信协议方案

**Decision**: 使用itchat（Web协议）

**Rationale**:
1. **成本优势**: 完全免费，适合个人学习项目（Constitution III. Cost Control）
2. **部署简单**: 无需额外配置，开箱即用（Constitution IV. Learning-Oriented Design）
3. **Python生态**: itchat是纯Python库，与chatgpt-on-wechat无缝集成
4. **学习友好**: 代码简单易懂，适合学习微信机器人开发

**Alternatives Considered**:
- **wechaty-puppet-wechat4u**: Node.js生态，虽然更灵活但学习曲线较陡
- **iPad协议**: ~200元/月成本，违反成本控制原则
- **MAC协议**: 成本更高，不适合个人学习

**Trade-offs**:
- ⚠️ **限制**: 部分微信账号可能无法登录（需使用测试小号）
- ⚠️ **风险**: 存在封号风险（已在Constitution II. Account Safety中明确并接受）
- ⚠️ **功能**: 无朋友圈等功能（已在Scope中明确排除）

**Implementation Notes**:
- 使用itchat最新稳定版
- 配置登录超时和重连机制
- 实现心跳检测，监控账号状态

---

## Decision 2: AI模型集成策略

**Decision**: 多模型支持，DeepSeek为主力，Claude为备选

**Rationale**:
1. **成本效益**: DeepSeek ~1元/百万token（Constitution III. Cost Control）
2. **中文能力**: DeepSeek针对中文优化，适合中文对话场景
3. **兼容性**: DeepSeek兼容OpenAI API，可使用openai Python SDK
4. **对比测试**: Claude作为备选，方便对比不同模型效果（学习目的）

**Alternatives Considered**:
- **仅OpenAI GPT**: 成本较高（$2-10/百万token），不适合个人学习
- **仅Claude**: 成本中等（~3-15元/百万token），但无中文性价比优势
- **通义千问等国产模型**: 作为未来扩展选项，不作为MVP

**Implementation Strategy**:
```python
# 统一LLM接口（base_llm.py）
class BaseLLM(ABC):
    @abstractmethod
    def generate_response(self, messages: List[Message]) -> str:
        pass

# DeepSeek实现（使用OpenAI SDK）
class DeepSeekLLM(BaseLLM):
    def __init__(self, api_key: str):
        self.client = OpenAI(
            api_key=api_key,
            base_url="https://api.deepseek.com"
        )

# Claude实现（使用anthropic SDK）
class ClaudeLLM(BaseLLM):
    def __init__(self, api_key: str):
        self.client = Anthropic(api_key=api_key)
```

**Configuration**:
```json
{
  "ai_model": {
    "provider": "deepseek",
    "deepseek_api_key": "sk-xxx",
    "claude_api_key": "sk-ant-xxx",
    "model": "deepseek-chat",
    "temperature": 0.7,
    "max_tokens": 1000
  }
}
```

---

## Decision 3: 对话历史存储方案

**Decision**: JSON文件存储，按会话隔离，30天自动清理

**Rationale**:
1. **简单性**: 无需安装数据库，符合"Learning-Oriented Design"原则
2. **可读性**: JSON格式便于人工查看和调试
3. **隔离性**: 按用户ID（私聊）和群组ID（群聊）分文件存储
4. **清理策略**: 30天自动清理，控制存储增长（已在Clarification中明确）

**Alternatives Considered**:
- **SQLite**: 结构化查询更强大，但增加复杂度（学习曲线、依赖管理）
- **MongoDB**: 过度工程化，不符合YAGNI原则
- **Redis**: 需要额外服务，不适合本地部署

**Data Structure**:
```json
// data/conversations/private_{wxid}_123456.json
{
  "session_id": "private_wxid_123456",
  "type": "private",
  "participant_id": "wxid_123456",
  "created_at": "2026-01-22T10:00:00",
  "updated_at": "2026-01-22T15:30:00",
  "messages": [
    {
      "role": "user",
      "content": "你好",
      "timestamp": "2026-01-22T15:28:00",
      "tokens": 2
    },
    {
      "role": "assistant",
      "content": "你好！我是AI助手，有什么可以帮助你的？",
      "timestamp": "2026-01-22T15:28:02",
      "tokens": 15
    }
  ],
  "total_tokens": 17
}

// data/conversations/group_{wxid}_789.json
{
  "session_id": "group_wxid_789",
  "type": "group",
  "participant_id": "wxid_789",
  "created_at": "2026-01-22T09:00:00",
  "updated_at": "2026-01-22T15:25:00",
  "messages": [
    {
      "role": "user",
      "content": "@bot 今天天气怎么样？",
      "timestamp": "2026-01-22T15:25:00",
      "tokens": 8,
      "sender": "wxid_abc"
    }
  ],
  "total_tokens": 8
}
```

**Cleanup Strategy**:
- 启动时执行清理任务
- 每日凌晨3点执行定时清理（使用sched库）
- 删除30天前的对话JSON文件

---

## Decision 4: 上下文窗口管理

**Decision**: 滑动窗口策略，限制~1000 tokens，保留最近3-5轮对话

**Rationale**:
1. **成本控制**: 限制token消耗（Constitution III. Cost Control）
2. **模型限制**: DeepSeek上下文窗口4k-8k tokens，留有余量
3. **用户体验**: 3-5轮对话足够维持上下文连贯性
4. **性能优化**: 减少API调用payload，提升响应速度

**Implementation Strategy**:
```python
class ContextManager:
    MAX_TOKENS = 1000  # 约等于中文3000-5000字

    def trim_context(self, messages: List[Message]) -> List[Message]:
        """
        滑动窗口策略：
        1. 始终保留系统提示词（第一条）
        2. 从最新消息向前遍历，累加tokens
        3. 超过MAX_TOKENS时停止，丢弃更早的消息
        """
        if not messages:
            return []

        # 估算token数（中文约1字符=0.3 token）
        def estimate_tokens(text: str) -> int:
            return int(len(text) * 0.3)

        # 从最新消息向前累加
        total_tokens = 0
        trimmed_messages = []
        for msg in reversed(messages):
            msg_tokens = estimate_tokens(msg['content'])
            if total_tokens + msg_tokens > self.MAX_TOKENS:
                break
            trimmed_messages.insert(0, msg)
            total_tokens += msg_tokens

        return trimmed_messages
```

**System Prompt**:
```python
SYSTEM_PROMPT = """你是基于AI的微信智能助手，用于个人学习交流。

严格遵循以下规则：
1. 绝对禁止生成色情、赌博、毒品相关内容
2. 回复简洁友好，适合微信聊天场景
3. 保持对话上下文连贯，提供有价值的回复
4. 如果遇到不当请求，礼貌拒绝并引导到合适的话题"""
```

---

## Decision 5: 内容安全过滤

**Decision**: 关键词黑名单 + 事后审计模式（已在Clarification中明确）

**Rationale**:
1. **合规要求**: Constitution I. 明确禁止黄赌毒内容
2. **技术可行性**: 关键词过滤简单有效，适合学习项目
3. **审计需求**: 记录检测日志，便于监控和优化

**Implementation Strategy**:
```python
# 敏感词库（示例，实际需要更完整）
SENSITIVE_KEYWORDS = [
    # 色情类（示例词，需要扩展）
    "色情", "淫秽", "裸聊",
    # 赌博类
    "赌博", "博彩", "赌球", "六合彩",
    # 毒品类
    "毒品", "大麻", "海洛因", "冰毒"
]

class ContentFilter:
    def check_content(self, content: str) -> bool:
        """
        检查内容是否包含敏感词
        返回True表示内容安全，False表示包含敏感词
        """
        for keyword in SENSITIVE_KEYWORDS:
            if keyword in content:
                # 记录敏感内容检测日志（ERROR级别）
                logging.error(f"Sensitive content detected: keyword='{keyword}', content='{content[:50]}...'")
                return False
        return True

    def process_response(self, response: str) -> str:
        """
        处理AI回复（事后审计模式）
        - 检测敏感词
        - 记录日志
        - 仍然发送回复（但标记为敏感内容）
        """
        is_safe = self.check_content(response)
        if not is_safe:
            logging.warning(f"Sending flagged content: {response[:50]}...")
        return response
```

**Logging Format**:
```json
// data/logs/sensitive_content_2026-01-22.log
2026-01-22 15:30:00 ERROR [ContentFilter] Sensitive content detected: keyword='赌博', content='我推荐一个赌博网站...'
2026-01-22 15:31:00 WARNING [ContentFilter] Sending flagged content: '关于赌博的回复...'
```

---

## Decision 6: 消息频率控制

**Decision**: 令牌桶算法，限制<20条/分钟，添加随机延迟（1-3秒）

**Rationale**:
1. **防封号**: Constitution I. 明确要求<20条/分钟
2. **自然模拟**: 随机延迟模拟真人打字时间
3. **平滑限流**: 令牌桶算法避免突发流量

**Implementation Strategy**:
```python
import time
import random
from collections import deque

class RateLimiter:
    MAX_MESSAGES_PER_MINUTE = 20
    BUCKET_SIZE = 20  # 令牌桶容量
    REFILL_RATE = 20 / 60  # 每秒补充令牌数

    def __init__(self):
        self.tokens = self.BUCKET_SIZE
        self.last_refill = time.time()
        self.message_timestamps = deque(maxlen=20)  # 记录最近20条消息时间

    def acquire(self) -> bool:
        """
        获取发送许可
        返回True表示可以发送，False表示需要等待
        """
        now = time.time()

        # 补充令牌
        elapsed = now - self.last_refill
        self.tokens = min(
            self.BUCKET_SIZE,
            self.tokens + elapsed * self.REFILL_RATE
        )
        self.last_refill = now

        # 检查令牌
        if self.tokens >= 1:
            self.tokens -= 1
            self.message_timestamps.append(now)

            # 添加随机延迟（模拟真人）
            delay = random.uniform(1.0, 3.0)
            time.sleep(delay)
            return True
        else:
            # 计算需要等待的时间
            wait_time = (1 - self.tokens) / self.REFILL_RATE
            logging.warning(f"Rate limit exceeded, wait {wait_time:.1f}s")
            return False
```

**Logging**:
```python
# 记录频率警告
if not rate_limiter.acquire():
    logging.warning(f"Rate limit triggered: {len(rate_limiter.message_timestamps)} messages in last minute")
```

---

## Decision 7: 日志和监控策略

**Decision**: ERROR + INFO两级日志，每日汇总统计

**Rationale**:
1. **可观察性**: Constitution要求记录token消耗和关键错误
2. **简洁性**: 两级日志避免噪音，适合个人项目
3. **成本监控**: 每日统计帮助控制费用

**Implementation Strategy**:
```python
import logging
from datetime import datetime

# 配置日志
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s %(levelname)s [%(name)s] %(message)s',
    handlers=[
        logging.FileHandler('data/logs/bot.log'),
        logging.StreamHandler()
    ]
)

# 日志级别使用
logger = logging.getLogger(__name__)

# ERROR级别：关键错误
logger.error(f"API call failed: {str(e)}")
logger.error("WeChat login failed")

# INFO级别：token消耗、API调用
logger.info(f"API call successful: tokens={usage.tokens}, cost={usage.cost}")
logger.info(f"Message sent to {user_id}")
```

**Daily Statistics**:
```python
class DailyStats:
    def __init__(self):
        self.date = datetime.now().date()
        self.total_messages = 0
        self.total_tokens = 0
        self.total_cost = 0.0
        self.sensitive_content_count = 0

    def record_message(self, tokens: int, cost: float, is_sensitive: bool = False):
        self.total_messages += 1
        self.total_tokens += tokens
        self.total_cost += cost
        if is_sensitive:
            self.sensitive_content_count += 1

    def generate_report(self) -> str:
        return f"""
=== 每日统计报告 {self.date} ===
总消息数: {self.total_messages}
总Token消耗: {self.total_tokens}
总成本: ¥{self.total_cost:.2f}
敏感内容检测: {self.sensitive_content_count}次
===============================
"""
```

---

## Decision 8: AI API失败重试策略

**Decision**: 指数退避重试最多3次（1秒、2秒、4秒）（已在Clarification中明确）

**Rationale**:
1. **可靠性**: 大多数瞬时错误可通过重试恢复
2. **用户体验**: 3次重试平衡可靠性和等待时间
3. **业界实践**: 指数退避是标准重试策略

**Implementation Strategy**:
```python
import time

def call_ai_with_retry(llm_client, messages, max_retries=3):
    """
    AI API调用，带指数退避重试
    """
    for attempt in range(max_retries):
        try:
            response = llm_client.generate_response(messages)
            return response
        except RateLimitError as e:
            if attempt < max_retries - 1:
                wait_time = 2 ** attempt  # 1s, 2s, 4s
                logging.warning(f"Rate limit hit, retrying in {wait_time}s... (attempt {attempt + 1}/{max_retries})")
                time.sleep(wait_time)
            else:
                logging.error(f"API call failed after {max_retries} retries")
                raise
        except APIError as e:
            # 非速率限制错误，立即失败
            logging.error(f"API error: {str(e)}")
            raise
```

---

## Decision 9: 配置文件格式

**Decision**: JSON配置文件，支持热重载（可选）

**Rationale**:
1. **简单性**: JSON格式易读易写
2. **灵活性**: 支持多种配置项
3. **标准化**: 符合Python生态惯例

**Configuration Structure**:
```json
{
  "ai_model": {
    "provider": "deepseek",
    "deepseek_api_key": "sk-xxx",
    "claude_api_key": "sk-ant-xxx",
    "model": "deepseek-chat",
    "temperature": 0.7,
    "max_tokens": 1000,
    "system_prompt": "你是基于AI的微信智能助手"
  },
  "wechat": {
    "login_timeout": 60,
    "heartbeat_interval": 300
  },
  "auto_reply": {
    "enabled": true,
    "delay_min": 1.0,
    "delay_max": 3.0,
    "work_hours": {
      "start": "08:00",
      "end": "22:00",
      "enabled": false
    }
  },
  "rate_limit": {
    "max_messages_per_minute": 20
  },
  "conversation": {
    "context_max_tokens": 1000,
    "session_expire_seconds": 3600,
    "retention_days": 30
  },
  "groups": {
    "whitelist": ["测试群", "AI学习群"],
    "blacklist": []
  },
  "users": {
    "ignore_list": ["wxid_blocked_user"]
  },
  "storage": {
    "conversations_dir": "data/conversations",
    "logs_dir": "data/logs"
  }
}
```

---

## 技术风险与缓解

| 风险 | 影响 | 概率 | 缓解措施 |
|------|------|------|---------|
| itchat登录失败 | 高 | 中 | 使用测试小号，提供登录重试机制 |
| 微信账号被封 | 高 | 低 | 严格频率控制，敏感词过滤，使用小号 |
| AI API成本超支 | 中 | 低 | Token限制，每日统计，成本告警 |
| Web协议失效 | 中 | 低 | 基于成熟开源项目，社区支持 |
| 对话上下文混乱 | 中 | 低 | 会话隔离，上下文测试 |

---

## 下一步行动

进入**Phase 1: Design & Contracts**，生成：
1. `data-model.md` - 详细的数据模型设计
2. `contracts/ai-api-interface.md` - AI模型接口契约
3. `quickstart.md` - 快速启动指南
