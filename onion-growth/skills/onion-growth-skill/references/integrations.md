# Integration status and changes

Use these tools when someone asks whether an integration is connected, why something is not syncing, or to change a connection.

## Read status

Call `integrations_status`. It returns every project the user can open, each with every integration: whether it is connected, the account, non-secret details (webhooks, inbox scan, last error), the actions allowed over MCP and a settings link. Pass `provider` to narrow it to one integration.

- Answer per project. An integration can be connected in one project and disconnected in another, so say which is which, for example "Instantly is connected in MeisterCRM and not connected in Default".
- The project marked `current` is the one this MCP connection is pointed at. Other tools act on that project only.
- When the result says integrations are hidden, the user's role cannot see integrations. Say so and do not guess.
- Never ask for or repeat keys, passwords or tokens. The tools never return them.

## Change a connection

Call `integration_update` with `project_id`, `provider` and `action`.

- Always name the project. If the user did not say which project the change is for, ask them before calling the tool, listing their projects from `integrations_status`. Never assume the current or default project, even when the user has only asked about one. The tool refuses a call without `project_id` and returns the list of projects to ask about.
- Actions: `test` checks the connection, `enable_webhooks` and `disable_webhooks` register or remove Instantly's reply webhooks, and `disconnect` removes the connection. Confirm a disconnect with the user before calling it.
- Connecting, changing an API key, or signing in again (Google, GitHub, Meta and the rest) happens only on the Integrations page. Give the user the `settings_url` from the status for that project instead of trying it in chat.
- Only someone with access to the project can change its integrations.
