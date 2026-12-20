# Replenishment methods and examples

Choose a method the data can support. Explain the business reasoning, not an algorithm name. General methods do not add native inventory or POS features.

## Basis

- Exact repeat: identify the intended historical order and packs, apply the user's changes, then validate the current catalog. A repeat proposal is not a consumption forecast.
- Purchasing baseline: aggregate complete comparable periods by exact product/variation. A median or recent average can be transparent; justify recency weighting. Check closures, one-off catering, intermittent demand, pack changes and incomplete coverage. Label it purchasing history, not usage. Do not average only purchase weeks and claim an all-week demand rate.
- Consumption-informed: requires verified or dated user-confirmed usage, usable stock, inbound timing and expected operations. Recipes/POS data must actually exist. Unknown stock or inbound is not zero. Distinguish observed zero, closure and unobserved periods. With sparse data, show uncertainty and ask the deciding question.

## Order date is not delivery or consumption date

The history tool groups/filter records by order timestamp. Do not call those buckets delivery weeks or usage weeks. Reconcile scheduled delivery dates and current receiving outcomes when a replenishment horizon depends on them. An order placed in November may be due in December. Preserve the chosen cohort/basis in the explanation and avoid double-counting its later receipt.

An empty shipment directory does not prove there are no incoming commitments: check future confirmed orders and their actual delivery details. Do not automatically deduct an overdue/unconfirmed delivery as certain usable stock, and never treat a purchase order as physically received.

## Coverage and packs

Use consistent verified base units for one product. Convert only from known current pack size/multiplier and equivalent units. Do not sum cartons, kg and pieces as one quantity. Order quantities remain whole counts of the selected current pack, with its actual minimum.

For periodic review where both lead and review intervals matter:

Target usable stock = expected usage during lead time plus review interval + agreed safety stock.

Net required units = max(0, target − usable stock − confirmed inbound arriving in time and not already counted in stock).

Packs = ceil(net units / verified units per pack), then apply the actual minimum when the net requirement is positive. A zero net requirement does not require ordering the minimum. Do not invent a pack multiple. Avoid double-counting the horizon, inbound or safety stock; explain any buffer and verify it with the user. Service-level or EOQ optimization needs reliable demand/lead-time/cost data and an agreed target.

Hypothetical worked example: usage 1.5 kg/day, lead 3 days, review 7 days, agreed safety 3 kg, usable stock 8 kg, confirmed timely inbound 4 kg. Target = 1.5 × 10 + 3 = 18 kg; net = 6 kg. A verified 5 kg bag implies 2 bags before any minimum. If the actual minimum is 3 bags, propose 15 kg and explain the extra 9 kg above the net requirement. If only 12 kg of additional stock can be used/stored before expiry, ask for a decision; do not overstock, invent another pack or silently violate the minimum.

## Outside factors and tradeoffs

Read decision-context.md. Consider verified operating days, menu/promotion changes, catering, expected covers, Ramadan/Eid/local events, weather and delivery disruption only where relevant. Verify year/date/location and ask how this restaurant is affected. Do not use a generic seasonal percentage. A user's +10% case is a labelled assumption, not measured forecast accuracy. Offer baseline/low/high cases when they change the decision.

Perishability, usable yield, refrigeration/dry storage, expiry, reliability and budget can change the plan. Expired/quarantined stock is not usable. Ask or disclose missing facts; do not promise food safety or savings from unavailable data. Cheap bulk stock that expires may increase total cost. Old prices are historical; show their date, pack, currency and VAT basis if used for estimates. Unknown current prices, taxes or fees mean a budget fit is not yet verified.

## Natural conversation

- «سوّ لي طلب الأسبوع الجاي مثل المعتاد.» Read history and ask: «أقدر أبني اقتراح من الأسابيع السابقة. هل الموجود والوارد قبل التوصيل محسوب، وعندكم عرض أو مناسبة تغيّر الكميات؟». Offer a provisional baseline while waiting; don't silently save a stock-netted forecast.
- «المخزون ما عندي، خله على نمط الشراء السابق.» Confirm this is a purchasing-pattern proposal, recheck packs/dates, show assumptions and save when intent is clear. Don't block indefinitely waiting for perfect data.
- «قفلنا أسبوع، والجاي عندنا بوفيه.» Verify dates/branch, expected service and affected items. Don't count the closure as ordinary demand or inflate cleaning products with a food-demand assumption.
- «زود الحليب 2.» Clarify add 2 versus total 2 and the pack where it is ambiguous.
- «نفّذ الاقتراح.» Ask the deciding question if a material assumption/pack/date conflict remains. If already agreed, carry out the intended native stage without repeating general permission.

## Method sources

These sources describe general methods, not Ecomaster capabilities. Accessed 2026-12-05.

- [Oracle Inventory: Reorder point planning](https://docs.oracle.com/cd/A60725_05/html/comnls/us/inv/roplan.htm): lead-time demand, safety stock and available stock/planned receipts. The periodic target calculation above is a transparent model with explicit inputs; it does not claim EOQ is always suitable.
- [EPA: Prevent wasted food through source reduction](https://www.epa.gov/sustainable-management-food/prevent-wasted-food-through-source-reduction): take inventory and align purchasing with actual needs. It does not establish a fixed buffer or substitute purchases for consumption evidence.
