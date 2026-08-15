# resume-kb-to-feishu · 简历 → 飞书面试复习知识库

> 输入任意简历，自动生成「技能知识点 + 项目深度复盘 + 面试题库」三部分图文并茂的面试复习知识库，一键发布到你的飞书知识空间。

`SKILL.md` 是一份 AI 可读的技能定义：任何接入 lark-cli 的 AI Agent 加载它之后，只需收到一份简历，就能自动完成从简历解析、文档生成、质量检查到飞书发布的全流程，产出**每篇都含 Mermaid 图 + 对比表 + 代码示例 + 预设面试题**的复习文档。

---

## ✨ 功能特性

| 特性 | 说明 |
|---|---|
| 📋 简历全量覆盖 | 每个技能点 1 篇复习文档（IoC/AOP/事务/MVC/JWT/MySQL/Redis/MQ/工程化/AI编程/全栈/工程素养…），每个项目 1 篇深度复盘 |
| 🧠 WHY→WHAT→HOW 方法论 | 每个知识点从「为什么需要」推导，配 ≥3 个方案对比 + Trade-off 权衡，杜绝"只讲技术不讲原因" |
| 📊 图文并茂 | 每篇 ≥4 张 Mermaid 图 + ≥4 张表格（知识地图/时序图/状态图/ER 图/对比表），飞书原生渲染 |
| 💻 代码对照 | 每个方案带 ❌错误示范 + ✅正确示范，中文注释讲清"为什么错/为什么对" |
| 🎯 面试题库 | 自动生成约 70 题分 8 类（Java/Spring/MySQL/Redis/分布式/消息队列/项目深挖/行为面试 STAR），高频题标 ⭐，附 30 分钟模拟面试流程 |
| 🔍 项目深挖 | 每个项目亮点 = 一个"图文包"（痛点→方案对比→时序图→面试追问），简历量化数字配"口径解释话术" |
| 🔒 数字零编造 | 只使用简历原文数字，自动检查并拦截 QPS/万级/99.9% 等编造指标 |
| 📦 自动交付 | 创建私有知识空间 → 建目录 → 发布 18 篇左右文档 → 验证 revision → 返回全部链接 |

## 🎯 适用场景

- **求职者**：准备 Java/后端/全栈/算法等岗位面试，需要把简历上的每个技能点都复习到位
- **应届生/实习生**：简历项目经历少但技能条目多，需要系统梳理知识体系
- **转岗/跳槽**：一份简历对应一个新知识库，不同岗位可以各生成一份定制题库
- **技术教练/老师**：批量为学生生成个性化面试复习资料
- **面试官**：把候选人简历转成结构化考察清单，快速定位提问点

## 🚀 使用方法

在支持技能加载的 AI Agent（如接入 lark-cli 的 Claude Code / CodeBuddy / DSH 等）中触发：

```
/resume-kb-to-feishu <简历内容或文件路径> [目标位置]
```

| 参数 | 说明 |
|---|---|
| 简历内容 | 直接粘贴简历全文，或给出本地文件路径（支持 Markdown/纯文本） |
| 目标位置（可选） | 不填 → 自动新建知识空间「`<姓名>面试复习知识库`」<br>知识空间名 → 在指定空间内新建目录<br>Wiki 父节点 URL → 在其下新建目录节点 |

**示例**

```
/resume-kb-to-feishu （粘贴简历全文）
/resume-kb-to-feishu ./resume.md
/resume-kb-to-feishu ./resume.md https://xxx.feishu.cn/wiki/<父节点token>
```

**完整流程（约 30~50 分钟自动完成）**

```mermaid
flowchart LR
    A[简历输入] --> B[阶段一 解析与规划<br/>技能点/项目/题库清单]
    B --> C[阶段二 生成文档<br/>SPEC + 并行子代理<br/>每篇 8~15KB]
    C --> D[阶段三 QA 检查<br/>Mermaid/箭头/数字<br/>文件大小]
    D --> E[阶段四 飞书发布<br/>建空间/节点/写入<br/>验证 revision]
    E --> F[阶段五 交付<br/>全部链接清单]
```

## 📐 生成的知识库结构示例（某java开发求职简历）

