# FunderHawk

Grant writers can search federal and state funding opportunities, open the agency’s application instructions and see when a grant is due. FunderHawk tracks federal agencies and selected publishers in all 50 states, D.C. and five U.S. territories. For foundation research, look up a past award by recipient and follow the payment back to its IRS filing.

**In Cowork**, ask “Which deadlines changed on my saved grants this week, and which two applications should I work on first?” Public research is free. Sign in to save grants and funders with a stage and notes. Pro can compare your organization’s facts with eligibility rules and build an application checklist from the available documents.

**In Claude Code**, try “I’m building a grant finder for rural hospitals. Show me a Minnesota grant and the API fields for its deadline and application link.” Your app can call the public grant search API without a key. Display the agency’s notice alongside its deadline so an applicant can verify the terms. [REST API reference](https://funderhawk.com/developers/reference) · [Permitted use of the public search](https://funderhawk.com/terms)

```sh
curl https://funderhawk.com/api/search_opportunities \
  -H 'Content-Type: application/json' \
  -d '{"query":"rural health","state":"MN","current_only":true,"limit":1}'
```

In Cowork, open **Customize → Plugins** and upload the FunderHawk Claude ZIP. In Claude Code, unpack the ZIP and run `claude --plugin-dir /absolute/path/to/funderhawk`. Open `/mcp` to see the FunderHawk connection and sign in when a protected tool requests it. The plugin connects to `https://funderhawk.com/mcp` over Streamable HTTP.

Public research can start signed out. Your workspace permissions control access to saved information. Pro operations require a current entitlement and can consume requests from its allowance. Review the tool and workspace before approving a private action. Use FunderHawk’s sign-in page for authentication. [Connections](https://funderhawk.com/connect) · [Plans](https://funderhawk.com/pricing)

W89 Labs provides support at info@w89labs.com. [Privacy](https://funderhawk.com/privacy) · [Service terms and support](https://funderhawk.com/terms)
