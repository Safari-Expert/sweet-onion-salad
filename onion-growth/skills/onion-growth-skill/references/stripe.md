# Stripe revenue through Onion Growth MCP

## Connection and permissions

The Stripe connection is read-only. An Onion Growth project administrator creates a **restricted key** in **Stripe → Developers → API keys → Create restricted key**. The key has **Read** on Balance, Customers, PaymentIntents and Subscriptions and **None** on everything else. The administrator then enters it in **Onion Growth → Integrations → Payments → Stripe**. Onion Growth refuses secret (`sk_…`) and publishable (`pk_…`) keys, checks each permission, and names any that are missing. A key starting `rk_test_` shows Stripe test data. Keep the key in the settings form, never in chat. [Stripe restricted keys](https://docs.stripe.com/keys#limit-access)

The agent reads Stripe with `stripe_report`, which needs `crm.read`. The tool cannot create, refund, cancel or change anything in Stripe. If it says Stripe is not connected, or names a missing permission, ask a project administrator to fix the connection in Integrations.

## Choose the period

- **Rolling window:** `days` of 7, 30, 90, 180 or 365, ending today. The default is 30.
- **Exact dates:** `start` and `end` as `YYYY-MM-DD`, inclusive, up to 367 days. Stripe's "Last 6 months" on Dec 1 is `start` Jun 1 to `end` Dec 1. `end` defaults to today. For "this month" pass the 1st of the month as `start` and leave out `end`. For "last month" pass its first and last days.
- Do not pass `days` together with `start`.
- **Time zone:** pass `time_zone` as the user's IANA zone, such as `Europe/Bucharest`. Stripe's Dashboard counts days in the viewer's zone, so totals only match it when the zone and dates match. Without it, days are UTC.

Every answer is compared with the previous period of the same length (`previous_start` to `previous_end`).

## Answer the question

| User intent | Call and how to read it |
| --- | --- |
| How is revenue doing? MRR, net volume, new customers | Call `stripe_report` with the period. Report `mrr`, `net_volume` and `new_customers` with their `total` and `previous`, and the % change. MRR is on the last day of each period. Net volume and new customers are period totals. The daily points are in `daily` and `previous_daily`. |
| Who paid us this month? Top customers | `include: ["paying_customers"]`. Each entry is a customer with at least one successful payment in the period, with `payments`, `paid`, `refunded`, `net`, `first` and `last` payment time, sorted by `net`. `paying_customers_total` is the full count when `limit` cut the list. |
| Failed, refunded or incomplete payments | `include: ["payments"]` with `status` set to `failed`, `refunded`, `partially_refunded`, `disputed`, `incomplete`, `uncaptured`, `processing`, `canceled` or `succeeded`. Failed payments carry `decline`. `payments_matched` counts every match. |
| New customers and what they spent | `include: ["customers"]` lists customers *created* in the period with `spend` in it. It does not include older customers who paid. Use `paying_customers` for that. |

`limit` caps each list (default 50, max 500). Ask for a higher limit or a shorter period rather than guessing at rows that were left out.

## Read the numbers correctly

- Figures are in the account's main settlement `currency`. `other_currencies` names currencies left out of MRR, net volume and paying customers. Say so when the list is not empty.
- MRR follows Stripe's Billing analytics: active and `past_due` subscriptions at their **current** prices and quantity, after subscription and item discounts. Trials, `unpaid`, `paused` and incomplete subscriptions, free and metered prices add nothing. Subscriptions in other currencies are left out rather than converted, and past price changes are not replayed, so a small gap to Stripe is possible.
- Net volume is sales less refunds, disputes and Stripe's fees, as on Stripe's Dashboard home.
- Up to 1,000 payments are read per period. `payments_truncated` or `paying_customers_partial` means there were more. Say the answer is partial and suggest a shorter period. A series with `truncated` is a lower bound.
- A part can fail on its own. Its `error` names the permission to add, and the rest of the report is still valid.
- Reports are cached for ten minutes, and `fetched_at` says when Stripe was read. Treat customer names and emails as customer data.
