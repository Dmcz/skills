---
name: maintain-design-notes
description: Write, update, or assess Design Notes in source files, including requests to capture a component's responsibilities, boundaries, rationale, and tradeoffs in a file header. Skip ordinary implementation work, standalone design documents, API comments, and cosmetic edits alone.
---

# Maintain Design Notes

Help the next maintainer understand a local design choice they could easily misread or undo. A Design Note records design decisions for a file or component and can cover several related types.

Recognize explicitly identified Design Notes. For an unlabeled comment, look for an existing design explanation, such as how responsibility is divided between components or why a tradeoff was accepted. A file summary, type introduction, or local explanation of a method or call site does not qualify merely because it mentions the same topic or appears at the top of the file.

## Establish the request and evidence

- If the user asks only for an assessment, give a recommendation without editing. If they authorize an edit conditionally, evaluate the condition first. When it holds, make the authorized change without asking again. Otherwise leave the note intact and explain why.
- Deliver a requested inline draft in the conversation. Write only within the authorized files and scope. A request for a note alone leaves implementation, other comments, and separate documents untouched.
- Use the discussion's final decisions and still-valid constraints. Inspect the existing note and enough of the affected implementation and relevant agreements to check the claims. Follow the project's reading boundaries. Treat earlier proposals, rejected alternatives, and incidental implementation choices as background.
- When a choice depends on a shared agreement or the user asks whether it belongs in another reference, locate and read the relevant clauses. Reuse clauses already supplied. Code alone cannot establish what other implementations are allowed or required to do.
- Distinguish observed behavior from a confirmed target. If the distinction matters, state what remains to be implemented where a reader might mistake the target for a current guarantee. Do not infer intent from code alone or present a suggestion as a decision.
- If it is unclear which agreement governs a material claim, explain the conflict or missing decision and ask before writing that passage. Proceed when the evidence already distinguishes an obsolete statement from an unimplemented target. Omit unsupported explanations.

## Choose what to record

Ask what a maintainer might change incorrectly after reading the code alone. Use the relevant questions below to select content without imposing headings or a fixed length.

- **Responsibility.** What does this component own, decide, or deliver?
- **Boundary.** Where does ownership pass to another component? What can each side rely on, and where does that guarantee end?
- **Rationale.** Which constraint or failure scenario explains the chosen design?
- **Tradeoff.** What cost, limitation, or surprising outcome was accepted, and what does that choice make possible?

Keep a mechanism, ordering constraint, or short example when it explains a consequential choice. Skip method inventories, incidental data structures, exhaustive event sequences, and the history of the discussion. If a newly discussed scenario follows from the existing explanation, no extra paragraph is needed.

A Design Note can be the sole record of a confirmed choice and its rationale when only this component's maintainers need them. A usage detail may need only a method or property comment.

When the Design Note is the primary reference for a shared contract or architecture decision, maintain the full agreement there, including the conditions, exceptions, and limits other components rely on. When another source defines the agreement, summarize just enough of it to explain this component's role and reasoning without a lookup.

Distinguish the shared rule from the local choice. When the contract gives the component discretion, state in the note what the contract permits, which constraints still apply, and why this component chose that behavior.

When several files are in scope, explain each owner's part at its own location. When both a document and a note are requested, check that their overlapping claims agree without duplicating the full explanation.

## Edit and check

For a new note, use the requested location or the file's customary opening comment position. Preserve required headers and directives. Follow the requested language and format or the surrounding comment conventions. For an existing note, integrate the change into the relevant passage, preserving unrelated text and formatting. Remove obsolete qualifications when the evidence shows they no longer apply.

Inspect the saved changes. Check that the note preserves the agreed limits, distinguishes pending work from current behavior, and explains the decision without requiring the original conversation. Verify the edit stayed within scope. Report any material uncertainty or reason for leaving the note unchanged. A comment edit does not establish implementation or runtime correctness.

[Behavior evaluation cases](evals/behavior-cases.md) are for maintenance only. Do not load them during ordinary note work.
