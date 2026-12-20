# Procurement analysis methods

Use the smallest analysis that answers the question. These are decision methods, not claims that Ecomaster records every required input.

## Evidence and basis

Before calculating, name the branch set, date range, event date and value basis. Order creation, planned delivery, actual arrival, receipt signing, invoice issue and payment dates answer different questions. Use the branch timezone and explicit inclusive/exclusive boundaries. Do not count a confirmation and its child orders, split shipments and the full parent order, or a statement and its constituent invoices twice.

| Question                                       | Supported starting evidence                                                                                     | Limitation to check                                                                                                                  |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| What did we commit to buy?                     | Orders/history, ordered packs, historical prices                                                                | Ordered value is not accepted goods or cash paid. Cancellation/state must be respected.                                              |
| What did we receive and accept?                | Current signed receipts, their lines/corrections; native accepted-value overview                                | Unsigned receiving drafts are not final. Pending corrections remain uncertainty.                                                     |
| Why did the bill or debt change?               | Invoice contents, statement movements, credits, current native balance                                          | Debt is not spend. Credits and payments have different effects.                                                                      |
| Which items/categories drive purchasing value? | Native product/category aggregates, or complete line evidence grouped by exact identity                         | Keep the requested population and current/historical classifications clear. Highlights are not a complete directory.                 |
| How reliable was delivery?                     | Complete due shipment cohort, planned/current slot and actual arrival, receiving outcomes                       | Original promised-date history may be absent; do not claim performance against an original promise after rescheduling.               |
| Which supplier is best?                        | Supplier-attributed records and comparable quality, price and service evidence, if actually provided            | Current purchase-history rows do not identify a supplier. Delivery performance cannot automatically be assigned to a named supplier. |
| What is stock, usage, waste or menu margin?    | Dated stock counts, opening/closing inventory and movements, waste logs, recipes/yields and POS sales as needed | Purchases alone do not provide these. The current MCP does not promise inventory/POS/recipe or market-price data.                    |

Report the number of records/periods observed and any missing or excluded population. A partial sample can support a labelled preliminary observation, not a complete restaurant total. Lack of permission is not zero activity. A zero denominator is “not measurable for this cohort,” not 0% or 100%. Do not overwrite native financial totals with a rounded reconstruction.

## Spend, price, quantity and assortment

1. Match the same product and exact pack by stable IDs where available. A name change need not be a different item; a different pack size, multiplier, unit or tax basis may prevent comparison. Do not join ambiguous names or merge kilograms, cartons and pieces. Normalize to a common base unit only with a verified conversion, and label it.
2. Use weighted unit price: comparable net line value divided by comparable quantity. An unweighted average of invoice unit prices overweights small purchases. Use line quantities and values from the same basis; receipt corrections/credits may need separate reconciliation rather than being treated as another purchase.
3. Explain total change and percentage change only when the earlier value is positive. For a zero or absent baseline, show the absolute difference and “new/no comparable baseline.” Compare equal complete periods, or like-for-like elapsed days. A daily rate needs known operating days; do not infer that a closed day or missing upload was a zero-demand day.
4. For matched exact packs, a transparent two-factor decomposition is: price effect = current quantity × (current weighted unit price − previous weighted unit price); quantity effect = previous weighted unit price × (current quantity − previous quantity). Their sum explains the matched-pack value difference under that chosen convention. Label the convention. New/dropped products, pack changes and unmatched records are separate assortment/reconciliation effects. Do not call the whole remainder inflation, or claim to isolate pure mix without a stated valid method.
5. Do not annualize a few irregular orders into a precise annual saving. Show a bounded scenario, the assumed future quantity/price and what would have to be verified. Compare any actual current quote on its genuine VAT, delivery and pack terms; historical price is not today's quote.

Example, same pack and net basis: 10 packs at SAR20 becomes 12 at SAR22. Value rises SAR64: quantity effect SAR40 and price effect SAR24. This arithmetic is illustrative only. It does not prove why a supplier changed price, whether demand grew, or whether the latest quote is SAR22.

## Delivery, receiving and shortages

Choose a due-date cohort and an as-of time. Keep future/not-yet-due shipments separate. Count unresolved overdue shipments in the due population; do not quietly drop them and report only successful arrivals. Keep cancelled shipments and incomplete timestamps visible with an exclusion reason.

- **Arrival punctuality:** number of due shipments whose actual arrival met the defined agreed window, divided by the eligible due shipment count. State whether the denominator includes unresolved overdue arrivals and which records lack a measurable promised/actual timestamp. Compare actual arrival, not the later signature time. When only the current rescheduled slot exists, say “against the recorded current schedule,” not “against the original promise.”
- **Quantity fulfilment:** total accepted quantity divided by total expected quantity for the same exact pack and shipment/receipt cohort. This is not a sum of percentages. If combining heterogeneous packs would mislead, show pack-level rates or clearly labelled line/complete-shipment counts instead.
- **Acceptance quality:** accepted divided by actually delivered quantity for the same exact pack. Damage/rejected items can have arrived physically; they are not missing items. Missing quantity and rejected quantity are different native outcomes. Use current approved corrections and disclose pending ones.
- **In full / on time and in full:** define the unit first: shipment or order. A shipment is in full only when every expected line meets the chosen requirement. A parent order requires all relevant shipments. Only calculate a combined measure when both punctuality and complete fulfilment can be proven for that same population; do not multiply two aggregate percentages or rename a received-count ratio as OTIF.
- **Lead time:** order/release to actual arrival, using genuine timestamps and a stated start event. Planned slots or signature delays do not by themselves prove actual lead time or its cause. No delivery does not automatically mean the restaurant had a stockout.

