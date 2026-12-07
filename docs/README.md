# Content Publishing Workflow

A workflow template that starts a publishing run for a draft and routes the draft to an editor for approval.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)

## 1. Quick start

The package holds workflow templates only. It declares no function and no route, so there is no code example: you activate a template.

1. Install the extension in your project.
2. Open the **Content publishing: draft to publish** draft.
3. Map the **Editor** slot to a role.
4. Activate the workflow.
5. Start it for a draft, passing `draftId` and `source`.

## 2. What it does and does not do

**Content publishing: draft to publish** (`draft_to_publish`)

- Trigger: manual. An operator starts it for a draft, passing `draftId` and `source`. You can connect it to your project's draft-submission event.
- Step 1: inserts a row into the `content_publishing_runs` collection with the draft id and source.
- Step 2: asks the person mapped to the **Editor** slot to approve.

Map the editor slot to a role before activating.

**Not included.** SEO analysis, image preparation, internal-link suggestion, scheduling, channel publishing and performance tracking are not part of the template. Add them on the workflow canvas.

## 3. Requirements

- A project with the extension installed.
- A role to map to each approver slot: **Editor**.
- The project collection the templates write to: `content_publishing_runs`.
- No credential, no external account and no permission.

## 4. Install and configure

Install the extension in your project. It declares no permission and has no setting.

| Feature flag | Scope | Default | Description |
|---|---|---|---|
| `enable_seo_analysis` | project | on | Run the SEO optimization analysis step before publish. |
| `enable_compliance_review` | project | off | Route content through regulated-industry compliance review before publish. |

No template step reads a feature flag.

## 5. Troubleshooting

| You see | Cause | Fix |
|---|---|---|
| The workflow cannot be activated as drafted | An approver slot has no role. | Map every approver slot to a role. |
| A submitted draft starts no run | The trigger is manual. | Start the workflow, or connect it to your project's draft-submission event. |
| A step you expect does not run | The step is not part of the template (section 2). | Add it on the workflow canvas. |

## 6. What it stores and where it sends data

The package declares no tables, functions or permissions of its own. The workflow, once you activate it, writes to the project collection named above, and approvals are recorded by the workflow engine. The templates call no vendor host.

## 7. Limits

The package declares no rate limit, payload cap or quota.

## 8. Placeholders

| Placeholder | Meaning |
|---|---|
| none | This page uses no placeholder. |
