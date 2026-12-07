# Content sources and maintenance

This redesign serves Indian users, the Indian diaspora, and readers who are new to Vedic astrology. Introduce a plain-English explanation on first use: birth chart (kundli), daily almanac (panchang), and auspicious timing (muhurta). Use clear, personal language and distinguish astronomical calculations from astrological interpretation.

## Product facts

- `src/data/site.ts` contains the website's shared plan allowances, supported languages, and store URLs. The product references checked for this revision are the companion mobile repository's `src/modules/billing/tiers.ts` and the backend's `src/jyotish_agent/billing/usage.py`.
- Free: 3 lifetime Vani questions, 1 profile. Pro: 45 questions per calendar month, up to 5 per day, 5 profiles. Max: 120 per calendar month, up to 10 per day, 10 profiles. Paid quotas use UTC calendar boundaries, rather than the subscription renewal date.
- Birth Snapshot, the daily reading, and the basic panchang are free. Eligible additional content can unlock with rewarded ads. Vastu, Kalachakra, Jaimini, Tajika, and KP are subscription chapters. Both paid plans remove ads.
- Use `src/data/faq.ts` for answers that appear on both the homepage and help page. Do not create a second homepage copy of an FAQ answer.
- Prices, availability, and device requirements are determined by the visitor's store. The redesign removes hardcoded rupee prices and the country count, which could become stale or confuse a visitor in another market.
- The screenshots are genuine app captures, presented as examples. Since 2026-12-02 they are 1.1.0 screens of the store demo profiles (Ananya; Rohan in Match) from `AppScreens/_source/screens/`, and the site says so under the product tour. Product-tour captions describe the screen actually pictured. The Match screenshot shows the app's real result for the two demo profiles; the Vani screenshot shows a real reply for the demo profile, labelled as an example in its alt text. The question list in the Vani section is prompts, not fabricated AI replies or testimonials.

## Factual corrections made in this revision

- Privacy: removed the assertion that Free Vani history is only local. The current backend permits saved chats for Free users too (`src/jyotish_agent/app.py`, `src/jyotish_agent/billing/usage.py`, and `src/jyotish_agent/repositories/chats.py`).
- Privacy: corrected the encrypted-local-store claim. The mobile app's `src/lib/storage.ts` initializes MMKV without an application encryption key. Device operating-system protections are distinguished from separate app-level encryption.
- Advertising: reflected the current non-personalized rewarded-ad requests and the absence of an ATT prompt (`src/modules/ads/useRewardedAd.ts` and `app.config.js`).
- Deletion: replaced a nonexistent web form with email-assisted instructions. Distinguished backend account deletion, local clearing on the current device, other-device data, provider retention, and store subscription cancellation. Removed the unsubstantiated promise of deleting a RevenueCat customer record: the current client logs out of RevenueCat; that is not the same as deleting its provider-side customer record.
- Terms: fixed section references and replaced the nonexistent account email with the account phone number. Replaced the retired EU ODR link with the Commission's current consumer-redress resource.
- Refunds: removed automatic 48-hour refund language. Google describes conditional eligibility, not guaranteed approval.
- FAQ: described the app's exact/approximate/unknown birth-time modes, offline limitations, premium gates, and actual purchase/deletion flows.
- Marketing: removed absolute promises about predictive accuracy, instant AI replies, universal deletion, and the provenance of every translation. Calculation accuracy is not presented as proof of predictive certainty.
- Website disclosures: updated font hosting and accessibility descriptions to reflect the rebuilt site. Unchanged substantive policy text remains available at the same public URLs and section anchors.

These comparisons use the current local app and backend checkouts. Confirm their release parity when publishing a future update rather than assuming every checkout change has shipped to the stores.

## App 1.1.0 update (done 2026-12-02)

Published while Android 1.1.0 rolls out and iOS 1.1.0 is in App Review (phased release), so iOS users may stay on 1.0.0 for some days. Anything that depends on the app version says "in the latest version" (or "current versions" in the policies) and describes the earlier behaviour too. Plan allowances in `src/data/site.ts` were rechecked against the app's `src/modules/billing/tiers.ts` and the backend's `billing/usage.py` (questions, daily caps, profiles, saved chats 5/75/200, history 7/90/unlimited) and are unchanged.

