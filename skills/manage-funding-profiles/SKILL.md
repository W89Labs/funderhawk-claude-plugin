---
name: manage-funding-profiles
description: Read or update the approved organization facts and project profile used for matching in a connected workspace.
---

For an explicitly requested workspace, use `get_funding_workspace` to read its funding profile. `prefill_funding_profile` suggests facts from a nine-digit EIN and saves nothing. Confirm the intended updates, then use `update_funding_profile` with just those fields and its current revision. If another edit wins, reread the profile before applying the original request.

Use `get_org_profile` for the workspace's saved applicant facts and `update_org_profile` for authorized edits to that record. Prefer a patch for specific changes. Replace the full profile only when the user supplied and requested the full replacement. Public searches can use facts provided in the conversation.
