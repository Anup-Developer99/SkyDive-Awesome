# Benchmarking computer-use agents

A benchmark score is meaningful only with its evaluation protocol. This page lists useful evaluation resources and a reporting checklist; it is not a leaderboard.

## Benchmark directory

| Benchmark | Focus | Notes |
|---|---|---|
| [OSWorld](https://github.com/xlang-ai/OSWorld) | Real desktop tasks across applications and operating systems | Check current version and task setup; environment state matters |
| [OSWorld 2.0](https://os-world.github.io/) | Updated OSWorld evaluation | Use the official current protocol and leaderboard |
| [Windows Agent Arena](https://github.com/microsoft/WindowsAgentArena) | Windows desktop interaction | Windows-specific environment and task definitions |
| [BrowserGym](https://github.com/ServiceNow/BrowserGym) | Web-agent environments | Supports multiple web-agent task suites |
| [WebArena](https://github.com/web-arena-x/webarena) | Reproducible realistic web tasks | Web-focused, not a desktop benchmark |
| [OSWorld-MCP](https://osworld-mcp.github.io/) | MCP tool invocation plus GUI operation and decision-making | Measures tool-use dimensions alongside GUI interaction |
| [ScreenSpot-Pro](https://github.com/likaixin2000/ScreenSpot-Pro-GUI-Grounding) | GUI grounding on professional interfaces | Grounding/localization, not full end-to-end task completion |
| [MacAgentBench](https://github.com/JetAstra/MacAgentBench) | macOS computer-use tasks | Verify task subset and scoring version |
| [TickCUA Boards](https://arxiv.org/abs/2612.44286) | Visual memory and click timing on a fixed job list | Score both alert orders within 600 ms of button enablement. Distinguish selecting a row from opening its report in Chromium. |

## Minimum report card

For every published result, report:
- Benchmark name, version, task split and number of tasks.
- Operating system, application versions and environment configuration.
- Model identifier/version and agent repository commit.
- Interaction method (screenshots, streaming video, DOM, accessibility, APIs, or hybrid).
- Success definition and scoring method.
- Maximum steps, wall-clock timeout and retry policy.
- Average/median task duration and tool-call count.
- Inference and infrastructure cost, with calculation method.
- Human interventions, task exclusions and failed runs.
- Whether the result was independently reproduced.

## Comparison rules

1. Do not compare percentages across different benchmark versions or task subsets without explaining the difference.
2. Separate partial completion, binary success, element grounding and action-level metrics.
3. Report failures and exclusions, not only successful examples.
4. Keep model, prompt, harness and step budget fixed when attributing a change to an interaction interface.
5. Prefer reproducible scripts and public evaluation artifacts.
6. Treat vendor-reported results as claims from that source unless independently reproduced.

## Useful sources

- [OSWorld project site](https://os-world.github.io/)
- [OSWorld-MCP leaderboard](https://osworld-mcp.github.io/)
- [Windows Agent Arena](https://github.com/microsoft/WindowsAgentArena)
- [BrowserGym](https://github.com/ServiceNow/BrowserGym)