```
知识空间「<姓名>面试复习知识库」
├── 00-知识库导览与复习路线          # 全景 mindmap + 4 周复习计划 + 自查清单
├── 第一部分 · 技能知识点复习         # 13 篇左右，每个技能点 1 篇
│   ├── 01-Spring Boot 核心：IoC 与 Bean 生命周期
│   ├── 02-AOP 切面编程
│   ├── 03-声明式事务与全局异常处理
│   ├── 04-Spring MVC 请求处理链路
│   ├── 05-Spring Security + JWT 鉴权体系
│   ├── 06-MyBatis-Plus 与 MySQL 实战
│   ├── 07-Redis 缓存策略与一致性
│   ├── 08-Redisson 分布式锁
│   ├── 09-消息队列：RabbitMQ 与 RocketMQ 削峰
│   ├── 10-工程化：Maven-Docker-RESTful-Swagger-Playwright
│   ├── 11-AI 辅助编程与 RAG 知识库
│   ├── 12-全栈基础：TypeScript-Node.js-Vue3-NestJS
│   └── 13-工程素养：Linux-Git-HTTP 排查
├── 第二部分 · 项目深度复盘           # 每个简历项目 1 篇
│   ├── NN-项目复盘：<项目A>          # 架构图 + 亮点图文包 + 20+ 面试题
│   └── NN-项目复盘：<项目B>
└── 第三部分 · 面试题库与 STAR 话术
    └── NN-面试高频题库与 STAR 话术    # 70 题 / 8 类 / 高频 ⭐ / 模拟面试流程
```

> 文档数量随简历内容自动增减：技能点多就多分几篇，大项目可拆两篇，小简历可精简到核心 6~7 篇。

## 📋 质量保证（内置铁律）

1. **图文并茂**：每篇 ≥4 张 Mermaid 图 + ≥4 张表格；仅用飞书支持类型（flowchart/sequenceDiagram/stateDiagram/erDiagram/classDiagram/mindmap/gantt）
2. **先问题后技术**：WHY（痛点/生活类比）→ WHAT（能力清单）→ HOW（≥3 方案对比 + Trade-off）→ 代码对照 → 时序图 → 面试追问
3. **数字零编造**：简历原文数字保留并配口径话术；QPS/万级/99.9% 等指标自动拦截
4. **发布前 QA**：脚本检查 Mermaid 花括号、代码块 ASCII 箭头、不支持图表类型、文件大小
5. **发布后验证**：逐篇确认 `revision_id > 1`，抽查 Mermaid 渲染为飞书图表

## 📁 仓库结构

```
resume-kb-to-feishu/
├── SKILL.md                        # 技能主文件（AI 加载入口）
├── references/
│   ├── resume-kb-structure.md      # 知识库目录模板 + 技能点拆分对照表
│   ├── doc-template.md             # 概念篇 8 段式 / 项目复盘篇 / 题库篇模板
│   ├── qa-checks.md                # 发布前自查清单 + PowerShell QA 脚本
│   └── publish-workflow.md         # 飞书发布全流程（新版 CLI 语法）
```

## 🔧 安装与接入

### 依赖

- [lark-cli](https://open.larksuite.com/document/mcp_open_tools/feishu-cli-let-ai-actually-do-your-work-in-feishu)（v1.0.86+）并完成授权：`lark-cli auth login --domain all`
- 所需飞书权限：`wiki:space:write_only`、`wiki:node:create`、`docx:document:write_only`、`docx:document:readonly`（user 身份）

### 接入 AI Agent

```bash
# 克隆到本机
git clone https://github.com/Cup-fish/resume-kb-to-feishu.git

# 放入 Agent 的技能目录（以 Claude Code / DSH 为例）
# 将 SKILL.md 与 references/ 复制到：
#   ~/.agents/skills/lark-resume-kb-to-feishu/
#   （或其他 Agent 的技能加载目录，重启会话后生效）
```

## 🔒 隐私与安全

- **本仓库不含任何凭证**：无 API Key、无 App Secret、无飞书租户域名、无个人联系方式；所有路径/ID 均为占位符（`<space_id>`、`<node_token>` 等）
- **简历数据处理**：简历内容仅用于生成知识库文档；生成的知识空间默认为**私有**（仅本人可见），发布到公开 Wiki 节点需显式指定目标
- **量化指标**：技能强制只使用简历原文数字，防止生成内容编造数据
- **发布动作**：创建知识空间/节点属于写操作，执行前会与你确认结构与目标位置
- 如果你 fork 本项目，请勿把任何真实 token、密钥或他人简历提交进仓库

## 📄 许可证

[MIT](./LICENSE) © 2026 Cup-fish

---

**灵感来源**：lark-tech-doc-to-feishu（开源项目深度学习文档方法论：WHY→WHAT→HOW、Mermaid 图文铁律、飞书发布流程）。
