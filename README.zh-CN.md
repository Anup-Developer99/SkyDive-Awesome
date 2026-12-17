# SkyDive-Awesome

<p align="center">
  <strong>流式计算机操控智能体实用指南</strong><br/>
  从 OpenAI Skydive 到开源桌面智能体、本地运行环境、MCP 工具与评测基准。
</p>
<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="CONTRIBUTING.md">贡献指南</a></p>
<p align="center"><img alt="Awesome list" src="https://awesome.re/badge.svg"/> <img alt="Curated" src="https://img.shields.io/badge/list-curated-6c5ce7"/> <img alt="License" src="https://img.shields.io/badge/license-MIT-2ea44f"/></p>

> 本项目整理能够通过浏览器、桌面或其他交互环境感知并操作计算机的软件。我们区分正式产品与研究项目、开源代码与开放模型权重，以及实时流式交互与传统截图/动作循环。

## 什么是计算机操控智能体？

计算机操控智能体（Computer-use agent）会把自然语言目标转换为交互环境中的操作。根据具体实现，它可以读取屏幕截图或实时视频、访问无障碍树或 DOM，并通过鼠标键盘、浏览器 API、命令行或应用接口执行操作。

**流式计算机操控**强调在操作执行期间持续或高频接收视觉/音频上下文，而不只是严格执行“截图 → 模型响应 → 操作 → 再截图”的循环。下列项目实现方式并不相同，不能默认它们都支持流式输入。

## 快速比较

