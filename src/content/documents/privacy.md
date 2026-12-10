---
title: "Privacy Policy"
description: "AstroDyuti privacy policy covering phone-number sign-in, birth data, Vani conversations, AI processing, purchases, ads, retention, and deletion."
updated: "2026-12-10"
category: "Policies & notices"
---

<p>This Privacy Policy describes how <strong>Gregforge Labs LLC</strong> ("we", "our", or "us") collects, uses, discloses, retains, and protects information when you use the <strong>AstroDyuti</strong> mobile application (the "App").</p>



<h2 id="1-who-we-are">1. Who we are</h2>
<p>Gregforge Labs LLC is a California limited liability company based in Sunnyvale, California, United States. Privacy contact: <a href="mailto:support@gregforgelabs.com">support@gregforgelabs.com</a>. Legal mail and service of process may be sent to Gregforge Labs LLC c/o ZenBusiness Inc., 2520 Venture Oaks Way Suite 120, Sacramento, CA 95833, United States.</p>

<h2 id="2-information-we-collect">2. Information we collect</h2>
<p>We collect only what is needed to operate the App. We do not sell personal information, and we do not share it for cross-context behavioral advertising.</p>
<ul>
  <li><strong>Account information.</strong> Phone number, phone-verification status, and account identifiers. Sign-in uses phone-number verification only; one-time verification codes are handled by our third-party authentication provider and are never visible to us in plaintext.</li>
  <li><strong>Birth profile.</strong> Name, date of birth, time of birth, place of birth with derived latitude, longitude, and timezone, gender, and optional occupation. You provide this so the App can compute your astrological chart.</li>
  <li><strong>Profiles you add for other people.</strong> If you save chart profiles for family members, partners, or others, we store the details you enter for them: name, date, time, and place of birth, and gender. Only add another person's details where you are entitled to do so, for example with their permission or as their parent or guardian. See Section 7.1 of the <a href="/terms.html">Terms of Service</a>.</li>
  <li><strong>Chat history.</strong> Messages you send to the in-app astrology assistant ("Vani") and the assistant's replies. Chat continuity may be stored locally on your device and on our backend for Free, Pro, and Max accounts. Saved conversations can include chat titles, messages, replies, chart-profile identifiers, language, timestamps, and message counts. The number of conversations and the history available in the App depend on your plan.</li>
  <li><strong>What Vani receives with each question.</strong> Each Vani request sends to our backend, and from there to our AI service providers (see Section 4): your message; up to your last 20 messages in that conversation; and the selected chart profile, meaning its name, date, time, and place of birth (with coordinates), gender, occupation if given, and current place, together with the App's readings for that day.</li>
  <li><strong>Vani reports.</strong> If you report a Vani reply in the App, we store the reported reply, your preceding question, the reason you chose, any note you add, the conversation ID, the app version, and the platform.</li>
  <li><strong>Vani and AI data consent.</strong> When you agree to the in-app consent screen before your first Vani chat, we record the version of the consent and the time you gave it with your account, and the time you withdraw it if you do.</li>
  <li><strong>Voice dictation.</strong> If you dictate a message in the Vani composer, your device's speech service (provided by Apple or Google) turns your speech into text. Only the resulting text is sent to us; we do not receive the audio.</li>
  <li><strong>Location you enter.</strong> If you choose to set a birth place or current place, we process the place name and derived latitude, longitude, and timezone so chart and timing features can use the correct location. The App does not request device GPS permission.</li>
  <li><strong>Device and diagnostic information.</strong> Generic technical data such as app version, OS version, device model, language, country, timestamps, network status, crash traces, stack traces, breadcrumbs of in-app navigation immediately preceding a crash, request metadata, and abuse-prevention signals. Crash reports are processed through a third-party error-monitoring provider. They are tagged with your pseudonymous account ID (your Firebase user ID) so we can connect a crash to the account it affected; we remove email address, username, and IP address from crash events.</li>
  <li><strong>App integrity signals.</strong> The App uses Firebase App Check, which relies on Apple App Attest or Google Play Integrity, to confirm that requests to our backend come from a genuine copy of the App.</li>
  <li><strong>Advertising and rewarded ads.</strong> The App may show optional rewarded advertisements, for example to let a free-tier user earn a limited bonus action after watching an ad. The App uses an advertising SDK (Google AdMob) for this purpose. Rewarded ads are requested as non-personalized. The current App does not request Apple's App Tracking Transparency permission or use IDFA for personalized advertising. From version 1.1.2 of the App, users in the United Kingdom, and in any other region where it is required, are asked for consent through Google's consent tool before ads load, and can change their choice later in Settings → Ad privacy options. The advertising SDK may still process IP address, platform-permitted identifiers, coarse device and app information, ad interactions, and fraud-prevention signals to deliver ads and prevent abuse.</li>
  <li><strong>Purchase and subscription information.</strong> If paid features are offered, purchase status, subscription status, entitlement state, product identifiers (including subscription tiers and consumable Vani credit packs), transaction identifiers, country of purchase, currency, and renewal state may be received from the app store (Apple App Store or Google Play) and from a third-party subscription-management provider so the App can provision access to purchased features, restore purchases across devices, and detect abuse. We do not receive your full payment-card number.</li>
  <li><strong>Usage counters for subscription enforcement.</strong> To enforce the monthly Vani chat allotments included in each paid tier and the lifetime Vani allotment included in the free tier, our backend maintains per-account counters of Vani turns. These counters store your account identifier, the current and recent month keys, integer counts per day and per month, and a last-updated timestamp. They do not contain your chat content, names, birth profile, or any other personal data beyond the account identifier. Counters reset on the first day of each calendar month (UTC) for paid tiers and persist for the life of the account for the free-tier lifetime allotment. Current versions of the App send your device's time zone with each Vani question so the daily limit resets at your local midnight; the counter stores that time zone and the current day's start and end times. If you buy consumable Vani credit packs, this backend usage record also stores an integer credit balance (independent of your tier) so credits can be applied after your plan allotment is reached. These records contain no chat content, names, or birth profile beyond the account identifier, apart from the keyed codes described in the next item.</li>
  <li><strong>Free-question record.</strong> The free plan includes a few Vani questions per person, not per account. So that deleting an account and signing up again does not give a fresh set, we keep a small record of how many free questions have been used. It is filed under scrambled codes made from your phone number, your Google or Apple sign-in if you use one, and an ID the App creates on your device. The codes are one-way: they cannot be turned back into your number or ID, and the record holds nothing else, no name, no chats and no birth details. It stays when you delete your account and is erased automatically 3 years after it was last used. We keep it because we have a legitimate interest in preventing misuse of the free questions.</li>
