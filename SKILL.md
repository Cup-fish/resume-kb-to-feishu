---
name: lark-resume-kb-to-feishu
version: 1.0.0
description: "根据任意简历内容自动生成全面面试复习知识库并发布到飞书：解析简历 → 按技能点生成图文并茂复习文档（概念讲解+代码举例+Mermaid可视化+预设面试题）→ 项目深度复盘 → 面试题库 → 发布到飞书知识空间。当用户提供简历/项目经历/技能清单并要求生成面试复习资料、面试知识库、简历复习文档、面试题库并发布到飞书时使用。触发形式：/resume-kb-to-feishu <简历内容或文件路径> [目标位置]。"
metadata:
  requires:
    bins: ["lark-cli"]
---

# resume-kb-to-feishu

简历 → 飞书面试复习知识库：输入任意简历，自动生成「技能知识点 + 项目复盘 + 面试题库」三部分图文并茂的复习文档，发布到飞书知识空间，返回全部链接。

> **前置条件：** 先阅读 [`../lark-shared/SKILL.md`](../lark-shared/SKILL.md)（认证、身份、权限处理）；涉及知识空间/节点操作参考 [`../lark-wiki/SKILL.md`](../lark-wiki/SKILL.md)；文档写入参考 [`../lark-doc/SKILL.md`](../lark-doc/SKILL.md)。

## 使用方法

```
/resume-kb-to-feishu <简历内容或文件路径> [目标位置]

# 示例：简历直接粘贴在对话里
/resume-kb-to-feishu （粘贴简历全文）

# 目标位置（可选）：
#   不填        → 自动新建知识空间「<姓名>面试复习知识库」
#   空间名      → 在指定知识空间内新建目录
#   Wiki 父节点 → https://xxx.feishu.cn/wiki/<node_token> 在其下新建目录节点
```

开始前确认：用户身份可用（`lark-cli auth status --json --verify` 显示 user identity 可用）；目标位置写入意图已确认（`wiki +space-create` / `wiki +node-create` 均会创建资源，先与用户确认结构规划再创建）。

## 工作流程

### 阶段一：简历解析与知识库规划（5 分钟）

1. 通读简历，提取四类信息：
   - 基本信息（姓名、求职意向、联系方式、教育背景）
   - 专业技能（每个技能点 = 一篇文档候选）
   - 实习/项目经历（每个项目 = 一篇深度复盘文档）
   - 相关课程（补知识点候选）
2. 把技能清单拆解为「知识点篇」候选（示例：Java 后端 → IoC、AOP、事务与异常、MVC、Security+JWT；数据库 → MyBatis-Plus+MySQL、Redis、Redisson 分布式锁；中间件 → MQ、Docker/Maven；AI 编程 → LangChain/RAG 等）。
3. 输出知识库结构规划表（模板见 [`references/resume-kb-structure.md`](references/resume-kb-structure.md)）+ 文档清单（`NN-标题`）。
4. 默认全量覆盖；用户要精简时保留核心（Java/数据库/缓存）+ 项目复盘 + 题库。

### 阶段二：编写 SPEC 并生成文档（15~25 分钟）

1. 在工作目录写 `SPEC.md`：简历全文（作为唯一事实来源）+ 质量铁律 + 每篇文档大纲（大纲模板见 [`references/doc-template.md`](references/doc-template.md)）。
2. 用**并行子代理**生成文档（每个子代理 1~3 篇），子代理先读 SPEC.md 再写文件：
   - 每篇 8~15KB；项目复盘可放宽至 20~30KB；超过 40KB 必须拆成两篇
   - 文件名 `NN-短横线中文标题.md`（Windows 文件名禁用 `: * ? " < > |`，用全角冒号或短横线）
   - 落盘到 `docs/` 目录
3. 子代理交回报告：文件名、大小、Mermaid 图数、表格数。

### 阶段三：QA 检查（5 分钟）

按 [`references/qa-checks.md`](references/qa-checks.md) 跑检查脚本，全部通过才能发布：
- Mermaid 块内禁止 `{}`（菱形决策节点 `B{判断}` 属标准语法，允许）；只允许 flowchart/graph/sequenceDiagram/stateDiagram-v2/erDiagram/classDiagram/mindmap/gantt
- 代码块内禁止 ASCII 箭头/框线（→ ↓ ↑ ─ │ 等）；流程/时序/架构必须用 Mermaid
- 每篇 Mermaid 图 ≥ 4、表格 ≥ 4；全文总图 ≥ 15
- 只允许出现简历原文数字，禁止编造 QPS/万级/99.9% 等指标
- 注意：Windows PowerShell 5.1 读取无 BOM 的 UTF-8 脚本会乱码，QA 脚本应只用 ASCII 字符或加 BOM