| 项目 | 类型 | 接口 / 环境 | 开放程度 | 适合场景 |
|---|---|---|---|---|
| [OpenAI Skydive](https://openai.com/index/meet-skydive/) | 实时桌面操控产品 | macOS 桌面应用；实时视觉/音频交互 | 专有产品 | 体验成熟的流式交互 |
| [Agent S](https://github.com/engaotb/agent-s) | 通用计算机操控研究框架 | 桌面 GUI | 框架开源；模型和数据条款需单独核实 | 研究规划与 GUI 执行 |
| [UI-TARS Desktop](https://github.com/bytedance/UI-TARS-desktop) | GUI 智能体桌面客户端 | 桌面 GUI | 客户端开源；模型/服务条款各异 | 体验桌面智能体应用 |
| [OpenCUA](https://github.com/xlang-ai/OpenCUA) | 开放计算机操控研究生态 | 桌面 GUI | 代码、模型和数据分别核实 | 研究模型与数据流程 |
| [UFO](https://github.com/microsoft/UFO) | Windows 智能体框架 | Windows 应用 | 框架开源 | Windows 原生工作流 |
| [Browser Use](https://github.com/browser-use/browser-use) | 浏览器智能体库 | Web 浏览器 | 开源库 | 网站自动化 |
| [Skyvern](https://github.com/Skyvern-AI/skyvern) | 浏览器/工作流自动化平台 | Web 应用 | 核心开源；托管功能可能不同 | 可重复的 Web 流程 |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | 软件开发智能体平台 | 代码、终端、浏览器和工具 | 开源平台；模型选项各异 | 开发者工作流 |
| [CUA](https://github.com/trycua/cua) | 计算机操控基础设施与 SDK | 浏览器和桌面环境 | 开源工具集；组件各异 | 构建和评测系统 |
| [Hybrid Computer Use](https://github.com/microsoft/Hybrid-Computer-Use) | 结合无障碍、GUI 与 Shell 的 MCP 接口 | Linux、macOS、Windows | 开源 | 为现有智能体增加结构化桌面控制 |

**开放程度说明：** 仓库公开不代表模型权重、训练数据、托管服务及所有依赖都采用相同的开源许可证。正式采用前请逐项核对许可证与使用条款。

## 目录

- [旗舰智能体与平台](#旗舰智能体与平台)
- [跨平台桌面与计算机操控客户端](#跨平台桌面与计算机操控客户端)
- [本地优先与可自托管工具](#本地优先与可自托管工具)
- [高性能与原生交互层](#高性能与原生交互层)
- [MCP、集成与机器人扩展](#mcp集成与机器人扩展)
- [架构模式](#架构模式)
- [基准测试与评估](#基准测试与评估)
- [指南与文档](#指南与文档)
- [如何选择](#如何选择)
- [负责任地使用](#负责任地使用)
- [如何贡献](#如何贡献)

## 旗舰智能体与平台

这些项目提供智能体、综合平台或重要研究实现。它们并不完全相同：有些专注 Windows，有些专注浏览器，有些面向通用桌面任务。

- **[OpenAI Skydive](https://openai.com/index/meet-skydive/)** — OpenAI 于 2026 年 12 月公布的 macOS 桌面体验。官方介绍了连续桌面视频输入、语音交互的流式音频、实时可见操作以及屏幕叠加层。它是专有产品，不是开源框架，也不是公开 API。平台支持和可用性请以官方公告为准。
- **[Agent S](https://github.com/engaotb/agent-s)** — 面向真实桌面 GUI 操作的开源研究框架，适合研究规划、目标定位、交互和评测。请查看仓库确认当前版本及模型要求。
- **[UI-TARS Desktop](https://github.com/bytedance/UI-TARS-desktop)** — 围绕 GUI 智能体工作流构建的桌面客户端。模型接入与部署方式取决于所配置的后端。
- **[OpenCUA](https://github.com/xlang-ai/OpenCUA)** — 开放计算机操控研究生态，涵盖智能体、模型、数据集和训练/评测工作。不同产物的许可证需要分别检查。
- **[UFO](https://github.com/microsoft/UFO)** — 面向 Windows 桌面应用的智能体框架，适合研究 Windows 原生和跨应用工作流。
- **[Skyvern](https://github.com/Skyvern-AI/skyvern)** — 面向浏览器业务流程的自动化平台，更偏向 Web 工作流，而非通用桌面操控。
- **[Browser Use](https://github.com/browser-use/browser-use)** — Python 浏览器智能体库。当目标是网站而不是任意原生应用时，这是一个很好的起点。
- **[OpenHands](https://github.com/All-Hands-AI/OpenHands)** — 主要面向软件工程任务的智能体平台，可使用终端、浏览器和工具，但不应将其视为专用通用桌面控制栈。

## 跨平台桌面与计算机操控客户端

“跨平台”可能指客户端界面、智能体运行时或底层输入驱动。选择前请检查各自的操作系统支持矩阵。

- **[UI-TARS Desktop](https://github.com/bytedance/UI-TARS-desktop)** — GUI 智能体桌面应用。
- **[CUA](https://github.com/trycua/cua)** — 面向计算机操控智能体和隔离计算机环境的 SDK 与基础设施。
- **[Hybrid Computer Use](https://github.com/microsoft/Hybrid-Computer-Use)** — 为 Linux（X11）、macOS 和 Windows 提供原生驱动，并通过 MCP 服务暴露。它结合无障碍树和视觉交互，是交互层而不是独立推理模型。
- **[OpenAdapt](https://github.com/OpenAdaptAI/OpenAdapt)** — 探索通过示范学习桌面工作流的开源项目。用于生产环境前，请核实平台支持与项目活跃度。

## 本地优先与可自托管工具

本地优先意味着部分或全部执行可以在自己控制的基础设施上完成；这并不保证模型、依赖、遥测或可选云功能全部在本地运行。

- **[UI-TARS Desktop](https://github.com/bytedance/UI-TARS-desktop)** — 可配置受支持的模型后端；请确认选用的模型是在本地还是远程运行。
- **[OpenCUA](https://github.com/xlang-ai/OpenCUA)** — 可研究其已发布模型权重、数据和推理资源要求，以搭建自托管研究环境。
- **[Open Interpreter](https://github.com/OpenInterpreter/open-interpreter)** — 通过自然语言调用本地代码执行和计算机交互。执行权限与模型路由应分别配置。
- **[OpenAdapt](https://github.com/OpenAdaptAI/OpenAdapt)** — 研究从示范中学习桌面工作流的工具。
- **[PyAutoGUI](https://github.com/asweigart/pyautogui)** — Python 本地鼠标、键盘和截图自动化库。它是自动化基础组件，不是自主智能体。
- **[RobotJS](https://github.com/octalmage/robotjs)** — Node.js 原生桌面自动化库。请检查维护状态和目标平台兼容性。

## 高性能与原生交互层

当延迟、输入可靠性、无障碍语义或平台集成很重要时，这些项目可作为构建组件。“快”取决于具体任务，应比较端到端任务耗时，而不是假设原生绑定一定让整个智能体更快。

- **[Hybrid Computer Use](https://github.com/microsoft/Hybrid-Computer-Use)** — 使用原生无障碍提供程序（AT-SPI、macOS Accessibility、Windows UI Automation），并结合截图和输入。其 MCP 接口支持批量操作与状态检查。
- **[Playwright](https://github.com/microsoft/playwright)** — 通过浏览器原生协议进行自动化。仅限 Web 任务且适合 DOM 控制时，优先考虑它而不是像素点击。
- **[nut.js](https://github.com/nut-tree/nut.js)** — Node.js 桌面键鼠与屏幕自动化工具包。
- **[RobotJS](https://github.com/octalmage/robotjs)** — Node.js 原生桌面输入和屏幕操作绑定。
- **[PyAutoGUI](https://github.com/asweigart/pyautogui)** — 简单桌面自动化的 Python API；窗口移动或布局变化时，基于坐标的操作可能不稳定。

## MCP、集成与机器人扩展

MCP（Model Context Protocol，模型上下文协议）标准化智能体发现和调用工具的方式。MCP 服务只是集成接口，本身并不提供规划、视觉理解或安全自主能力。

### MCP 与计算机操控集成

- **[Hybrid Computer Use](https://github.com/microsoft/Hybrid-Computer-Use)** — MCP 服务，为 Linux、macOS 和 Windows 提供无障碍（AX）与视觉（GUI）操作。
- **[Playwright MCP](https://github.com/microsoft/playwright-mcp)** — 通过 MCP 提供浏览器自动化工具，适合网页和浏览器工作流。
- **[Model Context Protocol](https://modelcontextprotocol.io/)** — 协议规范、SDK 和文档。
- **[CUA](https://github.com/trycua/cua)** — 可与智能体运行时和工具组合使用的计算机操控基础设施。

### 机器人与具身智能相关项目

这些项目在感知、动作空间、仿真或具身控制方面相关，但它们**不是桌面计算机操控智能体**。

- **[LeRobot](https://github.com/huggingface/lerobot)** — 开源机器人模型、数据集和工具。
- **[ROS 2](https://github.com/ros2/ros2)** — 机器人中间件与生态系统。
- **[RoboCasa](https://github.com/robocasa/robocasa)** — 家庭机器人研究仿真环境。

## 架构模式

多数系统可以拆分为以下层次：

1. **目标与策略** — 理解用户请求、规划步骤、跟踪约束，并决定何时请求确认。
2. **感知** — 读取截图、实时视频、无障碍树、DOM、应用状态或其组合。
3. **目标定位** — 将预期操作映射到坐标、DOM 选择器、无障碍引用、应用 API 或语义命令。
4. **动作运行时** — 发送鼠标/键盘事件、调用浏览器协议、应用 API 或执行命令。
5. **观察与恢复** — 检查状态是否按预期变化，检测过期目标，并安全重试或升级处理。
6. **评测与审计** — 记录任务成功率、耗时、工具调用、成本、错误和人工介入。

| 模式 | 优势 | 权衡 |
|---|---|---|
| 截图 → 操作 → 截图 | 兼容大量视觉界面 | 反复传图；坐标定位可能脆弱 |
| 连续视频 / 流式感知 | 操作执行期间反馈更及时 | 实时系统复杂度更高；需考虑隐私和带宽 |
| DOM / 浏览器协议 | Web 交互结构化且高效 | 无法直接覆盖任意原生应用 |
| 无障碍树 / 原生 UI 自动化 | 语义目标和应用状态 | 无障碍覆盖率及驱动行为因平台而异 |
| 混合方式（代码 + 无障碍 + 像素） | 每一步选择合适通道 | 需要管理更多组件和状态同步 |
| 应用 API / 工作流集成 | 通常更可靠、更确定 | 仅限支持的应用和公开 API |

更多设计检查项见 [docs/architecture.md](docs/architecture.md)。

## 基准测试与评估

基准测试用于理解能力，不应被当作通用排行榜。只有基准版本、任务集、环境、模型、运行框架、步骤预算和评分指标一致时，分数才适合比较。

- **[OSWorld](https://github.com/xlang-ai/OSWorld)** — 跨桌面应用和操作系统的真实计算机任务。
- **[OSWorld 2.0](https://os-world.github.io/)** — 当前版本和评测协议请以项目网站为准。
- **[Windows Agent Arena](https://github.com/microsoft/WindowsAgentArena)** — Windows 智能体评测环境。
- **[BrowserGym](https://github.com/ServiceNow/BrowserGym)** — Web 智能体统一环境与基准。
- **[WebArena](https://github.com/web-arena-x/webarena)** — 可复现环境中的真实 Web 任务基准。
- **[OSWorld-MCP](https://osworld-mcp.github.io/)** — 同时评估 MCP 工具调用、GUI 操作和决策能力。
- **[ScreenSpot-Pro](https://github.com/likaixin2000/ScreenSpot-Pro-GUI-Grounding)** — 面向专业界面的 GUI 目标定位基准。
- **[MacAgentBench](https://github.com/JetAstra/MacAgentBench)** — macOS 计算机操控任务评测。

发布结果时，至少报告：基准/版本、任务数量、操作系统与应用环境、模型和智能体提交版本、成功指标、步骤/时间预算、成本计算方法、重试次数，以及是否经过独立复现。详见 [docs/benchmarks.md](docs/benchmarks.md)。

## 指南与文档

- [OpenAI — Meet Skydive](https://openai.com/index/meet-skydive/) — 官方产品介绍及流式交互方式说明。
- [Microsoft — Hybrid Computer Use](https://github.com/microsoft/Hybrid-Computer-Use) — 混合 MCP 桌面交互的代码、安装和架构文档。
- [MCP 文档](https://modelcontextprotocol.io/docs/) — 协议概念与实现指南。
- [Playwright 文档](https://playwright.dev/docs/intro) — 浏览器自动化基础。
- [OSWorld 项目](https://os-world.github.io/) — 基准设计、任务和评测。
- [BrowserGym 文档](https://browsergym.readthedocs.io/) — Web 智能体环境与任务。

## 如何选择

- **想体验流式桌面交互：** 从 [Skydive 官方公告](https://openai.com/index/meet-skydive/) 开始，并确认你的平台是否可用。
- **想研究开源桌面 GUI 智能体：** 对比 [Agent S](https://github.com/engaotb/agent-s)、[UI-TARS Desktop](https://github.com/bytedance/UI-TARS-desktop) 和 [OpenCUA](https://github.com/xlang-ai/OpenCUA)。
- **主要需要浏览器自动化：** 从 [Browser Use](https://github.com/browser-use/browser-use)、[Playwright](https://github.com/microsoft/playwright) 或 [Skyvern](https://github.com/Skyvern-AI/skyvern) 开始。
- **已有智能体，只需要桌面工具：** 评估 [Hybrid Computer Use](https://github.com/microsoft/Hybrid-Computer-Use) 和 [Playwright MCP](https://github.com/microsoft/playwright-mcp)。
- **需要 Windows 应用工作流：** 研究 [UFO](https://github.com/microsoft/UFO)，并针对目标应用验证支持情况。
- **希望本地运行：** 检查每个组件的模型部署、网络请求、遥测、权限和数据保留策略；“开源”本身并不保证隐私。

## 负责任地使用

计算机操控智能体可能执行有实际影响的操作。实验时使用专门测试账户或一次性虚拟机。不要把凭据放进提示词或日志；限制文件系统和网络权限；发送消息或发布内容前进行检查；购买、账户变更、删除及其他不可逆操作必须由人确认。将屏幕内容和下载文件视为不可信输入，绝不要让智能体绕过访问控制。

## 如何贡献

欢迎提交项目建议和内容修正。提交 Pull Request 前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。本项目追求的是有用且持续维护的索引，而不是尽可能长的链接列表。

<p align="center"><sub>由 <a href="https://github.com/Anup-Developer99">Anup-Developer99</a> 整理 · 欢迎贡献 · 最近编辑审查：2026-12-17</sub></p>
