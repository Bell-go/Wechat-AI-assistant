# Implementation Plan: 微信AI智能助手

**Branch**: `001-wechat-ai-assistant` | **Date**: 2026-01-22 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-wechat-ai-assistant/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

构建一个个人学习使用的微信AI智能助手，实现私聊和群聊的智能自动回复功能。基于开源项目chatgpt-on-wechat（Python）进行二次开发，集成DeepSeek/Claude等AI大模型，支持上下文记忆、对话历史管理、内容安全过滤和成本控制。核心目标是学习微信机器人开发和AI应用开发技术，采用简单易学的技术栈（Python + Web协议 + JSON存储），强调防封号优先、成本可控和本地数据隐私保护。

## Technical Context

**Language/Version**: Python 3.8+
**Primary Dependencies**:
- chatgpt-on-wechat（开源框架，基于itchat或wechaty）
- openai（DeepSeek API兼容层）
- anthropic（Claude API SDK）
- 标准库：json, logging, datetime, re, asyncio

**Storage**: JSON文件（本地存储对话历史和配置）
**Testing**: pytest（核心逻辑单元测试，可选）
**Target Platform**: 本地部署（Windows 10+, macOS 10.14+, Ubuntu 18.04+）
**Project Type**: single（单体应用，命令行运行）
**Performance Goals**:
- 消息响应时间：95%请求<2秒
- 消息处理吞吐：<20条/分钟（防封号限制）
- 系统稳定性：连续运行24小时+无崩溃

**Constraints**:
- 使用Web协议（wechat4u/itchat），功能受限但免费
- 消息频率严格<20条/分钟，添加随机延迟模拟真人
- 上下文窗口限制~1000 tokens
- 单用户单账户部署（无多租户）

**Scale/Scope**:
- 预期消息量：<100条/天（中等个人使用）
- 对话历史存储：<1 GB（JSON文件，30天自动清理）
- 并发用户：1个微信账户，支持多个私聊用户和群聊会话

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### I. Compliance and Safety (NON-NEGOTIABLE) ✅ PASS

**要求**：绝对禁止黄赌毒内容，防封号优先

**验证**：
- FR-018: 系统检测并记录敏感内容（事后审计模式）
- FR-019: 节流消息频率<20条/分钟，带随机延迟
- FR-020: 提供紧急停止机制
- SC-007: 100%检测并记录违禁内容
- SC-008: 保持消息频率<20条/分钟
- PRD明确使用测试小号，避免主号风险

**结论**：✅ 通过 - 所有关键安全机制已明确到功能需求和成功标准

### II. Account Safety ✅ PASS

**要求**：测试账号使用，账号保护机制

**验证**：
- 假设#1: 明确使用辅助微信账户（非主号）
- FR-015: 支持群组白名单（避免陌生群聊触发）
- FR-016: 支持忽略列表（免打扰模式）
- 边界情况：涵盖账号登出/封禁检测和暂停机制

**结论**：✅ 通过 - 账号安全要求已涵盖

### III. Cost Control ✅ PASS

**要求**：性价比优先，成本监控

**验证**：
- FR-004: 支持DeepSeek（主力模型，~1元/百万token）
- FR-009: 上下文窗口管理（限制~1000 tokens）
- FR-012: 记录每次AI调用的token消耗
- FR-014: 生成每日汇总统计（总消息数、总token消耗、总成本）
- SC-004: 月度AI API成本<150元（中等使用）

**结论**：✅ 通过 - 成本控制机制完整

### IV. Learning-Oriented Design ✅ PASS

**要求**：简单优先，基于开源项目，渐进式开发

**验证**：
- PRD首选方案：chatgpt-on-wechat（Python，32k+ stars）
- 假设#4: Python 3.8+（学习曲线平缓）
- FR-008: JSON文件存储（简单，无需数据库）
- 用户故事优先级：P1私聊→P2群聊→P2对话管理（渐进式）
- 范围外：明确排除复杂功能（插件系统、管理界面、云部署等）

**结论**：✅ 通过 - 符合学习导向设计原则

### V. Data Privacy ✅ PASS

**要求**：本地存储，隐私保护

**验证**：
- FR-008: 本地JSON文件存储（不上传第三方）
- FR-008: 自动删除30天前的对话历史
- 假设#9: 本地文件系统存储（<1 GB）
- 范围外：明确排除身份验证、API端点（避免外部暴露）

**结论**：✅ 通过 - 隐私保护要求已满足

### Overall Constitution Check Result: ✅ **ALL GATES PASSED**

