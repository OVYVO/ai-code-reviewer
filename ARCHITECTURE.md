# AI Code Reviewer 项目架构说明文档

## 1. 项目概述

AI Code Reviewer 是一个基于大语言模型（LLM）的自动化代码审查工具，旨在通过 AI 提供类人化的精准代码改进建议，提升开发效率与代码质量。

### 1.1 核心特性

- **多平台集成**：支持 GitHub、GitLab、Gitea 的 Webhook 自动触发审查
- **双运行模式**：
  - Webhook Server 模式：监听 Pull Request/MR 事件并自动审查
  - CLI 模式：可在 CI 中手动调用进行代码检查
- **智能 Diff 分析**：使用 `parse-diff` 解析代码变更，自动映射行号
- **ChatOps 支持**：在评论中输入 `/review` 可手动触发重新审查
- **并发控制**：使用 `p-queue` 实现全局请求队列，防止 API 超限
- **增量去重机制**：防止对同一问题多次评论
- **多语言支持**：支持配置审查语言（如 en, zh-CN）
- **可扩展 Prompt 配置**：支持自定义提示词模板

## 2. 技术架构

### 2.1 整体架构图

```
┌─────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│   Webhook/CLI   │───▶│  Express Server  │───▶│  Orchestrator    │
└─────────────────┘    └──────────────────┘    └──────────────────┘
                              │                         │
                    ┌─────────┴─────────┐      ┌────────┴────────┐
                    ▼                   ▼      ▼                 ▼
            ┌─────────────┐     ┌────────────┐  ┌────────────┐  ┌────────────┐
            │ GitHub/GitLab│     │  Gitea     │  │  Diff      │  │  OpenAI    │
            │  Adapter    │     │  Adapter   │  │  Parser    │  │  Provider  │
            └─────────────┘     └────────────┘  └────────────┘  └────────────┘
                    │                   │               │               │
                    └───────────────────┼───────────────┼───────────────┘
                                        ▼               ▼
                                ┌─────────────────────────────────┐
                                │        Platform SDKs            │
                                │  • octokit (GitHub)             │
                                │  • @gitbeaker/rest (GitLab)     │
                                │  • axios (Gitea)                │
                                └─────────────────────────────────┘
```

### 2.2 设计模式应用

- **适配器模式**：各 Git 平台（github.ts, gitlab.ts, gitea.ts）实现统一接口
- **单例模式**：日志器（logger.ts）、队列（queue.ts）全局实例管理
- **命令模式**：CLI 工具使用 `commander` 解析指令
- **观察者模式**：Webhook 监听事件驱动流程

## 3. 模块详细说明

### 3.1 核心模块

#### 3.1.1 `core/orchestrator.ts` - 业务协调器

**职责**：整个代码审查流程的核心协调者，负责串联各个组件完成完整的审查流程。

**主要功能**：
- 接收并验证审查事件
- 协调平台适配器获取代码变更
- 调用 AI 提供者进行代码分析
- 处理评论去重和过滤
- 将 AI 结果转换为平台评论格式
- 批量提交审查评论

**关键流程**：
```typescript
async handleEvent(event: ReviewEvent) {
  // 1. 获取变更和现有评论
  const [files, existingComments] = await Promise.all([
    this.platform.getChanges(event),
    this.platform.getReviewComments(event),
  ]);
  
  // 2. 过滤和分析文件
  const targetFiles = files.filter(file => !shouldSkipFile(file.filename));
  
  // 3. 并发分析（通过队列控制）
  const tasks = targetFiles.map(file => analysisQueue.add(() => this.analyzeFile(file)));
  
  // 4. 发布评论
  await this.platform.postReview(event, allComments);
}
```

#### 3.1.2 `interfaces/index.ts` - 接口定义

**职责**：定义系统各组件间的契约和数据结构。

**核心接口**：
- `IPlatformProvider`：平台适配器接口
- `IAIProvider`：AI 提供者接口
- `ReviewEvent`：审查事件结构
- `FileChange`：文件变更信息
- `ReviewComment`：审查评论结构
- `AIReviewResult`：AI 分析结果

