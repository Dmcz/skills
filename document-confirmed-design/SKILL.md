---
name: document-confirmed-design
description: Write or maintain formal software-design references from confirmed decisions and relevant current facts. Use when the user asks to document settled concepts, relationships, responsibilities, contracts, and future directions, consolidate an agreed working draft, or substantively update an existing formal design reference. Do not use to develop unchosen proposals, compare architecture options, or answer ordinary engineering questions. Routine wording edits alone should not trigger this skill. Honor explicit invocation while keeping the edit within the requested scope.
---

# Document confirmed design

Produce a formal reference that faithfully states the effective agreements and can be understood without the original conversation. Formal describes the document's role as a confirmed reference, not its length or proof that implementation is complete. A source comment, a short note, or a detailed specification can serve this role.

## Select and explain the content

- Start from the user's latest clarified purpose, supplied summary, explicit agreements, and still-valid accepted records. Earlier proposals, abandoned approaches, examples, and arguments are background rather than a transcript to preserve.
- Identify what this reference or section defines, who relies on it, and which decisions those readers need to understand. A confirmed choice that matters only to one component's maintainers can stay in its source Design Note.
- Ask whether another implementation could honor the agreements in this reference while assigning the work differently or using a different mechanism. If so, state the shared guarantee in terms of the roles bound by it. Retain a specific allocation or mechanism and its rationale when the choice itself is part of the requested design or defines a guarantee readers rely on.
- Organize the reference around the reader's design questions: the problem being addressed, agreed concepts and data relationships, ownership and responsibility boundaries, capabilities and contracts, and reasons for confirmed decisions. Include identified future directions at the requested level. Use code to verify facts rather than following a traversal of types, methods, fields, or execution branches. Add the context needed for an independent reader without introducing new decisions or inferring unconfirmed rationale.
- Preserve conditions, exceptions, timing, and limits. Do not strengthen a general goal into a specific execution contract, select an unstated strategy, or turn an assistant recommendation into an agreement.
- Distinguish current behavior, confirmed targets, and unresolved scope where confusion would change the meaning. Confirmed goals may be unimplemented. A deferred possibility is not a commitment to implement it.
- Explain execution behavior through guarantees, ownership of actions and outcomes, and relevant mechanisms. Preserve concurrency guarantees. Omit incidental execution steps and mention identifiers or locations only when they help the reader.
- Handle new conflicts, missing decisions, or substantive concerns through the [clarification rules](#clarify-conflicts-before-continuing).

For example, a protocol may require validation before dispatch while leaving each receiver free to organize that work. The protocol defines the order. The receiver's architecture reference explains any agreed division of responsibility between components and why it matters.

## Placement and reading role

Formal documentation is for looking up effective concepts, responsibilities, contracts, and design rationale. When working on existing implementation, related code establishes actual structure and behavior; relevant formal documents establish the agreements the change must respect. Requirements and confirmed choices establish the intended change. Distinguish an unimplemented target from an outdated description instead of automatically preferring code or prose.

Working manuscripts are not automatically formal references. Extract the confirmed content when asked to consolidate a manuscript; retain only the unresolved boundaries needed to explain the effective agreement.

For a new formal file, use the project's formal-documentation location unless the user specifies another destination. Follow project layout and preserve existing paths. Source comments stay in the requested source file. Do not move, delete, or archive a manuscript or reorganize indexes unless authorized.

## Verify and write at the requested level

Use the discussion and provided materials first. When a current-code claim needs checking, read the relevant declarations or affected context. Follow repository instructions; do not perform a project-wide review or load broad references merely to make the document more comprehensive.

Verify external API or platform facts used as design evidence against authoritative documentation or SDK declarations for the applicable version, and retain their source and relevant version context. A confirmed design choice does not verify the external facts it relies on. If evidence is unavailable or inconclusive, identify the gap without presenting the fact as verified. Keep checked facts and their provenance even when they disagree with an agreement; follow the [clarification rules](#clarify-conflicts-before-continuing) when uncertainty or a discrepancy affects how that agreement should be stated. Limit checking to evidence needed for the requested record.

Write in Chinese by default unless the request or existing artifact establishes another language. Preserve identifiers and terminology. State the data relationships and component responsibilities directly.

Follow the requested format and useful conventions of the target artifact. For a new reference, choose an outline for its design questions rather than inheriting the source material's structure. Use tables for concise comparisons or lookups across shared dimensions, and connected prose for relationships, guarantees, and rationale; do not default to one row per type or method. Short records do not need full-specification scaffolding; detailed accepted designs may need more explanation. Do not add dates, status taxonomies, fixed sections, examples, or checklists by default.

Save only when requested or already authorized, and update only the requested artifact. Preparing a formal reference does not confer new approval or authorize implementation.

## Cross-references and change impact

- Keep the document understandable within its own scope. Maintain detailed definitions in one primary source per topic. When another document or source note defines a contract, summarize the boundary readers need here without mirroring that record's internal structure, detailed rules, or progress.
- Add body links where the reader needs a specific external contract, evidence, or background, and make that purpose clear in the sentence. Use an existing index for broad navigation.
- Record document-level state and implementation progress only when requested or needed to interpret an agreement; keep them centrally in the source document and, when useful, its existing index. Omit routine wiring, migration tasks, and temporary implementation gaps unless they meet that condition. Avoid copying these mutable facts into inbound link labels or summaries; note a limitation at the point of use only when it affects interpretation.
- A draft or deprecated record can supply background; it is not the sole definition of an effective contract. State the independently confirmed agreement needed locally. Reclassification alone does not revoke an agreement.
- Prefer stable document paths or contract sections. Reciprocal navigation is acceptable when each document owns its definitions; do not pass a key definition around a reference cycle.
- Read only the linked material needed for the task. A cross-reference does not require reading the whole target document or recursively following its links.

Maintain related documents according to actual impact, within the authorized scope:

- Wording, internal details, or progress updates normally affect only the edited document.
- When a path or referenced anchor changes, repair the directly affected links.
- When an effective contract changes or is retired, check the documents that actually depend on it and update affected statements. Report needed changes outside the authorized file scope instead of expanding the task.

Write project-local links relative to the document being edited; crossing directory levels is valid. Mention type names and source locations as plain text by default rather than linking each symbol. Avoid machine-specific absolute paths and local targets outside the project.

Link to external material only when it provides a key basis for the design or the user explicitly requests it; do not add it as routine navigation.

## Clarify conflicts before continuing

When a conflict, missing decision, or substantive concern makes it unclear how an effective agreement should be stated, explain the checked facts or evidence gap, identify the affected agreement, and ask a focused question about what the record should say. Pause drafting and saving the affected content until the user clarifies. If the issue affects the document's central agreement or purpose, pause the whole artifact. Preserve existing content while waiting; independent inspection and unaffected preparation may continue.

Do not silently change an agreement's status or select a replacement design. When the supplied material already clearly distinguishes an unimplemented confirmed target from current behavior, record that distinction without asking again. An explicitly unresolved implementation detail or evidence limit can likewise be recorded without a question when the agreement's meaning is clear.

Once the user clarifies, resume the requested work within its existing authorized scope and inspect any saved changes.

## Check the result

Compare the record with the final agreements and intended reader. Check that its main line explains the design and its reasons rather than paraphrasing code execution, and consolidate repeated explanations of the same concept. Remove material retained only because it appeared earlier in the discussion. Verify that ownership, guarantees, decision status, and implementation status did not change through rewriting.

After removing implementation details or extending a rule to another case, read the revised passage together with any retained qualifiers. For each affected case, check that the text makes clear which actions require which prior conditions. If one prerequisite governs several actions, cover them all without assuming an unstated order between them. Revise any original clause that still limits a shared rule to one case.

After saving, inspect the affected content or diff and report the actual change and checks. Identify remaining uncertainty briefly; do not claim implementation or runtime verification from completing the document.

Maintenance [behavior evaluation cases](evals/behavior-cases.md) are available for requested evaluations; do not load them during ordinary documentation work.
