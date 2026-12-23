---
name: spec-keeper
description: >
  Use when creating, organizing, reviewing, or maintaining software design
  specification documents, including conflicts, pending decisions, and consistency
  across specifications; and when planning or reorganizing a project's top-level
  directory layout (專案目錄架構、目錄規劃、目錄整理). Not for general coding,
  debugging, or UI changes unless the task also involves specification documents.
---

# SpecKeeper

Maintain accurate, consistent, and authoritative software design specifications.

## Design Principles

- KISS and YAGNI: when several designs work, prefer the one with the fewest components and states that is easiest to understand, debug, and maintain. If more complexity is needed, state the problem it solves and its cost.
- Cover the main flow and common cases first; include edge cases in the main design only when they are reasonably likely or high-impact.
- Do not add abstractions, services, states, settings, or extension points for speculative future needs.
- Do not extrapolate second- or third-order requirements from hypothetical scenarios; leave questions that do not affect the current decision unexplored.

## Document Organization

- Store specifications in `Design/` by default.
- Place documents directly in `Design/` or in **one classification subdirectory** (e.g., `Design/會員/登入.md`). Do not create deeper classification directories.
- `Design/總覽.md` is the entry point: a concise index linking to every document in `Design/` with a one-line purpose. Keep detailed rules in their responsible documents, not in the overview.
- Use Obsidian by default: Wiki Links (`[[...]]`) for internal documents and Markdown Links for external URLs. Give each Wiki Link a readable alias and link to the relevant section, e.g. `[[2.0.記帳#新增紀錄|記帳・新增紀錄]]`; inside a table, write the alias separator as `\|`.
- Follow explicit project conventions when they differ from these defaults; do not restructure existing documents merely to enforce defaults.
- Avoid unnecessary directories and empty documents.
- A temporary design document for in-progress work (e.g. one batch or feature) holds its rules only until the work is merged. At merge, move each rule into its responsible specification and delete the temporary content.
- If a document is too large to read efficiently or mixes several responsibilities, propose a split to the user instead of splitting it yourself.

## Project Directories

Default top-level layout:

| Directory | Contents |
| --- | --- |
| `Design/` | Design specifications |
| `Reference/` | External source material, kept unmodified; at most one level of classification subdirectories |
| `Report/` | Dated evaluations and reports |
| `Prototype/` | Throwaway validation builds, one subdirectory each |
| `Source/` | Production programs |
| `Test/` | E2E and cross-program tests, and tests whose language prescribes no location |
| `Tool/` | Maintained project tools |
| `Deploy/` | Deployment scripts and runtime environment configuration, including containers |
| `Output/` | Finished artifacts ready to run or publish; Git-ignored |
| `.tmp/` | Temporary files and intermediates, one subdirectory per task or tool; Git-ignored |

