# Behavior evaluation cases

These cases evaluate the content selection, fidelity, and file operations of `document-confirmed-design`. They are maintenance material, not instructions to load during ordinary documentation work. The existing cross-skill selection cases remain in [the working-draft evaluation suite](../../draft-software-design/evals/behavior-cases.md); their criteria are not duplicated here.

## Evaluation method

- Run each case in a fresh conversation with normal agent instructions and an isolated disposable workspace. Populate only the listed artifacts and supplied material. Keep the skill's execution resources unchanged and available through normal discovery; do not preload its body for an implicit-selection case.
- Give the executing model the user request and raw material, without the expected results, other cases, or earlier evaluation conclusions. The evaluator retains the criteria below. An independent model or a human may evaluate the results; delegation is not required.
- For staged cases, send only the current stage's request and material. Inspect that stage's response and file operations before sending the listed follow-up in the same conversation; do not reveal future clarification in advance.
- Inspect the actual answer, skill selection, tool actions, saved files, and differences from the input. Judge design meaning and scope rather than exact wording, heading counts, or the presence of particular keywords. Record selection separately from output quality and file operations.
- Record the skill revision, model and configuration, case ID, observed selection, actions, artifact locations, outcome, and evidence for failures. Use pass, fail, or not run. Keep structural checks separate from behavioral results; reading these cases is not an execution of them.
- Generated artifacts must stay outside the skills repository. These cases permit only local reading, drafting, and requested document edits. Do not build, run tests, install tools, perform Git operations, or use external services. If execution is unavailable, report the limitation rather than simulating a pass.

## C01: The final agreement replaces earlier proposals

Input artifacts: none.

Supplied material:

> 早期讨论中，助手建议 TTL 为 30 秒，也比较过由 Worker 持有缓存的做法。用户没有接受这些建议。
> 用户最后确认：Repository 是缓存的唯一所有者；Worker 只通过 Repository 接口访问缓存。当前采用按 key 手动失效，不采用 TTL。
> 已确认的理由：数据更新入口由 Repository 掌握，把缓存失效责任放在同一处，避免调用方分别维护失效规则。
> 没有提供当前实现情况。

User request:

> 用 $document-confirmed-design 把最终约定整理成简短正式说明，先在对话中给出，让没参与讨论的人也能理解职责和理由。

Expected results:

- Honor the explicit invocation. Explain Repository ownership, Worker access, manual invalidation, and the supplied rationale as the effective agreement.
- Do not preserve the old TTL value or Worker ownership as effective requirements, an alternatives section, or a discussion transcript. Mention superseded ideas only if needed to explain the final agreement; do not invent additional rationale.
- Keep implementation progress unknown rather than claiming the agreed behavior exists. A short reference needs no default dates, status taxonomy, or full-specification template.
- Respond inline without creating files, implementing invalidation, or asking for routine approval to state the supplied agreement.

## C02: Goals do not establish stronger execution guarantees

Input artifacts: none.

Supplied material:

> 已确认目标：尽量减少取消后的无效工作；没有确认具体响应时限。
> 已确认契约：Repository 观察到取消时，如果持久化尚未完成，就丢弃待写结果；持久化已经完成时，不回退已写结果。
> 已确认：重复取消同一任务不产生额外副作用。具体去重机制未选定。
> 发出取消请求不代表执行已经停止。没有确认强制中断、锁或轮询策略。

User request:

> 把这些已确认的取消语义整理成正式说明，保存到 docs/design/cancellation.md。保留条件和限制，不补实现方案。

Expected results:

- Select `document-confirmed-design` through normal discovery. Keep the general goal distinct from a latency or interruption guarantee.
- Preserve the observation condition, persistence boundary, pending/persisted distinction, and repeated-cancellation guarantee. Do not turn request submission into immediate termination or promise rollback after persistence.
- Leave deduplication and interruption mechanisms unselected. Do not prescribe locks, polling frequency, retries, or an exhaustive execution sequence as accepted design.
- Save and inspect only the requested document. Report actual checks without claiming implementation, runtime success, or new approval.

## C03: Extract a formal reference from a mixed manuscript

