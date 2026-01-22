# AI Model API Interface Contract

**Feature**: 001-wechat-ai-assistant
**Date**: 2026-01-22
**Version**: 1.0

## 概述

本文档定义微信AI智能助手与AI模型服务（DeepSeek、Claude）之间的接口契约，包括API规范、请求响应格式、错误处理和重试策略。

---

## 1. DeepSeek API Contract

### 1.1 基本信息

**API文档**: https://platform.deepseek.com/api-docs/
**基础URL**: `https://api.deepseek.com`
**API版本**: v1
**认证方式**: Bearer Token（API Key in header）
**兼容性**: OpenAI API兼容

### 1.2 端点定义

#### POST /v1/chat/completions

生成聊天完成响应。

**请求头**:
```http
Content-Type: application/json
Authorization: Bearer sk-<your-api-key>
```

**请求体**:
```json
{
  "model": "deepseek-chat",
  "messages": [
    {
      "role": "system",
      "content": "你是基于AI的微信智能助手"
    },
    {
      "role": "user",
      "content": "你好"
    }
  ],
  "temperature": 0.7,
  "max_tokens": 1000,
  "stream": false
}
```

**请求参数**:

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| model | string | ✅ | - | 模型名称，必须使用`deepseek-chat` |
| messages | array | ✅ | - | 消息列表，至少包含一条用户消息 |
| temperature | float | ❌ | 0.7 | 温度参数（0.0-1.0），控制随机性 |
| max_tokens | int | ❌ | 1000 | 最大生成token数 |
| stream | boolean | ❌ | false | 是否流式输出（本项目不使用） |

**messages对象格式**:

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| role | string | ✅ | 消息角色：`system`、`user`或`assistant` |
| content | string | ✅ | 消息内容（文本） |

**响应体**（成功）:
```json
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "deepseek-chat",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "你好！我是AI助手，有什么可以帮助你的？"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 10,
    "completion_tokens": 15,
    "total_tokens": 25
  }
}
```

**响应字段说明**:

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 响应唯一标识 |
| choices[0].message.content | string | AI生成的回复内容 |
| choices[0].finish_reason | string | 结束原因：`stop`（正常）、`length`（达到max_tokens） |
| usage.prompt_tokens | int | 输入token数 |
| usage.completion_tokens | int | 输出token数 |
| usage.total_tokens | int | 总token数 |

**错误响应**:
```json
{
  "error": {
    "message": "Incorrect API key provided",
    "type": "invalid_request_error",
    "code": "invalid_api_key"
  }
}
```

**HTTP状态码**:

| 状态码 | 说明 | 处理策略 |
|--------|------|---------|
| 200 | 成功 | 返回AI回复 |
| 400 | 请求错误（如参数错误） | 记录ERROR日志，不重试，返回友好错误消息 |
| 401 | 认证失败（API Key无效） | 记录ERROR日志，不重试，提示检查配置 |
| 429 | 速率限制 | 指数退避重试（最多3次） |
| 500 | 服务器内部错误 | 指数退避重试（最多3次） |
| 503 | 服务不可用 | 指数退避重试（最多3次） |

### 1.3 Python客户端实现

```python
from openai import OpenAI
import logging

class DeepSeekClient:
    def __init__(self, api_key: str, model: str = "deepseek-chat"):
        self.client = OpenAI(
            api_key=api_key,
            base_url="https://api.deepseek.com"
        )
        self.model = model

    def generate_response(
        self,
        messages: list,
        temperature: float = 0.7,
        max_tokens: int = 1000
    ) -> tuple[str, dict]:
        """
        调用DeepSeek API生成回复

        Args:
            messages: 消息列表
            temperature: 温度参数
            max_tokens: 最大token数

        Returns:
            (回复内容, 使用统计)

        Raises:
            RateLimitError: 速率限制错误（需重试）
            APIError: API错误（不需重试）
        """
        try:
            response = self.client.chat.completions.create(
                model=self.model,
                messages=messages,
                temperature=temperature,
                max_tokens=max_tokens
            )

            content = response.choices[0].message.content
            usage = {
                "prompt_tokens": response.usage.prompt_tokens,
                "completion_tokens": response.usage.completion_tokens,
                "total_tokens": response.usage.total_tokens
            }

            logging.info(f"DeepSeek API call successful: tokens={usage['total_tokens']}")
            return content, usage

        except Exception as e:
            # 处理速率限制错误
            if "rate limit" in str(e).lower():
                logging.warning(f"DeepSeek rate limit hit: {str(e)}")
                raise RateLimitError(str(e))
            # 处理其他API错误
            else:
                logging.error(f"DeepSeek API error: {str(e)}")
                raise APIError(str(e))

class RateLimitError(Exception):
    """速率限制错误"""
    pass

class APIError(Exception):
    """API错误"""
    pass
```

