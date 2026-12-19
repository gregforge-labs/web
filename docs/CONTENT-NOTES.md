# Content notes

Where the site's facts come from, what is still open, and the checks to repeat when the app or backend changes. Detailed history is in Git (`git log -- docs/CONTENT-NOTES.md src/content/documents`).

## Audience and tone

Readers are users in India and South Asia, the diaspora worldwide, and people new to Vedic astrology in any of the store countries. Explain terms on first use in plain English: birth chart (kundli), daily almanac (panchang), auspicious timing (muhurta). Keep astronomical calculation separate from astrological interpretation; never present readings or match scores as validated predictions. Policies and help pages use a plain "we/you" voice with contractions (app `docs/EDITORIAL-GUIDE.md` Part 5). The Privacy Policy and Terms open with "The short version", whose bullets link to their sections, and a line saying the full text applies; keep the summaries in step when a section changes. Visible headings may be plain, but section ids stay fixed. The homepage stays short; deeper explanations live in the FAQ (`src/data/faq.ts`, shared by both pages, so never copy an answer into the homepage).

## Product facts and their sources

Recheck these against the app (`rork-jyotish-vani-app-new-theme-main/`) and backend (`jyotish-agent/`) before publishing a product change, and confirm the change has shipped to the stores, not just to a checkout.

