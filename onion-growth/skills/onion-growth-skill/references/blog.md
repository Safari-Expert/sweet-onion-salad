# Blog Calendar and MCP

Use the Onion Growth connection for the project whose Blog Calendar you want
to work on. Discover the available tools in the agent client. Read
`blog_settings_get` for the project's writing guide, template, repository
and locale requirements before drafting.

## Generate Ideas in ChatGPT or Claude

1. In the Blog Calendar, choose **Generate Ideas**, select the start and
   end dates, and optionally enter a topic focus. The range is inclusive
   and allows one topic per open calendar day, up to 20 days per preview.
   When both ChatGPT and Claude are connected to the CRM, choose which one
   opens. The dialog offers only the assistants you have connected.
2. Select **Open in ChatGPT** or **Open in Claude** and press **Send** in
   the new chat. The links open the desktop apps. The prefilled
   request calls `blog_topics_start` with `preview_only: true`,
   `after_approval: "calendar_draft"`, the derived count and the Calendar's
   project ID. The calendar dates specify when the posts would be scheduled.
   The research uses the last 90 days of search data by default.
3. Review the numbered suggestions with dates, titles, target keywords and
   SEO evidence. Approve the rows you want in that chat. The agent rechecks
   those dates, creates a Calendar draft for each approved topic,
   completes the source-writing pipeline, and reports the editable Calendar drafts.
   Review the article and all three illustrations in the Calendar. **Open PR & Approve**
   explicitly sends the reviewed source to GitHub and signs it off. A separate
   job handles translations. Check the connector's active project first.

## Blog MCP functions

| Tool | What it does |
| --- | --- |
| `blog_topics_start` | Read project Brand Kit, keyword evidence and existing coverage. Preview topics, then draft approved rows for Calendar review. Use `after_approval: "calendar_draft"`. |
| `blog_post_list` | List calendar entries by date and status, including PR and translation readiness. |
| `blog_post_get` | Read a post, its revision, source and locale files, missing files and PR state. |
| `blog_post_save` | Create a draft or save updates to its source or locale files. Supply the current revision when editing. |
| `blog_posts_due` | Find approved posts due for the publishing workflow. |
| `blog_pipeline_start` | Start or resume research and writing for an unsigned draft. Use `restart: true` to replace a failed run when requested. |
| `blog_pipeline_reference` | List the instruction pack or read a named stage, reference or template. |
| `blog_pipeline_step` | Submit research, writing, editing, hero or review output and get the next stage. |
| `blog_pipeline_status` | Read the saved brief, stage, attempts, review and check results. |
| `blog_hero_upload` | Upload one generated illustration to the chosen post slot and receive its stored URL for the article metadata. |
| `blog_post_open_draft_pr` | Legacy linked-PR operation. A new source PR requires a human to choose **Open PR & Approve**. |
| `blog_post_push_translations` | Put the saved translations on the same PR after human source sign-off. |
| `blog_post_refresh` | Sync GitHub PR status and checks with the Calendar. |
| `blog_post_publish` | Legacy publishing operation. Use the Calendar approval action for the reviewed source and retain its PR for translation. |
| `blog_settings_get` | Read the repository, target path, template, writing guide and locale keys. |
| `blog_settings_repositories` | List repositories accessible to the workspace's GitHub App installation. |
| `blog_settings_save` | Configure or update the project blog settings. |
| `blog_settings_delete` | Clear the blog configuration while retaining the GitHub App installation and Calendar entries. |

See the [tool reference](tools.md) for role and OAuth scope requirements.

## Google data for research

| Tool | What to use it for |
| --- | --- |
| `search_console_query` | Get live search performance for the project's Search Console property. For blog research, request `dimensions: ["query", "page"]` with `days: 90` or explicit `start` and `end`. Filter by country when it matters. Continue with `start_row` set to the returned `next_start_row` when you need more rows. |
| `seo_report` | Run a prepared report with `kind: "query_pages"`, `"page_queries"`, `"cannibalization"`, `"opportunities"`, `"movers"`, or `"landing_pages"`. Use these for ranking URLs, potential overlap, promising queries, changes between periods, or organic landing-page performance. |
| `ga4_report` | Run read-only reports for the connected Google Analytics property. Use organic landing-page behavior and configured key events to help prioritize existing pages. |

Search Console impressions measure the property's visibility for a query.
Record the reporting dates and any filters with the metrics. Treat keyword
demand as unknown when the evidence is unavailable. A live result review
helps verify intent and which pages compete for a new topic.

## Make a blog post

1. **Find a topic.** Follow `stage-topics`, then use `keyword-research` and
   `semantic-clustering` from `blog_pipeline_reference`. Use query-to-page
   data to find the best target and flag existing pages worth refreshing.
   Preview topics in chat. For approved topics, create
   drafts with the keyword, intent, angle and evidence in the notes.
2. **Research the article.** Run `blog_pipeline_start` and follow
   `stage-research`. Recheck intent and competing pages. Submit the target,
   search evidence, reader outcome, private sources, confirmed competitor domains, gaps and verified project links that answer the reader's next question, then an outline
   with `blog_pipeline_step`.
3. **Write and review.** Follow the saved research brief and writing
   template, save the source draft, and submit its revision. Complete
   humanization, hero and review. Use `blog_pipeline_status` to resume a run
   or inspect the checks after an interruption.
4. **Review the Calendar draft.** Report the saved entry and score. A reviewer with access to this project reviews the source and all three illustrations before choosing **Open PR & Approve**. Source edits keep the same PR and Calendar item, clear sign-off, and mark retained translations stale. **Update PR & Approve** signs off the revised source. A separate translation job uses that source and updates the linked PR. A person merges it on GitHub.

[Stage-by-stage inputs and recovery](blog-writing-pipeline.md).
[Workspace setup, scheduled jobs and translations](generate-blogs.md).

Use **Close PR & Delete** only on explicit deletion instructions. This Calendar action is available to a person with project access. The Calendar sends `blog_post_close_and_delete({post_id, revision})` to close the linked PR and remove its item.