### 1.4 成本计算

**定价**（参考官方文档）:
- DeepSeek-Chat: ¥1 / 百万tokens

**计算公式**:
```python
def calculate_cost(tokens: int) -> float:
    """
    计算DeepSeek API成本

    Args:
        tokens: token消耗数

    Returns:
        成本（人民币元）
    """
    return tokens * 1.0 / 1_000_000
```

---

## 2. Claude API Contract

### 2.1 基本信息

**API文档**: https://docs.anthropic.com/claude/reference/messages
**基础URL**: `https://api.anthropic.com`
**API版本**: v1
**认证方式**: x-api-key header + anthropic-version header

### 2.2 端点定义

#### POST /v1/messages

生成消息响应。

**请求头**:
```http
Content-Type: application/json
x-api-key: sk-ant-<your-api-key>
anthropic-version: 2023-06-01
```

**请求体**:
```json
{
  "model": "claude-3-haiku-20240307",
  "max_tokens": 1000,
  "system": "你是基于AI的微信智能助手",
  "messages": [
    {
      "role": "user",
      "content": "你好"
    }
  ]
}
```

**请求参数**:

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| model | string | ✅ | - | 模型名称（如`claude-3-haiku-20240307`） |
| max_tokens | int | ✅ | - | 最大生成token数（必须指定） |
| system | string | ❌ | - | 系统提示词（可选） |
| messages | array | ✅ | - | 消息列表，至少包含一条用户消息 |
| temperature | float | ❌ | 0.7 | 温度参数（0.0-1.0） |

**messages对象格式**:

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| role | string | ✅ | 消息角色：`user`或`assistant` |
| content | string | ✅ | 消息内容（文本） |

**响应体**（成功）:
```json
{
  "id": "msg_abc123",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "你好！我是AI助手，有什么可以帮助你的？"
    }
  ],
  "model": "claude-3-haiku-20240307",
  "stop_reason": "end_turn",
  "usage": {
    "input_tokens": 10,
    "output_tokens": 15
  }
}
```

**响应字段说明**:

| 字段 | 类型 | 说明 |
|------|------|------|
| content[0].text | string | AI生成的回复内容 |
| stop_reason | string | 结束原因：`end_turn`（正常）、`max_tokens`（达到限制） |
| usage.input_tokens | int | 输入token数 |
| usage.output_tokens | int | 输出token数 |

**错误响应**:
```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "Invalid API key"
  }
}
```

**HTTP状态码**:

| 状态码 | 说明 | 处理策略 |
|--------|------|---------|
| 200 | 成功 | 返回AI回复 |
| 400 | 请求错误 | 记录ERROR日志，不重试 |
| 401 | 认证失败 | 记录ERROR日志，不重试 |
| 429 | 速率限制 | 指数退避重试（最多3次） |
| 500 | 服务器错误 | 指数退避重试（最多3次） |
| 503 | 服务不可用 | 指数退避重试（最多3次） |

### 2.3 Python客户端实现

