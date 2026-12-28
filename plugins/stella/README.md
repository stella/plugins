# stella

Connect to [stella](https://stll.app), the open-source legal workspace, through
its remote MCP server. This plugin includes the server configuration and a
`get-started` skill that guides sign-in and verifies the connection.

The package includes listing descriptions, capability labels, starter prompts,
publisher and policy links, and 512 × 512 PNG icons.
The bundled onboarding skill runs setup only when requested. Icon artwork is
the app favicon from `stella/stella`, `apps/web/public/favicon.svg`; its blue
background keeps the same mark legible on both white and `#212121`, so the
package declares no separate dark-theme icons.
Increase the semantic version in both manifests and the root plugin entry
for every release.

## Connect

Install the `stella` plugin from the `stella/plugins` marketplace, then ask your
assistant to connect to stella. You need a stella account and access to an
organization. Open the authorization link in your browser, sign in, and review
the requested permissions. The skill checks authentication and can make one
public, read-only tool call when verification is requested. Keep passwords,
tokens, and callback URLs in the client's sign-in flow.

In clients that support the plugin install command:

```text
/plugin install stella --marketplace stella/plugins
```

## Commands and connections

The plugin registers an HTTP MCP connection to `https://api.stll.app/mcp`.
The skill uses your installed client's `mcp list`, `mcp get`, `mcp add`, and
`mcp login` commands as applicable. On macOS or Linux it can use `script` to
keep an interactive sign-in terminal open. OAuth sign-in temporarily listens
on a local callback port; your client stores the resulting authorization.
The skill links to the connection guide below for setup details.

MCP calls send the selected tool's arguments to the configured stella server
and return its results to your assistant. These arguments and results can
include legal-source text and the matter, document, or contact data your
account can access. The plugin bundles no hooks, package downloads, or local
server executable.

For self-hosted instances, use your own server address. The connection guide
also describes the `/mcp-anonymized` and `/mcp-law` endpoints.

## What the tools can do

Which tools you see depends on your permissions and the features enabled for
your organization. Besides searching and reading, the server's tools can:

- **Create and change** matters, documents and their versions, document
  properties, folders, templates, clauses, playbooks, contacts, tasks, time
  entries, highlights and comments, and notes about research websites.
- **Delete** matters (with their documents, tasks and chat history), documents,
  folders or single document versions, contacts, tasks, clauses, time entries,
  notes about research websites, and your own highlights and comments; and
  unlink a contact from a matter. Most deletions are permanent.
- **Change access**: give an organization member access to a matter, or remove
  it.
- **Change the organization**: set its practice jurisdictions or update its
  settings.
- **Send outside stella**: `submit_feedback` sends a report you approved to the
  stella maintainers by email, and the report may be published as a public
  issue. Company, counterparty and court-proceeding lookups send the details
  you look up, such as a name, birth date or number, to public registers and
  lists; so does filling a template that has register-lookup fields. Searches
  of Spanish legislation go to the official gazette (BOE). Tools that take a
  file can download it from a link your assistant passes.

No tool makes payments, moves money, files documents with a court, or emails
your clients. Your assistant may ask you to approve a tool call before it runs;
review calls that delete, share or send before you approve them.

## Tools that use another AI model

Most tools return stored data, and your assistant writes the answer. These
tools pass content to another AI model, which writes text or makes a decision
that stella returns or stores:

- `fill_template` and `save_filled_template`, when the template has AI fields,
  AI conditions, or fields that AI adapts to the surrounding text
- `preview_template_conditions`
- `run_playbook`, which reviews a matter's documents against a playbook

The model receives the content the task needs, such as template values or
document text. On `https://api.stll.app` it is run by the AI provider your
organization connected in its stella settings, under your organization's own
account with that provider: Google, OpenAI, Anthropic, Mistral, OpenRouter,
Amazon Bedrock, Microsoft Azure AI Foundry, or an OpenAI-compatible server your
organization chose. Yes/no and choice questions can go to a separate decision
model, run by TypeSafe or OpenAI, that your organization connected the same way.
If you set up stella to use a coding assistant on your own computer, that
assistant and its provider can run the model instead. Without either, these AI
steps do not run. On a self-hosted instance, the operator may also connect a
provider for everyone.

## Documentation and privacy

- [Connection guide](https://stll.app/docs/get-started/connect-ai-assistant/)
- [Privacy policy](https://stll.app/privacy/)
- [Source and issue tracker](https://github.com/stella/plugins)

## License

Apache-2.0; see [LICENSE](LICENSE).
