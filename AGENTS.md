# CS2680 项目说明

本项目用于学习 Harvard CS2680 Modern AI Systems: Agents and System Optimizations。本文件统一维护项目文件用途、命名规范与学习资料维护约定。

## 文件索引

| 文件或目录 | 用途 |
| --- | --- |
| [study.md](study.md) | 存放课程主页与课程大纲，并维护讲义、官方参考文档、作业说明和期末项目的资料入口 |
| [progress.md](progress.md) | 按年、月、Week 记录实际学习内容、完成状态、作业实验进展、疑问与继续学习的位置 |
| `materials/` | 按课程两个部分存放原始 PDF；资料入口与官方来源统一登记在 `study.md` |
| [README.md](README.md) | 项目的基本介绍入口 |
| [AGENTS.md](AGENTS.md) | 统一的项目说明与工作约定入口 |

## 命名规范

- 项目文件和目录使用英文名称，不使用中文名称；新增名称优先使用小写英文单词，以连字符分隔。
- `AGENTS.md`、`README.md` 等约定文件保留标准名称，课程 PDF 保留官方英文文件名，方便与原站对应。
- 文档正文可以使用中文，便于学习和查阅。

## materials 文件夹

`materials/` 按课程所属部分归档 PDF：

```text
materials/
├── part-1-llm-and-agents/
│   └── 2_agent_use_1.pdf
└── part-2-llm-and-agent-systems/
```

| 子目录 | 存放内容 |
| --- | --- |
| `materials/part-1-llm-and-agents/` | 第一部分 LLM 与 Agent 的 PDF：Agent 使用、上下文与工具设计、多 Agent、记忆、评估、成本与安全等 |
| `materials/part-2-llm-and-agent-systems/` | 第二部分 LLM 与 Agent 系统的 PDF：LLM 推理服务、GPU、批处理、调度、缓存、量化及系统优化等 |

## 资料维护约定

- 新增或更新课程学习资料时，优先维护 `study.md`，按现有主题归类。
- 优先链接课程官网、工具官方文档与论文原文；第三方整理内容标明为辅助资料。
- 更新课程信息时同步更新资料核对日期；链接说明应简要写清用途。
- 保留已有学习记录；如来源之间存在影响使用的差异，在对应资料附近说明。
- `study.md` 用于存储和查阅学习资料；学习计划仅在用户提出需要时添加。
- 学习进度更新到 `progress.md`，沿用“年 → 月 → Week”的层级和文件中的周编号规则；只记录已确认的进展，保留历史记录。
- PDF 按官方课程所属部分归档；第二讲属于第一部分，不按文件名中的讲次数字划分目录。
- 新增、移动或重命名资料后，同步维护本地链接与官方来源。
- 空目录中的 `.gitkeep` 用于让 Git 保留目录，添加首份资料后可以移除。
- 中文讲解与学习笔记单独维护，避免覆盖原始 PDF。
