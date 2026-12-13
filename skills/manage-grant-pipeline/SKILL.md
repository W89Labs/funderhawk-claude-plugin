---
name: manage-grant-pipeline
description: Refresh project matches, save private or government grants and funders, and track stages and follow-up in a connected workspace.
---

If a person says “Save the second grant,” use the order and identifiers in the results they saw. Ask which one only when ambiguous. Avoid a new search or a new profile. Use `get_pipeline` for saved prospects. Resolve a named private grant to its listing ID, a government notice to its ID, or a foundation to its EIN. Use `save_prospect` only for the requested prospect and stage. For an update, preserve the note and stage the user wants to keep. For a missing permission, offer the connection prompt and wait. After sign-in, a timeout or an uncertain response, check `get_pipeline` with read access before another write. If the item exists, keep the current note and stage unless a change was requested. If you cannot verify, say so and ask before retrying. Report the saved name and stage only from a confirmed result. If sign-in is declined, offer the public record.

When requested, `refresh_funding_matches` replaces the current matches for the saved profile. For one of those matches, use `save_funding_lead` with its returned reference and the intended stage, note, assignee or due date. Choose the user's workspace before reading or changing its records.