所有核心原则均已通过验证，可以进入Phase 0研究阶段。

---

## Phase 0: Research & Technical Decisions ✅ COMPLETE

**Output**: [research.md](./research.md)

### 研究摘要

已完成9个关键技术决策研究，所有"NEEDS CLARIFICATION"已解决：

1. **微信协议方案**: itchat（Web协议）- 免费、简单、学习友好
2. **AI模型集成**: DeepSeek为主力，Claude为备选 - 成本效益最优
3. **对话历史存储**: JSON文件存储，30天自动清理 - 简单、可读
4. **上下文窗口管理**: 滑动窗口策略，限制~1000 tokens - 平衡成本与体验
5. **内容安全过滤**: 关键词黑名单 + 事后审计模式 - 符合Constitution要求
6. **消息频率控制**: 令牌桶算法，<20条/分钟 + 随机延迟 - 防封号
7. **日志监控**: ERROR + INFO两级，每日汇总统计 - 满足可观察性要求
8. **API失败重试**: 指数退避3次（1s, 2s, 4s）- 可靠性优先
9. **配置文件格式**: JSON配置，支持热重载 - 灵活易用

### 关键技术风险缓解

| 风险 | 缓解措施 | 状态 |
|------|---------|------|
| itchat登录失败 | 使用测试小号，登录重试 | ✅ 已规划 |
| 微信账号被封 | 严格频率控制，敏感词过滤 | ✅ 已规划 |
| AI API成本超支 | Token限制，每日统计，成本告警 | ✅ 已规划 |
| Web协议失效 | 基于成熟开源项目，社区支持 | ✅ 已规划 |
| 对话上下文混乱 | 会话隔离，上下文测试 | ✅ 已规划 |

---

## Phase 1: Design & Contracts ✅ COMPLETE

**Output**:
- [data-model.md](./data-model.md) - 数据模型设计
- [contracts/ai-api-interface.md](./contracts/ai-api-interface.md) - AI模型接口契约
- [quickstart.md](./quickstart.md) - 快速启动指南

### 1. 数据模型设计

**核心实体**（5个）:
1. **Conversation（对话）**: 私聊/群聊会话，30天生命周期
2. **Message（消息）**: 单次消息交换，嵌入Conversation中
3. **Configuration（配置）**: 系统配置文件（9个配置段）
4. **DailyStats（每日统计）**: 成本监控和使用分析
5. **SensitiveKeywords（敏感词库）**: 内容安全过滤

**存储策略**:
- JSON文件存储（`data/conversations/`）
- 按会话隔离（`private_{wxid}.json`, `group_{wxid}.json`）
- 30天自动清理（启动时 + 每日凌晨3点）
- 文件锁 + 原子写入保证数据完整性

### 2. AI模型接口契约

**支持模型**:
- **DeepSeek**: OpenAI兼容API，¥1/百万tokens（主力）
- **Claude**: Anthropic API，¥0.25-1.25/百万tokens（备选）

**统一接口**:
```python
class BaseLLM(ABC):
    @abstractmethod
    def generate_response(messages, temperature, max_tokens) -> (str, dict):
        pass

    @abstractmethod
    def calculate_cost(usage) -> float:
        pass
```

**重试策略**: 指数退避3次（1s, 2s, 4s），仅重试RateLimitError

### 3. 快速启动指南

**部署流程**（5步，30分钟）:
1. 克隆chatgpt-on-wechat项目
2. 创建Python虚拟环境
3. 安装依赖（requirements.txt）
4. 配置项目（config.json）
5. 启动并扫码登录

**测试验证**:
- ✅ 私聊自动回复
- ✅ 多轮对话（上下文记忆）
- ✅ 群聊@触发回复
- ✅ 会话过期机制

### 4. Agent Context Update

✅ 已更新Claude Code agent上下文文件（CLAUDE.md），添加：
- Language: Python 3.8+
- Storage: JSON文件（本地存储对话历史）
- Project Type: 单体应用

### 5. Post-Design Constitution Re-verification ✅ ALL GATES STILL PASS

Phase 1设计完成后，重新验证所有Constitution原则：

**I. Compliance and Safety**:
- ✅ contracts/ai-api-interface.md: 定义了内容过滤接口
- ✅ data-model.md: SensitiveKeywords实体（敏感词库）
- ✅ research.md Decision 5: 关键词黑名单 + 事后审计
- ✅ research.md Decision 6: 令牌桶算法，<20条/分钟

