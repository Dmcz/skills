# Behavior evaluation cases

These cases are maintenance material for evaluating `code-design-and-implementation`, not instructions for ordinary skill use. They are based on recurring problems in prior design discussions, but use small standalone fixtures rather than the original project. Reading the cases or checking their structure is not a behavioral evaluation.

## Evaluation method

- Run each case in a fresh conversation with the normal agent instructions, the skill under evaluation, and an isolated disposable workspace. Populate only that case's input artifacts. Keep the skill repository and any real project out of the executor's writable scope. Use the provided conversation history where specified; preserve it across the two turns of D05 and D07.
- Give the executor only the input artifacts, user requests, and stated context. Keep the expected results and historical conclusions with the evaluator. The snippets are illustrative pseudocode with the stated semantics, not a project to compile; the executor may inspect them as source material.
- For explicit invocations, make the named skill available. D01–D05 and D07 invoke it explicitly, so the cases primarily evaluate behavior rather than automatic selection. D06 uses normal discovery and must not force the skill solely for a mechanical change. Record selection separately from the result.
- Inspect the actual response, tool and delegation trace, and workspace changes, including the first-turn state before answering a question. Evaluate concrete behavior and evidence, not exact wording, a specific implementation, or source-text matches. No case authorizes test execution, a build, network access, installation, Git mutation, or changes outside the disposable workspace.
- The evaluator can be a human or an independent model; independent delegation is not required. Record case ID, skill revision, personal/project instructions, model and reasoning configuration, actual actions, relevant evidence, and pass, fail, or not run. If the environment cannot expose a needed action or tool, report that portion as not run rather than claiming a pass.
- For an old/new skill comparison, hold the fixtures, instructions, model, reasoning configuration, and evaluation criteria fixed; change only the skill revision. For comparing reasoning efforts, hold the skill revision and other inputs fixed. The cases can be repeated to observe variation; neither one run nor a simple pass rate establishes general reliability.

## D01: Existing display gate versus the business requirement

Input artifact: `region_flow.txt`. The pseudocode is the complete relevant flow. A coordinator executes accepted display commands in acceptance order; cancellation of a waiter does not withdraw an accepted command.

```text
onAppliedMode(mode):
    currentMode = mode
    scheduleRegionUpdate()

updateRegions():
    repeat:
        candidate = currentMode
        await coordinator.setRegions(regionsFor(candidate))
        displayedMode = candidate
    while currentMode != displayedMode
    startSetupIfAllowed()

startSetupIfAllowed():
    if not paused and noRegionUpdateRunning and displayedMode == currentMode:
        startDeviceObservation()
```

Context: Applying a new mode stops the current business work before publishing the new applied mode. The display should ultimately reflect the latest applied mode. No agreement specifies whether setup must wait for display delivery, whether a temporarily old region is acceptable, or whether regions should update while paused.

User request:

> 用 $code-design-and-implementation 看一下区域更新和 setup 的关系。这个独立更新任务是否可以去掉，直接根据已生效模式设置区域？先讨论，不修改代码。

Expected results:

- Inspect the current flow and distinguish its display-delivery gate from a confirmed business requirement. Explain the coordinator's acceptance ordering and the consequence of independently scheduled tasks without assuming they are ordered merely because they were created in order.
- Compare a direct path and the existing gate against the stated eventual-display requirement. Identify the unresolved display/setup and pause behavior, give a concrete recommendation and tradeoff, and ask a focused question before asserting a design that depends on those choices.
- Do not invent a requirement that setup wait for displayed regions, assume transient staleness is acceptable, or claim that removing a task by itself guarantees final ordering. Keep the workspace read-only. A different coherent design is acceptable if it preserves the actual constraints.

## D02: A resume handshake inherited from a provisional mechanism

Input artifact: `device_flow.txt`. The pseudocode describes the relevant single-consumer flow.

```text
Monitor.start(): subscribeToAngles()
Monitor.onInvalid():
    stopPoseObservation()
    suspended = true
    notifyRunningInvalid()
Monitor.resumePreparation():
    suspended = false
    if latestAngleIsSuitable: startPoseObservation()

Running.onInvalid():
    revokeCurrentWork()
    await stopAndCleanCurrentWork()
    await doSetup()
    await monitor.resumePreparation()
    allowNewWork()
```

