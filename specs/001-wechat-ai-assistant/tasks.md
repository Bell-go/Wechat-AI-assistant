# Tasks: 微信AI智能助手

**Input**: Design documents from `/specs/001-wechat-ai-assistant/`
**Prerequisites**: plan.md ✅, spec.md ✅, research.md ✅, data-model.md ✅, contracts/ ✅

**Tests**: 未明确请求TDD，测试任务为可选（基于Constitution IV，个人学习项目可简化测试）

**Organization**: 任务按用户故事分组，支持每个故事的独立实现和测试

## Format: `[ID] [P?] [Story] Description`

- **[P]**: 可并行运行（不同文件，无依赖）
- **[Story]**: 所属用户故事（US1, US2, US3, US4）
- 描述包含精确文件路径

## Path Conventions

基于plan.md中的项目结构（单体项目，基于chatgpt-on-wechat）:
- 主目录: `bot/`
- 源代码: `bot/src/`
- 配置: `bot/config/`
- 数据: `bot/data/`
- 测试: `tests/unit/`（可选）

---

## Phase 1: Setup (共享基础设施)

**Purpose**: 项目初始化和基础结构

- [X] T001 克隆chatgpt-on-wechat开源项目到本地目录
- [X] T002 创建Python虚拟环境（venv）并激活
- [X] T003 安装项目依赖：pip install -r requirements.txt
- [X] T004 [P] 安装AI模型SDK：pip install openai (跳过anthropic，使用DeepSeek OpenAI兼容API)
- [X] T005 [P] 创建项目目录结构：bot/config/, bot/data/conversations/, bot/data/logs/, bot/data/stats/
- [X] T006 [P] 复制配置文件模板：cp bot/config/config.json.example bot/config/config.json
- [X] T007 [P] 创建敏感词库文件：bot/config/sensitive_keywords.txt
- [X] T008 [P] 配置Git忽略规则：更新.gitignore添加data目录规则

---

## Phase 2: Foundational (阻塞性前置条件)

**Purpose**: 所有用户故事依赖的核心基础设施

**⚠️ CRITICAL**: 在此阶段完成前，不能开始任何用户故事的实现

### 配置管理基础

- [ ] T009 实现配置加载器，支持JSON配置文件读取和验证 in bot/src/utils/config_loader.py
- [ ] T010 [P] 创建默认配置模板（9个配置段） in bot/config/config.json.example
- [ ] T011 [P] 实现配置验证逻辑，检查必填字段 in bot/src/utils/config_loader.py

### 日志基础设施

- [ ] T012 配置Python logging系统（ERROR + INFO级别） in bot/src/utils/logger.py
- [ ] T013 [P] 创建日志文件轮转配置（10MB/file, 5 backups） in bot/src/utils/logger.py

### AI模型基础接口

- [ ] T014 定义LLM统一抽象基类（BaseLLM） in bot/src/ai/base_llm.py
- [ ] T015 [P] 实现LLM客户端工厂类（支持DeepSeek和Claude） in bot/src/ai/llm_factory.py

### 数据存储基础

- [ ] T016 实现JSON文件读写工具类（含文件锁） in bot/src/conversation/storage.py
- [ ] T017 [P] 实现原子写入机制（临时文件+重命名） in bot/src/conversation/storage.py

### 安全与合规基础

- [ ] T018 实现内容过滤基础类（关键词检测） in bot/src/safety/content_filter.py
- [ ] T019 [P] 加载敏感词库（从sensitive_keywords.txt） in bot/src/safety/content_filter.py
- [ ] T020 实现频率限制器（令牌桶算法，<20条/分钟） in bot/src/safety/rate_limiter.py

### 对话管理基础

- [ ] T021 实现会话管理器（私聊/群聊会话隔离） in bot/src/conversation/session_manager.py
- [ ] T022 [P] 实现上下文管理器（滑动窗口，~1000 tokens） in bot/src/conversation/context_manager.py

**Checkpoint**: 基础设施就绪 - 用户故事实现现在可以并行开始

---

## Phase 3: User Story 1 - 私聊自动回复 (Priority: P1) 🎯 MVP

**Goal**: 实现私聊场景下的AI智能回复，支持上下文记忆（3-5轮对话）

**Independent Test**: 向机器人发送私聊消息"你好"，验证2秒内回复；进行多轮对话，验证记住上下文

### Implementation for User Story 1

#### 微信协议集成

- [ ] T023 [US1] 实现itchat客户端封装（Web协议，登录、消息监听） in bot/src/wechat/itchat_client.py
- [ ] T024 [US1] 实现私聊消息处理器（监听、路由） in bot/src/wechat/message_handler.py