</ul>

<h2 id="3-how-we-use-information">3. How we use information</h2>
<ul>
  <li>To create and authenticate your account.</li>
  <li>To compute your Vedic astrological chart and personalized interpretations.</li>
  <li>To deliver answers from the in-app assistant.</li>
  <li>To review Vani replies you report, and to review samples of saved conversations, in order to improve the accuracy and safety of Vani's answers. Only authorised staff carry out these reviews.</li>
  <li>To manage purchases, entitlements, subscription access, and account deletion requests.</li>
  <li>To provide optional rewarded ads, measure ad delivery, prevent ad fraud, and grant the in-app reward after a completed ad where available.</li>
  <li>To diagnose crashes and improve reliability.</li>
  <li>To confirm that requests come from the genuine App, prevent abuse, enforce our Terms, and protect the Service.</li>
  <li>To comply with applicable laws.</li>
</ul>

<h2 id="3a-lawful-bases">3a. Lawful bases (UK GDPR and similar laws)</h2>
<p>Where the UK GDPR, the EU GDPR, or a similar law applies, we rely on the following lawful bases:</p>
<table>
  <thead>
    <tr><th scope="col">Purpose</th><th scope="col">Data</th><th scope="col">Lawful basis</th></tr>
  </thead>
  <tbody>
    <tr><td>Account and sign-in</td><td>Phone number, verification status, account identifiers</td><td>Contract</td></tr>
    <tr><td>Vani chats and AI processing</td><td>Your messages, recent conversation messages, the selected chart profile, the day's readings, saved conversations</td><td>Consent</td></tr>
    <tr><td>Reports and quality review</td><td>Reported replies and report details; samples of saved conversations</td><td>Legitimate interests (improving the accuracy and safety of answers)</td></tr>
    <tr><td>Preventing misuse of free questions</td><td>One-way codes made from phone number, Google or Apple sign-in and an App-created device ID; the number of free questions used</td><td>Legitimate interests (stopping repeated sign-ups for free questions)</td></tr>
    <tr><td>Purchases</td><td>Purchase, subscription, entitlement, and credit records</td><td>Contract; legal obligation (tax and accounting records)</td></tr>
    <tr><td>Crash reports, security, and App Check</td><td>Crash and diagnostic data, pseudonymous account ID, request metadata, app integrity signals</td><td>Legitimate interests (keeping the App working and secure)</td></tr>
    <tr><td>Ads</td><td>Device, ad-interaction, and fraud-prevention data processed by the advertising provider</td><td>Consent, where required</td></tr>
    <tr><td>Legal compliance</td><td>Any of the above, as required</td><td>Legal obligation</td></tr>
  </tbody>
