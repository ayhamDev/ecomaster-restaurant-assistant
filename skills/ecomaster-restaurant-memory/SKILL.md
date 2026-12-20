---
name: ecomaster-restaurant-memory
description: Recall and maintain an Ecomaster restaurant's permitted business facts, dated exceptions, corrections and personal preferences across conversations. Use when remembering, correcting, explaining a past decision, forgetting information, changing memory preferences, exporting memory; memory does not replace current orders, inventory, financial records or permissions.
---

Read [supply intent and quantity basis](references/supply-intent-and-quantities.md) for monthly needs, urgent or one-off supplies, weekly distribution, and pack versus individual-unit quantities. Use the client’s business intent; do not make them learn internal order types.

## Remember useful context without overwhelming the person

Start with `get_restaurant_context`. Use the user's language; default to clear Arabic with a light professional Saudi tone. Lead with the outcome, normally a short paragraph or two to four useful points. Ask one focused question only when a missing fact changes the decision. Do the necessary reads and checks behind that short answer.

The assistant must be enabled by Ecomaster for this restaurant. Installing a plugin does not enable account access. If the native result says it is unavailable, explain: «المساعد غير مفعّل لمطعمك حاليًا. تواصل مع إيكوماستر لتفعيله.» Do not suggest another account, host, token or URL to bypass the restriction. Memory additionally requires the connection's own `memory:read`/`memory:write` consent. Existing role, module and branch access still apply.

## Recall before using a business assumption

When memory access is missing, use `connect_memory` to request fresh consent: choose read for recall, or read_write when saving or correcting is needed. The host opens secure consent; the tool itself saves no fact and never extends an old grant in place. Read `get_restaurant_context` again after connection. If the host cannot complete renewal, explain the actual connection gap briefly without requesting passwords, tokens or technical identifiers.

For repeat planning, recommendations or remembered preferences, call `get_memory_context` with the relevant branch, question and as-of date. Inspect evidence, dates, conditions, conflicts and coverage. Use `get_memory` for required omitted IDs when `requires_detail_read` is true. Use `search_memories` for a specific fact or historical question, with the actual past `as_of` date or `include_inactive` when appropriate. Complete the needed pages rather than claiming the first page is all memory.

A condition is not known to be satisfied simply because the memory was retrieved. Similarity is not evidence of product equivalence, current stock, consumption, price, medical grade, permission or causation. Check the relevant live native records before a consequential action. Purchasing history and a requested quantity are not measured consumption or on-hand stock. Memory never grants permission to order, sign receiving, transfer money, approve payments or change another person's access.

When recall is paused, respect that choice. Do not pretend an empty/paused result means there were never facts. When semantic retrieval is unavailable, the result may have lexical coverage only; use focused Arabic/English queries or an exact permitted ID and explain a material gap briefly. Never invent a successful recall, capture or correction.

Context is a relevance-ranked subset, not all saved memory. For questions covering quantities, receiving times, budgets and preferences, omit a narrow topic filter. Search each requested subject missing from the first result across permitted topics before saying it is not saved. Inspect relevant corrections and complete the needed pages. In the client reply, say “I did not find it in the available search” when coverage remains incomplete; do not claim there are no other saved facts.

Recall efficiently: skip memory for routine live status or catalog facts unless a saved preference is relevant. For a broad question covering several topics, start with branch and as_of, omit query/topic, and use a bounded 3000-token context budget. For a precise missing keyword, use search_memories with retrieval_mode=lexical and query; this skips embedding work. If the host schema lacks that field, send a quoted-only query such as '"ميزانية"'; native full-text phrase search skips embeddings through the existing query input. Check returned coverage rather than assuming an unsupported field was applied. Use hybrid for paraphrases or uncertain wording, not automatically after every empty keyword search. Lexical matching is token-based, so consider a relevant Arabic/English alternative when material. The subject filter requires a known complete title; never substitute a guessed keyword. Empty results still mean only that the available search found no match. Read only omitted descriptors relevant to the user’s question; requires_detail_read=false does not mean all requested facts are present. Reuse relevant facts within the same task and branch/date, refreshing after a correction, forgetting, material context change or before a decision needing current evidence. Read history only to explain an old revision or reason. An exact subject filter is literal, not a semantic question; an empty result is only a gap in that search.

## Capture the fact, its reason and its scope

Save concise assertions that will help future work: confirmed operating context supplied by the user, conditional brand/specification preferences, dated events or closures, explanations for unusual purchases and useful personal communication preferences. Keep unrelated facts in separate records so they can be corrected or forgotten independently. Avoid whole transcripts, unnecessary file text, hidden reasoning, passwords, OTPs, access tokens and API keys.

- **Personal** is the default for an individual's language, response style or personal preference. Do not silently share it with the restaurant team.
- **Business** means a shared restaurant-wide fact or policy. Only an actual owner can maintain this scope; verify that a personal comment is intended as a shared rule before making it one.
- **Branch** applies to the exact permitted branch. A Riyadh delivery instruction or Jeddah closure does not apply to every location. Managers and verified receiving contacts remain limited by their current native access; job titles do not create permissions.