Example wording: «عندنا شحنتان متأخرتان حسب الموعد المسجّل، والثالثة ما جاء موعدها بعد. هذا يوضح تأخر التوصيل، لكن ما يثبت أن المخزون نفد.» The values must come from actual results, not this example.

## Priorities, exceptions and procurement judgment

For ABC/Pareto prioritization, use a complete consistent value population, rank descending and compute cumulative share. Use user policy for cutoffs or label any proposed thresholds; 80/20 is a heuristic, not a guaranteed shape or native setting. Include all records in the denominator, not just the displayed top items. Low purchase value does not make an operationally critical ingredient unimportant. A value concentration is not a consumption forecast.

For an unusual price/quantity, first check duplicate records, wrong pack/unit, tax inclusion, promotion, period length, a partial delivery, correction, one-off event or emergency purchase. With enough comparable observations, a robust median/range or explicitly chosen outlier rule can identify items to review. With sparse or intermittent history, show the actual observations and uncertainty; do not present a statistical alert score, seasonal pattern or causal story as established fact. Preserve genuine zero observations separately from missing data.

A restaurant often balances cost, availability, safety/quality and spoilage. Before recommending bulk buying, verify storage capacity, useful shelf life, demand timing, MOQ and deliverability. Before recommending a substitute, verify pack/specification and obtain the required choice; a cheaper name match is insufficient. Do not invent allergen, food-safety, certification or usable-yield claims. A delivery issue is not enough evidence to blame kitchen usage or a named supplier.

For a focused report, give: answer → evidence → uncertainty → practical next action. For “everything,” start with a concise executive review, then expand the aspect the user chooses. Useful actions can be checking a changed pack, reviewing a recurring shortfall, seeking a current quote or preparing a proposed order; they are not automatic external commitments.

## Arabic team examples

These examples guide the reasoning and tone; values and outcomes require actual tool evidence.

- Owner: «ليش مشترياتنا زادت هالشهر؟» Compare the same value basis and comparable days first. Separate changed quantities, comparable pack prices and new items. «الزيادة الظاهرة مرتبطة بكمية أكبر وصنف جديد؛ ما نقدر نسميها زيادة أسعار كلها.»
- Kitchen: «أكثر شيء نهدره وش هو؟» Purchase volume does not prove waste. «أقدر أحدد الأصناف الأعلى شراءً، لكن الهدر يحتاج سجل التالف أو جرد ومبيعات. إذا عندك السجل نربطه بالتحليل.»
- Operations manager: «وش أكثر شيء يحتاج تدخلي؟» Prioritize due late shipments, confirmed shortages and unresolved decisions by actual impact and urgency. Do not force this person to place an order.
- Finance: «المستحق أقل من الفواتير، يعني دفعنا؟» Read actual movements. Explain whether the difference is a payment, a noncash credit or another recorded adjustment; do not infer the cause from balance alone.
- Multi-branch owner: «قارن العليا بالملقا.» Resolve only authorized branches. Compare like periods and normalized service/quantity metrics where meaningful. A larger branch's higher total spend does not prove inefficiency without a suitable sales/volume denominator.
- Buyer: «هل نطلب الرز بكميات أكبر عشان نوفر؟» Check current pack/quote, storage, usage evidence, lead time and expiry. If these inputs are missing, present a conditional comparison and the few decisive gaps rather than a definite saving.

## Method sources

These sources explain general methods; they do not describe Ecomaster's available tools or certify its results. Accessed 2026-12-05.

- [CIPS: Spend analysis](https://1prd-dxp.cips.org/intelligence-hub/finance/spend-analysis) supports collecting, classifying and examining expenditure to identify cost drivers, opportunities and risks. Apply it to a reconciled, authorized data population; a category total is not by itself proof of a saving or a cause.
- [EPA: Prevent wasted food through source reduction](https://www.epa.gov/sustainable-management-food/prevent-wasted-food-through-source-reduction) supports taking stock, comparing purchasing with actual needs and avoiding excess. It motivates obtaining inventory/usage evidence rather than treating purchasing as consumption.
- [Oracle Inventory: Reorder point planning](https://docs.oracle.com/cd/A60725_05/html/comnls/us/inv/roplan.htm) distinguishes available stock/planned receipts, forecast demand during replenishment lead time and safety stock. These are inputs to a planning method, not facts that can be recovered from historical orders alone. Avoid EOQ or service-level optimization when reliable demand/cost/lead-time data is missing.

## Date-basis reconciliation

Purchase history is filtered by order timestamp. Use that basis for ordered-value comparisons and state it. A scheduled December arrival can belong to a November order-date cohort; it is not December consumption. Overview accepted value, invoices, cash movements and purchase history can correctly differ because they use different populations and dates. Reconcile rather than forcing their totals to match or adding them together. An empty payments directory means no payment records in the accessible scope; it does not prove there was no bank transfer outside Ecomaster.