### 3.2 平台适配器模块

#### 3.2.1 `platforms/github.ts` - GitHub 适配器

**职责**：实现 GitHub 平台的具体集成逻辑。

**主要功能**：
- 解析 GitHub Webhook 事件
- 获取 Pull Request 文件变更列表
- 获取现有审查评论
- 发布内联评论到指定行

**特色功能**：
- 支持 ChatOps：通过 `/review` 命令触发审查
- 处理 GitHub App 安装认证
- 支持 Draft PR 跳过配置

#### 3.2.2 `platforms/gitlab.ts` - GitLab 适配器

**职责**：实现 GitLab 平台的具体集成逻辑。

**技术特点**：
- 使用 `@gitbeaker/rest` SDK 进行 API 调用
- 通过 Discussion API 实现内联评论
- 复杂的位置对象构造（position object）

**挑战处理**：
- GitLab Merge Request 的位置定位比 GitHub 更复杂
- 需要精确的 SHA 值来确定评论位置

#### 3.2.3 `platforms/gitea.ts` - Gitea 适配器

**职责**：实现 Gitea 平台的集成（基于现有实现推测）。

### 3.3 AI 集成模块

#### 3.3.1 `ai/openai.ts` - OpenAI 提供者

**职责**：与 OpenAI API 进行交互，将代码变更发送给 LLM 分析。

**核心功能**：
- 构造系统提示词和用户提示词
- 调用 OpenAI Chat Completions API
- 解析 JSON 格式的 AI 响应
- 错误处理和重试机制

**提示词工程**：
```typescript
const systemPrompt = `
You are an expert code reviewer.
Your task is to review the provided code diff and identify potential bugs, 
security issues, and bad practices.
Output your review in a strictly JSON format (array of objects).
`;
```

### 3.4 工具模块

#### 3.4.1 `utils/diff.ts` - Diff 解析工具

**职责**：处理代码差异分析和文件过滤。

**主要功能**：
- `shouldSkipFile()`：判断文件是否应该跳过审查
- `getReviewableLines()`：解析 diff 获取可评论的行号

**过滤策略**：
- 二进制文件（图片、字体等）
- Lock 文件（package-lock.json 等）
- 用户配置的忽略模式

#### 3.4.2 `utils/queue.ts` - 并发控制队列

**职责**：全局任务队列管理，防止 API 限流和内存溢出。

```typescript
export const analysisQueue = new PQueue({
  concurrency: parseInt(process.env.CONCURRENCY_LIMIT || '5'),
});
```

#### 3.4.3 `utils/logger.ts` - 日志系统

**职责**：结构化日志记录，支持开发和生产环境不同格式。

**技术选型**：使用 Pino 实现高性能结构化日志。

### 3.5 配置管理模块

#### 3.5.1 `config/index.ts` - 系统配置

**职责**：集中管理所有环境配置和系统参数。

**配置项分类**：
- 平台认证信息（GitHub Token、GitLab Token 等）
- AI 相关配置（API Key、模型选择、提示词）
- 审查规则配置（语言、分支、忽略模式）
- 系统运行配置（端口、并发限制）

**特色功能**：
- 支持从外部文件加载提示词
- 环境变量优先级管理
- 配置验证和默认值设置

### 3.6 入口模块

#### 3.6.1 `server/index.ts` - Webhook 服务器

**职责**：HTTP 服务入口，处理来自各平台的 Webhook 请求。

**主要功能**：
- Express 服务器初始化
- 多平台 Webhook 路由分发
- 事件异步处理
- 开发环境请求调试

**路由设计**：
```
GET  /ping           - 健康检查
POST /webhook        - 统一 Webhook 入口
```

#### 3.6.2 `cli/index.ts` - 命令行工具

**职责**：提供命令行界面，支持手动触发代码审查。

**使用场景**：
- CI/CD 流水线集成
- 本地开发环境测试
- 手动触发特定 PR 审查

**命令选项**：
```bash
aicr run --platform github --pr 123 --repo owner/repo
```

## 4. 业务流转流程

### 4.1 Webhook 触发流程

