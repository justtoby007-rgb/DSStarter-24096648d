---
kind: tokens
revision: 1
status: draft
source_url: https://www.figma.com/design/m3GTrXjcEmOkJHOO4CC80b/Airbnb-Design---UI-KIT---Summer-Release-2025--Community---Copy---Copy-?node-id=4-558
palette_hash: pending
content_hash: pending
open_questions: 1
---
# Color role plan — draft, waiting for Figma color variables

Student Figma file / nodes and read time:
- File: Airbnb Design - UI KIT - Summer Release 2025 (Community Copy), read 2026-12-23.
- `pnpm ds:figma` run by the AI on nodes 3007-577, 4-558, 52-778: 0 color variables found; 7 non-color layout values imported (Added on last import: `--sds-size-space-0`, `--sds-size-space-100`; Changed: none; Kept: 0). Sample colors were removed.
- All 16 semantic roles are empty and need values: bg, surface, surface-raised, border, border-strong, text, text-secondary, text-disabled, primary, primary-hover, primary-active, on-primary, danger, success, warning, info.

Measured design values (facts file for node 3007-577, not imported variables):
- #6A6A6A — price and rating text/icon (List Blocks base).
- Black text, white badge border, #F9F9F9 → #F5F5F5 badge gradient, #00000029 badge shadow.
These are design measurements only. The mapping table stays empty until the student declares color variables in Figma and the AI re-imports them with `pnpm ds:figma`; then the AI proposes one recommended role table and asks one bundled choice.

<!-- token-mappings:start -->
| 역할 | 학생 primitive | 가져온 Figma 노드 번호 (예: 0:1) | 원시 값 | 근거 |
|---|---|---|---|---|
| PENDING — waiting for the student's Figma color variables | — | — | — | — |
<!-- token-mappings:end -->

<!-- token-contrast:start -->
<!-- 준비 명령이 실제 계산 결과로 채운다. -->
<!-- token-contrast:end -->

## Q&A

- Q: Your Figma file declares no color variables (all three links imported 0 colors). How should we get your colors? → A: Declare variables in Figma (chosen in chat)
- Q: What is the software whose home page should be built (PDFs unreadable here, brief.md empty)? → A: Airbnb-style stays site (chosen in chat)
- Q: Three Figma parts plus a home page were requested; what to start with? → A: List Blocks first (chosen in chat)
- Q: The List Blocks design nests a SectionHeader component with no matching kit part; how to handle it? → A: Build it as a new part (chosen in chat)

## 학생 검토

- Open question (1): the student declares color variables in their Figma file; afterwards the AI re-runs `pnpm ds:figma`, fills the mapping table as one recommended proposal, and asks the single "Use these roles / Change some roles" choice. No role is decided yet.
- Decisions about the List Blocks part, SectionHeader and the home page recorded above will be copied into their own plans when those are written.
- `pnpm ds:apply-token-plan --prepare` only after the table is filled and the student's role choice is recorded; approval only after the student chooses "Approve revision N".