</table>
<p>Where we rely on consent, you can withdraw it at any time (see Section 8). Withdrawing consent does not affect the lawfulness of processing carried out before you withdrew it. Where we rely on legitimate interests, you can object by writing to <a href="mailto:support@gregforgelabs.com">support@gregforgelabs.com</a>.</p>

<h2 id="4-categories-of-service-providers">4. Categories of service providers</h2>
<p>We use service providers to operate the App. Specific vendors within each category may change over time as the Service evolves; providers process information only for the purposes described here and under agreements or platform terms intended to protect user data. The categories below are exhaustive for the App as of the date at the top of this policy:</p>
<ul>
  <li><strong>Authentication, account store, and app integrity (currently Google Firebase).</strong> Firebase Authentication manages account sign-in by phone-number verification and stores verification state, the phone number used for sign-in, and account identifiers. Cloud Firestore is our cloud account store for saved chart profiles, conversations, and related account records. Firebase App Check (using Apple App Attest or Google Play Integrity) confirms that requests come from a genuine copy of the App.</li>
  <li><strong>Cloud hosting provider (currently Google Cloud Platform, United States).</strong> Hosts our backend services that mediate Vani chat requests, entitlement checks, and other server functions.</li>
  <li><strong>AI service providers (United States).</strong> Vani's replies are written and checked by AI models from established AI companies, which we reach through their business services. For each question they receive what is listed under "What Vani receives with each question" in Section 2, and they use it only to produce the reply. They do not use it to train their models, and they keep it only for a short time for safety and abuse checks. Which providers and models we use may change; the protections described here stay the same.</li>
  <li><strong>Places and timezone API provider (currently Google Maps Platform — Places &amp; Time Zone APIs).</strong> Used to look up the city you typed during onboarding and to resolve its timezone.</li>
  <li><strong>Crash diagnostics provider (currently Sentry).</strong> Receives crash reports, stack traces, breadcrumbs, minimal runtime context, and your pseudonymous account ID to help us diagnose and fix bugs. Email address, username, and IP address are removed from crash events.</li>
  <li><strong>Subscription-management provider (currently RevenueCat).</strong> Validates receipts, restores purchases across devices linked to the same store account, and maintains entitlement state. Receives app-user identifiers and platform receipts. Does not receive your name, birth profile, or chat content.</li>
  <li><strong>Advertising provider (currently Google AdMob).</strong> Delivers optional rewarded ads, measures whether an ad was loaded, shown, clicked, or completed, and helps detect invalid traffic. Where consent is required, Google's consent tool collects and stores your choice. The advertising provider may receive device and ad-event data described above and may act as an independent controller for some advertising processing under its own terms.</li>
  <li><strong>App stores (Apple App Store, Google Play).</strong> Process in-app purchases, subscriptions, cancellations, refunds, taxes, receipts, and payment disputes when paid features are offered.</li>
</ul>
<p>The App also embeds the <strong>Swiss Ephemeris</strong> ("SWISS EPHEMERIS Inside") astronomical calculation library locally. It runs on your device, does not send your birth data to any external server, and is not a service provider.</p>
<p>Voice dictation uses the speech service built into your device's operating system (Apple or Google) under that company's own terms. We do not receive the audio; only the resulting text reaches us when you send the message.</p>
<p>To request the current list of named sub-processors (for example to satisfy a GDPR Article 15 access request, an Indian DPDP Act request, or an enterprise vendor-review process), email <a href="mailto:support@gregforgelabs.com">support@gregforgelabs.com</a> with subject "<em>Sub-Processor List Request</em>". We will provide the current list within a reasonable time after verifying your identity.</p>