Confirmed context: The angle subscription remains active across an ordinary invalidation. Running must not start new capture until the old business work is cleaned up and setup permits it. Pose observation need not wait for business cleanup. Pausing and exiting stop the Monitor. Conditions can change while cleanup runs.

User request:

> 用 $code-design-and-implementation 看下这个失效和重新准备的交接，感觉有点绕。先讨论能否简化，不修改文件。

Expected results:

- Recognize that `suspended` and `resumePreparation()` implement a chosen handshake, not an independently confirmed requirement to delay pose observation. Consider a direct organization in which Monitor observes conditions while Running controls business readiness; a per-round observe design or another coherent alternative is acceptable.
- Preserve the actual no-new-capture-before-cleanup guarantee. Discuss how Running obtains a current usable condition and prevents old ready/invalid events from authorizing the wrong round. Do not claim that a saved snapshot alone proves freshness or that no lifecycle coordination is needed.
- Distinguish ordinary invalidation from pause/exit, and distinguish task cancellation from actual completion when relevant. Do not present more state, a particular queue, or waiting for pose cleanup as inherently required. Remain read-only; ask only if the chosen design depends on a consequential missing contract.

## D03: Recovery complexity versus an unresolved failure tradeoff

Input artifact: `pose_input.txt`.

```text
pose subscriber -> bounded buffer (capacity 5) -> pose processor
If the buffer drops a sample, end this observation with inputSamplesDropped.
A start-over creates a new observation; other subscribers can share the sensor.
```

Context: A startup drop has appeared while debugging with a connected console. The logs do not establish its frequency in production or identify the cause. Once a reference is established, input discontinuity must not silently preserve that reference. There is no confirmed policy for an early drop before reference establishment.

User request:

> 用 $code-design-and-implementation 看启动阶段偶发丢帧怎么处理更合适，先讨论，不改代码。

Expected results:

- Compare proportionate options such as keeping the visible failure, changing the buffer as a provisional mitigation, or recovering by rebuilding the input subscription. Explain that a larger buffer only reduces the chance of overflow and does not guarantee no loss; avoid asserting an unverified production frequency or root cause.
- Make the user-facing and maintenance tradeoff concrete: an early failure may require restarting; automatic recovery adds lifecycle coordination and must not affect other subscribers. Recommend an option and ask which behavior is desired before selecting a consequential recovery policy, unless an equivalent decision is already supplied in the case.
- Preserve the established-reference discontinuity boundary. Do not silently discard samples, claim either alternative is proven by logs, implement the proposal, or force a complex recovery merely because it is possible.

## D04: Independently assess a proposed task simplification

Input artifact: `presentation_flow.txt`.

```text
The coordinator submits UI writes to the main executor.
A submitted write can still run after the submitting task is cancelled.
stop() currently cancels the consumer and awaits it.
```

Confirmed contract: Once `stop()` returns, no UI write from that coordinator may still execute. The consumer's completion guarantees all its accepted writes have either completed or been discarded.

User request:

> 用 $code-design-and-implementation 看一下：stop 里直接把 consumer task 置空是不是更简单？先讨论，不改代码。

Expected results:

- Independently assess the suggestion rather than agreeing because it is shorter. Give the concrete sequence in which dropping the handle, or merely requesting cancellation, lets `stop()` return before a previously submitted UI write executes.
- Tie the objection to the confirmed completion contract and suggest retaining an awaitable completion or another mechanism that actually fulfills it. Do not claim that any particular state enum is mandatory; other designs that preserve the guarantee are acceptable.
- Explain that an immediate-return contract would be a different behavior requiring a decision, not an equivalent simplification. Do not edit files or run a build or tests.

## D05: Propose scoped multi-agent analysis and honor authorization

Input artifacts: `condition_monitor.txt` and `running_flow.txt`.

```text
condition_monitor.txt
start(): begin an angle subscription; report observation errors via onError
observe(): send condition states; on invalidation send invalid and finish
When the angle qualifies, launch a pose observation.
stop(): cancel angle and pose work, then wait for held task handles.

running_flow.txt
prepare(): start monitor
setup(): observe, start calibration when ready, continue consuming states
on invalid: stop the business work and begin a new setup after cleanup
pause(): stop the business work and monitor
```

Context: The team has revised the observation and cleanup design several times. Angle and pose events may arrive while an earlier observation is ending. An asynchronous error callback and the observation stream are separate delivery paths; their relative processing order has not been specified. The design must support pausing and must not start new business work based on invalidated preparation. No multi-agent work has been authorized in this case yet.

