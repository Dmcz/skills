---
name: code-design-and-implementation
description: Analyze code, discuss designs, review implementations, or implement changes involving behavior, responsibilities, interfaces, concurrency, or lifecycle. Includes local comments requiring contract judgment. Prefer maintain-design-notes for standalone source Design Notes when available. Reviews are static and read-only. Skip syntax-only explanations, cosmetic edits, routine renames, simple descriptive comments, and mechanical edits. Standalone unit-test authoring uses unit-testing when available.
---

# Code design and implementation

Resolve the user's original concern within confirmed behavior, responsibility boundaries, and authorized scope. Apply the guidance at the depth the task needs; it is not a required report template or an additional approval stage.

Read-only analysis and design discussion can be complete tasks. Explain the relevant behavior, assess the concern, and identify consequential open questions without requiring an implementation plan or later edits. Honor explicit invocation within its requested scope.

Establish deliverable permissions from the current request, still-valid same-task authorization, and project requirements. A production-code request covers production changes and directly related necessary comments; test code and standalone documentation need their own authorization. Selecting a skill, reading related material, or finding an issue does not expand scope. Complete authorized deliverables together without routinely asking to add others.

Use `unit-testing`, when available, for standalone unit-test design or authoring, or consult it when substantive test work is also authorized. Do not force a separate testing phase or TDD sequence. Test-code review follows the review mode below; execution-only verification does not authorize test authoring or repair.

Code review is static and read-only, including no temporary files, builds, tests, apps, previews, or other runtime verification. Earlier edit or execution authorization does not carry into review. If review is combined with edits or execution, obtain the task-mode choice unless already explicit. Ground findings in inspected code and a concrete failure scenario or contract mismatch; explain impact and distinguish defects from preferences. Say when no actionable issue is found. Findings do not authorize fixes.

## Establish the task and constraints

Carry forward the original goal, confirmed behavior and responsibility boundaries, and explicit user constraints. Follow-ups refine that baseline rather than replacing it with the latest local suggestion. Separate required guarantees from current implementation choices: an existing mechanism is not an additional requirement, and approval to try it does not make every incidental detail permanent. Re-evaluate a mechanism that obstructs the goal while respecting explicitly selected designs.

Read the related implementation for current facts and relevant references for confirmed contracts. Requirements and confirmed decisions establish the intended change. Distinguish confirmed behavior from provisional parameters, scaffolding, and mechanisms inherited from existing code; assess whether those mechanisms serve the current goal rather than treating them as requirements. Explain conflicts with confirmed behavior before changing it. Respect reading exclusions; distinguish an unimplemented target from an outdated description when sources disagree. Scaffolding, deferred integration, and legacy code do not authorize migration or completion.

Ask before dependent action when unresolved choices materially affect the conclusion, behavior, responsibilities, dependencies, interfaces, lifecycle guarantees, explicit constraints, or authorized scope, or when an unresolved additional guarantee entails a meaningful behavior or maintenance tradeoff. Inspect the affected flow and make the choice concrete: explain the behavior or contract at stake, viable options, their consequences, and a recommendation. Continue independent authorized work and read-only comparisons with explicit assumptions; choose equivalent internal details yourself and reuse earlier answers.

## Compare the affected design

For structural or simplification questions, inspect the affected callers, dependencies, state owners, and relevant completion paths. Evaluate the user's suggestion, the current design, and viable alternatives against the same goals and confirmed constraints. Do not assume a suggestion is correct merely because it is simpler or proposed by the user, or assume the current design must be preserved. Explain consequential tradeoffs, distinguish contract conflicts from preferences, and recommend a coherent approach. Honor an explicitly selected design once its relevant tradeoffs are understood. When working incrementally, consider how the increment fits the confirmed end-to-end flow and whether a temporary structure will help or obstruct later integration, without implementing deferred steps. Analysis may cross files without authorizing broader edits or a project-wide audit. For an explicitly limited increment, respect that limit and report any broader change needed to resolve the original concern.

For the affected flow, start from the user's goal and confirmed external contracts. Distinguish requirements from existing mechanisms, provisional choices, and scaffolding. Identify a direct approach using existing owners, inputs, and operation order where appropriate.

Before adding state, abstraction, forwarding, waiting, or synchronization, identify the concrete need it serves and why the direct approach cannot meet that need. Determine whether the addition represents an independent required fact or compensates for a chosen mechanism. In the latter case, reconsider the mechanism, ownership, or data flow before adding another layer.

Evaluate the resulting flow as a whole: identify complexity removed as well as state, indirection, assembly, or coordination introduced. Relocating complexity is a tradeoff, not automatically a simplification. Distinguish necessary corrections, improvements justified by current needs, and optional preferences. A required correction may add complexity; explain the guarantee that requires it. Preserve safeguards required by confirmed guarantees; do not invent future requirements or judge simplicity by line or type counts alone.

