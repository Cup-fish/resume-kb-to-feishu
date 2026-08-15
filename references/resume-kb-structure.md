# 知识库结构模板（resume-kb-structure）

根据简历内容套用本模板生成知识库目录规划。**文档数不固定**，随简历技能点增减，但三部分结构不变。

## 目录结构（三部分 + 导览）

```
知识空间「<姓名>面试复习知识库」
├── 00-知识库导览与复习路线            （根节点，1 篇）
├── 第一部分 · 技能知识点复习          （目录节点）
│   ├── 01-<技能点1>
│   ├── 02-<技能点2>
│   └── ...（每个技能点 1 篇）
├── 第二部分 · 项目深度复盘            （目录节点）
│   ├── NN-项目复盘：<项目A>
│   └── ...（每个项目 1 篇）
└── 第三部分 · 面试题库与 STAR 话术    （目录节点）
    └── NN-面试高频题库与 STAR 话术    （1 篇，含 70 题左右）
```

## 命名规则

- 节点标题：`NN-中文标题`（NN 两位数字前缀保证排序）
- 文件名：`NN-短横线中文标题.md`，Windows 下禁用 `: * ? " < > |` 字符，冒号用全角 `：` 或省略
- 每篇文档的 markdown H1 建议与节点标题一致（否则发布后 H1 会覆盖节点标题，需再改回）

## 技能点拆分参考（Java 后端简历常见）

| 简历技能条目 | 拆出的知识点篇 |
|---|---|
| Spring Boot 核心机制 | 01-IoC 与 Bean 生命周期 / 02-AOP 切面编程 / 03-声明式事务与全局异常处理 |
| Spring MVC、Security+JWT | 04-Spring MVC 请求处理链路 / 05-Spring Security + JWT 鉴权体系 |
| MyBatis-Plus + MySQL | 06-MyBatis-Plus 与 MySQL 实战（乐观锁/索引/分页） |
| Redis 缓存、Redisson | 07-Redis 缓存策略与一致性 / 08-Redisson 分布式锁 |
| RabbitMQ/RocketMQ | 09-消息队列：RabbitMQ 与 RocketMQ 削峰 |
| Docker/Maven/RESTful/Swagger/Playwright | 10-工程化：Maven-Docker-RESTful-Swagger-Playwright |
| AI 编程助手、LangChain、RAG | 11-AI 辅助编程与 RAG 知识库 |
| TS/Node/Vue3/NestJS/CloudBase | 12-全栈基础：TypeScript-Node.js-Vue3-NestJS |
| Linux/Git/HTTP/日志排查 | 13-工程素养：Linux-Git-HTTP 排查 |

前端/大数据/运维等其他方向按同样粒度拆分：每个技能点 1 篇，知识点多的技能点可拆 2~3 篇（如缓存与分布式锁分开）。

## 每篇文档规模建议

| 类型 | 大小 | Mermaid 图 | 表格 |
|---|---|---|---|
| 概念知识点篇 | 8~15KB | ≥4 | ≥4 |
| 项目复盘篇 | 15~30KB（大项目可拆两篇） | ≥8 | ≥12 |
| 面试题库篇 | ≤15KB | ≥3 | ≥8 |
| 导览篇 | 4~6KB | ≥2 | ≥3 |

## 00 导览篇必含

- 知识库全景 mindmap（9 分支左右）
- 分周复习路线 flowchart（建议 4 周：第 1 周概念篇 → 第 2 周概念+项目 → 第 3 周项目复盘 → 第 4 周题库冲刺）
- 使用说明表（每类文档怎么用/建议时间/输出物）
- 自查清单表（概念/缓存/项目/题库/面试前夜 5 个阶段）