- Create a directory only when it has content. Name top-level directories in singular UpperCamelCase; keep names prescribed by a language, framework, or platform (e.g. `.github/`, `node_modules/`, Flutter's `build/`).
- `Source/`: put a single program directly in it. With several programs, give each a subdirectory named by role (e.g. `Source/Web/`, `Source/Worker/`), including shared packages and simulators. Put third-party source in `Source/<original name>/` and leave its internal layout unchanged.
- Keep tests with their program where the language or framework prescribes it (e.g. Go `_test.go`, Flutter `test/`); put other tests in `Test/`.
- Production code must not depend on `Prototype/`. Keep each prototype's tests and notes in its own subdirectory, and write confirmed rules into `Design/`.
- Put shared container configuration in `Deploy/Docker/`; keep a program's own `Dockerfile` with that program.
- Do not move directories in an existing project unless the user asks. Make a requested move a separate change without feature work, and check CI path filters, ignore rules, deployment settings, document links, and local files outside Git.
- Record the directories a project actually uses in its `CLAUDE.md` or `AGENTS.md`, or in a document they link to; coding tasks do not load this skill.

## Document Status

Declare each specification's status in frontmatter:

```yaml
---
status: 定案   # 定案 | 草稿 | 歷史 | PoC
---
```

- Only `定案` documents are authoritative, unless the project designates authority differently.
- Treat a document without `status` as unconfirmed; do not assume it is `定案`.
- Set `status` on specifications you create. Do not add or change `status` on existing documents unless requested; change to `定案` only when the user confirms.
- `status` applies to specifications only. The overview, the pending-decisions document, and generated documents carry no `status`. Research and reference material (e.g. competitor studies) carries no `status` and is never authoritative. Operational guides (setup, deployment, manuals) follow the project's convention.

## Specification Authority

- Never treat assumptions, proposals, drafts, history, or PoC findings as approved requirements.
- Give each detailed rule one authoritative location; link to it rather than duplicating it.
- A document written for a specific audience (e.g. member-facing terms, an owner's guide) may restate rules in that audience's language. The responsible specification stays authoritative; when a rule changes, check whether such documents need the same change.
- Identify conflicting rules and their sources. Do not silently choose, merge, or overwrite unresolved alternatives.
- Incorporate only confirmed, current decisions into `定案` specifications; historical discussions provide context only.
- Write specifications as current rules only. Do not record change history, reasons for a change, contrasts with superseded designs (e.g. 「不再區分 A 與 B」), confirmation dates (e.g. 「2026-11-09 確認：」), or notes about removed content (e.g. 「舊版已移除，可查 Git 歷史」); remove superseded concepts entirely. Git keeps the history.
- Current state is not history. A document may record where ongoing work currently stands (e.g. the next review's starting commit, items awaiting acceptance) and risks accepted so far; it does not record how that state was reached.

## Workflow

1. **Discover:** Read `Design/總覽.md`, then only the specifications relevant to the task. Read frontmatter first to check `status`. For a long document, read its heading outline first (e.g. search for `^#`), then only the relevant sections. If the overview is missing, locate documents by filename or search instead of reading `Design/` wholesale.
2. **Validate:** Identify confirmed rules, pending items, and conflicts.
3. **Organize:** Determine which document owns each rule; reuse existing documents where possible.
4. **Maintain:** Make only the requested specification changes and necessary dependent updates, including `Design/總覽.md` when documents are added, renamed, or removed.
5. **Verify:** Check terminology, conditions, cross-document references (including section anchors), and affected specifications. When documents were added, renamed, or removed, confirm that every document in `Design/` appears in the overview.

Apply only the steps relevant to the task; do not scan the entire repository without a concrete reason.

## Pending Decisions

Record all unresolved issues in one central document, `Design/待決事項.md`, unless the project has an established name or convention. Create it when the first pending item needs recording.

The pending-decisions document consists of exactly:

1. A title and a one-line purpose.
2. Open items, grouped under one heading per topic.

Each item is:

```markdown
## 會員

- 待決：每日登入獎勵是否可補領？（企劃決定）
  - 背景：連續登入天數影響獎勵等級，漏登入的玩家目前無法追回。
  - 選項：不可補領；或每月可補領 1 次，消耗道具。
```

- The question line is required; background (1–3 sentences), options, and who decides are added when known.
- Put decision logs, progress notes, and workflow instructions in the project's instructions or Git; put reference material in its own document.
- Items waiting on verification or testing rather than on a decision go in the responsible document's verification section.
- In the responsible specification, state in one sentence that the topic is undecided and link to its topic section, e.g. `[[待決事項#會員|待決事項]]`; do not restate the item.
- Never write a pending item into a specification as if it were a confirmed rule.
- When the user confirms a decision, write it into the responsible specification and remove the item. When only part is decided, write that part into the specification and keep only the open part in the item.

## Boundaries

- Respect established terminology, metadata, links, and document organization.
- Do not expand scope, invent future requirements, or modify unrelated files.
- Do not change Obsidian interface state or generated views unless requested.
- When only analysis or recommendations are requested, do not modify files.

## Completion

Briefly report changed documents, confirmed decisions incorporated, remaining pending items, affected references, and checks actually performed. Omit irrelevant items.
