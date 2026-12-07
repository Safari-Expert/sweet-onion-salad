# General operations

Use the authenticated Onion Growth MCP for the requested workspace. The hosted endpoint is `https://app.oniongrowth.com/mcp`. If it needs setup, open **Integrations → AI Agents**, choose the client, and use its setup details. The workspace session supplies tenant ownership. Keep account names, sales rules and targets specific to the workspace named in the request.

| Task | How to operate |
| --- | --- |
| Find a lead | Use `lead_search` with the supplied email, domain, name or filters. Follow pagination for a complete result. Read `lead_get` using the numeric CRM ID before editing an ambiguous match. |
| Change pipeline stage or labels | Use `lead_move` for one stage change and `lead_update_many` for selected IDs or a reviewed filter. Use the returned IDs and counts to report what changed. |
| Import or export | For CSV, use `import_preview` to inspect the matched columns, matches, duplicates, skipped rows and warnings, then `import_apply` with the same source, `mapping` and `skip_duplicates` when import is requested. Only an email column is required. Use `lead_export` for the requested selection. |
| Bring in qualified leads | Use `import_qualified` on the requested records. Supply a stable `source_ref`, the source channel, an email or phone, and a supported status such as `interested` or `meeting_booked`. Preserve the actual source event time when known. The tool supports up to 100 records per call. |
| Draft a lead's outreach emails | Read `lead_get`, then `lead_save({id, outreach_email: {initial: {subject, body}, follow_up: {...}, final: {...}}})`. Send only the steps and fields being written; the rest keep their text. Leave a follow-up or final subject empty to send it as a reply in the initial email's thread. Saving a draft sends nothing. If the save reports that migration `0013_lead_outreach_email.sql` is missing, tell the user an admin must apply it. |
| Manage a CRM campaign | Use `campaign_list`, `campaign_save` and `campaign_add_leads` with numeric CRM IDs. `campaign_delete` removes a campaign and unlinks its leads; the leads and their history stay. For an Instantly campaign, use the matching provider tools and the ID returned by Instantly. |
| Classify a lead | Read `industry_settings_get` for that workspace's current taxonomy. Assign supported values from evidence. Use the returned update version when applying topologies. |

For writes that accept `request_id`, reuse the same ID and payload for a retry. Read back a changed lead or campaign when the write response lacks the fields needed to confirm the result. A request to draft, inspect or export data authorizes that operation. Sending, enrollment and campaign activation have separate effects.

## Campaign outreach

When the user asks you to send outreach from a local CRM campaign list, identify the active campaign with `campaign_list` and read its members with `lead_search({campaign_id})`. Use the campaign tool that matches its channel for each authorized send.

| Campaign type | Tool |
| --- | --- |
| WhatsApp | `send_campaign_message({campaign_id, lead_id, text, request_id, connection?})` |
| Email over a connected mailbox | `send_campaign_email({campaign_id, lead_id, subject, text, request_id, connection?})` |

Both tools use the enrolled lead's saved recipient and record a successful send against the campaign. Reuse the same `request_id` and payload for an exact retry. If the campaign tool is missing, check the connector's available tools and permissions before sending. For a remote Instantly campaign, use the [Instantly workflow](instantly.md).

Use the dashboard's **Contacted** column or the lead's `contacted_campaigns` field to check which campaigns have a recorded send. A lead's campaign membership establishes enrollment. For send time and channel, read its `message_sent` activities through `lead_get`.

## Manage AI Jobs

Use the authorized workspace’s MCP tools when the user asks to create, edit, pause or archive a job. Reads use `crm.read`. Writes require a current workspace admin with `crm.manage`. Discover the live tool catalog first. If the existing grant lacks `crm.manage`, have the administrator refresh the connector authorization. An hourly checker runs jobs on their assigned schedule.

| Task | Tool and input |
| --- | --- |
| Identify jobs | `ai_job_list({agent?})` shows job IDs, schedules and checker activity. Use the job ID when names are ambiguous. |
| Inspect one job | `ai_job_get({job_id, limit?, before_run_id?})` returns its current prompt, configuration and run history. |
| Create | `ai_job_save({name, prompt, agent, schedule, status?, request_id?})`. Schedule times are UTC. |
| Edit, pause or resume | `ai_job_save({job_id, ...changes, request_id?})` patches the supplied fields. For a prompt-only change, send `job_id` and `prompt` and verify the original schedule, agent and status on read-back. Use `status: "paused"` or `status: "active"` when requested. |
| Delete from active jobs | `ai_job_archive({job_id, request_id?})` deletes the saved job from lists and prevents future claims. Prior runs are retained. |

Read the job before writing and verify the saved values afterwards. An edit to a prompt alone preserves its next scheduled run. Reuse a `request_id` only for the exact same payload. **Run now** remains an AI Jobs page action. Use checker actions only when execution is requested. See [Schedule the translation job](generate-blogs.md#schedule-the-translation-job) for blog prompts and checker setup.

The live tool schema defines the available fields, filters and limits. [Onion Growth tool contracts](https://github.com/Safari-Expert/internal-crm/blob/main/src/contracts.ts)
