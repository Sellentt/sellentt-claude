# Sellentt in Claude: connecting and using

With the Sellentt connector you talk to Claude about your sales operation: who to contact today, how the team is doing, what is stuck. Claude queries Sellentt with your account and only sees what your profile already sees.

## Who can use it

Active Sellentt users in companies with the connector module enabled.

| Profile | Reach |
| --- | --- |
| Sales rep | Their own accounts |
| Manager or supervisor | Their team (linked reps or regions) |
| Administrator | The whole company |

To enable the module for your company, contact Sellentt support.

## Connecting

1. In Claude, open **Settings** → **Connectors** and look for **Sellentt** (or add a custom connector with the address `https://mcp.sellentt.com.br/mcp`).
2. Click **Connect**. Sellentt opens for you to sign in with your account.
3. Check the company and permissions and approve.

The connection stays active across conversations. It ends if you change your password, end your account sessions or disconnect in Claude.

## Things to ask

- "Build my contact agenda for today."
- "I want to prepare for a call with customer Mercado Central."
- "Close a reorder for customer 1234."
- "Prepare the agenda for the team meeting."
- "Where is revenue at risk in my accounts?"
- "Which orders are waiting for approval?"
- "What grew and what fell in sales by product in the last 30 days?"

## Portfolio analysis in version 6

Ask “Which categories have fewer buyers despite higher sales?” or “Which active customers in my portfolio have reduced their assortment?” Managers can prepare a meeting with up to five accounts belonging to a single representative. Representatives can only work within their own portfolio. Segment comparisons require at least ten other eligible accounts in the same portfolio.

Choose one of the six most recent closed months. The analysis uses six months ending at that cutoff and up to two complete subsequent months for follow-up. It uses positive BI purchases from the currently assigned representative for accounts with a single active assignment. Returns are not deducted. These figures can differ from company totals. A purchase alone does not establish that a visit or an agreed action took place.

Availability depends on company settings and the account's permissions. Ask Claude to check `whoami` for `analise_carteira=6`. Existing queries remain available according to your role.

## Tools

| Tool | What it does |
| --- | --- |
| `whoami` | Shows company, profile, reach and available tools |
| `repurchase_agenda` | Customers past their usual buying interval, with evidence and revenue at risk |
| `customer_brief` | Cadence, recent orders, suggested basket, last price paid and terms of the last order |
| `customers_search` | Finds a customer in your accounts by name or code |
| `orders_list` | Orders in a period, with status, pending approvals and integration |
| `sales_summary` | Monthly sales, orders and buyers within the authorized scope |
| `team_overview` | Team totals for sales, buyers, overdue accounts, revenue at risk and target. A separate name lookup returns a portfolio ID only |
| `approvals_queue` | Orders waiting for approval, for how long and what is missing |
| `open_quotes` | Quotes not yet converted, by age and value |
| `sales_breakdown` | Sales by customer, product, category or state against the previous period |
| `get_policy`, `explicar_config` | Explain the company's commercial rules (administrators) |
| `prepare_order` | Builds the basket and returns the review link in Sellentt |
| `prepare_task`, `prepare_customer` | Leave a task or a customer record ready for you to confirm in Sellentt |
| `order_status` | Tells whether a prepared order became an order and its status |
| `outcomes` | How many prepared actions became orders and how fast |

## Preparing a sales meeting

In Claude and Claude Code, managers see team totals. They can select one portfolio to review up to five accounts. Use the portfolio ID or the representative’s full name. An exact, unique match returns only the ID. For duplicate names, incomplete results or teams of 100 or more, supply the ID shown in Sellentt. The connector does not score or rank people. A gap between purchases does not tell you whether a visit took place.

## Confirming a draft

The connector saves a temporary draft in Sellentt. You have 12 hours to confirm an order or 15 minutes to confirm a task or customer record. These are confirmation windows. Data retention is described in the [privacy notice](privacy.md).

1. Claude builds the basket and returns a link.
2. You open the link with your account in Sellentt. Customer, items and, when possible, the terms of the last order are already filled in.
3. You check prices, stock and terms and confirm.
4. Only then does the order exist. Claude shows its number and status when you ask for the receipt.

The amount Claude mentions before the review is an estimate based on the last price paid. The order amount is what Sellentt calculates.

## Data and privacy

- Claude receives only what the tools return: business customer names, city and state, dates, quantities and amounts. Customer phone, e-mail and tax id are not sent.
- The connector does not store your password or your Sellentt access token.
- Every call checks again that your account is active and what your reach is.
- The connector does not read your conversation history, memory or files in Claude.

See the [connector privacy notice](privacy.md).

## Limits

- Each company has a monthly call limit. When it is reached, the connector says so and resumes on the 1st.
- The reorder agenda looks at the last 365 days and needs at least three purchase days to compute a customer's interval.
- Orders are confirmed in the Sellentt web panel.

## Support

suporte@sellentt.com.br