- **Plans** (`src/data/site.ts`; app `src/modules/billing/tiers.ts`, backend `src/jyotish_agent/billing/usage.py`): Free 3 lifetime Vani questions, 1 profile; Basic the same Vani allowance and profile, every chapter, no ads; Pro 45 a month, up to 5 a day, 5 profiles; Max 120 a month, up to 10 a day, 10 profiles. Saved chats 5/75/200, history 7/90/unlimited days. The "longer chat history" perk is advertised but not yet enforced in the app; owner decision to keep it and build it later.
- **Resets:** the daily limit resets at local midnight when the app sends its time zone (1.1.0 and later), otherwise 00:00 UTC; the monthly allowance resets at the start of the UTC month. Stated in `terms.md`, `refund.md`, `privacy.md`, the `plans` FAQ and `Plans.astro`.
- **Free vs paid content:** Birth Snapshot, the daily reading and the basic panchang are free; some content unlocks with rewarded ads; Vastu, Kalachakra, Jaimini, Tajika and KP need a subscription; paid plans remove ads. Basic, Pro and Max are billed monthly or yearly (yearly from 1.4.0); no trials. Credit packs (10, 30, 75) are for Pro and Max only. Max carries "Our most capable AI"; never name the model.
- **Vani:** replies in the language of the message (backend `chat/reply_language.py`); reads the same chart the app shows; "How Vani answers" sets the answer style. What a request sends and to whom is in `privacy.md` sections 2 and 4.
- **Prices and availability** come from the stores; the site hardcodes neither. Since 2026-12-18/19 the app is sold in 66 countries per store (all EU, EEA, Switzerland, UK, Brazil, the Philippines, Africa and more; four price tiers); the site names no country list, count, currency or price.
- **Place time:** dates, "today" and weekdays in the app follow the place (current place, else birth place), not the phone's time zone (1.4.0). The daily Vani limit still follows the device time zone the app sends.
- **Screenshots** (`public/assets/screens/`) are genuine 1.1.0 captures of the store demo profiles (from the app repo's `AppScreens/_source/screens/`), labelled as examples. Captions and alt text describe the screen pictured; the Vani section's questions are prompts, not invented replies. `public/assets/astrodyuti-social-card.png` is the Open Graph image.
- **Calculations** described on the site were checked against the app's `src/lib/jyotish-core/` (`ephemeris.ts`, `dasas/vimsottari.ts`, `panchang/calculator.ts`, `compatibility/ashtakoota.ts`) and the [Swiss Ephemeris documentation](https://www.astro.com/swisseph/swephprg.htm).

## Policy facts to keep true

From the November 2026 rewrite and the 2026-12-07 compliance pass; recheck if the code changes.

- Free users' Vani chats are saved on the backend too, not only on the device.
- The app's local store (MMKV) has no app-level encryption key; only the device's own protection applies.
- Ads: users in the UK, the EEA and Switzerland (and wherever required) see Google's consent form before ads load (Settings → Ad privacy options; UK from 1.1.2, EEA and Switzerland from the AdMob message of 2026-12-19); no ATT prompt. The app does not sell or share data for cross-context advertising and cannot receive Global Privacy Control.
- Vani consent can be declined or withdrawn (Settings → Vani & AI data, from 1.1.2); withdrawal stops new requests and does not delete chats.
- Deletion is in the app or by email (no web form). Logging out of RevenueCat is not deleting its customer record. Store subscriptions must be cancelled in the store; the app (1.4.0 and later) blocks in-app deletion while a subscription is set to renew.
- Retention: data is kept until the user deletes it; accounts with no sign-in for 3 years are deleted (backend `maintenance/inactive_accounts.py`). Chat turn records 10 minutes, deletion guard 2 hours, logs up to 30 days.
- No account is needed to start (app 1.2.0, live in both stores 2026-12-10); an account is needed only for Vani and purchases. FAQ, home trust card and Terms §3 say so.
- Free-question record (privacy policy, published 2026-12-10): the backend keeps one-way codes of phone number, Google/Apple sign-in and the app's device ID with a count, for 3 years after last use, through account deletion.
- AI processing names only "AI service providers", reached directly or through a US routing service. Owner (2026-12-11): which provider or model answers can change with traffic and cost, so no page ties a provider to a plan or describes one as cheaper or lesser. (Backend today: free-plan answers from app 1.2.0+ come from another provider and are checked by the main one.)
- Refunds follow each store's rules; no automatic refund promise. The free allotment "may not be refreshed" by recreating an account.
- The EU ODR platform is closed; terms link to the [Commission's dispute-resolution bodies](https://consumer-redress.ec.europa.eu/dispute-resolution-bodies) (`scripts/check-site.mjs` fails on the old ODR link). Refund references: [Google Play refund policy](https://support.google.com/googleplay/answer/15574908).

- Sign-in from app 1.3.0 (published 2026-12-10, `73c6b29`; app 1.3.0 live in both stores from 2026-12-13, phone sign-up closed in the four countries from that day): Google (name, email, photo link, Google ID) and Apple on iPhone or iPad (email or relay address, Apple ID and, if shared, the name; the app asks Apple for name and email since 1.3.0, `c025b91a`, `socialSignIn.ts`). Deletion re-checks with Google or Apple; Apple tokens are revoked by the backend (`api/apple_signin.py`) and Google access by the app (`revokeGoogleAccess`). Phone sign-in: offered in the 14 launch countries (IN NP LK MY MU NZ US GB CA AU AE SA QA SG); the 2026-12-13 closure in Nepal, Mauritius, Sri Lanka and Qatar was dropped on 2026-12-18 (backend `00140-vow`). Countries added to the stores in December sign in with Google or Apple only; from 1.4.1 the app asks for the country first. 1.3.0/1.4.0 still offer phone-only users in the four a switch to Google or Apple, which removes the phone number; 1.4.1 has no switch. Site pages say phone sign-in is "in some countries" and name no list. Privacy §2/§3/§4/§9, Terms §3, FAQ, delete-account and support pages say so.

- **Legal pass for the new countries (2026-12-19):** EULA §10 follows Terms §16; Terms §14 has the non-excludable-liability and EEA/UK/Swiss consumer carve-out, §15 "to the extent the law allows", §16.4 lets users elsewhere use their courts where local consumer law allows; privacy names the controller, a rights paragraph for everywhere else, a one-month reply time and transfer safeguards for non-European laws; refund explains the EEA/UK 14-day withdrawal right through the stores. Not done (owner): no EU/UK/Swiss representative (GDPR art. 27), no Brazil encarregado beyond the support address, no Kenya/Philippines registration.

- **When app 1.4.1 is live** (in review since 2026-12-19): the sign-in FAQ (`faq.ts`, "Google, Apple on iPhone or iPad, or, in some countries, your phone number") can add that the app asks for your country first.

## Open items

- **3-year inactivity deletion:** the policy states it; the backend script exists but is not scheduled yet. It must run before July 2029 (see the backend's `docs/DEPLOYMENT.md`).
- **"Earlier versions reset at midnight UTC"** clauses can be shortened once few installs older than 1.1.0 remain.
- **Owner decisions:** review the privacy policy's time-zone sentence; whether the Vani image should show the "How Vani answers" sheet instead of a reply.
- **Translations:** the site is English only. The privacy policy offers a copy in eight Indian languages on request.