```mermaid
sequenceDiagram
    participant GH as GitHub
    participant S as Server
    participant O as Orchestrator
    participant P as PlatformAdapter
    participant Q as Queue
    participant AI as OpenAI
    participant G as GitHubAPI

    GH->>S: Webhook Event
    S->>S: 解析事件头识别平台
    S->>P: parseEvent()
    P->>S: 返回 ReviewEvent
    S->>O: 创建 Orchestrator
    O->>P: getChanges() & getReviewComments()
    P->>O: 返回文件列表和现有评论
    loop 每个目标文件
        O->>Q: 加入分析队列
        Q->>AI: analyzeCode()
        AI->>Q: 返回 AI 分析结果
        Q->>O: 处理结果
    end
    O->>P: postReview()
    P->>G: 发布评论
    G->>P: 确认发布
    P->>O: 完成
```

### 4.2 CLI 执行流程

```
用户命令 → CLI 解析 → 初始化平台适配器 → 构造事件对象 → 
调用 Orchestrator → 并发分析文件 → AI 评估 → 生成评论 → 
平台 API 发布 → 完成报告
```

### 4.3 AI 分析流程

```
文件变更 → Diff 解析 → 提示词构造 → 
LLM 调用 → JSON 响应解析 → 
结果验证 → 严重性过滤 → 评论格式化
```

## 5. 关键技术决策

### 5.1 架构决策

| 决策项 | 选择 | 理由 |
|--------|------|------|
| 编程语言 | TypeScript | 强类型支持，更好的开发体验 |
| Web框架 | Express | 轻量级，生态成熟 |
| LLM客户端 | OpenAI SDK | 官方维护，稳定性好 |
| 日志系统 | Pino | 高性能结构化日志 |
| 队列管理 | p-queue | 轻量级，Promise友好 |

### 5.2 平台集成策略

- **统一接口**：通过适配器模式抽象平台差异
- **异步处理**：Webhook 快速响应，后台异步处理
- **错误隔离**：单个文件分析失败不影响整体流程
- **幂等设计**：支持重复触发，通过去重机制避免重复评论

### 5.3 性能优化

- **并发控制**：全局队列限制 AI API 调用并发数
- **增量处理**：只分析变更的文件
- **缓存机制**：评论去重避免重复工作
- **资源清理**：及时释放大对象引用

## 6. 部署和运维

### 6.1 部署方式

1. **Docker 部署**（推荐）
```bash
docker-compose up -d --build
```

2. **源码部署**
```bash
npm install
npm run build
npm start
```

### 6.2 环境配置

关键环境变量：
```bash
# 基础配置
PORT=4000
LOG_LEVEL=info

# 平台认证
GITHUB_TOKEN=xxx
GITLAB_TOKEN=xxx
GITEA_TOKEN=xxx

# AI 配置
AI_API_KEY=sk-xxx
AI_MODEL=gpt-4o
AI_BASE_URL=https://api.openai.com/v1

# 审查配置
REVIEW_LANGUAGE=zh-CN
CONCURRENCY_LIMIT=5
SKIP_DRAFT_PR=true
```

### 6.3 监控要点

- Webhook 响应时间
- AI API 调用成功率
- 队列积压情况
- 内存使用情况
- 平台 API 限流状态

## 7. 扩展性和维护性

### 7.1 扩展点

1. **新增平台支持**：实现 `IPlatformProvider` 接口
2. **新增 AI 提供者**：实现 `IAIProvider` 接口
3. **自定义过滤规则**：扩展现有过滤逻辑
4. **插件系统**：未来可考虑插件化架构

### 7.2 维护建议

- 定期更新依赖包版本
- 监控 API 成本和使用量
- 收集用户反馈优化提示词
- 建立完善的测试覆盖
- 文档持续更新

## 8. 安全考虑

### 8.1 认证安全

- 敏感信息通过环境变量管理
- Webhook 签名验证（待完善）
- Token 权限最小化原则

### 8.2 数据安全

- 不存储敏感代码内容
- 临时数据及时清理
- 日志脱敏处理

### 8.3 系统安全

- Docker 容器以非 root 用户运行
- 适当的资源限制配置
- 网络访问控制策略