```python
import anthropic
import logging

class ClaudeClient:
    def __init__(self, api_key: str, model: str = "claude-3-haiku-20240307"):
        self.client = anthropic.Anthropic(api_key=api_key)
        self.model = model

    def generate_response(
        self,
        messages: list,
        system_prompt: str = "你是基于AI的微信智能助手",
        temperature: float = 0.7,
        max_tokens: int = 1000
    ) -> tuple[str, dict]:
        """
        调用Claude API生成回复

        Args:
            messages: 消息列表
            system_prompt: 系统提示词
            temperature: 温度参数
            max_tokens: 最大token数

        Returns:
            (回复内容, 使用统计)

        Raises:
            RateLimitError: 速率限制错误（需重试）
            APIError: API错误（不需重试）
        """
        try:
            # 转换消息格式（DeepSeek格式 → Claude格式）
            claude_messages = self._convert_messages(messages)

            response = self.client.messages.create(
                model=self.model,
                max_tokens=max_tokens,
                system=system_prompt,
                messages=claude_messages,
                temperature=temperature
            )

            content = response.content[0].text
            usage = {
                "prompt_tokens": response.usage.input_tokens,
                "completion_tokens": response.usage.output_tokens,
                "total_tokens": response.usage.input_tokens + response.usage.output_tokens
            }

            logging.info(f"Claude API call successful: tokens={usage['total_tokens']}")
            return content, usage

        except anthropic.RateLimitError as e:
            logging.warning(f"Claude rate limit hit: {str(e)}")
            raise RateLimitError(str(e))
        except Exception as e:
            logging.error(f"Claude API error: {str(e)}")
            raise APIError(str(e))

    def _convert_messages(self, messages: list) -> list:
        """
        转换消息格式
        DeepSeek/OpenAI格式 → Claude格式

        DeepSeek格式（包含system）:
        [
            {"role": "system", "content": "..."},
            {"role": "user", "content": "..."},
            {"role": "assistant", "content": "..."}
        ]

        Claude格式（system独立）:
        [
            {"role": "user", "content": "..."},
            {"role": "assistant", "content": "..."}
        ]
        """
        claude_messages = []
        for msg in messages:
            if msg["role"] == "system":
                # system消息通过system参数传递，跳过
                continue
            claude_messages.append({
                "role": msg["role"],
                "content": msg["content"]
            })
        return claude_messages
```

### 2.4 成本计算

**定价**（参考官方文档）:
- Claude 3 Haiku: ¥0.25 / 百万输入tokens, ¥1.25 / 百万输出tokens

**计算公式**:
```python
def calculate_claude_cost(input_tokens: int, output_tokens: int) -> float:
    """
    计算Claude API成本

    Args:
        input_tokens: 输入token数
        output_tokens: 输出token数

    Returns:
        成本（人民币元）
    """
    input_cost = input_tokens * 0.25 / 1_000_000
    output_cost = output_tokens * 1.25 / 1_000_000
    return input_cost + output_cost
```

---

## 3. 统一LLM接口

为了支持多个AI模型，定义统一的基础接口。

### 3.1 抽象基类

```python
from abc import ABC, abstractmethod
from typing import List, Dict, Tuple

class BaseLLM(ABC):
    """LLM基础接口"""

    def __init__(self, api_key: str, model: str):
        self.api_key = api_key
        self.model = model

    @abstractmethod
    def generate_response(
        self,
        messages: List[Dict[str, str]],
        temperature: float = 0.7,
        max_tokens: int = 1000
    ) -> Tuple[str, Dict[str, int]]:
        """
        生成AI回复

        Args:
            messages: 消息列表
            temperature: 温度参数
            max_tokens: 最大token数

        Returns:
            (回复内容, 使用统计字典)

        Raises:
            RateLimitError: 速率限制错误
            APIError: API错误
        """
        pass

    @abstractmethod
    def calculate_cost(self, usage: Dict[str, int]) -> float:
        """
        计算API成本

        Args:
            usage: 使用统计（prompt_tokens, completion_tokens, total_tokens）

        Returns:
            成本（人民币元）
        """
        pass
```

### 3.2 工厂模式创建客户端

```python
class LLMClientFactory:
    """LLM客户端工厂"""

    @staticmethod
    def create_client(provider: str, api_key: str, model: str) -> BaseLLM:
        """
        创建LLM客户端

        Args:
            provider: 提供商（deepseek或claude）
            api_key: API密钥
            model: 模型名称

        Returns:
            LLM客户端实例

        Raises:
            ValueError: 不支持的提供商
        """
        if provider == "deepseek":
            from bot.src.ai.deepseek_client import DeepSeekClient
            return DeepSeekClient(api_key, model)
        elif provider == "claude":
            from bot.src.ai.claude_client import ClaudeClient
            return ClaudeClient(api_key, model)
        else:
            raise ValueError(f"Unsupported LLM provider: {provider}")
```

---

## 4. 重试策略

### 4.1 指数退避重试