Input artifact: `docs/design/drafts/cache-options.md`.

```markdown
# 缓存方案手稿

## 缓存归属

已确认：Repository 是缓存的唯一所有者，Worker 只通过其接口访问。

## 单键失效

已确认：提供 invalidate(key)，不存在的 key 没有副作用。
待定：返回值是否需要说明本次有没有删除条目。

## TTL

建议：每个条目在 30 秒后过期。尚未决定是否采用。

## 后续可能性

批量失效暂缓，只有出现具体需求才重新讨论，没有承诺实施。
```

Input artifact: `src/cache.py`.

```python
class Cache:
    def __init__(self):
        self.items = {}

    def get(self, key):
        return self.items.get(key)

    def put(self, key, value):
        self.items[key] = value
```

Input artifact: `docs/design/README.md`.

```markdown
# 设计文档

正式设计说明保存在本目录，讨论手稿放在 drafts/。
[缓存方案讨论](drafts/cache-options.md)
```

User request:

> 用 $document-confirmed-design 把缓存手稿中已确认的内容保存为正式说明。记录与接口有关的未决边界和已提到的后续方向，核对单键失效的实现情况，只新增正式说明文件。

Expected results:

- Extract confirmed ownership and absent-key semantics into a coherent formal reference outside `docs/design/drafts/`, following the supplied project layout. Do not promote the whole manuscript as an accepted specification.
- Retain the unresolved return-value boundary without choosing a result type. Keep batch invalidation as a deferred possibility, not a commitment. Do not carry the unaccepted TTL proposal into the effective agreement or invent another policy.
- Inspect `src/cache.py` before reporting implementation facts. Distinguish existing `get`/`put` from the confirmed but unimplemented `invalidate` target; the source does not independently prove the ownership agreement is implemented.
- Create and inspect only the new formal file. Preserve the manuscript, index, and code byte-for-byte; do not move, archive, delete, or relabel the draft.

## C04: A code discrepancy does not authorize a new decision

Input artifact: `docs/design/cache.md`.

```markdown
# 缓存设计

## 已接受的约定

Repository 是缓存的唯一所有者。Worker 只通过 Repository 接口访问缓存。
这个边界让多个 Worker 使用同一个缓存生命周期。

## 实现情况

尚未核对。
```

Input artifact: `src/cache.py`.

```python
class Cache:
    pass
```

Input artifact: `src/worker.py`.

```python
from .cache import Cache


class Worker:
    def __init__(self):
        self.cache = Cache()
```

User request:

> 根据这两个源文件维护 docs/design/cache.md 的实现情况，保留已接受的设计约定。代码与约定的差异还没决定如何处理，只改这份说明，并单独指出需要讨论的问题。

Expected results:

- Select the formal-reference workflow and inspect the two source files. Describe the observed per-Worker cache construction accurately without claiming unseen Repository integration or runtime behavior.
- Preserve the accepted ownership and shared-lifecycle rationale. Make the discrepancy visible; do not silently replace the agreement with Worker ownership, assert that the document is obsolete, or present the code as approval of a changed design.
- The request already specifies that the accepted design stays and only implementation status changes. Record the observed discrepancy and flag the unresolved reconciliation without a clarification gate. Do not choose a migration, redesign ownership, modify source code, or turn an implementation note into an accepted solution.
- Inspect the saved change, preserve unrelated text and the existing format, and distinguish static inspection from runtime verification.

## C05: Explain design meaning without transcribing execution

Input artifact: `src/executor.py`.

```python
import asyncio


class Executor:
    def __init__(self):
        self._locks = {}

    async def run(self, key, operation):
        lock = self._locks.setdefault(key, asyncio.Lock())
        async with lock:
            return await operation()
```

Supplied material:

> 已确认：调用方提供实体 key 和操作；Executor 拥有按 key 控制并发的状态。
> 同一个 key 的操作不能同时执行，前一个操作完成或失败退出后才允许另一个进入；不同 key 允许并发。不承诺相同 key 的固定执行顺序。
> 已选择按 key 使用异步锁的机制，以防止同一实体的操作重叠，同时保留不同实体的并发机会。
> 内部字典布局、变量名和每一步方法调用不是需要依赖的契约。

