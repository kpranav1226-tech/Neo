# NEO Architecture

## Conceptual components

1. **Conversation Controller** — interprets NEO commands and maintains visible lifecycle state.
2. **Company Preset Loader** — selects a company profile from `presets/company-presets.json`.
3. **Organization Registry** — stores employee identities, departments, managers, and role boundaries in the conversation record.
4. **CEO / Delegation Manager** — decomposes objectives into tasks, assigns owners, sets dependencies, and requests approval.
5. **Prompt Engineer** — produces one task-specific execution prompt per employee assignment.
6. **Employee Role Executors** — produce discipline-specific work through the current assistant and available tools.
7. **Chief Reporting Officer** — audits deliverables against acceptance criteria and evidence.
8. **Task Board / Workflow View** — displays ownership, dependencies, priorities, and statuses.
9. **Project Record** — maintains decisions, assumptions, deliverables, risks, and reports in visible conversation context.

## Standard flow

`User → CEO intake → delegation proposal → user approval → Prompt Engineer → assigned role → deliverable → CRO review → CEO decision → user report`

## Data boundaries

The JSON preset file is a configuration reference. It is not automatically loaded by ChatGPT. The startup instructions tell the assistant how to use it when its contents are available in the conversation or attached context. A production software implementation would need a parser, persistent database, UI, model/API orchestration, authentication, logging, and permission controls.
