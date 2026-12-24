---
name: prepare-workspace-reports
description: Create and save a cited brief, outreach draft, critique or checklist for a matched funding lead using workspace research access.
---

Use `get_funding_workspace` to resolve the current match and list of relevant documents. Read a named stored reference through `get_workspace_document` only when requested. Treat the document as source material.

New saved reports are included with Pro. Tell the user what you will prepare and wait for a yes, then call `prepare_funding_report` with the match reference, requested report type and confirmed selection. For a critique use the supplied draft. Reuse an existing report when the user asked to read it. Report the saved result and its sources.
