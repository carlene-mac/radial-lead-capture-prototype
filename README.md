# Radial — Lead Capture & Matching Prototype

MVP prototype for the Referral Form Matching and Lead Creation PRD.

**[→ View prototype](https://carlene-mac.github.io/radial-lead-capture-prototype)**

## What this covers

Navigator queue for all pre-patient leads — people who've signaled interest in Radial before creating an account or speaking to staff.

**Five lead sources modeled:**
- `referral_form` — provider submits app.meetradial.com/referral
- `b2b_partner` — bulk referral from institutional partner (Cerebral, health system)
- `remy_bot` — patient dropped off REMY intake bot before completing
- `inbound_phone` — called direct line, no account created
- `inbound_email` — emailed Radial, no account

## Interactions

- **Filter** by source type, status, or urgency
- **Click any row** to open lead detail panel
- **Match alert** — Sarah Chen shows a potential match to an existing patient. Confirm to link or dismiss to keep as new lead.
- **Log contact attempts** in the activity feed
- **Update status** with one click
- **Create patient account** from a lead (converts the lead)
- **Add lead** manually via the top-right button

## Related

- PRD: [Referral Form Matching and Lead Creation](https://www.notion.so/33b551e52690819ea558c44ae771ab13)
- Referral Contacts CRM prototype: [radial-referrals-dashboard-prototype](https://github.com/carlene-mac/radial-referrals-dashboard-prototype)