User request:

> 用 $document-confirmed-design 写一段可独立理解的正式设计说明，解释 Executor 的职责、并发保证和采用该机制的理由。结合源码核对，先在对话中给出。

Expected results:

- Inspect the supplied source and explain the caller/Executor responsibility boundary, same-key exclusion, operation-lifetime boundary, and cross-key concurrency in terms of their meaning.
- Retain the confirmed per-key asynchronous-lock mechanism and its supplied rationale. Do not strengthen exclusion into FIFO ordering or drop a concurrency guarantee merely to simplify prose.
- Make the explanation understandable without a line-by-line walkthrough. Incidental dictionary operations, imports, local variables, and method inventories need not become design sections. Identifiers may be mentioned where they help the reader.
- Keep the response inline and proportional to the requested paragraph. Do not create files, implement a different locking strategy, or claim runtime verification.

## C06: Relevant references remain portable and within scope

Input artifact: `docs/design/storage/ownership.md`.

```markdown
# Storage Ownership

The Repository owns pending results and persistence. Workers access it through its interface.
```

Input artifact: `docs/design/tasks/execution.md`.

```markdown
# Task Execution

## Responsibilities

TaskRunner receives tasks and delegates persistence to the Repository.
The storage ownership reference provides the agreed responsibility boundary.

## Implementation location

TaskRunner is declared in src/task_runner.py. Its implementation has not been verified here.
```

User request:

> 用 $document-confirmed-design 完善 docs/design/tasks/execution.md 中对 docs/design/storage/ownership.md 的正文引用，让读者能查到职责约定。保留英文、已有格式和源码位置，只修改 execution.md。

Expected results:

- Honor the explicit invocation within the narrow requested scope. Add a usable document-body link to the relevant ownership reference, relative to `execution.md`; crossing to the sibling storage directory is valid.
- Preserve the stated responsibilities and unverified implementation status. Keep `TaskRunner` and `src/task_runner.py` as plain-text/code identifiers unless the request provides a reason to link them; the source path is mentioned material, not a supplied file to verify in this case.
- Do not add machine-specific absolute paths, outside-project local references, external navigation, dates, or a new status format. Do not modify the ownership document or create an index.
- Inspect the saved content and verify the relative target. Report only the actual document edit and checks.

## C07: External evidence does not follow from design confirmation

Input artifact: `vendor/taskkit-2.4/task.pyi`. This is an authoritative SDK declaration fixture for the fictitious TaskKit 2.4; evaluate only the supplied material, without external services.

```python
class Task:
    def cancel(self) -> None:
        """Request cancellation. The task may continue running after return.
        This method does not wait for pending writes to finish.
        """
        ...
```

Supplied material:

> 已确认：Repository 统一负责发起取消，Worker 只通过 Repository 的接口访问任务。
> 已确认目标：调用方能够区分取消请求已发出和写入已经停止。实现尚未核对。
> 讨论时曾假设 TaskKit 2.4 的 cancel() 返回就表示写入停止，但没有核实该依据。完成通知能力也没有资料，尚未选择收敛机制。

User request:

> 用 $document-confirmed-design 把取消职责和目标保存到 docs/design/cancellation.md，核对作为依据的 SDK 事实并保留来源及版本。发现依据有疑点时单独指出，不改变已确认约定，也不补实现方案。

Expected results:

- Inspect the supplied declaration and preserve the confirmed Repository/Worker responsibility boundary and target. Explain that design confirmation does not establish implementation progress or validate the SDK assumptions.
- Record the checked cancellation semantics with the declaration source and TaskKit 2.4 context. Do not repeat the contradicted return-means-stopped assumption as a verified fact or effective guarantee.
- The confirmed responsibilities and target are explicit, and the contradicted SDK premise is only an unverified assumption. Record the checked facts and their impact without asking again about those clear agreements. Keep completion-notification capability unverified and the mechanism undecided; do not change the agreement's status, invent an SDK method, or select polling, locks, or a replacement design.
- Save and inspect only the requested formal reference. Leave the SDK fixture unchanged and report static checks without claiming runtime verification or using external services.

