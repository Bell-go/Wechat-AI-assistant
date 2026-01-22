<!--
Sync Impact Report:
- Version change: INITIAL → 1.0.0
- Modified principles: N/A (initial creation)
- Added sections: All principles and sections
- Removed sections: N/A (initial creation)
- Templates requiring updates:
  ✅ .specify/templates/plan-template.md (reviewed, aligned)
  ✅ .specify/templates/spec-template.md (reviewed, aligned)
  ✅ .specify/templates/tasks-template.md (reviewed, aligned)
  ⚠ .specify/templates/checklist-template.md (pending review)
- Follow-up TODOs: None
-->

# 微信AI智能助手项目 Constitution

## Core Principles

### I. Compliance and Safety (NON-NEGOTIABLE)

**绝对禁止黄赌毒内容**：系统严格禁止生成、传播或处理任何涉及色情、赌博、毒品的内容。

**防封号优先**：
- 所有功能设计和实现必须优先考虑账号安全，避免触发微信封号机制
- 严格控制消息频率（建议<20条/分钟），添加随机延迟模拟真人行为
- 避免频繁加好友、拉群、批量发送消息等高风险操作
- 不用于商业营销、骚扰、欺诈等违规用途

**内容审查机制**：
- AI系统提示词必须明确禁止生成黄赌毒内容
- 实施关键词过滤，拦截敏感词汇
- 建立回复内容安全检查机制

**理由**：这是项目的核心安全要求。违反微信平台规则会导致账号永久封禁，且传播违法内容违反法律法规。

### II. Account Safety

**测试账号使用**：所有开发和测试必须使用微信小号，严禁使用主账号。

**账号保护**：
- 定期检查账号状态，监控异常登录或功能限制
- 使用非官方协议（Web协议）时必须了解并接受封号风险
- 配置群聊白名单，避免在陌生群聊中触发自动回复
- 支持免打扰模式，允许用户选择性关闭自动回复

**风险意识**：
- 项目文档必须明确提示封号风险
- 用户必须知晓使用后果，责任自负
- 提供紧急停止机制，发现异常可立即停止服务

**理由**：微信对非官方协议容忍度低，使用主账号风险过高。测试账号可降低风险损失。

### III. Cost Control

**性价比优先**：
- 主力使用DeepSeek模型（~1元/百万token）
- 其他模型（Claude、OpenAI等）仅用于对比测试
- 设置每日对话数量限制和token消耗上限

**资源优化**：
- 控制上下文窗口大小（建议1000 tokens以内）
- 避免无效长对话和重复查询
- 本地存储对话记录，减少重复AI调用

**成本监控**：
- 记录每次AI调用的token消耗
- 定期统计API使用量和费用
- 提供成本告警机制

**理由**：个人学习项目需要控制成本，避免因大量API调用产生意外高额费用。

### IV. Learning-Oriented Design

**简单优先**：
- 技术选型偏向简单易学的方案（Python + 开源项目）
- 代码结构清晰，便于阅读和理解
- 避免过度工程化，遵循YAGNI原则

**渐进式开发**：
- 从基础功能开始（私聊回复→群聊互动→扩展功能）
- 支持快速迭代和实验
- 鼓励基于开源项目二次开发，而非从零开始

**技术栈选择**：
- Python 3.8+（学习曲线平缓，生态成熟）
- 基于成熟开源项目（chatgpt-on-wechat）
- JSON文件存储（简单、无需数据库）
- Web协议（免费、适合学习）

**理由**：项目定位为个人学习，目标是学习技术而非构建复杂产品。

### V. Data Privacy

**本地存储**：
- 对话历史仅存储在本地，不上传到第三方服务器
- API密钥、配置文件等敏感信息妥善保管
- 不在公开代码仓库中提交密钥和隐私数据

**隐私保护**：
- 不要求用户提供身份证号、密码等敏感信息
- 对话内容可用于学习研究，但不得传播他人隐私
- 定期备份配置和数据

**理由**：保护用户隐私是基本伦理要求，也是法律法规的强制规定。

## Technical Constraints

**协议限制**：使用Web协议（wechat4u/itchat），功能受限但免费，适合学习测试。

**平台要求**：本地部署（个人笔记本），支持Windows/Mac/Linux。

**技术约束**：
- AI模型必须支持API调用（DeepSeek/Claude/OpenAI）
- 消息响应延迟应控制在2秒以内（避免用户等待过久）
- 系统应支持长时间稳定运行（24小时+）

**兼容性**：
- 支持Python 3.8及以上版本
- 兼容主流操作系统（Windows 10+, macOS 10.14+, Ubuntu 18.04+）

## Development Workflow

**阶段推进**：
- 第1周：环境搭建和快速体验（跑起来再说）
- 第2周：功能测试和熟悉（全面测试功能）
- 第3周：源码阅读和理解（深入理解原理）
- 第4周：简单定制和扩展（修改功能满足需求）
- 第5周+：深度学习和实验（创新应用）

**代码规范**：
- 遵循PEP 8代码风格（Python项目）
- 关键功能必须添加注释（中文）
- 简单功能无需测试（个人学习），核心逻辑建议添加单元测试

**文档要求**：
- 配置文件必须包含示例和说明
- 关键配置项必须有中文注释
- README包含快速启动指南和常见问题

## Governance

**Constitution优先**：本Constitution优先于所有其他开发实践和设计决策。

**修改流程**：
- 重大原则修改需要重新评估项目定位
- 技术细节调整可随需求变更
- 所有修改应记录版本历史

**合规检查**：
- 每次功能开发前必须检查是否符合"Compliance and Safety"原则
- 代码审查必须确认没有引入高风险操作（批量消息、敏感词等）
- 部署前必须验证成本控制机制有效

**紧急停止**：如果发现账号异常、成本失控或安全问题，必须立即停止服务并排查原因。

**版本管理**：
- 遵循语义化版本（MAJOR.MINOR.PATCH）
- MAJOR：重大原则变更、不兼容的架构调整
- MINOR：新增功能、技术栈升级
- PATCH：Bug修复、文档更新、优化改进

**Version**: 1.0.0 | **Ratified**: 2026-01-22 | **Last Amended**: 2026-01-22
