# globalize.now plugin

Localization infrastructure for React, Next.js and Vue apps, usable from your editor or agent.

Connect this plugin and your agent can set up a Workflow for your GitHub repository: it detects your locale files and languages, shows you what it will publish, and from then on translates your locale files when they change and delivers the translations as a pull request. After that, start and follow runs, change target languages, and keep glossaries and style guides consistent, without leaving your editor. GitLab repositories on gitlab.com work too, with merge requests.

Translations live in your repository, not in a runtime widget.

## What you get

A remote MCP server (`https://api.globalize.now/mcp`) with these tools:

| Area | Tools |
|---|---|
| Workflow setup | `preview_workflow_setup`, `set_up_workflow`, `get_setup_progress`, `get_translation_setup_guide` (for Lovable apps) |
| GitHub and GitLab | `start_github_install`, `list_github_installations`, `start_gitlab_connection`, `list_gitlab_connections`, `list_gitlab_repositories`, `list_repository_branches` |
| Workflows | `list_workflows`, `get_workflow`, `reconnect_workflow`, `set_workflow_archived` |
| Runs | `start_workflow_run`, `get_workflow_run`, `list_workflow_runs` |
| Languages | `list_languages`, `set_workflow_languages` |
| Glossaries | `list_glossaries`, `list_glossary`, `add_glossary_entries`, `update_glossary_entry`, `delete_glossary_entry`, `create_repository_glossary`, `create_document_glossary`, `set_glossary_file`, `set_glossary_mapping`, `fetch_glossary` |
| Glossary drafts | `draft_glossary`, `get_glossary_draft`, `accept_glossary_draft_candidates`, `reject_glossary_draft_candidates`, `discard_glossary_draft` |
| Style guides and contexts | `list_assets`, `list_style_guides`, `get_style_guide`, `set_style_guide`, `delete_style_guide`, `set_project_context`, `create_repository_style_guide`, `create_repository_context`, `create_document_asset`, `set_asset_file`, `set_asset_pages`, `fetch_asset` |
| Moving glossaries and style guides into a repository | `preview_glossary_move`, `move_glossary_to_repository`, `get_glossary_move`, `cancel_glossary_move`, `preview_asset_move`, `move_asset_to_repository`, `get_asset_move`, `cancel_asset_move` |
| Notion and Chatwoot connections | `start_document_connection`, `list_document_connections`, `list_document_connection_pages`, `list_document_connection_databases`, `sample_document_data_source`, `list_chatwoot_connections` |
| Translation memory | `list_translation_memories`, `search_translation_memory`, `delete_translation_memory_entries` |
| Source checks and findings | `list_run_findings`, `get_finding_cited_assets`, `dismiss_findings`, `list_dismissed_findings`, `undismiss_findings`, `retry_check`, `skip_check`, `list_check_assets`, `get_check_asset`, `create_check_asset`, `edit_check_asset`, `rename_check_asset`, `delete_check_asset` |
| References | `list_references`, `get_reference`, `create_reference`, `create_document_reference`, `edit_reference`, `rename_reference`, `set_reference_selection`, `fetch_reference`, `delete_reference` |
| Translation quality | `list_run_qa_failures`, `get_qa_failure_cited_assets`, `dismiss_qa_failures`, `undismiss_qa_failures`, `list_run_poor_ratings`, `dismiss_poor_ratings`, `undismiss_poor_ratings`, `list_issues`, `get_string_images` |
| Edits | `edit_translation`, `edit_source_string`, `accept_finding_rewrites`, `get_edit_set`, `discard_edit`, `apply_edit_set` |
| Approvals | `list_my_approvals`, `list_gate_strings`, `approve_gate_strings`, `set_gate_condition`, `test_gate_condition`, `get_gate_condition_test` |
| Organizations and members | `list_orgs`, `invite_member`, `create_role`, `set_member_access`, `preview_member_access`, `remove_member`, `preview_member_removal` |

Your access level and plan decide which of these you can use. On a Project? The server still has the tools that manage existing Projects.

Supported file formats: JSON (flat, nested, ARB, Chrome `messages.json`), PO, XLIFF 1.2 and 2.0, YAML, `@wxt-dev/i18n` TOML/JSON5/JSONC, Android XML, iOS `xcstrings`, Fluent, Markdown and HTML.

## Setup

1. Install the plugin.
2. The first tool call opens a browser window to sign in to globalize.now. Approve access and you're connected.
3. No API key, no config file. Authentication is OAuth against your own globalize.now account.

A globalize.now account is required ([sign up free](https://app.globalize.now/sign-up)). Workflow runs consume account credits.

## Example prompts

- "Set up translation for my GitHub repo acme/storefront into German and French"
- "Start a translation run and give me the pull request when it's delivered"
- "Add Japanese to my storefront Workflow"
- "Add a glossary entry so 'Pro Plan' is never translated"
- "Set the German style guide to use informal 'du'"

## Scope

This plugin sets up and manages the Workflows that translate your repository. It never edits your code itself. Converting hardcoded strings in your source code into i18n keys is done by the globalize.now app or the setup skills — see the [developer docs](https://globalize.now/en/developers/).

## Links

- Website: https://globalize.now/en/developers/
- Documentation: https://help.globalize.now
- Privacy: https://globalize.now/en/privacy/
- Terms: https://globalize.now/en/terms/
- Support: support@globalize.now

## License

MIT