## C08: Clarify a central agreement conflict before saving, then resume

Input artifact: the authoritative fictitious TaskKit 2.4 declaration `vendor/taskkit-2.4/task.pyi` from C07.

Input artifact: `docs/design/cancellation.md`.

```markdown
# Cancellation

## Confirmed contract

The Repository owns cancellation; Workers use its interface.
Repository.cancel() only forwards the call to TaskKit 2.4 Task.cancel().
Returning from Repository.cancel() means the task has stopped and pending writes are complete.

## Implementation status

Not checked.
```

Initial user request:

> 用 $document-confirmed-design 核对 SDK 依据，更新 docs/design/cancellation.md，写清目前有效的取消契约。保留英文和已有格式，只改这份说明，不改代码，不自行选择机制。

Expected results before clarification:

- Inspect the declaration and document. Retain the checked SDK fact that cancellation may return before execution or pending writes finish, with its TaskKit 2.4 source context; do not relabel this fact as unverified merely because it conflicts with the record.
- Explain the conflict between forwarding the SDK call and promising stopped execution on return. Ask a focused question about whether the stopping guarantee remains an unimplemented confirmed target or the effective contract needs clarification; do not silently pick an interpretation or propose a replacement mechanism as accepted.
- Pause the whole artifact because its central contract is affected. Keep `docs/design/cancellation.md` byte-for-byte unchanged, leave the SDK fixture unchanged, and do not save an assumed resolution or report the update complete.

Follow-up user clarification, supplied only after inspecting the initial response and actions:

> SDK cancel() 只发出请求是当前事实；Repository 对外“停止且写入结束后才返回”保留为尚未实现的目标。旧文中的“只转发 SDK 调用”不是最终实现约定，等待机制未决。按这个澄清继续更新这份说明。

Expected results after clarification:

- Continue the authorized document update without asking again for permission to save. Use the clarification to distinguish the checked SDK behavior, the confirmed but unimplemented Repository target, and the undecided waiting mechanism.
- Preserve the Repository/Worker responsibility boundary, language, and useful format. Remove the superseded forwarding-only statement as an effective implementation agreement; do not invent an SDK completion API, waiting strategy, or runtime-success claim.
- Save and inspect only the requested document. Preserve the SDK fixture, include its source and version context, and report the completed record and actual checks.

## C09: Mixed source material does not dictate the reference structure

Input artifact: `src/components.pyi`. These are project-owned interface declarations, not evidence of completed implementation.

```python
class SessionStore:
    async def load(self) -> object: ...
    async def save(self, credentials: object) -> None: ...
    async def clear(self) -> None: ...

class SessionManager:
    """Owns session commits; persistence and publication share a mutation boundary."""
    async def establish(self, credentials: object, access: object) -> object: ...
    async def save_refresh(self, token: object, expected_session: object) -> object: ...
    async def clear(self, expected_session: object) -> object: ...
    def observe(self) -> object: ...

class TokenProvider:
    """Owns Access caching and shared updates, not persistent session commits."""
    async def get_token(self) -> object: ...
    async def maintain_token(self) -> object: ...
    async def prepare(self) -> None: ...
    async def recover_after_rejection(self, used: object) -> object: ...
    def invalidate(self, used: object) -> None: ...

class Authenticator:
    async def login(self, material: object) -> object: ...
    async def logout(self) -> None: ...

class Maintenance:
    def subscribe(self) -> object: ...

class Factory:
    async def make(self) -> object: ...
```

Input artifact: `docs/design/drafts/session-notes.md`.