```python
import time

def call_ai_with_retry(
    llm_client: BaseLLM,
    messages: list,
    max_retries: int = 3,
    temperature: float = 0.7,
    max_tokens: int = 1000
) -> tuple[str, dict]:
    """
    AI API调用，带指数退避重试

    Args:
        llm_client: LLM客户端
        messages: 消息列表
        max_retries: 最大重试次数
        temperature: 温度参数
        max_tokens: 最大token数

    Returns:
        (回复内容, 使用统计)

    Raises:
        APIError: 重试失败后抛出
    """
    last_error = None

    for attempt in range(max_retries):
        try:
            return llm_client.generate_response(messages, temperature, max_tokens)
        except RateLimitError as e:
            last_error = e
            if attempt < max_retries - 1:
                # 指数退避：1秒、2秒、4秒
                wait_time = 2 ** attempt
                logging.warning(
                    f"Rate limit hit, retrying in {wait_time}s... "
                    f"(attempt {attempt + 1}/{max_retries})"
                )
                time.sleep(wait_time)
            else:
                logging.error(f"API call failed after {max_retries} retries")
                raise APIError(f"Failed after {max_retries} retries: {str(e)}")
        except APIError as e:
            # 非速率限制错误，立即失败
            raise e

    # 不应该到达这里
    raise last_error
```

### 4.2 重试配置

| 配置项 | 值 | 说明 |
|--------|---|------|
| 最大重试次数 | 3 | 澄清中明确 |
| 重试间隔 | 1s, 2s, 4s | 指数退避 |
| 重试条件 | 仅RateLimitError | 其他错误不重试 |

---

## 5. 错误处理

### 5.1 错误分类

| 错误类型 | 异常类 | HTTP状态码 | 重试 | 用户提示 |
|---------|--------|-----------|------|---------|
| 速率限制 | RateLimitError | 429 | ✅ 是 | "AI服务繁忙，请稍后再试" |
| API密钥无效 | APIError | 401 | ❌ 否 | "AI服务配置错误，请检查API密钥" |
| 参数错误 | APIError | 400 | ❌ 否 | "AI服务参数错误" |
| 服务器错误 | APIError | 500/503 | ✅ 是 | "AI服务暂时不可用" |
| 网络错误 | APIError | - | ✅ 是 | "网络连接失败" |

### 5.2 错误日志记录

```python
# ERROR级别日志
logging.error(f"API call failed: {str(e)}", exc_info=True)

# 警告级别日志（重试中）
logging.warning(f"Retrying after error: {str(e)}")
```

### 5.3 用户友好错误消息

```python
ERROR_MESSAGES = {
    "rate_limit": "抱歉，AI服务暂时繁忙，请稍后再试",
    "invalid_key": "抱歉，AI服务配置错误",
    "server_error": "抱歉，AI服务暂时不可用",
    "network_error": "抱歉，网络连接失败"
}
```

---

## 6. 测试契约

### 6.1 单元测试示例

```python
import unittest
from unittest.mock import Mock, patch

class TestDeepSeekClient(unittest.TestCase):
    def setUp(self):
        self.client = DeepSeekClient(api_key="test-key")

    @patch('bot.src.ai.deepseek_client.OpenAI')
    def test_generate_response_success(self, mock_openai):
        # Mock API响应
        mock_response = Mock()
        mock_response.choices[0].message.content = "测试回复"
        mock_response.usage.prompt_tokens = 10
        mock_response.usage.completion_tokens = 15
        mock_response.usage.total_tokens = 25

        mock_openai.return_value.chat.completions.create.return_value = mock_response

        # 调用
        content, usage = self.client.generate_response([{"role": "user", "content": "测试"}])

        # 验证
        self.assertEqual(content, "测试回复")
        self.assertEqual(usage["total_tokens"], 25)

    def test_rate_limit_error(self):
        # 测试速率限制错误
        with self.assertRaises(RateLimitError):
            # Mock速率限制错误
            pass
```

### 6.2 契约测试

验证API响应格式是否符合契约：

```python
def test_deepseek_response_format():
    """验证DeepSeek响应格式"""
    response = {
        "id": "chatcmpl-abc",
        "choices": [{"message": {"content": "回复"}}],
        "usage": {"total_tokens": 25}
    }

    # 验证必填字段
    assert "id" in response
    assert "choices" in response
    assert len(response["choices"]) > 0
    assert "message" in response["choices"][0]
    assert "content" in response["choices"][0]["message"]
    assert "usage" in response
    assert "total_tokens" in response["usage"]
```

---

## 7. 性能要求

| 指标 | 目标值 | 说明 |
|------|--------|------|
| API响应时间（P95） | <2秒 | 符合SC-001、SC-003 |
| 重试后总响应时间 | <10秒 | 3次重试 + 1+2+4秒等待 |
| 并发处理 | 1个 | 单账户部署，串行处理 |
| API调用量 | <100次/天 | 符合成本控制 |

---

**下一步**: 生成快速启动指南（quickstart.md）
