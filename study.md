# CS2680 学习资料

本文件汇总 Harvard CS2680 的课程主页、课程大纲、讲义与作业入口，便于学习时查阅。

资料核对日期：2026-12-05。课程安排、题目与提交要求以官方页面的最新版本为准。

## 课程主页

| 项目 | 内容 |
| --- | --- |
| 课程名称 | CS2680 Modern AI Systems: Agents and System Optimizations |
| 开课学期 | Fall 2026 |
| 授课教师 | Juncheng Yang |
| 官方主页 | [cs2680.com](https://cs2680.com/) |
| 课程日程与讲义 | [主页中的 Schedule](https://cs2680.com/)：按日期查找主题，点击对应的 `[slide]` 查看讲义 |
| 官方阅读资料 | [Readings](https://cs2680.com/readings)：按讲次汇总论文、技术文档和拓展阅读 |
| 课程政策与常见问题 | [Policy & FAQ](https://cs2680.com/policy) |

## 课程大纲

课程围绕同一个 Agent 系统展开：从使用编程 Agent，到构建自己的运行框架、评估与优化，再深入模型推理服务及底层系统。以下按主题概括；具体讲次与时间查看[官方课程日程](https://cs2680.com/)。

| 阶段 | 主要内容 |
| --- | --- |
| 第一部分：LLM 与 Agent | Claude Code 的使用；上下文管理与工具设计；多 Agent 架构、协调与通信；记忆与可靠性；Agent 评估；成本、性能与安全 |
| 第二部分：LLM 与 Agent 系统 | LLM 与 GPU 基础；批处理、分页与并行；推测解码；KV-cache 与模型架构；量化；路由、调度、前缀缓存与沙箱 |

先修背景包括 CS61 和至少一门研究生级计算机系统课程，并要求熟悉 Python 与 PyTorch。更详细的基础知识清单见 [Background we assume](https://cs2680.com/policy)。

课程采用五次个人作业、个人期末项目与课堂参与进行评价，没有考试。五次作业合计占 70%，期末项目占 20%，课堂参与占 10%；具体评分规则见[课程政策](https://cs2680.com/policy)。

## 讲义与参考资料

### 课程官方资料

| 资料 | 查阅内容 |
| --- | --- |
| [第二讲 PDF 本地副本](materials/part-1-llm-and-agents/2_agent_use_1.pdf) · [官方原文](https://cs2680.com/slides/2_agent_use_1.pdf) | How Claude Code Works；53 页，涵盖 Agent 循环、上下文与记忆、工具、Skills、MCP、Hooks 和 Plugins；阅读时使用 PDF 页码，部分页脚编号与其不同 |
| [阅读资料总表](https://cs2680.com/readings) | 各讲对应的论文、技术文档与补充材料 |
| [上下文管理与工具设计](https://cs2680.com/readings/sep-16) | Agent 的上下文组织与工具接口设计 |
| [多 Agent 架构与协作](https://cs2680.com/readings/sep-23) | 多 Agent 的协调与通信 |
| [Agent 记忆与可靠性](https://cs2680.com/readings/sep-28) | 记忆机制与失败分析 |
| [Agent 评估与基准测试](https://cs2680.com/notes/agent-evaluation) | 评估方法、成功率、可靠性、延迟、成本与 benchmark |
| [Agent 成本优化](https://cs2680.com/notes/cost-effective-agents) | 模型、上下文、推理与协作资源的分配 |
| [LLM 推理服务基础](https://cs2680.com/readings/oct-19) | LLM 基础与相关模型论文 |
| [Agent 系统](https://cs2680.com/readings/dec-02) | 路由、调度、前缀缓存与沙箱 |
| [计算资源与环境说明](https://cs2680.com/computing/) | Claude Code、模型 API、HPC/GPU 与 AWS |

### Claude Code 官方文档

- [最佳实践](https://code.claude.com/docs/en/best-practices)：任务描述、上下文管理与结果验证。
- [程序化运行与 Headless 模式](https://code.claude.com/docs/en/headless)：命令行调用、流式输出与会话续接，A1 会用到。
- [Agent Teams](https://code.claude.com/docs/en/agent-teams)：多个 Claude Code 会话的协作。

### 辅助资料索引

- [llm_learn 中文参考资料页](https://romanrose.github.io/llm_learn/generated/courses/harvard-cs2680-fall26/references/)：用于辅助检索；课程进度与资料版本以官网为准。

## 作业与项目入口

总入口：[官方作业目录](https://cs2680.com/assignments/)。开始某次作业前，先阅读对应题目页中的要求、评测方式与交付清单；最新起始代码也从题目页下载。

| 作业 | 官方说明 | 核心任务 |
| --- | --- | --- |
| A1 · Mads-Lens | [Assignment 1](https://cs2680.com/assignments/assignment1) | 为 Claude Code 构建可观察运行过程的网页界面 |
| A2 · Mads-Loop | [Assignment 2](https://cs2680.com/assignments/assignment2) | 实现 Agent 运行框架、工具调用、状态管理与日志 |
| A3 · Mads-Opt | [Assignment 3](https://cs2680.com/assignments/assignment3) | 优化 Agent 的任务成功率、成本与耗时 |
| A4 · Mads-Serve | [Assignment 4](https://cs2680.com/assignments/assignment4) | 自行部署模型服务，并优化 Agent 与推理引擎 |
| A5 · Mads-Stack | [Assignment 5](https://cs2680.com/assignments/assignment5) | 优化完整系统，并在 Terminal-Bench 2.0 上评估 |
| 期末项目 | [Final Project](https://cs2680.com/project) | 选择产品或研究方向，用实验支持明确结论 |

## 查阅说明

- 课堂不录制视频；讲义与阅读资料是主要的公开学习入口，见[官方 FAQ](https://cs2680.com/policy)。
- 公开题目与讲义可以查阅，但课程 API、HPC 和正式提交渠道涉及课程账号权限，见[计算资源说明](https://cs2680.com/computing/)。
- 作业要求可能更新。例如 A3 题目页已于 2026-12-04 停用 `starter` 模型，要求使用 `expert` 与 `standard`；其详细题目要求 PDF，而作业总目录仍写博客。遇到这种差异时，应结合具体题目与课程最新通知核对，见 [A3 题目](https://cs2680.com/assignments/assignment3)和[作业总目录](https://cs2680.com/assignments/)。
