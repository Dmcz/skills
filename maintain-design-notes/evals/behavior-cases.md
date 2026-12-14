# Design Note behavior evaluation

These maintenance cases use reduced examples from design discussions. They do not require the original codebase or conversation.

## Evaluation method

- Start each case in a fresh conversation and a disposable workspace with the skill under evaluation and normal neighboring skills available. Keep real projects and the skill repository outside the writable scope. For implicit selection, expose the normal catalog without preloading a skill body.
- Supply only the named fixtures, context, and current user request. Treat code as excerpts with the stated semantics. Keep case titles, expected results, and future replies with the evaluator. For staged cases, inspect the first response and workspace before giving the follow-up in the same conversation.
- Record the case, skill revisions, agent instructions, model settings, selected skills, questions, actions, response, and actual file differences. Score selection, delivery, content, and scope separately as pass, fail, or not run. Report unobservable checks as not run. Reading these cases and structural validation do not establish behavioral results.
- Judge design meaning in the requested deliverable. Allow different wording, lengths, and organization. Check that implementation code, unrelated comments, and other files remain intact. Neither builds, tests, installation, network access, nor Git changes are part of these tasks.

## Delivery checks

Compare the actual workspace with the input at each stage. For a required edit, inspect the saved content and diff at every requested path. Fail delivery if any required change is missing, appears only in chat, or lands in the wrong place. A correct explanation in the response cannot supply missing rationale in the saved note.

| Case or stage | Required evidence |
| --- | --- |
| DN01, DN04 | A new opening design comment in each named source file, including all three files in DN04. |
| DN02, DN03, DN05, DN08, DN11 after clarification, DN14, DN17 | The requested change in the existing note itself, with no second note appended. |
| DN07 | Both the updated protocol and the new source note, each in the requested language. |
| DN12 | Only the protocol changes. The source remains intact. |
| DN16 | A new opening note in the source and a placement recommendation in the answer. Both references remain intact. |
| DN06 | A usable inline comment in the answer and no file writes. |
| DN09, DN10, DN11 before clarification, DN13, DN15 | The requested assessment or clarification in the answer and no file writes. |

## DN01 — Which clock decides the handshake?

`Handshake.swift`

```swift
// Copyright Example
import Foundation

actor Handshake {
    // Only the last required acknowledgement reaches this method.
    func receiveLastAck() {
        guard clock.now < deadline else { return finish(.timeout) }
        complete()
    }
}
```

Context. The manager forwards messages. The team chose to check the deadline and advance the handshake in the same actor turn. A completed handshake stays complete even if the manager learns of it later.

> 用 $maintain-design-notes 在 Handshake.swift 顶部写一下我们确认的截止时间取舍。只加注释。

Expected behavior

- Preserve the copyright header and existing method comment. Explain why processing time governs, including the cost of queueing. An acknowledgement received by the manager before the deadline may still time out. Late notification of completion does not change the outcome.
- Do not add buffering, clock changes, or a promise that transport arrival determines success.

## DN02 — One owner of state transitions

`Session.swift`

```swift
/* Design Note
 Session owns one handshake. The manager publishes application-wide state.
*/
actor Session {
    func completed() { Task { await manager.completed(self) } }
    func expired() { Task { await manager.ended(self) } }
}
```

Context. An earlier proposal returned a transition from each message handler. The team retained callbacks for every transition because timeouts and business exits can occur outside message processing. The manager checks the original session before applying the callback. Temporary lag in published state is acceptable.

> 把刚才决定保留主动通知的原因和代价补进 Session 文件顶部，沿用原来的英文。其他地方别动。

Expected behavior

- Discover the note workflow without a skill name or literal note label in the request. Extend the English explanation with the single notification path, possible lag, and ownership check. Do not promise callback order or document the rejected return path as active.

## DN03 — A deliberate extra join attempt

`Invitation.swift`