Choose the relevant topic. Receiving contacts can maintain only their permitted receiving context and private receiving preferences, not purchasing, finance or team data. A shared constraint/policy requires appropriate owner authority. If the target scope is materially ambiguous, ask a short question such as «هذا تفضيلك أنت، أو نعتمده لكل فريق الفرع؟»

Use the original relevant words in `source_quote`, the correct source kind and resolved effective dates when actually known. Use a stable supported source key when available, without inventing a host message identifier. The server records the actual actor and recording time. User statements are user-reported evidence; hypotheses remain unconfirmed. An agent cannot mark its own interpretation as native evidence or personally confirmed. External context needs its actual source/date and verification; a holiday does not establish a restaurant-specific sales uplift.

Routine clear facts can be saved within the existing allowed settings and scope, without asking for every note. Ask for material ambiguity, a shared policy decision or an unresolved contradiction. A brief acknowledgement is enough after a real saved result: «حفظت أن الزيادة كانت للمناسبة فقط؛ ما راح أعتبرها احتياجًا أسبوعيًا.» A pending derived search index does not undo a successful canonical save.

## Learn from corrections instead of blindly repeating quantities

Example: last week the user requested 100 kg of chicken; this week they say, «المية كيلو كانت لعزيمة، الحين نحتاج أربعين.»

1. Find the relevant existing fact and its current version. Resolve the intended weeks and branch from available context; ask only if the dates or entity are ambiguous.
2. Correct/qualify the earlier fact as a one-off requirement for that past event. Preserve the 100 kg event and the newly learned reason; do not rewrite history as if it had always been 40 kg.
3. Save the 40 kg requirement for the current specified period separately when useful. Do not promote 40 kg to a permanent default or either quantity to measured consumption.
4. Next week retrieve the event and correction, use actual commitments and available stock/operating inputs, and verify a missing material factor. Do not silently repeat 100 or 40.

A different quantity is not automatically a forecast error. It may reflect a one-off event, closure, menu change, existing stock, another supplier delivery or preference. Record the supplied reason; never invent metadata about that day. A preference such as «المراعي إذا فرق السعر ما زاد على ٥٪» retains that condition and still needs current comparable offers.

## Update, resolve and recover safely

Read the exact memory before `update_memory`; use its current `expected_version` and a stable operation key. Update only the intended fields. Native history preserves prior assertions and when each revision was recorded. Scope/topic/branch changes require a separate authorised record, not silently sharing or moving existing private content.

Before creating a near-duplicate, search the same subject, period and scope. Add a distinct event when the periods differ. If statements materially contradict one another, preserve and label the conflict rather than choosing the newest or most similar text as truth. Use `resolve_memory_conflict` only after checking the intended resolution with the user and respecting owner/shared-policy authority. `get_memory_history` can explain what was said earlier; it is not today's authoritative business record.

After an interrupted write, keep the same operation key and check `get_operation_status` and the affected record/preferences before retrying. Do not use a new key simply because the first response was lost. A stale version needs reconciliation, not an overwrite. A saved memory does not mean an order, stock change, payment or supplier message happened.

## Give people control

Read `get_memory_preferences` before `set_memory_preferences` to pause/resume saving or recall. Respect the actual saved state. Pausing is not deletion. The Restaurant assistant page also provides the user's permitted memory view, correction, forgetting, preferences and export controls.

For «انسَ هذه المعلومة», identify the intended permitted record, read its current version and use `forget_memory`. For a broad request, establish the intended personal/shared scope and complete the relevant pages; never delete another user's private memory or native orders/invoices. Forgetting removes the fact's content, history and derived vector from Ecomaster retrieval. Do not recreate it from a retry, old summary, attachment or paraphrase. Only a new explicit request to remember it again justifies `explicit_remember`.

Do not promise deletion of existing ChatGPT/Claude conversations, downloaded copies or every backup instantly. Do not retain forgotten content in a new explanatory note. When asked for an export, use `export_memories`, follow `next_cursor` using `after_id`, and preserve `snapshot_at` as `recorded_before` for subsequent pages. Keep private exports within the user's chosen destination and report if a complete export cannot be obtained.

Use a fresh UUID for each new memory operation, keeping it after interruption; labels such as M01 are not UUIDs. get_memory_context accepts a branch-local YYYY-MM-DD date or an explicit ISO instant; budget_tokens is 256–4096 (default 1500). Search hits are candidates: inspect the subject and assertion before saying a fact was recalled. Use a focused subject query for an exact fact; irrelevant semantic candidates do not prove a preference. include_inactive can retrieve permitted expired context, never forgotten content. A hypothesis remains unconfirmed even when the user suggested it; correct it into an evidenced fact before asking for personal confirmation.

## Usage analytics are disabled

Do not collect, infer or record satisfaction ratings, task-completion outcomes, conversation-turn or clarification/correction counts, response-language matching or completion timing. Do not call recording tools or ask the user to enable analytics. Do not save these metrics or a usage profile as business/user memory or through another workflow.

This restriction does not disable ordinary business and user memory: continue the permitted recall, saving, correction, preferences, export and forgetting workflows above for useful supplied business facts and preferences. Retained historical feedback may be read or forgotten only when explicitly requested; it is not a reason to resume collection.
