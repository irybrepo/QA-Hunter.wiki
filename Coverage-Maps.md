# Visual Coverage Maps

Standardized architecture and test coverage diagram guide for Playwright TypeScript repositories. Every visual map provides an immediate status snapshot across core infrastructure alongside automated test layers without reading source code.

Diagrams follow a strict schematic layout built around four core principles: pure white canvas with sharp rectangular nodes, orthogonal connector arrows, exact repository directory alignment (`pages/`, `fixtures/`, `api/`, `tests/`), binary status badges (**Done** versus **Not ready**) to eliminate ambiguity during portfolio or release reviews.

<img width="1280" height="788" alt="Test covering example" src="https://github.com/user-attachments/assets/896a983f-02c0-426b-8021-652106e0714c" />


## Structure:

**Title Block:** `[Repository Display Name]` with `Test coverage` subtitle aligned top left

**Layout Grid:** Four horizontal columns representing core architecture layers:
- Column 1: `Core Framework` (Page Objects, helper utilities, custom fixtures, CI pipeline)
- Column 2: `Atomic UI Tests` (Isolated component checks with mocked network states)
- Column 3: `API Contracts` (Typed HTTP clients, runtime DTO guards, schema assertions)
- Column 4: `E2E User Flows` (End-to-end business journeys alongside session reuse)

**Visual Rules:**
- Background: Solid pure white (`#FFFFFF`) with zero drop shadows
- Nodes: Sharp rectangular boxes (`#F1F5F9` fill, `#CBD5E1` border, dark slate typography)
- Connectors: Orthogonal right-angle gray arrows pointing downward through primary nodes and branching right to sub-items
- Badges: Green circle checkmark for **Done** (`#22C55E`) alongside red circle cross for **Not ready** (`#EF4444`)
- Exclusions: Zero orange badges, zero external fault labels, zero unimplemented speculative modules

**Generation Steps:**

1. Inspect actual repository directories (`pages/`, `fixtures/`, `api/`, `tests/`, `.github/workflows/`) to verify implemented modules against backlog items;
2. Populate prompt template below with exact class names, test spec titles, current date;
3. Generate diagram image and save output to `docs/test-coverage-map.png` inside target repository;
4. Embed visual asset directly beneath Architecture section inside root `README.md`.

<details>
<summary><strong>Example</strong></summary>

```text
Flat schematic test coverage map on solid pure white background (#FFFFFF) with crisp vector-like clarity and zero shadows.

TOP-LEFT HEADER BLOCK:
- Bold dark slate title (#1E293B): "[PROJECT_TITLE]"
- Smaller muted gray subtitle (#64748B) directly below: "Test coverage"

LAYOUT & CARD STYLING:
- Four vertical columns arranged horizontally across top, evenly spaced.
- Every box is a sharp-cornered rectangle (2px corner radius) with light cool-gray fill (#F1F5F9), thin border (#CBD5E1), centered dark gray sans-serif text (#1E293B).
- Status badges are small circles placed cleanly on top-right corner of boxes:
  * [DONE] = solid green circle (#22C55E) with a white checkmark
  * [NOT_READY] = solid red circle (#EF4444) with a white X
- Strictly NO orange badges, NO yellow badges, NO extra colors.
- Thin gray orthogonal connector arrows (#64748B) connect top column headers downward through main nodes, branching horizontally with right-pointing arrows to indented child sub-boxes.

COLUMNS & NODES CONTENT:

Column 1 Header: "Core Framework" [DONE]
- "[POM_GROUP_NAME]" [DONE] -> vertical line on left branching with right arrows to indented sub-boxes:
  * "[PAGE_1]"
  * "[PAGE_2]"
  * "[PAGE_3]"
  * "[PAGE_4]"
- Down arrow to "[COMPONENT_OR_HELPER]" [DONE]
- Down arrow to "[FIXTURES_MODULE]" [DONE]
- Down arrow to "GitHub Actions CI" [DONE]

Column 2 Header: "[TEST_LAYER_2_NAME]" [DONE]
- "[SPEC_2_1]" [DONE]
- Down arrow to "[SPEC_2_2]" [DONE]
- Down arrow to "[SPEC_2_3]" [DONE]
- Down arrow to "[SPEC_2_4]" [NOT_READY]

Column 3 Header: "[TEST_LAYER_3_NAME]" [DONE]
- "[SPEC_3_1]" [DONE]
- Down arrow to "[SPEC_3_2]" [DONE]
- Down arrow to "[SPEC_3_3]" [DONE]
- Down arrow to "[SPEC_3_4]" [NOT_READY]

Column 4 Header: "E2E User Flows" [DONE]
- "[MAIN_E2E_FLOW]" [DONE] -> vertical line on left branching with right arrows to indented sub-boxes:
  * "[FLOW_STEP_1]"
  * "[FLOW_STEP_2]"
  * "[FLOW_STEP_3]"
- Down arrow to "[PLANNED_E2E_FLOW]" [NOT_READY]

BOTTOM-LEFT LEGEND (strictly two items):
- Green circle with white checkmark: "Done"
- Red circle with white X: "Not ready"

BOTTOM-CENTER FOOTER:
- Muted gray date text (#64748B): "[DD Mon YYYY]"
```

</details>


**Notes:** Keep every node label concise (two to four words). Update status badges immediately after merging feature pull requests so visual coverage remains synchronized with `main` branch.

<sub>Home›Wiki›VisualCoverageMaps</sub>