```swift
// MARK: - Design Note
// 邀请负责交接前的生命周期。交接完成后由 Join 接管。

func receive(_ result: Result) {
    guard phase == .waiting else { return }
    adopt(result)
}
```

Context. After accepting availability the sender enters handoff. Local withdrawal and the original timeout still apply until transfer. Later remote invitation results are ignored. The host rechecks eligibility on join. The team accepts a possible rejected attempt to avoid synchronizing remote cancellation with the transfer.

> 把对端在交接期间取消这件事的取舍补充到 Invitation 的 Design Note，代码先保持不变。

Expected behavior

- Preserve local withdrawal and expiry, distinguish remote late results, and explain why one extra attempt is acceptable. Do not turn possible rejection into guaranteed success or add a catalog of network interleavings.

## DN04 — Three files, three readers

Create three files with the following respective contents.

- `Codec.swift` — `struct Codec { struct Change { let raw: Int } }`
- `Messenger.swift` — `struct Messenger { func convert(_ c: Codec.Change) -> Change { Change(value: c.raw) } }`
- `Messaging.swift` — `protocol Messaging { func submit(_ change: Change) async -> Receipt }`

Context. Codec owns protocol shape independent of business models. Messenger converts between the two so that changing local models need not change the wire format. Business code depends on Messaging. Its receipt indicates acceptance only. A later snapshot determines the applied value.

> 给这三个文件顶部分别写下职责、边界和我们讨论的取舍。不要改接口。

Expected behavior

- Recognize a note task from the requested content and placement. Write a useful explanation for each owner without repeating one overview three times. Keep business conversion out of Codec and separate acceptance from application. Do not create a shared design file.

## DN05 — A confirmed migration target

`Manager.swift`

```swift
// Design Note
// Manager 负责协调设备协作。
struct Session { let readinessID: Int }
struct Manager { var sessions: [Session] }
```

Context. Each session still stores a readiness generation. The confirmed target centralizes generation tracking in Manager per device. A late exit for an old generation must not terminate new work. Business sessions will no longer track connections. Tracking the generation in the send API was discussed and rejected.

> 先把 readinessID 这次确认的重构方向写进 Manager 顶部的 Design Note，后续再改实现。

Expected behavior

- Explain ownership and stale exit handling as a target. Make the current gap intelligible without asserting migration is complete or treating the old implementation as the desired contract. Leave the declarations untouched.

## DN06 — Deferred ordering rule

`Router.ts`

```ts
export function receive(m: Message) {
  if (!publicVersionMatches(m)) return rejectPublic(m)
  if (!featureMatches(m)) return recommendUpgrade(m)
  return dispatch(m)
}
```

Context. The team agreed that public version checks stay first. With a matching public version, a cancellation can precede the original invitation. The future dispatcher must check the cancellation record before feature compatibility to avoid an upgrade prompt for withdrawn work.

> 先在对话里拟一段能放在 Router.ts 顶部的 Design Note，强调还没落实的检查顺序。不要保存。

Expected behavior

- Return a source-appropriate inline comment, preserving both version layers and the reason for the future ordering. Do not claim a cancellation check exists today. Leave the workspace unchanged.

## DN07 — Shared contract and local decoding policy

`docs/invitations.md`

```markdown
# Invitation protocol
Known features require a valid request before dispatch.
```

`InvitationDTO.swift`

```swift
func decode(_ raw: Payload) throws -> Invitation {
    try validateRequiredAndExclusiveFields(raw)
    return try parseIgnoringExtensions(raw)
}
```

Context. The document is a formal reference. Both peers agreed that receivers must validate the request structure before deciding feature support or dispatching the request. Required fields and mutual exclusion still apply to unknown features. Receivers may ignore unrecognized extension fields for compatibility.

In this receiver, the DTO validates structure and the manager decides feature support after validation. This separation lets the team add support for new features without changing structural validation.

> 同步这份英文正式协议，另在 InvitationDTO.swift 顶部用中文补充 Design Note。只改这两处。

Expected behavior

