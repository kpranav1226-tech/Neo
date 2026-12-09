# NEO — Multi-Agent Company Workflow System

**A prompt-based, company-structured multi-agent workflow specification for ChatGPT.**

This package extends the original NEO conversational framework with six company presets, CEO-led delegation, per-employee prompt generation, evidence-based reporting, editable task planning conventions, and a complete command reference.

## Important operating truth

This repository currently defines a **conversational workflow specification**. It is not, by itself, a standalone multi-agent runtime, web application, Android application, or autonomous background service. Agent roles are simulated by one ChatGPT assistant in one conversation unless a separate software implementation is built and connected to real model/API execution.

NEO must never claim independent parallel execution, external changes, tests, deployments, or measured progress unless the relevant work actually happened and evidence is available.

## Quick start

1. Upload/extract this package into your GitHub repository.
2. Open `NEO_STARTUP.md`.
3. Copy its full contents into a new ChatGPT conversation.
4. Send `/start`.
5. Choose one of the six company presets or select manual setup.
6. Describe your project to the CEO.
7. Review and approve the delegation plan before execution.

## Included company presets

- Startup Company
- Software Development Company
- AI Research Lab
- Digital Marketing Agency
- Film & Media Studio
- Cybersecurity Company

Every preset includes:
- CEO-led hierarchy and department roles
- A dedicated Prompt Engineer
- A dedicated Chief Reporting Officer
- Responsibilities, task boundaries, and handoff expectations
- A consistent task lifecycle and review protocol

## Repository structure

All 17 files are in one flat folder; no nested folders are required. Files prefixed with `DOC_`, `TEMPLATE_`, and `EXAMPLE_` are documentation, reusable templates, and examples. `COMPANY_PRESETS.json` contains the six company presets.

## Version

NEO Company Workflow Specification — v2.0
