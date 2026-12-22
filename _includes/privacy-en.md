# Privacy Policy

This policy explains how **It Is Done** (the "App"), operated by **Ring** (a sole proprietorship represented by Yuseung Jang, "we"), handles your information.

Effective date: **2026-12-23** (previous version: 2026-12-19)

## 1. Summary

- The App has **no sign-up or login.** We do not collect your email, phone number, location, contacts or photos. The name you enter in the App does not leave your device, with one exception: if you type a placeholder such as "(my name)" in an answer, the App puts your name there, and that scene text is sent as described in item 1 below.
- Your affirmation, your name, your scene, the audio of your scene and your daily records are **stored on your iPhone.** We don't keep a copy on any server. (If iCloud Backup is on, this data is included in your Apple backup.)
- Data leaves your device in only two cases, and only when you choose it:
  1. **Writing your scene and hearing it in a voice.** Only if you tap **Yes, read it to me**: your onboarding answers (excluding your name) go through our relay server to Anthropic's Claude API, which writes the follow-up questions, your scene and the one-sentence affirmation you'll say each day. If your answers mention other people by name, those names are sent too; a word like “Mom” or “a friend” works just as well. Then the scene text goes to Typecast, a speech service run by Neosapience, to make the voice. Below, "scene text" means the scene and the affirmation. If you tap **Don’t send, I’ll write my own line**, nothing leaves your device: you write one line yourself and, if you like, record it in your own voice. Any recording of your own voice made in the App, then or later, stays on your iPhone and is never uploaded. The App asks for microphone access only when you first start a recording, and you can delete the recording in Settings. The guide recordings built into the App are only played back on your device.
  2. **Backups you export.** In **Settings > Export & restore records**, exporting creates one file with your scene, records and audio, and the share sheet sends it wherever you pick (Files, AirDrop, Mail and so on). We never receive that file.
- We don't use advertising SDKs or App Tracking Transparency, and we don't track you across other companies' apps or websites.
- **Anonymous usage data and error reports** are sent **only if you tap Allow** in the App. If you decline, every feature and purchase works exactly the same.
- Anonymous usage data never includes what you type or the content of your onboarding answers. A few events carry only a yes/no value (for example, whether a grey example word ended up in your answer) or a length range (for example, how long a rewritten scene is).

## 2. What we process and why

| Category | Data | Purpose | When |
|---|---|---|---|
| Anonymous usage data | A random anonymous ID; a fixed set of events (such as onboarding progress and viewing the purchase screen) and their values (such as step number, yes/no values, length ranges, purchased product, price and currency); app version; device type and OS version; language; approximate country/city derived from IP address | Find where people get stuck and improve the App | **Only if you consented** |
| Error reports | Error name and message (only the name, if the message is long or could contain your input), code location, app and OS version | Find and fix crashes and bugs | **Only if you consented** |
| Purchase status | Anonymous purchaser ID; purchase and subscription history (product, period, trial, renewal/cancellation status); store country | Unlock what you bought and restore purchases | When you buy or restore (independent of the consent switch) |
| Support email | Your email address and message, plus the app version and build, iOS version, device model and language added at the bottom of the email | Answer your message | When you email us from Settings > Contact Us |
| Scene writing | Your onboarding answers (what you want, the first thing you want to do once it happens, the feeling words you pick, your first words when it happens, your answers to follow-up questions, and the person who would be happiest to hear the news (as you call them, such as "Mom") with the words you hear them say; your name is not sent), language, a random device ID used for a daily limit, your IP address | Write the follow-up questions, your scene and your one-sentence daily affirmation | **Only if you allow it** in the App, while you answer during onboarding and when your scene is made |
| Scene voice | Scene text, its language, a random device ID used for a daily limit, your IP address | Turn your scene into an audio file saved on your device | **Only if you allow it** in the App, when your scene is first created or changes |

- Payment details (such as card numbers) are handled by Apple. We never receive them.
- A backup file is created on your device and goes only where you send it, so we don't process it. It contains your own words and audio; keep it the way you would keep a private document.
- We do not try to identify you personally from this data.

## 3. Service providers and international transfer

We use the following service providers. Each protects your data under its own privacy policy and contractual terms (such as a data processing agreement).