<h2 id="5-where-data-is-stored">5. Where data is stored</h2>
<p>Your chart profiles and current location are stored <strong>locally on your device</strong> using an on-device key-value store. Local storage relies on your device's operating-system protections; we do not currently add separate application-level encryption to this store. Saved chart profiles, including profiles you add for other people, are also stored in our cloud account store (Google Cloud Firestore) linked to your account.</p>
<p>Vani chat history may be stored locally and on our backend on every plan, including Free. The history available in the App depends on your plan. Backend conversations are kept until you delete them, delete the related chart profile, or delete your account, or until the account is deleted for inactivity (see Section 6). Each Vani chat message you send is processed through our backend service and our AI service provider to generate a reply.</p>
<p>Crash diagnostics are stored by our crash diagnostics provider. Subscription entitlement records are stored by our subscription-management provider and the respective app store. All transit between the App, our backend, and these providers is protected with TLS.</p>

<h2 id="5a-international-data-transfers">5a. International data transfers</h2>
<p>Our service providers are predominantly based in the United States, and the App is operated from the United States. By using the App you understand that information about you may be transferred to, processed in, and stored in the United States and in other countries where service providers operate. Where we transfer personal information of EEA, UK, or Swiss data subjects out of those regions, we rely on standard contractual clauses (with the UK International Data Transfer Addendum where applicable) or the UK Extension to the EU–US Data Privacy Framework where the provider is certified, or on another safeguard permitted by applicable law.</p>

<h2 id="6-data-retention">6. Data retention</h2>
<ul>
  <li><strong>Account, chart profiles, and chats.</strong> Your account data, saved chart profiles, and Vani conversations are kept until you delete them or delete your account (see Section 8). Records tied to your account, such as Vani reports, your consent record, and usage counters, are deleted with the account. Deletion is subject to limited legal, security, fraud-prevention, dispute, tax, and accounting retention needs.</li>
  <li><strong>Free-question record.</strong> Kept for 3 years after it was last used, including after you delete your account, as described in Section 2.</li>
  <li><strong>Inactive accounts.</strong> If no one signs in to an account for 3 years, we delete the account automatically, with all its data.</li>
  <li><strong>Local copies.</strong> Local copies are removed when you clear app data or use the relevant in-app deletion controls. Removing local data or uninstalling the App does not by itself delete cloud copies; use the profile, chat, or account deletion controls for those.</li>
  <li><strong>Short-lived records.</strong> Chat turn records, used to deliver a Vani reply if the App retries a request, are kept for 10 minutes. After an account is deleted, a deletion guard record is kept for 2 hours so that requests still in progress cannot recreate the account's data.</li>
  <li><strong>Backend logs.</strong> Operational logs such as timestamps, error traces, request metadata, and abuse-prevention signals are retained for up to 30 days unless a longer period is reasonably needed for security, fraud prevention, dispute resolution, or legal compliance.</li>
  <li><strong>Purchase records.</strong> Purchase and subscription records are primarily retained by the app store under its own policy. We may retain entitlement or support records as needed to provide access, handle disputes, and comply with tax or accounting obligations.</li>
</ul>

<h2 id="7-children">7. Children</h2>
<p>The App is intended for adults. You must be at least 18 years old (or the age of majority in your jurisdiction if higher) to create an account or use the Service, as set out in Section 2 of the <a href="/terms.html">Terms of Service</a>. The App is not directed to anyone under 18, and we do not knowingly collect personal information from anyone under 18. Birth profiles you enter for younger family members are processed as <em>profile data about a third party</em>, not as that person's account, and you are responsible under Section 7 of the <a href="/terms.html">Terms of Service</a> for having the authority to enter that information. If you believe someone under 18 has created an account or provided us information, please contact us and we will delete it.</p>