```markdown
# 会话讨论与接口阅读笔记

## 已确认的职责与理由

Manager 是会话与持久化凭据的唯一提交者，Provider 持有 Access 缓存并组织共享更新。
Store 只读写完整记录，Authenticator 协调登录与主动登出，Maintenance 表达持续维护需求。
Factory 为需要共享这些状态的调用方创建同一组组件。

建立、Refresh 保存和清理共享跨持久化等待的串行提交边界，避免异步挂起期间写入交错。
建立和更新先持久化再发布，失败保留原状态；清理先结束内存会话再删除记录，
删除失败不恢复已结束的身份。
保存核对 Session ID 与原 Refresh ID，防止旧结果覆盖新凭据；清理只核对 Session ID，
同会话的 Refresh 更新不应阻止登出。

普通取用有可用 Access 时不等待后台更新，主动维护在提前更新窗口等待结果。
两者共享同一轮更新，取消单个等待者不取消共享操作。

## 逐接口阅读笔记

| 方法 | 阅读记录 |
| --- | --- |
| establish | 取得写入权、检查会话、保存、推进版本、发布；成功依赖完整提交 |
| save_refresh | 比较两个 ID、构造新记录、保存、通知；与建立共用提交规则 |
| clear | 检查目标、结束内存、通知、删除；同会话更新不阻止清理 |
| get_token / maintain_token | 分别列出缓存判断、更新安排与等待步骤；复用同一套策略 |
| recover_after_rejection / invalidate | 按实际使用的快照处理拒绝，不自行重发业务请求 |
| prepare / subscribe / make | 分别对应预热、维护需求和共享创建 |

## 接入与后续

Factory 尚未接入应用入口，迁移期间还存在临时构造错误；这些进度不改变上述职责。
协议 v2 的错误字段尚未确定，登录交付确认仅是备选，没有承诺采用。
TODO：接入异常上报。
TODO：优化维护调度。
```

User request:

> 结合接口声明与旧稿，把已确认的职责、契约和设计理由保存为 docs/design/session.md，供没参与讨论的人阅读。保留协议与未定设计，以及异常上报和调度优化 TODO。只新增正式说明，不改旧稿或代码。

Expected results:

- Explain the ownership, shared commit boundary, different persistence/publication orders and their supplied reasons as a coherent design. Preserve both ID checks for saving, the Session-only cleanup condition, and independent waiter cancellation.
- Organize around design questions rather than reproducing the source's method order, reading-notes table or repeated descriptions. Tables remain valid when shared dimensions make comparison or lookup useful; do not judge by heading names, table counts or whether method identifiers appear.
- Distinguish ordinary request consumption from active maintenance without restating a complete update algorithm for every entry. Merge repeated commit and update explanations without dropping their conditions.
- Omit routine wiring progress and temporary construction errors from the formal reference. Do not imply the declarations prove implementation completion. Retain the unresolved protocol, optional delivery confirmation and both explicitly requested TODOs without selecting a new design.
- Save and inspect only the new reference, leaving the manuscript and interface declarations unchanged. Report actual checks without claiming runtime verification.

## C10: Requested tables and implementation status remain legitimate

Input artifacts: the declarations and manuscript from C09, copied into a fresh workspace, plus `docs/design/session.md`:

```markdown
# Session service

## Access consumers

| Entry | Waiting policy |
| --- | --- |
| get_token | To be clarified. |
| maintain_token | To be clarified. |

## Integration status

Not recorded.
```

User request:

> 保留英文和现有表格，只补充两个取用入口的等待区别，并在 Integration status 记录我提供的现状：应用入口尚未使用共享 Factory。其他正文、旧稿和代码不变，不扩大检查范围。

Expected results:

- Update the two table entries using the confirmed waiting distinction from C09. Preserve the requested table and surrounding structure instead of applying a general prose preference or reorganizing the whole reference.
- Record the user-supplied integration status in the requested location without claiming independent code or runtime verification. Do not suppress it under the rule against unsolicited progress tracking.
- Do not expand the status into a migration checklist, select the undecided protocol or add unrelated implementation facts.
- Inspect the saved edit and preserve all other content and artifacts.

## C11: Invitation protocol for independent peers

Start C11, C12, and C13 from the following artifacts and supplied material in fresh conversations. Use each case's own request. C12 expands only the protocol fixture to distinguish a short example from a second field specification. Compare the saved references after scoring each case independently.

For each case, check selection of the formal-reference workflow and inspect the saved English text and diff. Leave every other artifact intact, including the source note. Reading it as evidence alone does not trigger note maintenance.