### 阶段四：飞书发布（5~10 分钟）

按 [`references/publish-workflow.md`](references/publish-workflow.md) 执行：
1. 创建知识空间（`wiki +space-create`，仅 user 身份）或解析目标父节点（`wiki +node-get`）
2. 创建目录节点与文档节点（`wiki +node-create`，记录每个节点的 `node_token` 与 `obj_token`）
3. 逐篇写入：`lark-cli docs +update --doc <obj_token> --command overwrite --content "@NN-xxx.md" --doc-format markdown --as user`
   - `@file` 只接受**相对路径**：先 `Push-Location` 到 docs 目录再执行
   - 写入是**异步**的
4. 等待 8~12 秒，逐篇验证 `GET /open-apis/docx/v1/documents/<obj_token>` 的 `revision_id > 1`
5. 发布后统一修正节点标题：markdown 的 H1 会覆盖节点标题（如变成 "Doc 01-xxx"），用 `lark-cli drive +update-title --url <wiki_url> --title <规范标题>` 改回
6. 可抽查一篇 `docs +fetch --scope full`，确认 Mermaid 已渲染为 `<whiteboard type="mermaid">` 块

### 阶段五：交付

输出：知识空间链接 + 每篇文档链接 + 统计（文档数 / Mermaid 图数 / 表格数 / 面试题数）+ 复习建议（先导览 → 概念篇 → 项目篇 → 题库）。

## 质量铁律（生成前必读）

### 铁律0：图文并茂是基本要求
每篇文档必须有可视化内容：
- [ ] 知识地图（mindmap）1 张
- [ ] 至少 1 张方案对比图（flowchart）
- [ ] 至少 1 张时序图（sequenceDiagram）或状态图
- [ ] 至少 4 张表格（WHY 痛点表、WHAT 能力清单表、方案对比表、Trade-off 表、面试追问表）

### 铁律1：先问题后技术，永远不要反过来
禁止直接写"系统用了 XX 技术、接口这么设计"，必须按顺序推导：
```
1. WHY（为什么需要解决）→ 业务场景/生活类比/传统方案痛点
2. WHAT（需要什么能力）→ 能力清单表（序号/能力/说明/优先级）
3. HOW（怎么做）→ 至少 3 个方案对比表 + Mermaid 对比图 + Trade-off 表
4. 代码落地 → ❌ 错误示范（为什么错）+ ✅ 正确示范（为什么对），代码带中文注释
5. 完整链路 → sequenceDiagram（6 步以上）
6. 面试追问 → ≥3 题问答表
```

### 铁律2：方案对比必须充分
每个问题至少 3 个方案，每个方案说明：做法/优点/缺点/为什么不选。搜索"方案1、方案2、方案3"，少于 3 个 → 重写。

### 铁律3：数字绝不编造（简历场景版）
- 学习/练习项目：禁用量化指标（QPS、延迟、成功率、XX 万笔），用"学习、理解、掌握、分析、总结"
- 简历**已有**的真实数字（如 PDF 失败率 0.07%、50+ 测试场景、18 个接口）：照实保留，并在项目复盘文档中配「如何向面试官解释口径」的话术
- 检查方法：搜索 "QPS|延迟|万笔|租户|事故|99.9%" → 有则删除

