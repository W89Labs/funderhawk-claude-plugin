---
name: manage-grant-pipeline
description: Refresh project matches, save private or government grants and funders, and track stages and follow-up in a connected workspace.
---

Use `get_pipeline` for saved prospects. Resolve a named private grant to its listing ID, a government notice to its ID, or a foundation to its EIN. Use `save_prospect` only for the requested prospect and stage. For an update, preserve the note and stage the user wants to keep. Report the saved name and stage from the receipt.

When requested, `refresh_funding_matches` replaces the current matches for the saved profile. For one of those matches, use `save_funding_lead` with its returned reference and the intended stage, note, assignee or due date. Choose the user's workspace before reading or changing its records.
