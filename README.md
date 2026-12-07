# FunderHawk

Find private funding programs and government grant notices for the work your nonprofit does. Open the funder’s or agency’s instructions to check who can apply, when applications are due and how to begin.

## Public research

In Cowork, try “We run an environmental education nonprofit in New York. Which private grants fit our work, who funds them and what should we do next?” Ask for each program’s service area, application window and source. You can also look up a foundation’s past payments and follow each award to its IRS filing. These searches work signed out.

In Claude Code, try “I’m building a grant finder for rural hospitals. Show me a Minnesota government grant and the API fields for its deadline and application link.” You can run the same public notice search from your app. Keep the agency’s notice alongside the deadline and application link. [REST API reference](https://funderhawk.com/developers/reference) · [API usage terms](https://funderhawk.com/terms)

```sh
curl https://funderhawk.com/api/search_opportunities \
  -H 'Content-Type: application/json' \
  -d '{"query":"rural health","state":"MN","current_only":true,"limit":1}'
```

## Your workspace

After selecting a grant, ask “Save Sustainable Ithaca as researching.” Claude uses the name of the grant you chose. Follow the FunderHawk sign-in and consent prompt to connect your workspace. You can then ask which grants you saved and see their stages.

With the appropriate research access, you can ask Claude to prioritize saved grants, check an applicant against a government notice or build a checklist from its documents. Some requests use the workspace’s research allowance. [Workspace connections](https://funderhawk.com/connect)

## Install

For Claude Code, load the public release from its tagged source.

```sh
git clone --depth 1 --branch v0.1.2 https://github.com/W89Labs/funderhawk-claude-plugin.git
claude --plugin-dir "$PWD/funderhawk-claude-plugin"
```

For Cowork, open **Customize → Plugins** and upload a ZIP containing the plugin files from this release. The plugin connects to `https://funderhawk.com/mcp` over Streamable HTTP. In Claude Code, open `/mcp` to see the connection.

W89 Labs provides support at info@w89labs.com. [Privacy](https://funderhawk.com/privacy) · [Service terms and support](https://funderhawk.com/terms)