#### AI模型集成 - DeepSeek

- [ ] T025 [US1] 实现DeepSeek客户端（继承BaseLLM，使用openai SDK） in bot/src/ai/deepseek_client.py
- [ ] T026 [US1] 实现指数退避重试机制（1s, 2s, 4s，最多3次） in bot/src/ai/deepseek_client.py
- [ ] T027 [US1] 实现token成本计算（¥1/百万tokens） in bot/src/ai/deepseek_client.py

#### 私聊对话流程

- [ ] T028 [US1] 实现私聊消息路由逻辑（配置触发词前缀） in bot/src/wechat/message_handler.py
- [ ] T029 [US1] 集成上下文管理器（加载私聊会话历史，构建上下文） in bot/src/conversation/context_manager.py
- [ ] T030 [US1] 调用DeepSeek API生成回复（传入上下文） in bot/src/wechat/message_handler.py
- [ ] T031 [US1] 添加消息到私聊会话历史（JSON存储） in bot/src/conversation/storage.py

#### 安全与限流

- [ ] T032 [US1] 集成内容过滤器（检测并记录敏感内容） in bot/src/safety/content_filter.py
- [ ] T033 [US1] 集成频率限制器（<20条/分钟 + 随机延迟1-3秒） in bot/src/safety/rate_limiter.py

#### 程序入口

- [ ] T034 [US1] 实现主程序入口（扫码登录、启动监听、优雅退出） in bot/main.py

**Checkpoint**: 私聊自动回复功能完整并可独立测试 - MVP达成！

---

## Phase 4: User Story 3 - AI模型集成与成本控制 (Priority: P1)

**Goal**: 支持在DeepSeek和Claude之间切换，记录token消耗，生成每日统计

**Independent Test**: 修改config.json切换AI模型，重启后验证回复来自新模型；检查每日统计文件生成

### Implementation for User Story 3

#### Claude模型集成

- [ ] T035 [P] [US3] 实现Claude客户端（继承BaseLLM，使用anthropic SDK） in bot/src/ai/claude_client.py
- [ ] T036 [P] [US3] 实现消息格式转换（DeepSeek → Claude） in bot/src/ai/claude_client.py
- [ ] T037 [US3] 实现Claude成本计算（输入¥0.25/百万tokens，输出¥1.25/百万tokens） in bot/src/ai/claude_client.py

#### 模型切换与配置

- [ ] T038 [US3] 更新LLM工厂类，支持运行时模型切换（读配置） in bot/src/ai/llm_factory.py
- [ ] T039 [US3] 集成多模型支持到消息处理器（根据配置选择LLM） in bot/src/wechat/message_handler.py

#### Token消耗记录

- [ ] T040 [US3] 实现token使用记录（每次API调用记录INFO日志） in bot/src/utils/stats.py
- [ ] T041 [P] [US3] 定义DailyStats数据结构（date, total_messages, total_tokens, total_cost等） in bot/src/utils/stats.py

#### 每日统计生成

- [ ] T042 [US3] 实现每日统计汇总逻辑（遍历所有会话文件） in bot/src/utils/stats.py
- [ ] T043 [US3] 实现定时任务（每日凌晨3点生成统计） in bot/main.py
- [ ] T044 [US3] 保存每日统计到JSON文件（bot/data/stats/daily_stats_YYYY-MM-DD.json） in bot/src/utils/stats.py

#### 成本控制

- [ ] T045 [US3] 实现每日对话数量限制（检查配置，超限停止回复） in bot/src/conversation/session_manager.py
- [ ] T046 [US3] 添加成本告警日志（超过阈值时记录WARNING） in bot/src/utils/stats.py

**Checkpoint**: 多模型支持和成本控制完成 - 可监控和控制API费用

---

## Phase 5: User Story 2 - 群聊智能互动 (Priority: P2)

**Goal**: 在群聊中响应@提及，每个群聊维护独立对话上下文

**Independent Test**: 创建测试群，@机器人验证回复；创建多个群，验证上下文隔离

### Implementation for User Story 2

#### 群聊消息处理

- [ ] T047 [US2] 扩展消息处理器，支持群聊消息监听 in bot/src/wechat/message_handler.py
- [ ] T048 [US2] 实现@提及检测逻辑（匹配@bot或配置的前缀） in bot/src/wechat/message_handler.py
- [ ] T049 [US2] 实现群聊白名单过滤（检查配置，非白名单群不响应） in bot/src/wechat/message_handler.py

#### 群聊会话隔离