<h2 id="8-your-choices-and-rights">8. Your choices and rights</h2>
<ul>
  <li><strong>Access, correction, deletion.</strong> You can edit your birth profile in the App at any time. To delete your account and associated data, use the in-app account deletion option or visit <a href="/delete-account.html">Account &amp; Data Deletion</a>.</li>
  <li><strong>Vani and AI data consent.</strong> The App asks for your permission on a consent screen before your first Vani chat. From version 1.1.2 of the App, you can decline it ("Not now") and withdraw it later in Settings → "Vani &amp; AI data". Withdrawing stops new Vani requests. It does not delete earlier chats; you can delete those chats, or your account, separately.</li>
  <li><strong>Ad consent.</strong> Where ad consent is required, you can change your choice in Settings → Ad privacy options.</li>
  <li><strong>Objecting to quality review.</strong> You can object to the review of your saved conversations described in Section 3 by writing to <a href="mailto:support@gregforgelabs.com">support@gregforgelabs.com</a>.</li>
  <li><strong>California residents (CCPA/CPRA).</strong> You may have rights to know, access, correct, delete, and limit certain uses of personal information, and the right not to be discriminated against for exercising those rights. We do not sell personal information and do not share it for cross-context behavioral advertising.</li>
  <li><strong>Other US states.</strong> Residents of Virginia (VCDPA), Colorado (CPA), Connecticut (CTDPA), Utah (UCPA), Texas (TDPSA), Oregon (OCPA), Montana (MTCDPA), Delaware, Iowa, Indiana, Tennessee, New Hampshire, New Jersey, and other states with comparable consumer-privacy statutes have rights of access, correction (where applicable), deletion, and portability with respect to personal data we control. Where required by state law, you also have the right to opt out of targeted advertising, the sale of personal data, and certain profiling that produces legal or similarly significant effects. We will respect a properly submitted opt-out. You may appeal a decision on your request by replying to our response.</li>
  <li><strong>EEA / UK / Switzerland residents (GDPR / UK GDPR / Swiss FADP).</strong> Depending on your location and circumstances, you may have rights of access, rectification, erasure, restriction, portability, and objection, the right to withdraw consent, and the right to lodge a complaint with your supervisory authority (in the UK, the Information Commissioner's Office). Our lawful bases are set out in Section 3a. Withdrawing consent does not affect the lawfulness of processing before you withdrew it.</li>
  <li><strong>India (DPDP Act, 2023).</strong> If you are a Data Principal in India under the Digital Personal Data Protection Act, 2023, you have the right to (a) obtain a summary of personal data we process and the processing activities, (b) request correction, completion, updating, or erasure of personal data, (c) nominate another individual to exercise your rights in the event of your death or incapacity, (d) withdraw consent, and (e) grievance redressal. Contact <a href="mailto:support@gregforgelabs.com">support@gregforgelabs.com</a> with subject "<em>DPDP Request</em>", or the Grievance Officer named in Section 12. If you are not satisfied with our response, you may complain to the Data Protection Board of India.</li>
  <li><strong>Australia, Canada, Brazil, and other jurisdictions.</strong> Where applicable, you may have additional rights under the Australian Privacy Act 1988, Canada's PIPEDA / Québec Law 25, Brazil's LGPD, the Lei Geral de Proteção de Dados, and equivalent regimes (including the South African POPIA, the Singapore PDPA, the UAE PDPL, and others). Contact us using the address below to exercise them.</li>
  <li><strong>Authorized agents.</strong> An authorized agent may submit a request on your behalf if you provide written authorization or proof of power of attorney; we will verify the relationship before acting.</li>
  <li><strong>Verification.</strong> We may need to verify your identity or account ownership before acting on a privacy request. For deletion of an account, we may require reauthentication.</li>
  <li><strong>No retaliation.</strong> We will not deny services, charge a different price, or provide a different level of quality because you exercised a privacy right.</li>
</ul>

<h3>8a. Consumer Health Data</h3>
<p>Some content in the App, for example dosha discussion, wellness-style remedies, fasting suggestions, gemstone recommendations, or content phrased as "good for body/mind/energy", could be characterized as <strong>consumer health data</strong> under Washington's My Health My Data Act ("<strong>MHMDA</strong>"), Nevada's SB 370, Connecticut's amendments to CTDPA, and similar state laws. We treat that content as follows: we do not sell consumer health data; we do not share consumer health data with advertising or data-broker partners; access inside our team is limited to personnel who need it to provide or support the App; and we do not geofence facilities that provide healthcare services. Rewarded ads are not targeted using your birth profile, Vani chat content, astrological readings, or consumer health data. To exercise rights specific to consumer health data, including the right to confirm whether we are processing your consumer health data, to access it, to withdraw consent, and to have it deleted, contact <a href="mailto:support@gregforgelabs.com">support@gregforgelabs.com</a> with subject "<em>Consumer Health Data Request</em>".</p>

<h3>8b. Automated processing and AI disclosure</h3>
<p>The Vani chat feature uses automated processing and large language models to produce responses. The assistant is software, not a human; the App labels it as such. We do not use automated decision-making to make decisions that produce legal or similarly significant effects about you. We do not use your User Content to train our own machine-learning models. Authorised staff may read reported replies and samples of saved conversations to improve the accuracy and safety of answers, as described in Section 3. Where third-party AI providers are involved, see Section 4 and Section 7 of the <a href="/terms.html">Terms of Service</a>.</p>

<h2 id="8c-cookies-and-similar-technologies">8c. Cookies and similar technologies</h2>
<p>The AstroDyuti App is a mobile application, not a website, and does not rely on browser cookies. It uses on-device storage (a fast on-device key-value store and operating-system caches) to remember your birth profile, language, theme, chat history, and authentication tokens. The App may also use platform identifiers for authentication, crash diagnostics, entitlement checks, app integrity checks, fraud prevention, and optional rewarded ads. For cookies set by our support website at <a href="https://astrodyuti.com">astrodyuti.com</a>, see <a href="/cookies.html">Cookies &amp; Web Tracking</a>.</p>

<h2 id="9-security">9. Security</h2>
<p>We use industry-standard safeguards including TLS encryption for data in transit, encryption at rest applied by our cloud and authentication providers, and least-privilege access controls. No system is perfectly secure; because sign-in is by phone-number verification (there is no password), we encourage you to keep control of your phone number and to enable platform-level security features such as device passcodes and biometric unlock on your phone.</p>

<h2 id="9a-sensitive-data-and-special-categories">9a. Sensitive data and special categories</h2>
<p>Birth date, time, and place are not themselves sensitive personal data under most laws, but in combination they can reveal information you may consider personal: approximate age, gender, ethnicity, or religious orientation. You provide this information voluntarily so the App can compute your chart. We do not use it to infer protected characteristics for any purpose other than producing astrological interpretations within the App, and we do not sell or share it for advertising, profiling, or any cross-context purpose.</p>

<h2 id="10-changes-to-this-policy">10. Changes to this policy</h2>
<p>We may update this Privacy Policy from time to time. The "Last updated" date at the top reflects the latest revision. Material changes will be communicated through the App.</p>

<h2 id="11-governing-law">11. Governing law</h2>
<p>This policy is governed by the laws of the State of California, United States, without regard to conflict-of-laws principles, except where mandatory local law requires otherwise (including, for example, mandatory consumer-protection or data-protection rules in your country of residence).</p>

<h2 id="12-grievance-officer-india">12. Grievance Officer (India)</h2>
<p>In compliance with the Information Technology Act, 2000, the Information Technology (Intermediary Guidelines and Digital Media Ethics Code) Rules, 2021, and the Digital Personal Data Protection Act, 2023, Indian users can contact the <strong>Grievance Officer, Gregforge Labs LLC</strong>:</p>
<ul>
  <li>Email: <a href="mailto:support@gregforgelabs.com">support@gregforgelabs.com</a>, with the subject line "<em>Grievance — AstroDyuti</em>".</li>
  <li>Post: Grievance Officer, Gregforge Labs LLC c/o ZenBusiness Inc., 2520 Venture Oaks Way Suite 120, Sacramento, CA 95833, United States.</li>
</ul>
<p>We respond to grievances within 90 days. If you are not satisfied with our response, you may complain to the Data Protection Board of India.</p>
<p>A copy of this notice in Hindi, Bengali, Tamil, Telugu, Kannada, Marathi, Gujarati, or Malayalam is available on request from the same address.</p>

<h2 id="13-contact">13. Contact</h2>
<p>Questions or privacy requests: <a href="mailto:support@gregforgelabs.com">support@gregforgelabs.com</a></p>
<p>Legal mail and service of process: Gregforge Labs LLC c/o ZenBusiness Inc., 2520 Venture Oaks Way Suite 120, Sacramento, CA 95833, United States.</p>