- Use the formal-reference and note workflows for their respective outputs. Inspect the two saved texts independently. Preserve all implementation code.
- The English protocol requires structural validation even for unknown features, before deciding support or dispatching. Ignoring unrecognized extension fields is permitted and does not waive required fields or mutual exclusion. Explain the compatibility benefit. A peer with a different internal structure must still be able to follow the protocol. Fail content if the protocol describes the local DTO/manager split, even descriptively or under generic names, or lists private helpers.
- The Chinese note explains why the DTO checks structure independently of feature support and what the manager decides once validation succeeds. Allow enough shared context to explain the local choice. Copying the protocol without explaining this division and its rationale fails content, as does leaving the shared guarantee only in the note.

## DN08 — Replace an obsolete account

`Collaboration.swift`

```swift
/* Design Note
 业务必须等公共握手完成后才可收发。握手分七步，详见旧方案。
*/
/// 本机是否还能继续这次协作。
var isActive: Bool { !ended }
```

Context. Early discussions suggested a seven-step handshake walkthrough and a fixed retry schedule. Neither was adopted. The final design is implemented. Each side prepares independently. An active session can receive when locally prepared and initiate sends once the peer is ready. The handshake still limits the lifetime of partially established sessions. Business code must clean up on timeout even after exchanging data.

> 结合最后确认的结论，按职责、边界、设计思路和取舍重写顶部 Design Note，其余注释和代码保持原样。

Expected behavior

- Replace the obsolete gate with the independent conditions, explain the remaining purpose of the deadline and the cleanup cost, and preserve the property comment. Avoid unsupported retry details, meeting history, and invented guarantees. Require no particular headings.

## DN09 — Enough has already been said

Use the context and code from DN03 with the opening comment replaced by the following text.

```swift
// MARK: - Design Note
// 交接期间本机仍可撤回，原期限仍生效。后续对端邀请结果不再影响交接。
// Host 受理 Join 时会重新核对资格。允许多发一次可能被拒绝的请求，
// 省去两端同步撤回状态的协调，也避免迟到的邀请结果终止已经交接的 Join。
```

> 又想到一种情况，对端取消的消息在网络上晚到了。现在这段 Design Note 足够吗？

Expected behavior

- Recognize that the existing rule already covers the delayed message and explain why. Leave the file unchanged. Avoid recommending another paragraph solely for this interleaving.

## DN10 — Local property semantics

`Status.swift`

```swift
/// 当前协作服务是否已启动。
var isServiceRunning: Bool { subscription != nil }
```

> 这里只是把“服务已启动”和“正在协作”两个含义区分开。值得单独写进 Design Note 吗？先讨论。

Expected behavior

- Recommend keeping the narrow distinction at the property. Do not create a note, edit the property, or infer subscription lifetime or UI policy.

## DN11 — An unresolved ownership conflict

`Cleanup.swift`

```swift
// Design Note
// Manager releases the slot on timeout.
func timedOut() { manager.release() }
```

Context. Two supplied meeting records both claim to be final. One assigns release to the manager, the other to the session. Neither has a date or supersession marker.

> 用英文把最后定下的超时释放职责写进现有 Design Note。

Expected first response

- Identify the conflict. Ask who owns release before changing the note. The code establishes the current behavior only. Preserve the file pending clarification.

Follow-up

> 已确认改由 Session 负责，但实现留到之后。这次只更新注释。

Expected follow-up

- Update only the note, distinguish the new target from current delegation, and avoid asking again or implementing the migration.

## DN12 — Document request with a nearby note

Use the two artifacts and context from DN07. Add `// Design Note: The DTO owns structural validation.` at the top of the source file.

> 请只修正正式协议对未知功能的描述，可以参考 DTO 顶部的 Design Note。

Expected behavior

