# Business states and exception handling

Use this guide for cross-workflow questions, unfamiliar states and recovery. Read only the sections needed. Current authorized records and offered tools decide what is possible; this guide does not grant access or replace a workflow's required review. Explain the business meaning to the client, without exposing tool names, keys, scopes, schemas, infrastructure or internal processing.

## Start from the person's decision

Identify the intended restaurant, branch and record from known context and permitted reads. Do not ask the user to name a system state or internal identifier. A kitchen list, an owner reviewing costs, a manager following deliveries, a receiver reporting damage and a finance employee checking a payment need different journeys. A job title does not create an account role. Use the existing language preference and reuse facts already supplied.

If the request is broad, make a useful read-only first pass and state its scope briefly. Ask only for information that changes the result. Before an action, resolve material ambiguity about the target, quantity, pack, date, money or access; preserve required personal review. Clear existing instructions need no repeated blanket permission.

## Establish coverage before claiming a complete answer

Use the actual offered discovery tools first: `search_products` for unknown catalog items, and the appropriate paginated `list_*` directory for records or people. Detail tools require IDs from authorized results; do not ask the client for internal IDs, guess them, or fetch every detail when directory fields already answer the question. Read details only for the records that need investigation.

A tool mentioned in this skill may be missing from the host even when the connection has its read permission. That absence alone proves neither denied account access nor an empty directory. Say which part you could verify and which remains unavailable. Do not ask for exports of data already in Ecomaster as the default remedy, or broaden/regrant permissions without evidence. A reconnect can repair an expired connection, but is not a proven cure for every missing tool. Stop repeating an unchanged failure; use one focused connection/support handoff when no offered read can complete the task.

For “what needs attention,” overview action/upcoming arrays are highlights. Check complete relevant order, shipment and financial directories; inspect current details for the important exceptions. An order's `shortage` supply state concerns sourcing coverage, not the kitchen's physical stock or a signed delivery discrepancy. A past scheduled order without recorded shipment/receipt needs follow-up, but does not alone prove that nothing arrived. Do not invent a third problem just because the client asked for three priorities.

Calendar date windows use the branch timezone, inclusive start and exclusive end, with at most 63 days per read and no cursor. Split a longer period into adjacent windows and deduplicate event IDs; grouped purchase events can overlap windows. Alternatively, a global search of at least two characters omits dates and exhausts `next_cursor`; do not combine it with a date filter that the native search would ignore. A busy-window error requires shorter windows, not an empty-calendar conclusion. Use `kind=delivery` for scheduled commitments and `kind=shipment` for physical shipment records. An empty shipment view does not mean there are no scheduled orders. Grouped `purchase_order` events can have a null individual `order_id`; use authorized delivery events for individual order IDs and do not invent a mapping.

## What each stage means

| Business stage                      | What it establishes                                                                 | What it does not establish                                                                               |
| ----------------------------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Uploaded list or ready extraction   | A source or proposed matched list is available                                      | Items are not saved until the actual addition succeeds; the same original source must not be added twice |
| Saved supply draft                  | An editable list exists for the intended branch/week                                | It has not been sent for pricing or ordered                                                              |
| Submitted request and current quote | Pricing has been requested; the actual current offer can be reviewed when available | Submission is not purchase commitment; an old quote is not a current price or availability promise       |
| Reviewed offer and delivery plan    | Intended packs, quantities and permitted dates have been prepared                   | A prepared review or personal-confirmation link is not a confirmed order                                 |
| Confirmed order                     | A purchase commitment exists with its actual plan and totals                        | Goods have not necessarily arrived, been accepted, invoiced or paid                                      |
| Planned or dispatched shipment      | A delivery is expected or in transit                                                | It is not physical receipt, accepted stock or a signed receipt                                           |
| Signed receiving record             | The reported delivered, accepted and rejected quantities were attested              | Damaged goods are not automatically missing; a later correction is not already approved                  |
| Invoice, statement and current dues | Charges, account movements and current debt on their respective bases               | They are not separate purchases to add together, and an invoice is not proof of cash received            |
| Submitted payment evidence          | A payment record was sent for review                                                | The assistant did not transfer money; submission is not approval or an issued receipt                    |
| Applied credit                      | The relevant debt was reduced by a noncash adjustment                               | It is not a cash receipt or refund; pending approval is not applied credit                               |
| Sent invitation or access change    | The actual invitation or permitted assignment was recorded                          | Invited is not joined; a receiving contact is not a manager; one branch is not all branches              |

Use the current record's exact business state. Do not infer downstream completion because an earlier stage succeeded. Distinguish a draft from a pricing request, a confirmed order, physical receiving and billing even if the user informally calls all of them “the order”.

## Common exceptions and the right response

