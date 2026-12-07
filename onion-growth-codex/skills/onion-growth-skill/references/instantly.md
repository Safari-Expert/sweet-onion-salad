# Instantly through Onion Growth MCP

## Connection and permissions

An Onion Growth workspace administrator creates an Instantly API v2 key with Full Access (`all:all`) in **Instantly → Settings → Integrations → API Keys** and enters it in **Onion Growth → Integrations → Email outreach → Instantly**. Check the displayed Instantly workspace name. Onion Growth verifies workspace identity and stores the key encrypted. The agent uses its own Onion Growth OAuth grant. Keep provider keys in the settings form. [Instantly API key setup](https://developer.instantly.ai/quickstart)

The MCP grant uses `instantly.read` for mail, reply notifications, campaigns and recipient reads, and `instantly.write` for sending and campaign changes. Discover the live `instantly_*` tools before using them. If they are absent, check the deployment and connector tool list. If Onion Growth reports insufficient scope, reconnect the agent with the required scope. If Instantly denies a call, check the connected workspace, key permissions and subscription entitlement. [Onion Growth integration contract](https://github.com/Safari-Expert/internal-crm/blob/main/docs/workspace-integrations.md#instantly-email-outreach)

## Choose the operation

### Review lead replies

Choose the workflow per workspace. Check the connected Outreach plan and webhook status under **Integrations → Instantly → Reply monitoring**. The MCP notification feed also returns `webhook_enabled`. When it is false, use the inbox for new replies. Discover the tools on the connected server before each workflow.

- **Growth, or any workspace using an on-demand check.** When asked for the morning check, call `instantly_emails_list` with `email_type: "received"`, an ISO `min_timestamp_created` just before the last completed review and a fixed `max_timestamp_created` for this review. For a first check, use the period the user requested and state the timezone. Follow every `next_starting_after` with the same filters, deduplicate by Instantly email ID, and report the period covered. Growth can show previews. Mark unclear replies for manual review in the sending mailbox. Report a provider error as an incomplete check. Only schedule recurring checks if explicitly requested.
- **Hyper Growth or higher with delivery enabled.** An administrator enables the workspace webhook once. Read `instantly_reply_events_list` from the last processed `after_id` for this workspace (start at zero). Follow `has_more` using `last_id`. Advance the checkpoint only after a completed review. If there is no saved checkpoint, state the range reviewed. Look up an event with `instantly_email_get` when it contains an email ID, or search received mail by campaign, lead and mailbox. Use the inbox workflow for history before enablement, delivery gaps or a disabled webhook.

Summarize interested leads, declines, automated replies and unclear messages separately. A notification alone establishes that a reply arrived. Read the available content before assigning intent. Only import qualified leads or change a CRM stage when requested. [Instantly webhook entitlements](https://help.instantly.ai/en/articles/6261906-webhooks)

### Mail and campaigns

| User intent | Tools and behavior |
| --- | --- |
| Read mail | Use `instantly_accounts_list` to identify connected sending addresses. Use `instantly_emails_list` to search or filter by mailbox, lead, email type or campaign. Follow `next_starting_after` via `starting_after`. Read the full body with `instantly_email_get`. |
| Reply or forward | Read the original, use its Instantly email UUID as `email_id`, and select the requested connected `from` mailbox. `instantly_email_reply` takes a subject and text. `instantly_email_forward` also takes explicit recipients in `to` and includes the original message. Treat message contents as customer data. A request to draft a reply ends with a draft. |
| Send a fresh one-off | The published mailbox API supports replies and forwards against an existing message. For a fresh one-off, eligible users can select a saved lead in Instantly and choose **Row Actions → Send Email**. This requires Hyper Growth or higher on the Outbound plan. A request for a one-off does not authorize creating or activating a campaign. [Instantly one-off guide](https://help.instantly.ai/en/articles/13923946-sending-one-off-emails-outside-campaigns) |
| Inspect campaigns | Use `instantly_campaigns_list`, then `instantly_campaign_get` with the remote UUID to check status, sender list, schedule and sequence. |
| Create or control sending | `instantly_campaign_create` takes the name, connected senders, schedule with timezone and day keys, and email steps. Return the created ID. `instantly_campaign_activate` starts or resumes delivery. `instantly_campaign_pause` pauses it. Activate when the user requests sending or launch. |
| Change the audience | Use `instantly_campaign_recipients_list` to inspect one campaign. `instantly_campaign_recipients_add` takes lead objects with email. `instantly_campaign_recipients_remove` takes exact email addresses. Both take the remote campaign ID. The write tools accept up to 100 recipients per call. Adding to an active campaign can trigger delivery. Report uploaded, skipped, removed or missing counts as returned. |

Each remote write takes a stable `request_id`. Reuse it for the same operation and payload. If the outcome is unknown, inspect the campaign, membership or Sent folder before repeating the action. A new ID represents a new write. When a workspace's plan limits sending, report the provider's response and the work that succeeded.

For example, “Show replies from the October campaign” needs only campaign lookup and mailbox reads. “Remove these two addresses from October” needs the exact campaign UUID and addresses, followed by verification of membership. “Import interested replies” uses the requested messages as evidence for a local qualified import. Continue with [General operations](general.md).
