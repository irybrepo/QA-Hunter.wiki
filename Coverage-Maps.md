# Visual Coverage Maps

Standardized architecture and test coverage diagram guide for software and QA automation repositories. Every visual map provides an immediate status snapshot across core application modules alongside automated test layers without reading source code.

Diagrams follow a strict vector-like schematic layout built around four core principles: pure white canvas, sharp 90-degree square-cornered boxes (`0px` radius), straight orthogonal connector arrows, exact repository directory alignment, and binary status badges (**Done** versus **Not ready**) to eliminate ambiguity during portfolio or release reviews.

<img width="860" alt="Test covering example" src="https://github.com/user-attachments/assets/896a983f-02c0-426b-8021-652106e0714c" />

## Structure

**Title Block:** `[Repository Display Name]` with `Test coverage` subtitle aligned top left

**Adaptive Layout Grid:** Horizontal columns representing real architectural layers and test suites of target repository (e.g., 3 to 4 columns tailored to actual project structure):
- **Core Modules Column:** Primary application or framework directories (e.g., `sources/`, `filters/`, `storage/` for Python scrapers or `pages/`, `fixtures/`, `api/` for UI/API frameworks) plus CI pipeline
- **Test Layer Columns:** Real test suites, contract checks, unit validations, and end-to-end flows mapped directly to existing repository test files and backlog items

*(Note: Image above illustrates a Playwright TypeScript repository layout as a visual style reference only. Column headers and node names must always adapt dynamically to target project architecture.)*

**Visual Rules:**
- **Background:** Solid pure white (`#FFFFFF`) with zero drop shadows, zero gradients, and zero textures
- **Nodes:** Strictly sharp-cornered rectangles (`0px` border radius, exact 90-degree corners, `#F1F5F9` fill, `1px` solid `#CBD5E1` border, centered dark slate `#1E293B` sans-serif text)
- **Connectors:** Crisp, perfectly straight orthogonal lines (`1.5px` `#64748B`) with exact 90-degree right-angle turns, sharp triangular arrowheads pointing straight down between primary nodes, and horizontal right-pointing arrows branching to indented child sub-items
- **Badges:** Solid green circle (`#22C55E`) with white checkmark for **Done** alongside solid red circle (`#EF4444`) with white X for **Not ready**, placed on top-right corner of primary nodes
- **Exclusions:** Zero rounded corners, zero curved lines, zero diagonal connectors, zero orange or yellow badges, and zero speculative modules absent from repository

## Generation Steps

1. Inspect actual root directory tree and folders of target repository (for example, `sources/`, `filters/`, `tests/`, or `pages/`, `api/`, `.github/workflows/`, depending on project stack) to map real architecture and verify implemented modules against backlog items;
2. Adapt column headers and node hierarchy to match actual project structure rather than copying reference labels;
3. Populate template example below with exact module names, test files, binary statuses, and current date;
4. Generate diagram image and save output to `docs/test-coverage-map.png` inside target repository;
5. Embed visual asset directly beneath Architecture section inside root `README.md`.


<details>
<summary><strong>Example (Playwright TypeScript Reference)</strong></summary>

```text
Flat 2D vector-style technical schematic diagram on solid pure white background (#FFFFFF) with crisp geometric precision, zero drop shadows, zero gradients, Arial fonts.

TOP-LEFT HEADER BLOCK:
- Bold dark slate sans-serif title (#1E293B): "[PROJECT_TITLE]"
- Smaller muted gray sans-serif subtitle (#64748B) directly below: "Test coverage of *TESTED_MODULE_NAME* "

STRICT GEOMETRY & CARD STYLING:
- Four vertical columns arranged horizontally across top, evenly spaced and top-aligned.
- Every box MUST be a strictly sharp-cornered rectangle with exact 90-degree right-angle corners (0px border radius, NO rounded corners anywhere).
- Box styling: flat light cool-gray fill (#F1F5F9), crisp 1px solid border (#CBD5E1), centered dark slate sans-serif text (#1E293B).
- Status badges are small flat circles placed cleanly on the top-right corner of primary boxes:
  * [DONE] = solid green circle (#22C55E) with a crisp white checkmark
  * [NOT_READY] = solid red circle (#EF4444) with a crisp white X
- Strictly NO orange badges, NO yellow badges, NO extra colors.
- Connectors MUST be crisp, ruler-straight orthogonal gray lines (#64748B, 1.5px stroke) with exact 90-degree turns and sharp arrowheads (NO curved lines, NO hand-drawn strokes):
  * Vertical straight arrows pointing downward between main column boxes.
  * Left vertical stem dropping from a parent box with 90-degree horizontal branches pointing right into indented child sub-boxes.

COLUMNS & NODES CONTENT (Adapt dynamically to repository architecture):

Column 1 Header: "Core Framework" [DONE]
- "[PRIMARY_MODULE_GROUP]" [DONE] -> left vertical stem branching at 90 degrees with right arrows to indented sub-boxes:
  * "[SUBMODULE_1]"
  * "[SUBMODULE_2]"
  * "[SUBMODULE_3]"
  * "[SUBMODULE_4]"
- Down arrow to "[HELPER_OR_STORAGE_MODULE]" [DONE]
- Down arrow to "[CONFIG_OR_FIXTURES_MODULE]" [DONE]
- Down arrow to "GitHub Actions CI" [DONE]

Column 2 Header: "[TEST_LAYER_1_NAME]" [DONE]
- "[TEST_ITEM_1_1]" [DONE]
- Down arrow to "[TEST_ITEM_1_2]" [DONE]
- Down arrow to "[TEST_ITEM_1_3]" [DONE]
- Down arrow to "[TEST_ITEM_1_4]" [NOT_READY]

Column 3 Header: "[TEST_LAYER_2_NAME]" [DONE]
- "[TEST_ITEM_2_1]" [DONE]
- Down arrow to "[TEST_ITEM_2_2]" [DONE]
- Down arrow to "[TEST_ITEM_2_3]" [DONE]
- Down arrow to "[TEST_ITEM_2_4]" [NOT_READY]

Column 4 Header: "[E2E_OR_INTEGRATION_NAME]" [DONE]
- "[MAIN_FLOW_NAME]" [DONE] -> left vertical stem branching at 90 degrees with right arrows to indented sub-boxes:
  * "[FLOW_STEP_1]"
  * "[FLOW_STEP_2]"
  * "[FLOW_STEP_3]"
- Down arrow to "[PLANNED_FLOW_NAME]" [NOT_READY]

BOTTOM-LEFT LEGEND (strictly two items):
- Green circle with white checkmark: "Done"
- Red circle with white X: "Not ready"

BOTTOM-CENTER FOOTER:
- Muted gray sans-serif date text (#64748B): "[DD Mon YYYY]"
```

</details>

**Notes:** Keep every node label concise (two to four words). Update status badges immediately after merging feature pull requests so visual coverage remains synchronized with `main` branch.

<sub>Home›Wiki›VisualCoverageMaps</sub>