### 铁律4：代码块只放真代码
代码块（```）只允许：真实可执行的 Java/SQL/Shell/TS/YAML/JSON 等。流程示意、调用链、架构、状态转移一律用 Mermaid 或表格，严禁 ASCII 箭头示意图。

### 铁律5：Mermaid 语法注意事项
- 飞书支持：flowchart/graph、sequenceDiagram、stateDiagram-v2、erDiagram、classDiagram、mindmap、gantt；不支持 radar/journey/pie
- 节点 label 禁止含 `{}`（菱形节点 `B{判断}` 是标准语法可保留）；换行用 `<br/>`
- erDiagram 关系符 `||--o{`、实体定义 `user { ... }`、classDiagram 类体 `class X { ... }` 均为合法语法

## 单篇文档结构模板

严格 8 段式（详见 [`references/doc-template.md`](references/doc-template.md)）：
```
# 标题
> 一句话导语

## 0. 知识地图（mindmap）
## 1. 核心概念一句话（生活类比）
## 2. WHY：为什么需要它（痛点对比表）
## 3. WHAT：需要什么能力（能力清单表）
## 4. HOW：怎么做（≥3 方案对比表 + Mermaid 对比图 + Trade-off 表）
## 5. 代码落地（❌ 错误示范 / ✅ 正确示范，带注释）
## 6. 完整链路（sequenceDiagram 6 步+ 或 stateDiagram / flowchart）
## 7. 面试追问（≥3 题问答表）
## 8. 高频面试题自测清单（勾选框）
```

## 面试题库设计（题库篇）

- 70 题左右分 8 类：Java 基础 / Spring 框架 / MySQL / Redis 缓存 / 分布式高并发 / 消息队列 / 项目深挖（针对简历每个项目各出题）/ 行为面试（STAR）
- 每题四要素：问题 / 考察点 / 回答要点 3~4 条 / 易踩的坑
- 高频题标 ⭐（10 道左右），文末附 TOP10 速记
- 行为面试用 STAR 结构（情境-任务-行动-结果），覆盖自我介绍、最有挑战的事、团队冲突、失败经历、为什么选我们
- 附「30 分钟自我模拟面试流程表」

## 常见问题

### Q1：用户身份 verify 失败，提示 "failed to acquire token storage lock"
原因：`~/.lark-cli/locks/` 残留陈旧锁文件（Windows: `C:\Users\<用户名>\.lark-cli\locks\`），或另一 lark-cli 进程持有锁。
解决：
1. 确认没有 lark-cli 相关进程在运行
2. 删除 `locks/` 下所有 `*.lock`（0 字节陈旧文件）
3. 重新 `lark-cli auth status --json --verify`，user identity 显示 verified 即可
注意：AI 代理在文件沙箱下可能无权写该目录，需要提升权限（danger-full-access）后操作。

### Q2：文档标题变成 "Doc 01-xxx"？
原因：`docs +update --command overwrite` 会用 markdown 的 `# H1` 覆盖节点标题。
解决：发布全部完成后，用 `lark-cli drive +update-title --url <wiki_url> --title <规范标题> --as user` 逐篇改回。已在流程中强制。

### Q3：写入后 outline 为空 / revision 没变化？
写入是异步任务：等待 8~12 秒后再查 `revision_id`；仍为 1 则重新执行写入并等待更久。成功标志：`revision_id > 1`。

### Q4：Mermaid 渲染失败？
原因：不支持的类型（radar/journey/pie）、语法错误、label 含 `{}`。修复后重新发布。可 `docs +fetch --scope full` 确认渲染为 `<whiteboard type="mermaid">` 块。

### Q5：文档太大报 "Invalid tool parameters"？
单篇 >40KB 或 >1000 行时风险陡增：拆分主题为两篇，或精简到 15KB 以内再写。`--content @file` 传的是文件路径，但飞书导入接口仍有体积限制。

### Q6：子代理还在改文件就发布了？
发布前检查 `docs/` 下文件 LastWriteTime：距当前 >5 分钟无变化才发布；对反复修改的代理可先 interrupt 再发布最终版。

## 权限

| 操作 | 所需 scope |
|------|-----------|
| 检查登录态 | （无） |
| 创建知识空间 | `wiki:space:write_only`（仅 user 身份） |
| 创建/查询 wiki 节点 | `wiki:node:create` / `wiki:node:retrieve` |
| 写入文档内容 | `docx:document:create` / `docx:document:write_only` |
| 读取文档验证 | `docx:document:readonly` |
| 修改节点标题 | `docs:document:copy`（drive update-title 所需） |

登录用 `lark-cli auth login --domain all` 或按缺失 scope 增量授权。

## 输出示例

```
✅ 完成！面试复习知识库已发布到飞书

📊 发布结果
- 知识空间：<姓名>面试复习知识库（space_id: xxxx）
- 文档数：18 篇（技能知识点 13 + 项目复盘 3 + 题库 1 + 导览 1）
- Mermaid 图：100+ 张 | 表格：180+ 张 | 面试题：70 道（含 TOP10 ⭐）

🔗 知识空间链接
https://<tenant>.feishu.cn/wiki/<space_root_token>

📄 文档清单（节选）
- 00-知识库导览与复习路线: https://.../wiki/<token>
- 01-...
```

## 版本历史

- **v1.0.0** (2026-08-14): 由真实执行案例（某 Java 求职者简历 → 18 篇知识库全流程）提炼而成；继承 lark-tech-doc-to-feishu 的 WHY→WHAT→HOW 方法论与图文铁律，适配「简历 → 面试复习」场景；内置新版 CLI 语法（docs +update --command overwrite --content @file --doc-format markdown）、标题覆盖修复、Windows 锁文件清理等实战经验。