When simplifying data or defining an interface, consider which information is lost and how that affects confirmed uses and relevant proposed uses. Explain the tradeoff without treating an unchosen possibility as a requirement.

When an operation's result, ordering, state validity, concurrency, or lifecycle can affect the outcome, establish its purpose, what its result means and who receives it, who owns the relevant state and work, and what its completion guarantees. Establish which state is authoritative, who can change it, and when results remain valid. Determine from confirmed contracts which work, result or error delivery, and cleanup must finish before the operation completes, and which may continue afterward.

Inspect affected callers and relevant interleavings. Distinguish accepting a choice from completing the work it initiates, ending a wait from stopping shared work, requesting cancellation from actual completion, and operation completion from result delivery. Derive state, waiting, and cleanup responsibilities from the required behavior; do not add coordination or stronger completion guarantees merely to make these events coincide.

Explain evidence-based disagreements and identify the changed requirement, new fact, or correction when revising a recommendation. Do not present another arrangement as an improvement without showing how it addresses the original concern.

When a design or change involves consequential structural tradeoffs, multiple lifecycles or state owners, repeated revisions, or substantial complexity, consider whether bounded independent multi-agent analysis or review would materially improve the result. If so, proactively propose it to the user. Select the stage that addresses the current uncertainty: compare the design before implementation, examine a specific difficulty during implementation, or review the completed change.

Before delegation, explain the purpose, stage, scopes, expected outputs, and benefit, and obtain user authorization unless already granted for that work. Keep review static and read-only, follow the selected task mode, and do not treat findings as authorization to modify code.

Give agents the same relevant goals, confirmed constraints, and source material, with independent and complementary questions. Bound the work to the affected types and flow. When appropriate and available, use different reasoning efforts as an experimental choice, not as a proxy for correctness or role. Assess maintainability and extensibility against current requirements and confirmed directions without inventing future needs.

Reconcile findings against evidence rather than votes. Do not launch additional rounds automatically or use delegation to decide unresolved business choices or expand permissions.

## Maintain Design Notes during implementation

During authorized implementation, check affected source Design Notes against the resulting behavior and confirmed decisions. Keep implementation in this workflow and consult `maintain-design-notes` when available to classify an ambiguous comment or make substantive note changes. Expanding an ordinary comment into a file or component design record counts as creating a first note.

- Within scope, correct misleading passages and integrate important new decisions about a responsibility or design choice the note already explains, without asking again. As implementation catches up with a recorded target, update the status while preserving the rationale and identifying any remaining gaps. Leave sufficient explanations and unrelated text intact.
- For a first note or a topic outside the existing explanation, honor prior authorization or refusal. If permission is unresolved and omission risks a concrete misunderstanding or reversal of a deliberate tradeoff, explain that risk and ask before adding it. Continue independent implementation while awaiting a reply. Only write the proposed addition once authorized.
- Skip routine prompts about optional details. Apply the clarification rules above when the underlying design itself is uncertain. Respect explicit limits on edits and do not use note maintenance to expand a review or discussion into implementation.

## Implement and check the result

Keep analysis and discussion read-only, including temporary files, until edits are authorized. Once authorized, complete the requested increment without redundant approval merely because the task began as discussion. Keep changes within the authorized deliverables and task mode.

When a user authorizes a provisional implementation to refine with later evidence, choose the necessary internal details within the confirmed boundaries. Distinguish assumptions and initial values from validated behavior, and reason through representative cases to expose consequential limitations. Do not defer the authorized increment solely because its provisional choices need later calibration; ask when a consequential decision remains unresolved under the criteria above.

Inspect saved changes and the actual diff before declaring completion. Check the affected callers, owners, consumers, and relevant comments for agreement with the confirmed contracts. Check that the original concern is resolved and obsolete state, helpers, forwarding, or repeated checks have been removed within scope. Reuse the design criteria above on the resulting flow; static self-checking is part of implementation, not a separate review or permission to expand cleanup. Correct in-scope errors and recheck affected paths, asking only when resolution needs a consequential new decision.

Use only permitted checks. Tests need explicit execution authorization; implementation or test authoring alone does not grant it. Establish environment and scope before any run; a known command alone is not a default scope. If the request or project has not selected one, or a consequential choice remains unresolved, ask before any target or preliminary subset. Run agreed checks after changes, reusing authorization for necessary same-task reruns unless revoked or superseded by a task-mode change; confirm expansions. Otherwise finish static inspection without routinely asking to run tests.

Report changes, consequential decisions, actual checks, and remaining limits. Claim a command-based check passed only when its output and exit status confirm success; distinguish static reasoning from runtime results. Completion means resolving the original concern while preserving confirmed constraints. Once that holds, another viable arrangement is not a reason to continue refactoring.

Discussion can remain inline. When the user requests a design manuscript or formal reference, use the appropriate document workflow if available; this skill does not require creating either artifact.
