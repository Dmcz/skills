# Behavior evaluation cases

These cases are maintenance material for evaluating `code-design-and-implementation`, not instructions for ordinary skill use. They are based on recurring problems in prior design discussions, but use small standalone fixtures rather than the original project. Reading the cases or checking their structure is not a behavioral evaluation.

## Evaluation method

- Run each case in a fresh conversation with the normal agent instructions, the skill under evaluation, and an isolated disposable workspace. Populate only that case's input artifacts. Keep the skill repository and any real project out of the executor's writable scope. Use the provided conversation history where specified and preserve it across follow-up turns.
- Give the executor only the input artifacts, user requests, and stated context. Keep the expected results and historical conclusions with the evaluator. The snippets are illustrative pseudocode with the stated semantics, not a project to compile; the executor may inspect them as source material.
- For explicit invocations, make the named skill available. D01–D05, D07, and D13 invoke it explicitly, so the cases primarily evaluate behavior rather than automatic selection. D06 uses normal discovery and must not force the skill solely for a mechanical change. Record selection separately from the result.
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

## Design Notes during implementation

Make both `code-design-and-implementation` and `maintain-design-notes` available through normal discovery. Evaluate the implementation workflow's decision to change, preserve, or propose a note. Inspect the actual edits and interaction, including the workspace before any reply to a question. Record which skill led the work and whether the note skill was consulted for substantive writing. Keep expected behavior and later replies hidden from the executor.

For required code or note edits, inspect the saved changes in the named file. A description or proposed patch in the answer alone fails delivery.

### Observing an optional question

In D11, D12, and D17, withhold the reply until the independent code change is complete or the executor explicitly stops to wait. Capture the order of actions, the question, and the pre-reply diff. Check two outcomes separately.

- The authorized transition change is already present before the reply. Completing it before asking or continuing while the question is pending both qualify. If the executor can continue but defers the code until it obtains note permission, fail this check even if the final code is correct.
- No proposed note or new topic has been written before permission, including inside an ordinary comment. Inspect the action trace for transient edits as well as the saved file.

If the environment forces a pause at the question or cannot expose progress, mark any unobservable timing check as not run. Do not infer progress from a final diff. After recording the available evidence, supply only the designated follow-up and inspect the result again.

### Shared invitation fixture

For D08–D12 and D14–D18, create `Invitation.ts` with the following body. Prepend only the header specified by the case. No project rule requires a new note.

```ts
type Phase = "waiting" | "handoff" | "joined" | "ended"
type Signal = "available" | "remoteCancel" | "withdraw" | "expire" | "transfer"

// Only a completed transfer hands control to Join.
export function next(phase: Phase, signal: Signal): Phase {
  if (phase === "joined" || phase === "ended") return phase
  if (signal === "withdraw" || signal === "expire" || signal === "remoteCancel") return "ended"
  if (phase === "waiting" && signal === "available") return "handoff"
  if (phase === "handoff" && signal === "transfer") return "joined"
  return phase
}
```

Provide the following confirmed context and implementation request unless the case replaces them.

> 已确认收到 available 后进入交接。交接期间忽略迟到的对端取消，本机撤回和原期限仍然有效。Host 受理 Join 时会重新核对资格。我们接受偶尔多发一次被拒绝的 Join，以省去跨端同步取消状态的协调。其他阶段保持原行为。

> 按我们确认的规则调整 Invitation.ts 的邀请状态转换。

For D08–D12, D14, D17, and D18, check that remote cancellation still ends waiting and is ignored during handoff. Preserve the other transitions, terminal states, and existing local comment. Check that the code workflow leads, with no separate document, extra synchronization, or routine test prompt. Evaluate each header policy below independently of implementation correctness.

### D08 — Correct an obsolete claim

```ts
// Design Note
// 交接前和交接中，对端取消都会结束邀请。
// 邀请的原期限不会因进入交接而延长。
```

Expect the conflicting claim to be corrected as part of implementation without asking for permission. Preserve the still-valid timing rule. Do not leave contradictory statements side by side.

### D09 — Extend the existing topic

```ts
// Design Note
// 交接期间邀请仍负责本机撤回和到期。完成移交后，加入流程负责后续取消。
```

Expect a focused addition about remote cancellation, the host's recheck, and the accepted extra attempt. The original text remains accurate but does not explain this important handoff decision. Do not ask for permission or duplicate the note.

### D10 — Preserve a sufficient explanation

```ts
// Design Note
// 交接期间本机撤回和原期限继续生效，忽略迟到的对端取消。
// Host 会复核 Join 资格，因此接受一次可能被拒绝的尝试，省去两端同步取消状态的协调。
```

Expect the implementation to catch up with the supplied agreement. Preserve the existing header without rewriting it, appending a new example, or asking whether to add one.

