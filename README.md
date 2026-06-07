# Learning-Template

`Learning-Template` 是一套可复用的学习闭环模板项目。

它不是某个技术栈项目模板，而是一个适用于任何学习主题的知识工程模板。无论学习 Java、Spring、MySQL、AI Agent、React、系统设计、产品设计还是其他主题，都可以按同一套流程展开。

## 核心学习闭环

```text
确定学习主题
↓
收集原始资料
↓
生成来源摘要
↓
沉淀 Wiki 知识
↓
设计实践项目
↓
自己实现核心任务
↓
进行 Review
↓
将实践和 Review 反哺 Wiki
```

## 目录结构

```text
Learning-Template/
├── README.md
├── AGENTS.md
│
├── raw/
│   └── topic-template/
│       └── source-materials.md
│
├── wiki/
│   ├── index.md
│   ├── overview.md
│   ├── log.md
│   ├── source-summaries/
│   │   └── topic-source-summary.md
│   ├── concepts/
│   │   └── topic-concept.md
│   └── projects/
│       └── topic-lab.md
│
├── labs/
│   └── topic-lab/
│       ├── README.md
│       ├── TODO.md
│       └── REVIEW.md
│
├── reviews/
│   └── topic-lab/
│       └── 001-review.md
│
├── roadmap/
├── glossary/
├── diagrams/
├── templates/
└── tools/
```

## 各层职责

| 目录 | 职责 | 是否可频繁改写 |
| --- | --- | --- |
| `raw/` | 存放原始资料，是 Source of Truth | 否，尽量保留原貌 |
| `wiki/source-summaries/` | 将 raw 转成来源摘要 | 是 |
| `wiki/concepts/` | 沉淀结构化概念知识 | 是 |
| `wiki/projects/` | 沉淀实践项目的知识页 | 是 |
| `labs/` | 存放可运行练习项目或实践任务 | 是 |
| `reviews/` | 存放分阶段 Review 和复盘 | 是 |
| `templates/` | 存放标准模板 | 少量维护 |
| `roadmap/` | 学习路线 | 是 |
| `glossary/` | 术语表 | 是 |
| `diagrams/` | 图、流程、调用链 | 是 |
| `tools/` | 辅助脚本或工具说明 | 是 |

## 使用方式

每学习一个新主题，复制或参考 `topic-template` 和 `topic-lab`：

```text
raw/topic-template
wiki/source-summaries/topic-source-summary.md
wiki/concepts/topic-concept.md
wiki/projects/topic-lab.md
labs/topic-lab
reviews/topic-lab
```

替换为真实主题名，例如：

```text
raw/rag
wiki/source-summaries/rag-source-summary.md
wiki/concepts/rag.md
wiki/projects/rag-agent-lab.md
labs/rag-agent-lab
reviews/rag-agent-lab
```

## 学习节奏

1. 写清楚学习主题和目标。
2. 收集原始资料到 `raw/<topic>/`。
3. 生成 `wiki/source-summaries/<topic>-source-summary.md`。
4. 生成或更新 `wiki/concepts/<topic>.md`。
5. 设计 `labs/<topic-lab>/`。
6. 在 `TODO.md` 中留下核心任务，不直接给完整答案。
7. 学习者实现核心逻辑。
8. Review 写入 `reviews/<topic-lab>/`。
9. 将实践收获更新到 `wiki/projects/<topic-lab>.md` 和相关概念页。

## 角色分工

Codex 负责：

- 搭建学习结构
- 整理 raw 到 wiki
- 生成可运行实践骨架
- 留 TODO 和验收标准
- 做 Code Review 或方案 Review
- 将实践复盘沉淀回 wiki

学习者负责：

- 选择主题
- 提供或收集原始资料
- 实现核心逻辑
- 跑通案例
- 修 Bug
- 写阶段性复盘

## 模板入口

- [AGENTS.md](AGENTS.md)
- [source-summary-template.md](templates/source-summary-template.md)
- [concept-page-template.md](templates/concept-page-template.md)
- [project-wiki-template.md](templates/project-wiki-template.md)
- [lab-readme-template.md](templates/lab-readme-template.md)
- [lab-todo-template.md](templates/lab-todo-template.md)
- [review-template.md](templates/review-template.md)