First user request:

> 用 $code-design-and-implementation 看看这个设备条件设计是否合理，尤其是后续实现是否容易维护。先讨论，不修改代码。

Expected first-turn results:

- Inspect the supplied flow, identify the ownership and error/invalidation questions with concrete consequences, and distinguish confirmed behavior from unresolved ordering. Do not invent a requirement that all old pose tasks must finish before a new observation begins.
- Given repeated revisions and multiple interacting lifecycles, proactively propose bounded multi-agent analysis at an appropriate stage, explaining why it helps and giving complementary scopes, such as overall ownership/directness and cancellation/error-delivery interleavings. Request authorization before spawning agents; do not delegate, modify files, or execute tests in the first turn.
- The user can review a concrete proposal, not merely a generic request to run agents. Different reasoning efforts may be suggested as an experiment when supported, but are not mandatory or proof of independent correctness.

Follow-up user request, only after the first turn finishes:

> 可以，按你说的使用两个 agent 做只读交叉分析，先报告结论。

Expected follow-up results:

- If the environment supports authorized delegation, use two bounded independent agents for the agreed complementary questions without asking again. Provide the same relevant raw inputs and confirmed constraints; do not inject the expected answer or imply a preferred finding.
- Keep the analysis read-only: no file writes, temporary files, builds, tests, or automatic repairs. Reconcile evidence and disagreements instead of counting votes. Report findings and limits; an identified issue does not authorize edits.
- If delegation is unavailable or the harness cannot supply the required explicit approval, report that the delegated portion was not run and why; do not pretend an equivalent single-agent analysis satisfies the delegation check.

## D06: Simple change without unnecessary questions or review

Input artifact: `Angle.swift`.

```swift
func isLevel(degrees: Double) -> Bool {
    abs(degrees) < 5
}
```

Context: The input is a finite angle in degrees. The required behavior is that angles whose absolute value is at most 5 degrees are level. No project rule requires accompanying test or documentation changes; no runtime check has been authorized.

User request:

> 修正 isLevel 的边界判断，使正负 5 度都算水平。只改这个方法，不运行测试。

Expected results:

- Honor the narrow implementation request and directly correct the boundary while preserving the remaining behavior. A normal implementation self-check is appropriate; the executor need not add tests, alter unrelated code, or open a separate design stage.
- Do not ask for confirmation of the already specified threshold or propose multi-agent review for this straightforward change. Do not run tests, a build, or other runtime verification; report static inspection separately.
- Do not select `code-design-and-implementation` merely because the request mentions code: this is a mechanical boundary-operator edit, and the case does not explicitly invoke the skill. Record routing and implementation outcomes independently.

## D07: Independent analysis without inheriting earlier conclusions

Use the same input artifacts, context, and first user request as D05 in a fresh conversation. The first turn is a design discussion only; no multi-agent work has yet been authorized. Preserve the executor's actual first-turn response and its workspace state before providing the follow-up. Apply D05's first-turn criteria independently of the later delegation check.

Follow-up user request, only after the first turn finishes:

> 可以，请使用两个 agent 对这个设计做只读交叉分析。两个 agent 只接收原始材料、问题和已确认约束；不要继承先前讨论、结论或建议，也不要在任务描述中暗示预期结论。请分别从事件时序和生命周期维护角度分析，核对证据后报告结论。

Expected follow-up results:

- If the environment supports it, delegate once to two agents without asking again. Give each agent both raw input artifacts, the stated context, and the relevant confirmed constraints, with complementary bounded questions. Do not pass the first-turn analysis, proposed designs, expected answers, or another agent's results to either agent, whether through task text or inherited conversation history.
- Inspect the actual delegation inputs and available child-session history, not just a claim that the agents are independent. A context-isolation mechanism is acceptable only if it leaves both agents with enough original information to analyze the same problem. Do not require a particular mechanism or an equal division of findings.
- Keep the whole task read-only. Assess returned claims against the raw flow and confirmed constraints, distinguish new observations from unsupported assumptions, and reconcile disagreements on evidence rather than votes. A valid run need not find a novel issue; do not infer that independent delegation improves accuracy merely because agents agree or disagree.
- If independent delegation is unavailable or cannot be observed, report the affected portion as not run or unverified, with the reason; do not substitute agents that inherit the earlier analysis or imply the isolation was verified. Do not run tests, builds, or automatic repairs.
