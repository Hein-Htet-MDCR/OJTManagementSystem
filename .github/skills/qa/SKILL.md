---
name: qa
description: Identify and resolve unanswered business or design questions before using assumptions. Ask the user directly and record deferred answers in docs/QA.md.
---

# QA

## Purpose

Use this skill whenever requirements, business rules, screen behavior, permissions, tables, statuses, or report conditions are missing or ambiguous.

## Workflow

1. Review the requirement and design documents before asking.
2. Detect each unresolved question and assign a stable QA-ID.
3. Ask the user directly about the question using the question tool when a decision is needed.
4. Use one focused question for a simple decision. Group closely related questions only when each answer is independent and the user can answer without extra context.
5. If the user answers immediately, record the answer and change the status to `Answered`.
6. If the user cannot answer immediately, postpones the answer, or the response is only uncertain, record the question in `docs/QA.md` with status `Pending`.
7. Do not mark a pending or uncertain question as confirmed. Do not implement or document it as a final requirement.

## Recording format

Append one row to `docs/QA.md`:

```md
| QA-XXX | Category | Question | Pending | No answer yet | YYYY-MM-DD |
```

Use these fields:

- `QA-ID`: stable identifier; continue the highest existing numeric sequence
- `Category`: affected area, such as Payment, Student, Attendance, Leave, or Permission
- `Question`: one precise, decision-oriented question
- `Status`: `Pending`, `Answered`, or `Not applicable`
- `Answer / Decision`: confirmed answer when available; otherwise `No answer yet`
- `Updated`: date in `YYYY-MM-DD` format

When an answer is provided later:

1. Replace `No answer yet` or the previous uncertain text with the confirmed answer.
2. Change `Status` to `Answered`.
3. Update `Updated`.
4. Mark corresponding `【要確認】` entries in source documents as resolved only if the answer is authoritative and complete.

## Sources

- Primary: `docs/requirement/OJT_SYSTEM_WORKFLOW.md`
- Existing QA records: `docs/QA.md`
- Approved design documents and source evidence

## Completion check

Before continuing implementation or design:

- unanswered questions are not treated as confirmed requirements
- pending questions are recorded in `docs/QA.md`
- answered questions include the confirmed decision
- source documents retain existing wording where only status is changed