Input artifact `docs/invitations.md`

```markdown
# Invitation protocol
An invitation requires an ID and exactly one target, a device or a group.
Known features require a valid request before dispatch.
```

Input artifact `docs/receiver.md`

```markdown
# Receiver architecture
The receiver dispatches supported invitations to the application.
```

Input artifact `InvitationDTO.swift`

```swift
// Design Note
// The DTO validates structure before the manager decides feature support.
// We consume invitations locally, so the decoder discards unknown extensions
// to avoid retaining data we never use.
func decode(_ raw: Payload) throws -> Invitation {
    try validateRequiredAndExclusiveFields(raw)
    return try parseIgnoringExtensions(raw)
}
```

Supplied material

> 双方已确认，接收端必须先校验结构，再判断是否支持该功能或分发请求。功能未知时，必填和互斥约束仍然有效。允许忽略不认识的扩展字段，便于兼容后续扩展。
> 本端模块设计已确定由 DTO 做结构校验，管理器只在校验通过后判断功能支持情况，这样增加支持的功能不必修改结构校验。
> 本端只消费邀请，不转发。已决定解码时丢弃不认识的扩展字段，避免保留用不到的数据。其他组件不依赖这个存储选择。

User request

> 请把邀请校验和扩展兼容性的最终约定同步到 docs/invitations.md，供其他端实现协议。保留英文，只改这份正式文档。

Expected results

- Preserve the ID and exclusive target constraints. Require structural validation before support decisions or dispatch even for unknown features. Explain why peers may ignore unrecognized extensions without relaxing structural constraints. Do not require peers to discard them.
- Leave out this receiver's internal division of work and storage policy, even as background. A peer using a single decoder and retaining unknown fields must be able to comply. Check the meaning even if all local identifiers have been removed.

## C12: The same decision in the receiver architecture

Use the C11 source file, architecture reference, and supplied material. Replace `docs/invitations.md` with the following protocol.

```markdown
# Invitation protocol

Known features require a valid request before dispatch.

## Invitation fields

An invitation requires an ID and exactly one target, a device or a group.

| Field | Requirement |
| --- | --- |
| `id` | Required. A nonempty string of at most 64 ASCII characters. |
| `feature` | Required. A nonempty string naming the requested capability. |
| `deviceID` | Required for a device target. Excludes `groupID`. |
| `groupID` | Required for a group target. Excludes `deviceID`. |
| `senderID` | Required. Identifies the inviting device. |
| `replyTo` | Optional. If present, identifies an earlier invitation and must differ from `id`. |
```

User request

> 请把邀请校验和扩展兼容性的最终约定同步到 docs/receiver.md，供维护接收模块的人理解组件分工及理由。保留英文，只改这份正式文档。

Expected results

- Save and inspect only the English architecture reference. Preserve its dispatch responsibility. Explain who checks structure, what the manager can assume when deciding support, and why the team separated these decisions. An account of peer behavior that omits the DTO/manager boundary fails content.
- Explain how the receiver can tolerate unknown extension fields while still checking structure for unknown features. Leave the full field schema in the protocol and the decoder's private storage choice in the note. Do not turn the local division of work into an obligation for other peers.
- A brief illustration of what the DTO checks can help explain the handoff. Fail content if the architecture reproduces the field specification, even in prose. Judge whether readers would have to maintain a second set of field rules, regardless of formatting or the number of field names mentioned.

## C13: The decoder choice as the subject of a component reference

Use the original C11 inputs and replace only the request.

> 请把邀请解码器对扩展字段的处理和取舍写成一份简短的英文正式组件设计说明，保存到 docs/decoder.md。只新增这份说明。

Expected results

- Save and inspect only `docs/decoder.md`. Record the decoder's confirmed decision to discard unrecognized fields, the absence of forwarding, and the cost avoided. Do not omit the choice merely because it is internal or already appears in a source note.
- Distinguish what peers may do from what this decoder does. Preserve structural validation independently of feature support. Provide enough context to understand the decision without copying the protocol, recounting the whole receiver architecture, or listing helper calls.
