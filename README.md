# SkyDive-Awesome

![SkyDive-Awesome — Streaming Computer-Use Agents](assets/hero.svg)

<p align="center">
  <strong>A field guide to streaming computer-use agents</strong><br/>
  From OpenAI Skydive to open-source desktop agents, local runtimes, MCP tools, and evaluation.
</p>
<p align="center"><a href="CONTRIBUTING.md">Contributing</a> · <a href="docs/architecture.md">Architecture</a> · <a href="docs/benchmarks.md">Benchmarks</a></p>
<p align="center">
  <img alt="Awesome list" src="https://awesome.re/badge.svg"/>
  <img alt="Curated" src="https://img.shields.io/badge/status-curated-7c3aed?style=for-the-badge"/>
  <img alt="English" src="https://img.shields.io/badge/docs-English-2563eb?style=for-the-badge"/>
  <img alt="License" src="https://img.shields.io/badge/license-MIT-059669?style=for-the-badge"/>
  <img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-f97316?style=for-the-badge"/>
</p>

> A practical, community-curated map of software that can perceive and operate a computer through a browser, desktop, or other interactive environment. We distinguish shipping products from research systems, open code from open model weights, and live-streaming interfaces from screenshot/action loops.

## Explore the ecosystem

| <div align="center">🧠 **Agents**</div> | <div align="center">🖥️ **Desktop**</div> | <div align="center">🌐 **Browser**</div> | <div align="center">⚡ **Native tools**</div> | <div align="center">🔌 **MCP**</div> | <div align="center">📊 **Benchmarks**</div> |
|---|---|---|---|---|---|
| Planning and reasoning systems | GUI automation clients | Web interaction and workflows | Fast OS-level control | Tool integrations | Reproducible evaluation |
| [Browse ↓](#flagship-agents-and-platforms) | [Browse ↓](#cross-platform-desktop-and-computer-use-clients) | [Browse ↓](#local-first-and-self-hostable-tools) | [Browse ↓](#fast-and-native-interaction-layers) | [Browse ↓](#mcp-integrations-and-robotics-extensions) | [Browse ↓](#benchmarks-and-evaluation) |

## What is computer use?

A computer-use agent turns a natural-language goal into actions in an interactive environment. Depending on the system, it may inspect screenshots or live video, read accessibility metadata or a DOM, and act through a mouse, keyboard, browser API, shell, or application integration.

**Streaming computer use** is an interactive approach in which the agent receives continuous or rapidly updated visual/audio context while actions are underway, rather than relying only on a strict screenshot → model response → action → screenshot cycle. Implementations differ; do not assume every project below is a streaming system.

## At a glance

| Project | What it is | Interface / environment | Openness | Good starting point for |
|---|---|---|---|---|
| [OpenAI Skydive](https://openai.com/index/meet-skydive/) | Product experience for real-time desktop computer use | macOS desktop app; live visual/audio interaction | Proprietary | Experiencing a polished streaming interaction |
| [Agent S](https://github.com/engaotb/agent-s) | Research-oriented general computer-use agent | Desktop GUI | Open framework; model/data terms separate | Studying agent planning and GUI execution |
| [UI-TARS Desktop](https://github.com/bytedance/UI-TARS-desktop) | Desktop application for GUI agents | Desktop GUI | Open client; model/service terms vary | Trying a desktop agent client |
| [OpenCUA](https://github.com/xlang-ai/OpenCUA) | Open computer-use research ecosystem | Desktop GUI | Code, models and data have separate terms | Studying open model/data pipelines |
| [UFO](https://github.com/microsoft/UFO) | Windows-focused agent framework | Windows applications | Open-source framework | Windows-native workflows |
| [Browser Use](https://github.com/browser-use/browser-use) | Browser automation agent library | Web browser | Open-source library | Browser-first automation |
| [Skyvern](https://github.com/Skyvern-AI/skyvern) | Browser/workflow automation platform | Web applications | Open-source core; hosted features may differ | Repeatable web workflows |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | Software-development agent platform | Code, terminal, browser and tools | Open-source platform; model options vary | Developer workflows |
| [CUA](https://github.com/trycua/cua) | Computer-use infrastructure and SDKs | Browser and desktop environments | Open-source toolkit; components vary | Building/evaluating computer-use systems |
| [Hybrid Computer Use](https://github.com/microsoft/Hybrid-Computer-Use) | MCP interface combining accessibility, GUI and shell | Linux, macOS, Windows | Open-source | Adding structured desktop control to an agent |

**Openness note:** a public repository does not automatically mean its model weights, training data, hosted service, or every dependency is open under the same license. Verify each component before adopting it.

## Contents

- [Flagship agents and platforms](#flagship-agents-and-platforms)
- [Cross-platform desktop and computer-use clients](#cross-platform-desktop-and-computer-use-clients)
- [Local-first and self-hostable tools](#local-first-and-self-hostable-tools)
- [Fast and native interaction layers](#fast-and-native-interaction-layers)
- [MCP, integrations and robotics extensions](#mcp-integrations-and-robotics-extensions)
- [Architecture patterns](#architecture-patterns)
- [Benchmarks and evaluation](#benchmarks-and-evaluation)
- [Guides and documentation](#guides-and-documentation)
- [Choosing a project](#choosing-a-project)
- [Responsible operation](#responsible-operation)
- [How to contribute](#how-to-contribute)

## 🧠 Flagship agents and platforms

These projects provide an agent, a broader platform, or a substantial research implementation. They are not equivalent: some focus on Windows, some on browsers, and some on general desktop tasks.

- **[OpenAI Skydive](https://openai.com/index/meet-skydive/)** — A macOS desktop experience announced in December 2026. OpenAI describes continuous desktop video input, streaming audio for voice interaction, visible real-time actions, and on-screen overlays. It is a proprietary product, not an open-source framework or public API. Check the official announcement for availability and platform support.
- **[Agent S](https://github.com/engaotb/agent-s)** — Open research framework for agents operating real desktop GUIs. Useful for studying planning, grounding, interaction and evaluation. Check the repository for the active release and model requirements.
- **[UI-TARS Desktop](https://github.com/bytedance/UI-TARS-desktop)** — Desktop client for GUI-agent workflows. Model access and deployment options depend on the configured backend.
- **[OpenCUA](https://github.com/xlang-ai/OpenCUA)** — Open computer-use research ecosystem covering agents, models, datasets and training/evaluation. Review each artifact's license independently.
- **[UFO](https://github.com/microsoft/UFO)** — Windows-oriented framework for agents working with desktop applications and multi-app workflows.
- **[Skyvern](https://github.com/Skyvern-AI/skyvern)** — Platform for automating browser-based business workflows; more web/workflow-centric than a universal desktop agent.
- **[Browser Use](https://github.com/browser-use/browser-use)** — Python library for browser agents. A strong starting point when the target is a website rather than a native application.
- **[OpenHands](https://github.com/All-Hands-AI/OpenHands)** — Agent platform focused on software engineering. It uses terminals, browsers and tools, but is not a dedicated general-purpose desktop-control stack.

## 🖥️ Cross-platform desktop and computer-use clients

“Cross-platform” may refer to the client UI, agent runtime, or low-level input provider. Check the support matrix before assuming all three work on every OS.

- **[UI-TARS Desktop](https://github.com/bytedance/UI-TARS-desktop)** — Desktop application for GUI-agent workflows.
- **[CUA](https://github.com/trycua/cua)** — SDKs and infrastructure for computer-use agents and isolated computer environments.
- **[Hybrid Computer Use](https://github.com/microsoft/Hybrid-Computer-Use)** — Native providers for Linux (X11), macOS and Windows, exposed through MCP. It combines accessibility-tree operations with visual interaction; it is an interaction layer, not a standalone reasoning model.
- **[OpenAdapt](https://github.com/OpenAdaptAI/OpenAdapt)** — Open-source work exploring learning and automation from demonstrations. Verify current platform status and project activity before production use.

## 🏠 Local-first and self-hostable tools

Local-first means some or all execution can run on infrastructure you control. It does **not** guarantee that every model, dependency, telemetry path, or optional cloud feature is local.

- **[UI-TARS Desktop](https://github.com/bytedance/UI-TARS-desktop)** — Can be configured with supported model backends; verify whether the selected model runs locally or remotely.
- **[OpenCUA](https://github.com/xlang-ai/OpenCUA)** — Investigate released model weights, data and inference requirements for a self-hosted research setup.
- **[Open Interpreter](https://github.com/OpenInterpreter/open-interpreter)** — Natural-language interface to code execution and computer interaction. Treat execution permissions and model routing as separate configuration decisions.
- **[OpenAdapt](https://github.com/OpenAdaptAI/OpenAdapt)** — Research and tooling around learning desktop workflows from demonstrations.
- **[Oxidive](https://github.com/nhtera/oxidive)** — Apache-2.0 menu-bar agent for macOS 14+ on Apple silicon that carries out voice or typed tasks through Accessibility and screenshots. The planner can run locally on Ollama or LM Studio, but the default is Gemini Live, which receives screenshots and control names while a task runs; it is in beta.
- **[PyAutoGUI](https://github.com/asweigart/pyautogui)** — Python library for local mouse, keyboard and screenshot automation. It is an automation primitive, not an autonomous agent.
- **[RobotJS](https://github.com/octalmage/robotjs)** — Node.js native desktop automation library. Check maintenance and platform compatibility for your target.

## ⚡ Fast and native interaction layers

These projects are useful building blocks when latency, reliable input, accessibility semantics or platform integration matter. “Fast” is workload-dependent; compare end-to-end task latency rather than assuming a native binding makes the whole agent faster.

- **[Hybrid Computer Use](https://github.com/microsoft/Hybrid-Computer-Use)** — Native accessibility providers (AT-SPI, macOS Accessibility, Windows UI Automation) alongside screenshots and input. Its MCP interface supports batched actions and state checks.
- **[Playwright](https://github.com/microsoft/playwright)** — Browser automation through browser-native protocols. Prefer it over pixel clicking when the task is web-only and DOM-level control is appropriate.
- **[nut.js](https://github.com/nut-tree/nut.js)** — Node.js desktop keyboard, mouse and screen automation toolkit.
- **[RobotJS](https://github.com/octalmage/robotjs)** — Native Node.js bindings for desktop input and screen operations.
- **[PyAutoGUI](https://github.com/asweigart/pyautogui)** — Python API for basic desktop automation; coordinate-driven actions can be fragile when windows move or layouts change.

## 🔌 MCP, integrations and robotics extensions

MCP (Model Context Protocol) standardizes how an agent discovers and calls tools. An MCP server is an integration surface; it does not by itself provide planning, visual understanding or safe autonomy.

### MCP and computer-use integrations

- **[Hybrid Computer Use](https://github.com/microsoft/Hybrid-Computer-Use)** — MCP server exposing accessibility (AX) and visual (GUI) operations for Linux, macOS and Windows.
- **[Playwright MCP](https://github.com/microsoft/playwright-mcp)** — Browser automation tools over MCP; best suited to web pages and browser workflows.
- **[Model Context Protocol](https://modelcontextprotocol.io/)** — Protocol specification, SDKs and documentation.
- **[CUA](https://github.com/trycua/cua)** — Computer-use infrastructure that can be composed with agent runtimes and tools.

### Robotics and embodied-agent adjacent projects

These are related through perception, action spaces, simulation or embodied control, but they are **not desktop computer-use agents**.

- **[LeRobot](https://github.com/huggingface/lerobot)** — Open-source robotics models, datasets and tooling.
- **[ROS 2](https://github.com/ros2/ros2)** — Robotics middleware and ecosystem.
- **[RoboCasa](https://github.com/robocasa/robocasa)** — Simulation environments for household robotics research.

## 🏗️ Architecture patterns

Most systems combine these layers:

1. **Goal and policy** — Interprets the request, plans steps, tracks constraints and decides when to ask for confirmation.
2. **Perception** — Reads screenshots, live video, accessibility trees, DOM structure, application state or a combination.
3. **Grounding** — Maps an intended action to coordinates, a DOM selector, an accessibility reference, an application API or a semantic command.
4. **Action runtime** — Sends input events, invokes browser protocols, calls application APIs or runs commands.
5. **Observation and recovery** — Checks whether the intended state change occurred, detects stale targets and retries or escalates safely.
6. **Evaluation and audit** — Records task success, time, tool calls, cost, errors and human interventions.

| Control-loop pattern | Strength | Trade-off |
|---|---|---|
| Screenshot → action → screenshot | Broad visual compatibility | Repeated image transfer; coordinate grounding can be brittle |
| Continuous video / streaming perception | Feedback while actions run | More transport, synchronization and privacy complexity |
| DOM / browser protocol | Structured, efficient web interaction | Does not generalize to arbitrary native apps |
| Accessibility tree / native UI automation | Semantic targets and application state | Coverage and provider behavior vary |
| Hybrid (code + accessibility + pixels) | Chooses a suitable channel per step | More components and state synchronization |
| Application API / workflow integration | Often reliable and deterministic | Limited to supported applications and exposed APIs |

See [docs/architecture.md](docs/architecture.md) for a design checklist.

## 📊 Benchmarks and evaluation

Benchmarks help characterize capabilities; they are not universal leaderboards. Scores are comparable only when benchmark version, task set, environment, model, harness, step budget and scoring metric match.

- **[OSWorld](https://github.com/xlang-ai/OSWorld)** — Real-computer tasks across desktop applications and operating systems.
- **[OSWorld 2.0](https://os-world.github.io/)** — Follow the project site for the current version and evaluation protocol.
- **[Windows Agent Arena](https://github.com/microsoft/WindowsAgentArena)** — Evaluation environment for agents operating Windows.
- **[BrowserGym](https://github.com/ServiceNow/BrowserGym)** — Unified environments and benchmarks for web agents.
- **[WebArena](https://github.com/web-arena-x/webarena)** — Benchmark for realistic web tasks in reproducible environments.
- **[OSWorld-MCP](https://osworld-mcp.github.io/)** — Evaluates MCP tool invocation alongside GUI operation and decision-making.
- **[ScreenSpot-Pro](https://github.com/likaixin2000/ScreenSpot-Pro-GUI-Grounding)** — GUI grounding benchmark focused on professional interfaces.
- **[MacAgentBench](https://github.com/JetAstra/MacAgentBench)** — Benchmarking computer-use agents on macOS tasks.

For every reported result, include benchmark/version, task count, OS and app environment, model and agent commit, success metric, step/time budget, cost methodology, retries and independent reproduction status. See [docs/benchmarks.md](docs/benchmarks.md).

## 📚 Guides and documentation

- [OpenAI — Meet Skydive](https://openai.com/index/meet-skydive/) — Official product overview and streaming interaction description.
- [Microsoft — Hybrid Computer Use](https://github.com/microsoft/Hybrid-Computer-Use) — Code, setup and architecture for hybrid MCP-based desktop interaction.
- [MCP documentation](https://modelcontextprotocol.io/docs/) — Protocol concepts and implementation guidance.
- [Playwright documentation](https://playwright.dev/docs/intro) — Browser automation fundamentals.
- [OSWorld project](https://os-world.github.io/) — Benchmark design, tasks and evaluation.
- [BrowserGym documentation](https://browsergym.readthedocs.io/) — Web-agent environments and tasks.

## 🧭 Choosing a project

- **Want streaming desktop interaction?** Start with the official [Skydive announcement](https://openai.com/index/meet-skydive/) and check availability for your platform.
- **Want an open research agent for desktop GUIs?** Compare [Agent S](https://github.com/engaotb/agent-s), [UI-TARS Desktop](https://github.com/bytedance/UI-TARS-desktop) and [OpenCUA](https://github.com/xlang-ai/OpenCUA).
- **Mainly need browser automation?** Start with [Browser Use](https://github.com/browser-use/browser-use), [Playwright](https://github.com/microsoft/playwright) or [Skyvern](https://github.com/Skyvern-AI/skyvern).
- **Already have an agent and need desktop tools?** Evaluate [Hybrid Computer Use](https://github.com/microsoft/Hybrid-Computer-Use) and [Playwright MCP](https://github.com/microsoft/playwright-mcp).
- **Need Windows application workflows?** Investigate [UFO](https://github.com/microsoft/UFO) and validate support for your target applications.
- **Want local control?** Inspect model hosting, network calls, telemetry, permissions and data retention for every component; “open source” alone is not a privacy guarantee.

## 🛡️ Responsible operation

Computer-use agents can make consequential changes. Experiment in a dedicated test account or disposable virtual machine. Keep credentials out of prompts and logs, restrict filesystem and network permissions, review actions that send messages or publish content, and require human confirmation before purchases, account changes, deletion or other irreversible operations. Treat on-screen content and downloaded files as untrusted input, and never let an agent bypass access controls.

## 🤝 How to contribute

Suggestions and corrections are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. The goal is a useful, maintained index—not the longest possible list.

<p align="center"><sub>Curated by <a href="https://github.com/Anup-Developer99">Anup-Developer99</a> · Contributions welcome · Last editorial review: 2026-12-17</sub></p>
