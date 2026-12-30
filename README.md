# Offline Conversion Import Template

Connect closed deals back to the Google Ads click that started them — so Smart Bidding optimizes for **revenue**, not form fills. By Fahim Kabir, Assistant Manager, Digital Marketing at Softvence Agency.

## How it works

Ad click (GCLID) → capture & store with the lead → CRM stages update → qualified / closed-won exported → imported to Google Ads with GCLID + value

## 1. Capture the click ID

Store gclid / gbraid / wbraid from the landing-page URL in a 90-day cookie and localStorage, then pass the stored ID into your form as a hidden field so it lands in the CRM with the lead.

## 2. Map CRM stages to conversions

| CRM stage | Google Ads conversion | Value |
|---|---|---|
| Qualified lead | Qualified Lead (secondary) | Expected value |
| Proposal sent | Proposal Sent (secondary) | Pipeline value |
| Closed won | Closed Won (primary) | Actual revenue |

## 3. Import

Scheduled upload (Sheets/CSV) or API sync with: Google Click ID, Conversion Name, Conversion Time, Conversion Value, Conversion Currency. Verify the first uploads match CRM records before switching bidding to the offline goal.

## Author

Fahim Kabir — Assistant Manager, Digital Marketing at Softvence Agency, Dhaka, Bangladesh.
Expertise: Digital Marketing, Google Ads, Meta Ads, Conversion Tracking (GA4 / GTM server-side).
[LinkedIn](https://www.linkedin.com/in/fahim-kabirr/) · [GitHub](https://github.com/fahimkabirr)