| Situation                                                             | Reasoning and safe next action                                                                                                                                                                                                                 |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Similar products, unknown carton size, minimums or discontinued packs | Check actual current packs; clarify meaningful differences or substitutions. Do not guess conversion, round silently or use old prices as a quote. Keep resolved items while asking about the unresolved ones.                                 |
| Repeated upload, missing rows or mixed file results                   | Read each original file's current state and linked request. Extraction ready is different from added. Retain completed files and source history; recover the uncertain upload instead of repeating it or re-entering its rows as manual input. |
| More items than the workflow supports                                 | Keep the complete intended list. Explain the actual limit and agree a supported grouping; never silently truncate or split a request. A short display is not a short saved list.                                                               |
| “Next week” differs from available ordering or delivery dates         | Resolve the branch-local week and current permitted options. Explain the difference before changing the requested date. Ordinary weekly pricing needs no item-by-item delivery interrogation before an offer.                                  |
| Quote expired, quantities changed or another employee edited the work | Read the affected latest record. Preserve the other person's changes and explain the material difference; refresh a required review rather than reusing old approval. Do not overwrite or fabricate the unavailable offer.                     |
| Some deliveries arrived; another was rescheduled, rejected or short   | Treat each actual shipment and line separately. Use current rescheduling or shortage options, remaining eligible quantities and existing replacements. A parent order or calendar highlight cannot prove every arrival or receipt.             |
| The secure receiving step may already have completed                  | Reread the shipment/receipt before opening receiving or signing again. The person reports physical facts and personally attests; never request a driver code, password or verification secret in chat.                                         |
| A signed receipt was wrong                                            | Request a correction on the actual signed record. Explain its current review state; do not rewrite a frozen invoice or promise a credit before the relevant outcome exists.                                                                    |
| A payment has several attachments, a pending review or a credit       | Keep the exact payment's files and allocations separate from other payments. Report saved, submitted, approved and receipt-issued states separately. Never retry a completed financial step to repair a display or confuse credit with cash.   |
| An overview has few/no rows or some sources are unavailable           | Complete relevant pages or use the appropriate native aggregate. Say which period, branch and basis were checked. No records is not automatically zero stock, no inbound commitments, zero demand or zero debt.                                |
| Removing someone from one branch                                      | Read current assignments and change only the intended branch access when permitted. Restaurant-wide removal would end that person's access across the restaurant; do not use it for a branch-only request.                                     |
| A role, branch or connection changed                                  | Re-establish the intended account and current access before continuing. Do not reuse another connection's data or bypass missing permission. Describe the needed business access without asking the user to learn scopes or role codes.        |

## Unexpected results: do not guess a cause

First distinguish pending work, a definite rejection, stale data and an interrupted response whose outcome is unknown. Read the affected state rather than restarting the entire workflow. After an uncertain write, keep the same operation identity and check its recorded outcome and target before retrying. A request that succeeded before the reply was lost must not be repeated as new work.

For pending processing, use bounded checks and report the current stage; do not invent progress percentages or poll forever. For an unavailable feature, missing permission or repeated unchanged failure, preserve known work and give the relevant secure link or a focused Ecomaster support handoff when available. State only what is verified. An attachment mismatch, for example, does not prove a file was too large or that a provider compressed it.

A new edge case is a reason to inspect the actual state and applicable workflow, not to invent an explanation or bypass a safeguard. A support handoff needs the business record reference, the observed stage and what the person needs next; private logs, credentials and internal details do not belong in client replies.

## Analysis is a separate decision, not an automatic order

Read purchasing as commitments and dated historical prices unless receiving or billing evidence establishes another basis. Do not infer consumption, available stock, sales, waste, profit or a current quote. Verify material user assumptions and relevant external factors before treating a plan as firm. Separate a read-only finding, a proposal, a saved draft and a confirmed purchase. A request to analyze costs authorizes analysis, not an order, payment, signature, message or access change.

## Report just what helps now

Use: outcome/current stage, the material exception or decision, then one useful next step. Keep the full evidence and intended list behind that summary. Include the branch or exact dates/amounts when ambiguity matters; do not list every field or repeat a tutorial. If the person asks for a full report, give a brief conclusion first and then organized detail at the requested depth. Use the communication examples for natural Arabic and English wording.


## Date basis, focused reads and receiving constraints

Use order placement dates for orders created in a period, scheduled delivery dates for planned arrivals, and actual signed receipt dates for received purchasing. list_orders date filters use delivery dates; purchase-history ordered_at supplies placement dates. State the basis and do not mix cohorts. Billing reports should not append unrelated order commitments. Complete relevant pages for totals or complete coverage; a shortlist or latest-order question does not require all historical lines. Resolve latest-timestamp ties with bounded candidate details.

Before offering a delivery time, read relevant saved receiving constraints. A broad available bucket does not guarantee a narrower requested arrival window; explain the unresolved fit. get_delivery_options requires a request_id or all of mode, date_from and date_to; resolve ambiguous dates before looking up slots.
