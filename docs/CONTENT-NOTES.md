# Content notes

Where the site's facts come from, what is still open, and the checks to repeat when the app or backend changes. Detailed history is in Git (`git log -- docs/CONTENT-NOTES.md src/content/documents`).

## Audience and tone

Readers are Indian users, the diaspora and people new to Vedic astrology. Explain terms on first use in plain English: birth chart (kundli), daily almanac (panchang), auspicious timing (muhurta). Keep astronomical calculation separate from astrological interpretation; never present readings or match scores as validated predictions. Policies and help pages use a plain "we/you" voice with contractions (app `docs/EDITORIAL-GUIDE.md` Part 5). The Privacy Policy and Terms open with "The short version", whose bullets link to their sections, and a line saying the full text applies; keep the summaries in step when a section changes. Visible headings may be plain, but section ids stay fixed. The homepage stays short; deeper explanations live in the FAQ (`src/data/faq.ts`, shared by both pages, so never copy an answer into the homepage).

## Product facts and their sources

Recheck these against the app (`rork-jyotish-vani-app-new-theme-main/`) and backend (`jyotish-agent/`) before publishing a product change, and confirm the change has shipped to the stores, not just to a checkout.

- **Plans** (`src/data/site.ts`; app `src/modules/billing/tiers.ts`, backend `src/jyotish_agent/billing/usage.py`): Free 3 lifetime Vani questions, 1 profile; Pro 45 a month, up to 5 a day, 5 profiles; Max 120 a month, up to 10 a day, 10 profiles. Saved chats 5/75/200, history 7/90/unlimited days. The "longer chat history" perk is advertised but not yet enforced in the app; owner decision to keep it and build it later.
- **Resets:** the daily limit resets at local midnight when the app sends its time zone (1.1.0 and later), otherwise 00:00 UTC; the monthly allowance resets at the start of the UTC month. Stated in `terms.md`, `refund.md`, `privacy.md`, the `plans` FAQ and `Plans.astro`.
- **Free vs paid content:** Birth Snapshot, the daily reading and the basic panchang are free; some content unlocks with rewarded ads; Vastu, Kalachakra, Jaimini, Tajika and KP need a subscription; paid plans remove ads. Plans are monthly only, no trials.
- **Vani:** replies in the language of the message (backend `chat/reply_language.py`); reads the same chart the app shows; "How Vani answers" sets the answer style. What a request sends and to whom is in `privacy.md` sections 2 and 4.
- **Prices and availability** come from the stores; the site hardcodes neither.
- **Screenshots** (`public/assets/screens/`) are genuine 1.1.0 captures of the store demo profiles (from the app repo's `AppScreens/_source/screens/`), labelled as examples. Captions and alt text describe the screen pictured; the Vani section's questions are prompts, not invented replies. `public/assets/astrodyuti-social-card.png` is the Open Graph image.
- **Calculations** described on the site were checked against the app's `src/lib/jyotish-core/` (`ephemeris.ts`, `dasas/vimsottari.ts`, `panchang/calculator.ts`, `compatibility/ashtakoota.ts`) and the [Swiss Ephemeris documentation](https://www.astro.com/swisseph/swephprg.htm).

## Policy facts to keep true

From the November 2026 rewrite and the 2026-12-07 compliance pass; recheck if the code changes.

- Free users' Vani chats are saved on the backend too, not only on the device.
- The app's local store (MMKV) has no app-level encryption key; only the device's own protection applies.
- Ads: UK users (and wherever required) see Google's consent form before ads load (Settings → Ad privacy options, from 1.1.2); no ATT prompt. The app does not sell or share data for cross-context advertising and cannot receive Global Privacy Control.
- Vani consent can be declined or withdrawn (Settings → Vani & AI data, from 1.1.2); withdrawal stops new requests and does not delete chats.
- Deletion is in the app or by email (no web form). Logging out of RevenueCat is not deleting its customer record. Store subscriptions must be cancelled in the store.
- Retention: data is kept until the user deletes it; accounts with no sign-in for 3 years are deleted (backend `maintenance/inactive_accounts.py`). Chat turn records 10 minutes, deletion guard 2 hours, logs up to 30 days.
- No account is needed to start (app 1.2.0, live in both stores 2026-12-10); an account is needed only for Vani and purchases. FAQ, home trust card and Terms §3 say so.
- Free-question record (privacy policy, published 2026-12-10): the backend keeps one-way codes of phone number, Google/Apple sign-in and the app's device ID with a count, for 3 years after last use, through account deletion.
- AI processing names only "AI service providers", reached directly or through a US routing service. Owner (2026-12-11): which provider or model answers can change with traffic and cost, so no page ties a provider to a plan or describes one as cheaper or lesser. (Backend today: free-plan answers from app 1.2.0+ come from another provider and are checked by the main one.)
- Refunds follow each store's rules; no automatic refund promise. The free allotment "may not be refreshed" by recreating an account.
- The EU ODR platform is closed; terms link to the [Commission's dispute-resolution bodies](https://consumer-redress.ec.europa.eu/dispute-resolution-bodies) (`scripts/check-site.mjs` fails on the old ODR link). Refund references: [Google Play refund policy](https://support.google.com/googleplay/answer/15574908).

- Sign-in from app 1.3.0 (edits ready, not published): Google (name, email, photo link, Google ID) and Apple on iPhone or iPad (email or relay address and Apple ID; the app asks Apple for email only, `socialSignIn.ts`). Deletion re-checks with Google or Apple; Apple tokens are revoked by the backend (`api/apple_signin.py`) and Google access by the app (`revokeGoogleAccess`). Phone sign-in: closed to new accounts in Nepal, Mauritius, Sri Lanka and Qatar, ends there on 21 December 2026; a switch to Google or Apple removes the phone number (`phoneRegions.ts`, backend `phone_signup.py`). Privacy §2/§3/§4/§9, Terms §3, FAQ, delete-account and support pages say so. **At publish:** set privacy, Terms and refund `updated`, and the FAQ, support and delete-account dates in `sitemap.xml.ts` and `delete-account.astro`, to the publish date.

## Open items

- **3-year inactivity deletion:** the policy states it; the backend script exists but is not scheduled yet. It must run before July 2029 (see the backend's `docs/DEPLOYMENT.md`).
- **"Earlier versions reset at midnight UTC"** clauses can be shortened once few installs older than 1.1.0 remain.
- **Owner decisions:** review the privacy policy's time-zone sentence; whether the Vani image should show the "How Vani answers" sheet instead of a reply.
- **Translations:** the site is English only. The privacy policy offers a copy in eight Indian languages on request.