| Recipient | Purpose | Data | Location · timing · method | Retention |
|---|---|---|---|---|
| PostHog, Inc. | Store and analyze anonymous usage data and errors | Usage data and error reports (section 2) | United States · while you use the App · encrypted over the internet | Section 4 |
| RevenueCat, Inc. | Check and restore purchase status | Purchase status (section 2) | United States · when you buy or restore · encrypted over the internet | Section 4 |
| Apple Inc. | Payments, app distribution, rating prompt | Payment and subscription data (tied to your Apple Account) | United States and others · when you pay · Apple's payment system | Per Apple's policy |
| Google LLC (Gmail) | Receive support email | Support email (section 2) | United States and others · when you email us · email | Section 4 |
| Anthropic, PBC (Claude API) | Write the follow-up questions, scene text and affirmation | Onboarding answers (section 2, excluding your name), language | United States and others · when questions or a scene are made · encrypted over the internet | Deleted within 30 days (section 4) |
| Neosapience, Inc. (Typecast) | Synthesize speech from your scene text | Scene text, language | Republic of Korea and others · when a scene voice is created · encrypted over the internet | Per Typecast's policy |
| Cloudflare, Inc. | Relay server between the App and Anthropic and Typecast (operated by us), daily limit | Onboarding answers and scene text (passed along, not stored); one-way hashes of the random device ID and IP with that day's count | United States and others · when questions, a scene or a scene voice are made · encrypted over the internet | Counts: 2 days |

- Their policies: PostHog <https://posthog.com/privacy>, RevenueCat <https://www.revenuecat.com/privacy>, Apple <https://www.apple.com/legal/privacy/>, Google <https://policies.google.com/privacy>, Anthropic <https://privacy.claude.com/en/articles/7996866>, Typecast <https://typecast.ai>, Cloudflare <https://www.cloudflare.com/privacypolicy/>
- Our relay server does not log or store your answers or scene text; it only passes them to Anthropic and Typecast. The scene and audio that come back are saved only on your iPhone.
- To keep this data from leaving your device, turn off the usage-data switch and the voice switch in Settings. Purchase status is required for paid features.

## 4. Retention and deletion

- Anonymous usage data and error reports: kept for **1 year**, then deleted automatically in PostHog.
- Purchase status: kept while your purchase or subscription is active and for any period required by law (e.g. 5 years for payment records under Korean consumer protection law).
- Support emails: kept for **1 year** after we reply, then deleted.
- Onboarding answers and scene text: not kept by us or by the relay server. By default, Anthropic deletes API inputs and outputs automatically **within 30 days** and does not use them to train its models (content its automated systems flag for a Usage Policy violation may be kept for up to 2 years, and data may be kept longer where the law requires it). Typecast follows its own policy. The daily counts (hashed values) are deleted automatically after **2 days**.
- Data on your device (affirmation, scene, records, audio files, recordings of your own voice, consent choices) is deleted when you delete the App. A backup file you exported stays where you saved it until you delete it.
- Deletion method: electronic files are deleted so they cannot be recovered. We keep no paper records.

## 5. Withdrawing consent and your rights

- **Usage data:** In the App, go to **Settings > Send anonymous usage data** and turn it off. Sending stops immediately. Turn it back on to resume. Everything, including purchases, works the same either way.
- **Scene writing and voice:** In the App, go to **Settings > Voice > Make a spoken version** and turn it off. From then on your answers and scene text are not sent; a new scene is made on your device and appears as text, with no voice. Everything, including purchases, works the same.
- You may ask to access, correct, delete or restrict processing of your data by emailing us (section 7). We will respond without delay (within 10 days). Because data is stored only under a random anonymous ID, we may be unable to find data that we cannot link to you. Deleting the App removes the anonymous ID from your device, so future data is not linked to past data.
- Subscriptions are cancelled and refunded through Apple (iPhone Settings > Apple Account > Subscriptions, or Settings > Manage subscription in the App; refunds at <https://reportaproblem.apple.com>).

## 6. Cookies, children, security

- The App does not use cookies. Usage data is grouped by a random ID created on your device and is not sent if you decline.
- The App is not directed to children under 14 (or the minimum age in your country), and we do not knowingly collect their data.
- Security: encrypted transfer (HTTPS), least-privilege access with two-factor authentication on provider accounts, and collecting only what we need.

## 7. Contact

- Privacy officer: Yuseung Jang, Representative
- Email: <tomokijang30@gmail.com>
- Operator: Ring (sole proprietorship) · Representative: Yuseung Jang

## 8. Changes

If we change this policy, we will post the new version on this page with its effective date. For important changes, such as collecting new kinds of data, we will give notice at least 7 days in advance.
