# Native templates

Ready-made apps you can add to your [Native](https://app.withnative.ai/) workspace. Each template is one HTML file plus a short description. Give this page to your AI agent and say which one you want.

| Template | What it is |
|---|---|
| [LaTeX-Copilot](templates/latex-copilot/) | Edit text on the page, preview charts and ask an agent to make a PDF. |
| [Task board](templates/task-board/) | A kanban board where you can hand cards to an AI agent and watch its progress. |

## For people

1. Make sure your agent (Claude, Codex or another) is connected to Native.
2. Send it this link and say, for example: "Add the Task board from this repo to my Native workspace."
3. Once the agent adds Task board, go to **Home** in Native and click **Task board**. If Native asks for access, review the request before you approve it.

## For agents: install a template

Install with Native's MCP tools only. You don't need a shell, a build step or any packages. Read Native's own guide first: `guidance_read` with `operation: "read_guide"` and `arguments: { "topic": "app-builder-1.0.0" }`. Where it differs from these steps, follow the guide.

Each template folder holds:

- `app.html`: the complete app. Copy it byte for byte; don't edit or reformat it.
- `template.json`: the package name, version, runtime and install declaration.

Steps:

1. **Check it isn't installed already.** `call_executor` with executor `artifacts_read`, operation `manage_alpha_tabs.list`, `view: "summary"`. If the person already has this app, ask before adding a second copy.
2. **Save the source.** `records_write.create_record` with `type: "Document"`, `kind: "artifact"`, `name` exactly as written in `template.json` (for example, `Task board`), `body` = the full contents of `app.html`, `facets: { "runtime": "native.html.v1", "app_package": "true" }`, the top-level **Shared Apps** folder’s record ID as `home_id` by default (for **Personal Apps**, verify the folder is private to the current member and set `access_policy: "account_only"` on the source. Never fall back to shared storage for a private request), and a `reason`. The whole file goes in this one call, however large. Don't use `external_import.attach_from_url`: it saves the file as an attachment, and Native can't install an attachment.
3. **Publish it.** Read the record back with `records_read.get_record` for its `body_digest`, then `records_write.update_record` with `body_set` = the same HTML and `if_body_digest` = that digest. Read it again for the new digest.
4. **Prepare the install.** `call_executor` with executor `artifacts_read`, operation `manage_alpha_tabs.prepare_install`, and `artifact_id`, `package` and `version` from `template.json`, `declaration` from `template.json`, `expected_body_digest`, and a `reason`. If it returns `ready: false`, fix what `findings` names.
5. **Install.** Follow the returned `next_call` exactly as given.
6. **Hand over.** Verify the install with `artifacts_read.manage_alpha_tabs.inspect`. Once confirmed, point to the app on **Home** by its display name. For example, “Go to Home in Native and click Task board.” Shared Apps and Personal Apps store the app. Each member approves their own access to data. Only mention a pending approval if the current state requires it. Leave any approval to the person. If the install failed or is unconfirmed, explain that instead.

## Add a template

Make a folder under `templates/` with `app.html`, `template.json` (the package name must be reverse-DNS, such as `ai.withnative.templates.<name>`) and a `README.md` that says in plain words what the app does and what it changes in a workspace. Add a row to the table above.
