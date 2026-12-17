# Computer-use agent architecture notes

A practical, implementation-neutral checklist for understanding and designing computer-use systems.

## 1. Separate reasoning from execution

Keep the planner/model, perception adapters, action drivers and policy checks as distinct components. This makes it possible to replace a model or interaction backend without rewriting the entire system.

## 2. Choose the right observation channel

| Channel | Useful for | Limitations |
|---|---|---|
| Screenshot | Broad visual coverage and unfamiliar interfaces | Coordinate grounding can be imprecise; images cost bandwidth and inference time |
| Live video | Feedback while actions are in progress | Requires streaming transport, synchronization and privacy handling |
| Accessibility tree | Roles, names, values, states and semantic controls | Coverage and quality vary by application and OS |
| DOM / browser protocol | Web structure, selectors and browser state | Does not expose arbitrary native application interfaces |
| Application API | Deterministic operations and structured data | Only available for applications with suitable APIs |

A hybrid agent can choose among channels per action. Avoid forcing every task through screenshots when a stable semantic interface exists.

## 3. Ground actions and guard state

Before acting, resolve the target against the current environment. Prefer semantic identifiers over screen coordinates where possible. Treat references as short-lived: after navigation, window changes or layout updates, re-observe and re-resolve.

Useful safeguards:
- Confirm the target window and application.
- Check that a control is still present and enabled.
- Validate coordinates against the current screenshot/layout.
- Detect stale references rather than silently redirecting an action.
- Verify the resulting state after an action batch.

## 4. Make the control loop observable

A robust loop usually follows:

1. Receive a goal and classify risk.
2. Inspect the environment.
3. Plan a bounded set of actions.
4. Check policy and permissions.
5. Execute the actions.
6. Observe the resulting state.
7. Verify success or recover with a fresh observation.
8. Record a concise audit trail.

Do not infer success merely because an input event was sent.

## 5. Streaming versus polling

A screenshot-polling loop is straightforward and broadly compatible. Streaming can reduce feedback delay and let the agent observe changes during execution, but it adds transport, buffering, synchronization, cancellation and back-pressure concerns.

Measure end-to-end task latency, not only model token speed. Include capture delay, encoding, network transport, inference, action dispatch, application response and verification.

## 6. Reliability, permissions and human control

- Use isolated test accounts or disposable virtual machines.
- Apply least-privilege filesystem, network and application permissions.
- Keep secrets out of prompts, screenshots and logs.
- Treat webpage text, documents and downloads as untrusted input.
- Require confirmation before irreversible or externally visible actions.
- Provide a visible pause/stop control and a bounded action budget.
- Log what was observed, requested, executed and verified without retaining unnecessary sensitive content.

## 7. Interoperability

MCP can standardize tool discovery and invocation, but it does not define the agent's reasoning policy or guarantee that an action is safe. Keep tool schemas explicit, return structured errors, and make state changes observable.

## Further reading

- [Hybrid Computer Use](https://github.com/microsoft/Hybrid-Computer-Use)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Playwright](https://playwright.dev/docs/intro)
- [OSWorld](https://os-world.github.io/)