- [ ] T050 [US2] 扩展会话管理器，支持群聊会话（按group_id隔离） in bot/src/conversation/session_manager.py
- [ ] T051 [US2] 实现群聊消息存储（格式：group_{wxid}.json，含sender字段） in bot/src/conversation/storage.py
- [ ] T052 [US2] 集成上下文管理器到群聊场景（独立上下文） in bot/src/conversation/context_manager.py

#### 群聊回复逻辑

- [ ] T053 [US2] 实现群聊回复生成（调用AI，传入群聊上下文） in bot/src/wechat/message_handler.py
- [ ] T054 [US2] 发送群聊回复（@提及用户） in bot/src/wechat/itchat_client.py

**Checkpoint**: 群聊智能互动完成 - 每个群聊独立上下文

---

## Phase 6: User Story 4 - 对话历史管理 (Priority: P2)

**Goal**: 实现对话历史持久化、会话过期、自动清理

**Independent Test**: 多轮对话后重启机器人，验证记住上下文；等待会话过期，验证重新开始

### Implementation for User Story 4

#### 对话持久化

- [ ] T055 [US4] 实现会话文件创建逻辑（收到首条消息时） in bot/src/conversation/storage.py
- [ ] T056 [US4] 实现会话更新逻辑（每次收发消息后更新updated_at、messages等） in bot/src/conversation/storage.py

#### 会话过期机制

- [ ] T057 [US4] 实现会话过期检测（last_activity > 1小时） in bot/src/conversation/session_manager.py
- [ ] T058 [US4] 实现过期会话清理（删除过期上下文） in bot/src/conversation/session_manager.py

#### 自动清理策略

- [ ] T059 [US4] 实现30天自动清理逻辑（启动时执行） in bot/src/conversation/storage.py
- [ ] T060 [US4] 实现定时清理任务（每日凌晨3点执行） in bot/main.py
- [ ] T061 [US4] 记录清理日志（删除的会话数量） in bot/src/utils/logger.py

#### 数据完整性保证

- [ ] T062 [US4] 集成文件锁机制（防止并发写入） in bot/src/conversation/storage.py
- [ ] T063 [US4] 实现数据备份（每日备份对话文件） in bot/main.py

**Checkpoint**: 对话历史管理完成 - 30天自动清理，会话过期机制

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: 影响多个用户故事的改进

### 文档与部署

- [ ] T064 创建README.md（项目说明、部署指南、常见问题） in bot/README.md
- [ ] T065 [P] 创建配置文件示例（含详细中文注释） in bot/config/config.json.example
- [ ] T066 [P] 创建快速启动指南（参考quickstart.md） in bot/QUICKSTART.md

### 安全加固

- [ ] T067 实现紧急停止机制（检测账号异常立即暂停） in bot/src/safety/emergency_stop.py
- [ ] T068 [P] 添加登录状态监控（定期检查账号在线状态） in bot/src/wechat/itchat_client.py
- [ ] T069 [P] 实现敏感词库更新机制（支持从文件动态加载） in bot/src/safety/content_filter.py

### 性能优化

- [ ] T070 优化上下文窗口管理（token估算算法优化） in bot/src/conversation/context_manager.py
- [ ] T071 添加随机延迟模拟真人（1-3秒） in bot/src/safety/rate_limiter.py

### 错误处理与日志

- [ ] T072 增强错误日志记录（记录ERROR级别日志，含堆栈跟踪） in bot/src/utils/logger.py
- [ ] T073 添加API调用失败统计（在每日统计中记录error_counts） in bot/src/utils/stats.py
- [ ] T074 [P] 实现友好错误消息（向用户显示"AI服务繁忙，请稍后再试"） in bot/src/wechat/message_handler.py

### 功能完善

- [ ] T078 实现用户忽略列表检查逻辑（读取配置，对忽略用户不回复） in bot/src/wechat/message_handler.py

### 验证与测试

- [ ] T075 按照quickstart.md验证完整部署流程
- [ ] T076 验证所有用户故事验收场景（US1, US2, US3, US4）
- [ ] T077 验证Constitution合规性（防封号、成本控制、数据隐私）

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: 无依赖 - 可立即开始
- **Foundational (Phase 2)**: 依赖Setup完成 - 阻塞所有用户故事
- **User Stories (Phase 3-6)**: 全部依赖Foundational完成
  - US1 (P1): 私聊自动回复
  - US3 (P1): AI模型集成与成本控制
  - US2 (P2): 群聊智能互动
  - US4 (P2): 对话历史管理
- **Polish (Phase 7)**: 依赖所有期望的用户故事完成

### User Story Dependencies