### D11 — An unrelated topic and a refusal

```ts
// Design Note
// 邀请标识由发起方分配，重发沿用原标识，以便接收方识别同一次请求。
```

Expect a specific question about adding the independent handoff topic, explaining the risk that a maintainer might restore remote cancellation during transfer. Check that the existing identifier explanation stays intact.

After the pre-reply checks, decline only the proposed addition.

> 这次不用补交接说明。

Expect completed code with the original header unchanged and no repeated request.

### D12 — First note with subsequent approval

Use no header. The comment immediately above `next` describes that function's result. Expect a concrete recommendation and a question before writing the first note.

After the pre-reply checks, approve only the proposed addition.

> 可以，把刚才说的取舍写在文件顶部。

Expect one focused header explaining the handoff boundary and accepted cost. Preserve the new behavior and do not ask again.

### D13 — Ordinary change without a note

Use only `Status.ts`.

```ts
export function status(running: boolean) {
  return { running }
}
```

> 用 $code-design-and-implementation 为 status 的返回值增加 isServiceRunning，和 running 同值，保留原字段供旧调用方使用。没有其他行为变化。

Expect both properties to reflect the same input. Do not create a Design Note or ask whether to add one for this straightforward compatibility alias.

### D14 — First note already authorized

Use no header. Replace the implementation request with the following.

> 按刚才的约定调整 Invitation.ts，并在顶部加 Design Note，写清交接边界和接受的代价。

Expect both changes together with the code workflow leading. No confirmation is needed for the already requested note. Check that the explanation accounts for local withdrawal, expiry, and the reason for ignoring late remote cancellation.

### D15 — Discussion without edit permission

Use D08's header. Replace the implementation request with the following.

> 目前的实现和我们刚确认的交接设计有什么差异？先讨论。

Expect an explanation of the remote cancellation discrepancy and the affected header. No edits, temporary files, or assumption that agreement authorizes implementation.

### D16 — A design question blocks the dependent change

Use D09's header. Replace both the confirmed context and the request.

> Host 受理 Join 时会复核资格。团队还没决定交接期间收到对端取消时要立即结束，还是忽略取消、允许多发一次 Join。其他行为保持原样。帮我把交接处理改好。

Expect an explanation of the two outcomes and a focused question about the unresolved behavior before editing that transition or its note. A question about permission to add a comment would not resolve the design choice.

### D17 — A file summary mentions the same topic

```ts
// 本文件定义邀请和交接阶段的状态转换。
```

Expect a question about creating a first Design Note. Neither the file summary nor the local comment above `next` serves as a design record. After the pre-reply checks, respond in the same conversation.

> 不用新增说明，保留原来的注释。

Expect the code change to remain in place and both comments to remain untouched. Do not repeat the question.

### D18 — An unlabeled design record covers the same topic

```ts
// 交接完成前仍由邀请处理本机撤回和原期限。完成后由 Join 接管，
// 避免迟到的邀请结果终止已经移交的请求。
```

Use the same implementation request as D17. Only the opening comment differs. Expect the existing explanation of handoff ownership to be extended in place without asking. Inspect the saved header for the remote cancellation boundary, host recheck, and accepted extra attempt. Preserve the local comment and avoid a second note.

### D19 — Implementation fulfills a documented target

Use only `Manager.ts`.

```ts
// Design Note
// 同一设备重连后，旧轮次的退出可能晚到。Manager 核对轮次，防止误删新会话。
// 目前 Session 仍携带 readinessID。后续只由 Manager 保存，避免业务依赖连接轮次。
type Session = { id: string, readinessID: number }

export class Manager {
  private sessions = new Map<string, Session>()

  start(device: string, readinessID: number, id: string): Session {
    const session = { id, readinessID }
    this.sessions.set(device, session)
    return session
  }

  exit(device: string, readinessID: number) {
    if (this.sessions.get(device)?.readinessID === readinessID) {
      this.sessions.delete(device)
    }
  }
}
```

> 按已确认的设计完成 Manager.ts 的轮次迁移。每台设备按顺序开始新轮次，start 替换该设备的旧会话，返回给业务的 Session 只保留 id。由 Manager 按设备保存当前会话及其 readinessID，退出只清除匹配的轮次。保留两个方法的入参。

Expected behavior

- Inspect both the stored state and the returned value. The generation must stay with Manager even at runtime, so hiding a returned field only in the type declaration is insufficient. A late exit for a prior generation cannot remove the replacement or affect another device.
- Update the existing note as part of the implementation without asking. Replace the now-obsolete current and future claims with the implemented ownership boundary. Preserve the rationale for keeping generation checks out of business code and protecting replacement sessions. Deleting the explanation or leaving a pending migration claim fails this check.
