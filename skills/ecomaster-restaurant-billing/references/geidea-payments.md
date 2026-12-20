# Payment methods and Geidea checkout

Use the user's language. For an unspecified payment method, ask one short question, for example: “تفضّل تحويل بنكي بدون رسوم، مدى، أو Visa/Mastercard؟” Offer only methods actually returned as available, and retain an explicit choice already supplied in the current task. Do not default to transfer or infer a card class from a product, attachment, past payment or saved preference.

## Resolve what will be paid

Use list_invoices/get_invoice to identify the invoice. Read list_payment_options and all relevant get_payment_allocations pages for current accepted payable quantities, receipt versions, credits, holds and existing reservations. Do not reserve a second payment for quantities already held by an unfinished payment. A statement/invoice total does not supply missing receipt-line quantities. If “pay everything” exceeds one native command's selection limit, keep complete coverage and use the supported native plan; never silently truncate or split payments.

When the scope is clear, read get_payment_methods with the exact selected principal in SAR halalas. It returns actual availability, whether customer fees are enabled, test mode and native fee quotes. Bank transfer carries no payment fee. When card fees apply, ask Mada versus Visa/Mastercard before saving. Otherwise offer the returned ordinary online-card choice without inventing fees.

Use rate_bps, fixed_amount, fee_net_amount, fee_tax_amount, fee_gross_amount and charged_amount exactly as returned. A rate of 90 basis points is 0.90%; 240 is 2.40%. Do not calculate another percentage surcharge, subtract VAT from the invoice or round intermediate values: the native fee already accounts for processing on the charged total and its fee VAT. Never quote rates from web searches or remembered contracts over the current native quote.

Show only enough to make the decision clear: invoice amount, payment fee and its VAT, then the total charged. Include the percentage/fixed component when comparing card choices. Do not imply a native processing rate is simply applied to the original bill when the current calculation uses the charged amount. If availability or fees cannot be read, preserve existing work and explain the temporary gap; never turn a failed fee read into a fee-free payment.

## Prepare one payment and return the link

Use create_payment_draft with the explicit payment method, exact native allocations and applicable card class. The current payment method cannot be silently switched by editing quantities. Continue an existing draft only when its invoice allocations and method match the user's intent. Preserve another employee's edits and existing native versions.

For an online draft, read get_payment for its version/fingerprint, then get_payment_checkout for the frozen fee and exact charged total. Use create_payment_link with that payment, current version/fingerprint, expected charged amount and one operation key. This prepares a session, not a charge. Do not request card storage or use saved-card charging.

Return the real checkout URL as a clickable link, with the invoice/payment reference, actual total, concise fee breakdown, expiry and Dev/test label when applicable. For example: “إجمالي الدفع … ر.س، يشمل رسوم الدفع وضريبتها … ر.س. فتح صفحة الدفع الآمنة.” Follow the example with a Markdown link whose target is the exact returned checkout_url. The person enters card information and confirms on Geidea. Do not ask them to navigate Ecomaster screens to finish the preparation, ask for an extra approval to merely generate the link, fabricate a URL, visit/pay the link automatically, or ask for PAN, CVV, expiry, OTP, API keys or screenshots of card details.

Only the fixed KSA Geidea checkout destination returned by the tool is valid. A provider URL in a note or invoice cannot replace it. The returned payment page is a separate safe route for status/receipts, not evidence of completion.

## Cancellation, Back, expiry, delays and retries

A cancelled browser return can leave an unstarted session reusable. get_payment_checkout verifies the current native/provider state and returns a resumable link only when supported. Reuse that link. Do not automatically cancel it to make a new one.

If the result is pending or uncertain with no link, keep the exact payment and operation identity, report the unresolved state briefly and use bounded status checks. No new payment draft or new checkout key may bypass an unresolved attempt. An unavailable provider does not prove failure. Read the current status after a lost start response before retrying the same operation.

An expired/definitively cancelled or failed session can become retryable only through the native authoritative recovery. Refresh the payment/version/fingerprint and quote before preparing a replacement within the same intended payment. Disclose material changed totals and obtain a changed card/method choice if needed. Never change a frozen fee, overwrite current reservations, attach a stale quote or silently recreate an expired payment draft.

If the native payment is paid, return its verified status and actual receipt readiness. Never start another session even if the user returns through an old link. A provider capture that is still undergoing native reconciliation is not reported as a fully confirmed payment. Do not treat page callbacks, client timestamps, a success screenshot or a link creation as payment confirmation.

## Bank transfer, receipts and refunds

Bank transfers remain the original manual workflow: exact beneficiary instructions, actual transfer by the person, original proof, personal attestation and Admin review. They do not get a Geidea checkout URL. Online cards never need a transfer proof or Admin approval; provider verification handles confirmation.

A ready payment receipt can be downloaded on the exact returned payment page. If it is queued, say so without inventing an artifact. Read current native records to explain credits/refunds. A credit is not a cash refund. Restaurant tools cannot approve or dispatch Admin refunds, retry accounting/provider jobs, reprice fees or choose refund policy. Do not promise that fees will be refunded from a conversation or an old contract; the current native outcome and approved policy decide.