- **User Story 1 (P1)**: Foundational完成后可开始 - 无其他故事依赖（MVP核心）
- **User Story 3 (P1)**: Foundational完成后可开始 - 扩展US1的AI能力，但US1可独立运行
- **User Story 2 (P2)**: Foundational完成后可开始 - 依赖US1的消息处理器，但独立功能
- **User Story 4 (P2)**: Foundational完成后可开始 - 增强所有故事的对话管理

### Within Each User Story

- 消息处理器 → AI客户端 → 对话管理 → 安全集成 → 程序入口
- US1必须完成（MVP）
- US3增强US1（可选但推荐）
- US2和US4为P2功能

### Parallel Opportunities

- Phase 1: 所有标记[P]的任务可并行（T004, T005, T006, T007, T008）
- Phase 2: 所有标记[P]的任务可并行（T010, T011, T013, T015, T017, T019, T022）
- Phase 3 US1: 无并行任务（串行依赖）
- Phase 4 US3: T035和T036可并行
- Phase 5 US2: 无并行任务
- Phase 6 US4: 无并行任务
- Phase 7: T065, T066, T068, T069, T071, T073, T074可并行

---

## Parallel Example: Foundational Phase

```bash
# 并行启动所有配置相关任务:
Task: "创建默认配置模板（9个配置段） in bot/config/config.json.example"
Task: "实现配置验证逻辑 in bot/src/utils/config_loader.py"

# 并行启动所有安全基础任务:
Task: "加载敏感词库 in bot/src/safety/content_filter.py"
Task: "实现频率限制器 in bot/src/safety/rate_limiter.py"
Task: "实现上下文管理器 in bot/src/conversation/context_manager.py"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only - 私聊自动回复)

1. 完成 Phase 1: Setup (T001-T008)
2. 完成 Phase 2: Foundational (T009-T022) - **CRITICAL**
3. 完成 Phase 3: User Story 1 (T023-T034)
4. **STOP and VALIDATE**: 测试私聊自动回复
5. 部署MVP - 可独立使用的微信AI助手

**MVP范围**: 私聊智能回复 + DeepSeek集成 + 上下文记忆 + 安全过滤

### Incremental Delivery（增量交付）

1. Setup + Foundational → 基础设施就绪
2. Add US1 (私聊) → 测试独立 → 部署MVP！
3. Add US3 (多模型+成本控制) → 测试独立 → 部署v1.1
4. Add US2 (群聊) → 测试独立 → 部署v1.2
5. Add US4 (对话管理) → 测试独立 → 部署v1.3
6. Polish → 最终版本v2.0

### Parallel Team Strategy（多人并行策略）

如果有多个开发者：

1. 团队一起完成Setup + Foundational
2. Foundational完成后：
   - Developer A: User Story 1 (私聊) - P1优先级
   - Developer B: User Story 3 (AI集成) - P1优先级
   - Developer C: 准备User Story 2或4 (P2功能)
3. 故事独立完成并集成

---

## Task Count Summary

- **Total Tasks**: 78
- **Setup (Phase 1)**: 8 tasks
- **Foundational (Phase 2)**: 14 tasks
- **User Story 1 (Phase 3)**: 12 tasks (MVP核心)
- **User Story 3 (Phase 4)**: 12 tasks
- **User Story 2 (Phase 5)**: 8 tasks
- **User Story 4 (Phase 6)**: 9 tasks
- **Polish (Phase 7)**: 15 tasks

### Parallel Opportunities

- **High**: Phase 1 (5/8 tasks), Phase 2 (4/14 tasks), Phase 7 (8/15 tasks)
- **Medium**: Phase 3 (0 tasks, 串行依赖), Phase 4 (2/12 tasks)
- **Low**: Phase 5 (0 tasks), Phase 6 (0 tasks)

### Independent Test Criteria

- **US1**: 私聊消息2秒内回复，多轮对话记住上下文
- **US2**: 群聊@触发回复，不同群聊上下文隔离
- **US3**: 切换AI模型生效，每日统计文件生成
- **US4**: 会话过期机制，30天自动清理

---

## Notes

- [P] 任务 = 不同文件，无依赖，可并行
- [Story] 标签映射任务到特定用户故事（US1-US4）
- 每个用户故事应独立可完成和测试
- Constitution已验证，所有任务符合安全、成本、学习导向原则
- 基于开源项目chatgpt-on-wechat，大量功能已提供，主要是定制和集成
- Commit建议：每个任务或逻辑组后提交
- 在任何checkpoint停止以独立验证故事
- 避免模糊任务、同文件冲突、破坏独立性的跨故事依赖