Done:

- **Daily reset.** The backend resets the daily Vani limit at local midnight when the app sends `client_timezone_name` / `client_utc_offset_minutes` (the app's `src/modules/oracle/api.ts` sends both from 1.1.0); the zone is fixed by the day's first charged question, and without a zone it is 00:00 UTC. The monthly allowance still resets at the start of the UTC month. Updated `terms.md` and `refund.md` (daily sub-cap sentence), `privacy.md` (the usage counter now stores the daily window's time zone and start/end times), the `plans` FAQ answer and the `Plans.astro` note. The three policies' revision date is now 2026-12-02.
- **Vani's language.** Vani replies in the language of the message, detected by script (backend `chat/reply_language.py`, server-side, so true for 1.0.0 too). Added to the `vani` and `languages` FAQ answers, the Vani section lede and the Languages section.
- **Answer style.** The `vani` FAQ answer and the Vani section note mention "How Vani answers" (simple, detailed or technical answers, chosen methods, "Vani chooses" by default) as a feature of the latest version.
- **Chart parity.** "Vani reads the same chart the app shows you" (backend whole-sign parity, `docs/CHAT-BEHAVIOR.md`).
- **Feature copy.** Product tour: Home (tithi and Moon phase, Right now with Good/Routine/Hold/Quiet hours, A Question for Vani, Your Reading with Your Day/Week/Month, daily Sanskrit verse, Today's Devotions), This Hour ("Is now a good time?"), Find Muhurta (recommended window and day timeline), Vastu ("Your stronger directions at home", Pro and Max). The `panchang` FAQ answer names This Hour and Find Muhurta the same way.
- **Screenshots.** Replaced at the same paths: `astrodyuti-home.webp` (hero, `en-home`), `astrodyuti-vani.webp` (Vani section, `en-vani`), and the product tour's `astrodyuti-store-04` (kundli), `-01` (Your Reading, `en-reading`), `-08` (Find Muhurta) and `-06` (Match result), redrawn in a phone frame on the original background. The hero and Vani screens are now 640×1302 (the 1.1.0 captures have no status bar), and the `<img>` sizes follow. `public/assets/astrodyuti-social-card.png` (Open Graph image) now shows the 1.1.0 home. `astrodyuti-store-02/03/07/09/12.webp` are unused by the site and still show 1.0.0; they were kept because `/assets/` paths are retained.

Still open:

- ~~**Privacy (owner decision).** A read-only, anonymized review of saved Vani chats was done on 2026-12-02 to improve answers. The privacy policy does not say chats may be reviewed for quality; the owner is to decide whether to add a sentence.~~ **Resolved 2026-12-07:** the privacy policy now says authorised staff review reported replies and may review samples of saved conversations (legitimate interests; users can object by writing to support). See the compliance pass below.
- **After iOS 1.1.0 is fully released**, the "earlier versions reset at midnight UTC" clauses can stay (old installs exist) but may be shortened.
- **Translated content.** The site is English only; there is no translated copy to update.

## Compliance pass (2026-12-07)

Closes gaps found in a privacy and consumer-law audit. Facts come from the app and backend code and from owner decisions of 2026-12-07. Revision date of every changed document: 2026-12-07.

- **Privacy, what Vani receives.** Section 2 lists exactly what each Vani request sends to the backend and Anthropic: the message, up to the last 20 messages of that conversation, the selected chart profile (name, birth date/time/place with coordinates, gender, occupation if given, current place) and the day's readings. Section 4 names Anthropic as the AI service provider: commercial API terms, no model training by default, limited retention for trust and safety (no day count stated, as it can change).
- **Privacy, new disclosures.** Vani reports (what is stored), quality review by authorised staff of reports and samples of saved conversations (legitimate interests, objection by email), the in-app Vani consent and its record (version and time), declining and withdrawing it from the next app version (Settings → "Vani & AI data"; withdrawal stops new requests, does not delete chats), voice dictation (device speech service; only text reaches us), profiles added for other people and the duty to be entitled to add them, Firebase App Check (App Attest / Play Integrity) in the provider list, and Cloud Firestore as the account store.
- **Privacy, corrections.** Removed the "cloud profile sync is enabled" wording (there is no toggle; saved profiles are always stored in Firestore). Sentry: crash reports carry the pseudonymous Firebase UID; email, username and IP are removed (not "identifiers scrubbed"). Removed the opt-out-of-sharing wording: the app does not sell or share for cross-context behavioural advertising. Ads: UK (and wherever required) consent through Google's consent tool before ads load, changeable in Settings → Privacy options, from the next app version.
- **Privacy, UK GDPR.** New section 3a with a purpose → data → lawful basis table; a sentence that withdrawing consent does not affect earlier processing; transfers name standard contractual clauses (with the UK IDTA Addendum) or the UK Extension to the EU–US Data Privacy Framework.
- **Privacy, retention.** New rule (owner): chats, profiles and account data are kept until the user deletes them or the account; accounts with no sign-in for 3 years are deleted automatically with all data. Short-lived records: chat turn records 10 minutes (`repositories/turns.py`, `TURN_RETENTION_SECONDS`), deletion guard 2 hours (`DELETION_GUARD_SECONDS`), logs up to 30 days (unchanged). The automatic 3-year deletion is a stated policy; confirm a job implements it.
- **Privacy, India.** Section 12 names the "Grievance Officer, Gregforge Labs LLC" with the support email and the ZenBusiness postal address, a 90-day response time, and complaint to the Data Protection Board of India (the "once it begins accepting complaints" wording is gone). A copy of the notice in Hindi, Bengali, Tamil, Telugu, Kannada, Marathi, Gujarati or Malayalam is available on request.
- **Cookies.** Removed the claim that the app honours Global Privacy Control: an app cannot receive the signal.
- **Refunds and Terms.** Plans are monthly only, with no trials: refund.md now says so and keeps the yearly/trial rules conditional. The lifetime free allotment "may not be refreshed" by deleting and recreating an account (account deletion erases usage records, so "is not refreshed" could not be enforced). The "longer saved-chat history" perk and `site.ts` `historyDays` are unchanged (owner decision). Terms §7 points to the in-app permission and to the privacy policy's list.
- **Deletion page.** Email requests for phone-only accounts may be verified by confirmation from the app or a code sent to the account's phone number; the 3-year inactivity deletion is mentioned. No page said deletion revokes tokens.

## Primary references

- [Google Play app and in-app purchase refund policy](https://support.google.com/googleplay/answer/15574908)
- [European Commission notice: ODR closed on July 20, 2025](https://consumer-redress.ec.europa.eu/site-relocation_en)
- [European Commission consumer dispute-resolution bodies](https://consumer-redress.ec.europa.eu/dispute-resolution-bodies)
- [Astro static output formats](https://docs.astro.build/en/reference/configuration-reference/#buildformat)
- [Astro on GitHub Pages](https://docs.astro.build/en/guides/deploy/github/)

## Beginner explanations

The homepage introduces unfamiliar terms where they occur and offers short answers about Vedic signs and dashas. The full FAQ adds optional, more detailed explanations of charts, zodiac frames, planetary periods, panchang, and compatibility. These share the same introductory answers; links open the relevant full answer directly. Keep the homepage overview concise and explain any new term within the deeper answer.

The calculation descriptions were checked against the mobile app's `src/lib/jyotish-core/ephemeris.ts`, `dasas/vimsottari.ts`, `panchang/calculator.ts`, and `compatibility/ashtakoota.ts`. The sidereal/tropical and Lahiri terminology also follows the [Swiss Ephemeris programming documentation](https://www.astro.com/swisseph/swephprg.htm). Definitions describe a traditional interpretive system and do not present its readings or matching scores as scientifically validated predictions.

## Release context

The redesigned site went live on November 17, 2026. Production now publishes a generated `dist/` artifact through GitHub Actions. The domain, app-ads.txt seller record, app/store-linked page URLs, and HTTPS configuration were preserved. See the README for the current deployment configuration and validation commands.

- **2026-12-02:** the five unused 1.0.0 screenshots (`assets/screens/astrodyuti-store-02/03/07/09/12.webp`) were deleted at the owner's request; no page, the app or the store listings referenced them.
