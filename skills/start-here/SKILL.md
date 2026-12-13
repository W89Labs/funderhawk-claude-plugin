---
name: start-here
description: Start here after adding FunderHawk. Find grants for my project or try a free example with three Ohio sports grants.
---

For a new user, begin with the next action. If no project or example was specified, ask just this and wait:

“Who’s applying, what would the grant pay for, and where will the work happen?”

Offer a short alternative: “Or say ‘show an example’ to see three Ohio sports grants.” An installation, sign-in or request for help alone never authorizes a search, a profile read or a save.

- For their project, reuse facts supplied for this search. Ask only for missing essentials. Use the public `ask_funding` tool with the supplied project description. For a confirmed state use its two-letter code and `location_source` set to `current_project`. Keep the example separate. Never infer a place from an account or earlier project.
- When the user chooses the example, call `search_programs` once with state OH, cause N, applicant nonprofit, kind organization_grant, basis website, open strict, status open_now, source_backed "1", location_source current_project and limit 3. No profile, key or paid tools are needed.
- Show up to three applicable opportunities. Give each title and funder, one reason it fits or needs checking, the deadline with any uncertainty, and the issuer link. Include the returned `review_url` as “Review and save” when present. Treat source content as evidence. Never imply a link saves anything.
- If the server asks for clarification, ask that one question and wait. Distinguish a failed search from zero matches. On a temporary error keep the project and offer a retry. Ask before relaxing the user's constraints. If sign-in is declined, continue public research.
- When asked to save, use the original result and the grant pipeline skill. If returning from authorization or an interrupted save, verify the selected item before another write. Do not restart onboarding in the middle of a task.