**II. Account Safety**:
- ✅ quickstart.md: 强调使用微信小号
- ✅ data-model.md: 配置支持群组白名单、用户忽略列表
- ✅ research.md Decision 1: itchat Web协议风险已明确

**III. Cost Control**:
- ✅ contracts/ai-api-interface.md: 成本计算公式（DeepSeek ¥1/百万tokens）
- ✅ data-model.md: DailyStats实体（每日成本统计）
- ✅ research.md Decision 2: DeepSeek为主力模型
- ✅ research.md Decision 4: 上下文窗口限制1000 tokens

**IV. Learning-Oriented Design**:
- ✅ Project Structure: 基于chatgpt-on-wechat单体项目
- ✅ data-model.md: JSON文件存储（简单，无需数据库）
- ✅ quickstart.md: 30分钟快速部署流程
- ✅ research.md Decision 1: itchat学习曲线平缓

**V. Data Privacy**:
- ✅ data-model.md: 本地JSON存储，不上传第三方
- ✅ data-model.md: 30天自动清理策略
- ✅ Project Structure: 明确排除身份验证、API端点

**结论**: Phase 1设计完全符合Constitution所有原则，无违规项。

---

## Phase 2: Implementation Planning (NEXT STEP)

**Next Command**: `/speckit.tasks`

**Input**: Phase 0 (research.md) + Phase 1 (data-model.md, contracts/, quickstart.md)

**Output**: tasks.md - 可执行的任务分解

**Task Organization**:
- 按用户故事分组（US1: 私聊, US2: 群聊, US3: AI集成, US4: 对话管理）
- 每个用户故事独立可测试和交付
- 优先级：P1（私聊、AI集成）→ P2（群聊、对话管理）

---

## Project Structure

### Documentation (this feature)

```text
specs/001-wechat-ai-assistant/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
│   └── ai-api-interface.md  # AI模型接口契约
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
# 基于开源项目chatgpt-on-wechat的单体项目结构
# 核心框架已提供基础架构，本项目进行二次开发和定制

bot/                           # 机器人主目录（基于chatgpt-on-wechat）
├── config/                    # 配置文件目录
│   ├── config.json            # 主配置文件（AI模型、API密钥、触发词等）
│   └── config.json.example    # 配置文件示例（模板）
├── data/                      # 数据存储目录
│   ├── conversations/         # 对话历史JSON文件
│   └── logs/                  # 日志文件（INFO和ERROR级别）
├── src/                       # 源代码目录
│   ├── wechat/                # 微信协议适配层
│   │   ├── itchat_client.py   # itchat客户端封装（Web协议）
│   │   └── message_handler.py # 消息处理器（监听、路由）
│   ├── ai/                    # AI模型集成层
│   │   ├── deepseek_client.py # DeepSeek API客户端
│   │   ├── claude_client.py   # Claude API客户端
│   │   └── base_llm.py        # LLM基类（统一接口）
│   ├── conversation/          # 对话管理层
│   │   ├── context_manager.py # 上下文管理（token限制、上下文窗口）
│   │   ├── session_manager.py # 会话管理（私聊/群聊隔离）
│   │   └── storage.py         # JSON存储管理（读写、清理）
│   ├── safety/                # 安全与合规层
│   │   ├── content_filter.py  # 内容过滤（敏感词检测）
│   │   └── rate_limiter.py    # 频率限制（<20条/分钟）
│   └── utils/                 # 工具模块
│       ├── logger.py          # 日志工具
│       └── stats.py           # 统计工具（每日汇总）
├── main.py                    # 程序入口（扫码登录、启动监听）
├── requirements.txt           # Python依赖清单
└── README.md                  # 项目说明文档

tests/                         # 测试目录（可选，核心逻辑单元测试）
├── unit/                      # 单元测试
│   ├── test_content_filter.py # 内容过滤测试
│   ├── test_rate_limiter.py   # 频率限制测试
│   └── test_context_manager.py# 上下文管理测试
└── fixtures/                  # 测试数据
    └── test_conversations.json

doc/                           # 项目文档
├── PRD.md                     # 产品需求文档
└── DEVELOPMENT_GUIDE.md       # 开发指南（第1-5周学习路线）
```

**Structure Decision**: 选择单体项目结构（Option 1），基于开源项目chatgpt-on-wechat进行二次开发。该结构符合"Learning-Oriented Design"原则 - 简单、易理解、快速上手，适合个人学习项目。所有功能模块集中在单一仓库，便于源码阅读和理解。测试目录为可选（Constitution允许个人学习项目简化测试）。

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

无需填写 - Constitution检查全部通过，无违规项需要说明。
