---
name: own-health-insurance-search
description: "Dec 2026: Yuvraj applied for Niva Bupa ReAssure 3.0 Black, unlimited, for himself (nr-axSpA); application 810007664836 under manual underwriting review; old 10 lakh application 810007664610 to be cancelled and refunded"
metadata:
  node_type: memory
  type: project
  originSessionId: 680749ce-ad64-4a73-87de-4f2fdf48205b
  modified: 2026-12-28T08:56:35.755Z
---

Started 2026-12-23. Individual policy for Yuvraj, separate from the family floater in [[family-health-insurance-search]]. Diagnosis he stated: non-radiographic axial spondyloarthritis (nr-axSpA), HLA-B27 positive, diagnosed 2018, no fusion, no hospital admission, no uveitis. Medicines: Saaz 1000 mg twice a day, Folitrax and Folvite weekly (exact strength not given). He excludes HDFC ERGO and Aditya Birla for himself too.

Status on 2026-12-23:
- New application 810007664836: Niva Bupa ReAssure 3.0, variant code Titanium / Variant_205 (the website's "Black"), sum insured Unlimited, premium Rs 13,174 after a 5% helpline discount, add-ons Claim Safeguard+, PED wait 1 year, specific disease wait 1 year. Medical disclosure "autoimmune disorder" ticked; result "Will undergo manual review". Final declaration submitted; an OTP step followed that he must complete.
- Old application 810007664610 (Rs 9,748, sum insured Rs 10 lakh) was my mistake: I assumed Unlimited was selected on the quote page and did not check. He is emailing Niva Bupa to cancel and refund it. Do not confirm it.
- Nominee entered: his father, DOB entered as 10 July 1973 (he wrote "10/7/1973" and did not confirm the day-month order).
- Medicines are not on the form (it did not ask). He must state them on the underwriting call.

Update 2026-12-28: he took the underwriting call around 25 Dec. Status of 810007664836 on 26 Dec 2026: "Counter Offer Released" (a premium loading offer with a choice between day-1 cover for the disclosed illness and serving the waiting periods). Terms not yet read; the offer page needs his OTP. Status lookup: rules.nivabupa.com/customer-service, "Application Status", by application number and date of birth. Offer page: transactions.nivabupa.com/services/Pages/counterofferloading.aspx.

**Why:** Only Niva Bupa had published evidence (Ditto RA article, Dec 2026) of accepting inflammatory arthritis without co-pay. Fallbacks: Acko Platinum, then Star Super Star.

**How to apply:** On Niva Bupa's quote page the default sum insured is 10 Lacs, not the first listed option; read the selected state from a screenshot, or from the `/api/getInitData` response (`sumInsured`, `variant`, `addOnsArray`). The medical questionnaire opens in a popup the browser tools can read but not operate; he must click in it. PAN, captcha, OTP, bank details and payment are his to enter. Reddit is blocked for search and browser tools. Policy wording facts: personal waiting period up to 48 months and loading up to 100% per condition are the underwriting outcomes to expect; 30-day free look after issuance.
