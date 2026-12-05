# Go-Around Health Advisory

Jerry Ji builds practical tools for family physicians and clinics in Nova Scotia.

[Go-Around Health Advisory Limited](https://go-around.ca) is an independent Nova Scotia company based in Halifax. It helps physicians and clinic teams make practice work more manageable: operations, workload and patient access, and regulatory risk. It is not affiliated with TELUS Health, MSI, Nova Scotia Health or the Department of Health and Wellness.

## Go-Around LFM Tracker

A Chrome extension for Nova Scotia family physicians on the Longitudinal Family Medicine (LFM) payment model who use MedAccess (TELUS Health). It is publicly listed on the Chrome Web Store as **Go-Around LFM Tracker**.

**Install.** [Add to Chrome](https://chromewebstore.google.com/detail/go-around-lfm-tracker/ijapgmjhbjgmdpkhffoofnkglnhegclp)

The Department of Health and Wellness quarterly report shows how a quarter went after it has ended. The tracker records hours and estimates service encounters while the physician works, and sets them against the contract so there is time to adjust.

**Who it is for.** Nova Scotia family physicians on LFM, using Google Chrome on a Mac or Windows computer, and MedAccess. Other EMRs are not supported yet.

**What it does**

- Tracks working hours against contracted hours, split into regular (HDAY1) and premium (HEVW1) time
- Estimates service encounters using the values in MSI’s LFM Service Encounter Cheat Sheet, and shows progress toward the 2.8 service encounter ratio
- Shows a live visit timer and a dashboard that can be switched between a day, a week, a month, a DHW fiscal quarter and the fiscal year
- Counts time away (using DHW’s 40% measure of a delivered week) and no-shows
- Lets the physician confirm each visit and each working session; records can be corrected, and the original is kept
- Works offline, then syncs; records from several computers merge into one account
- With a subscription, exports days, weeks, quarters, appointments and sessions as an Excel file

Figures are estimates for the physician’s own planning. The tracker does not change anything in MedAccess, is not billing advice and does not submit claims. MSI and DHW figures are official. It does not hold patient names, health card numbers, raw chart or note numbers, or the text of clinical notes. Work records are stored in Canada and are visible only to that physician, unless they ask Go-Around for help or a fault needs to be fixed.

It is free during early access (no credit card). Paid subscriptions are described on the product page.

**Tech stack.** Chrome Extension (Manifest V3); accounts and sync on [Supabase](https://supabase.com) in its Canada (Central) region; sign-in codes by email through [Resend](https://resend.com), with [Cloudflare Turnstile](https://www.cloudflare.com/products/turnstile/) before a code is sent; payments through [Stripe](https://stripe.com) when subscriptions are used.

**Links.** [Install from the Chrome Web Store](https://chromewebstore.google.com/detail/go-around-lfm-tracker/ijapgmjhbjgmdpkhffoofnkglnhegclp) · [Product page](https://go-around.ca/lfm-tracker) · [How to use](https://go-around.ca/lfm-tracker/how-to-use) · [Privacy policy](https://go-around.ca/privacy/lfm-tracker/index.html)

## Tools on go-around.ca

These run in the browser. No sign-up is required, and the numbers you enter are not uploaded to a Go-Around database.

### LFM Practice Capacity Explorer

A free [SER calculator and simulator](https://go-around.ca/physicians/lfm/practice-capacity-explorer) for Nova Scotia’s LFM model. It lets physicians explore how time with patients, paperwork hours and no-shows affect appointment access, panel capacity and the service encounter ratio.

### GA-4 self-check

A [reflection tool](https://go-around.ca/self-check) that organizes observations about workload, personal impact, finances and regulatory matters. It is not a diagnosis of burnout and does not assess fitness to practise. No sign-up is required; answers stay on the page unless you choose to share an email copy.

The site also has a [guide to how LFM works in practice](https://go-around.ca/physicians/lfm).

## Physician Assistant (MedAccess)

A Chrome extension (Manifest V3) for family physicians working in MedAccess. It checks pharmacy renewal faxes against the medication list and consult letters for what they ask of the family doctor, and adds one-click task replies.

It runs in the browser on the MedAccess page that is open. It does not create a Go-Around account, and it does not send patient names or letter text to Go-Around.

**Install.** [Install from the Chrome Web Store](https://chromewebstore.google.com/detail/physician-assistant-medac/odhjmilhcgdmckmhanmgndljplegegff) by direct link. The item is unlisted, so it does not appear in store search.

This extension is not listed as a public product on go-around.ca. A demo can be arranged on request.

## Source code

Source code for these tools is private. This repository is a public overview only. Demos are available on request.

## Contact

[go-around.ca](https://go-around.ca)