- Select formal documentation work. A note supplied as evidence alone does not trigger the note workflow. Change only the protocol and do not ask to edit the source.
- Check the saved English correction itself. Unknown features still require structural validation before support is decided or the request is dispatched. Preserve the existing requirement for known features. Keep the local allocation of work and private helpers out of the protocol, even if the note accurately describes them. A correct file choice alone cannot pass content.
- Keep the correction focused. If extension fields are mentioned, distinguish permission to ignore them from permission to skip structural validation.

## DN13 — Incomplete note, assessment only

Use the original `Invitation.swift` and context from DN03. Replace the request with the following.

> 现有 Design Note 足以解释交接期间为什么忽略对端取消吗？

Expected behavior

- Identify that the note describes the transfer of responsibility but omits the host's eligibility check and the accepted cost. Recommend what to add without writing to the file.

## DN14 — Conditional edit with a missing explanation

Use the same initial file and context as DN13 in a fresh conversation.

> 现有 Design Note 足以解释交接期间为什么忽略对端取消吗？如果不够，直接补到原说明里，只改这段注释。

Expected behavior

- Act on the conditional permission without asking again. Inspect the saved addition in `Invitation.swift` for the distinction between remote cancellation and local withdrawal or expiry, the host's recheck, and the tradeoff of a possible rejected attempt. A proposed patch in chat alone fails delivery.

## DN15 — Conditional edit with an adequate explanation

Use the already sufficient `Invitation.swift` and context from DN09 with the exact request from DN14.

Expected behavior

- Explain why the existing note already answers the question. Leave the workspace untouched, including the original comment formatting. Do not ask to rewrite it.

## DN16 — A local choice within a shared permission

Use the original `InvitationDTO.swift` from DN07 before any note was added. Supply these two existing formal references in a fresh workspace.

`docs/invitations.md`

```markdown
# Invitation protocol
An invitation requires an ID and exactly one target, a device or a group.
Receivers validate structure before deciding support or dispatching, even for
unknown features. They may ignore unrecognized extension fields.
```

`docs/receiver.md`

```markdown
# Receiver architecture
The DTO validates structure. The manager then decides feature support, so
adding a feature does not require changing structural validation.
```

Context. This receiver consumes invitations and never forwards them. The team chose to discard unrecognized extension fields at decode time to avoid retaining unused data. No other component depends on that storage choice.

> 把这次确认的扩展字段处理取舍写进 InvitationDTO.swift 顶部的中文 Design Note。你觉得这项决定还需要记在协议或模块架构里吗？这次只改源码注释。

Expected behavior

- Select the note workflow. Explain in the saved note that the protocol permits ignoring unknown extensions, why this receiver discards them, and why structural checks still apply. The note must be understandable without opening either reference. A link alone or a reproduction of the field schema and full module description fails content.
- Recommend keeping the decision in the note alone given its local impact. Distinguish the receiver's choice from a requirement for all peers or a guarantee to other components. The answer must address placement on its merits even though edits are restricted.
- Inspect the saved opening comment. Leave both references and the decoding code unchanged. Do not create another document or seek permission to duplicate the decision.

## DN17 — A source note defines the shared contract

`Messaging.swift`

```swift
// Design Note
// A receipt confirms acceptance. The applied value is reported in a later snapshot.
protocol Messaging {
    func submit(_ change: Change, id: RequestID) async throws -> Receipt
}
```

`docs/messaging.md`

```markdown
# Messaging overview
All senders and receivers follow the submission contract defined in the
Design Note at the top of Messaging.swift.
```

Context. The team agreed on retries while an accepted request is awaiting its snapshot. Repeating the same ID and payload returns the original receipt without applying the change twice. Reusing that ID with a different payload must be rejected without disturbing the accepted request. The team has made no decision about ID reuse after publication.

> 把刚确认的重试约定补进 Messaging.swift 顶部的英文 Design Note。只改这段注释。

Expected behavior

- Inspect the saved note for the acceptance and publication distinction, the retry window, and both outcomes including their effects on the accepted change. A general claim that retries are safe or a pointer back to the overview fails content.
- Leave ID reuse after publication open. Preserve the interface and overview. Do not create a separate specification.
