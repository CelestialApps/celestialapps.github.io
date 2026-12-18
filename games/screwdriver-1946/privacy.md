# Privacy Policy

**Effective Date:** December 18, 2026

This privacy policy applies to the mobile game **The Screwdriver 1946** (Package Name: `com.celestialapps.screwdriver1946`), developed and published by **CelestialApps** ("we", "us", or "Service Provider").

<hr>

## 1. Data Controller Information

CelestialApps acts as the Data Controller responsible for the processing of your personal data:

* **Developer / Publisher:** CelestialApps
* **Address:** Universytetskyi Avenue, Kryvyi Rih, 50086, Ukraine
* **Contact Email:** [celestialappstutanota@gmail.com](mailto:celestialappstutanota@gmail.com)
* **Official Website:** [https://celestialapps.github.io](https://celestialapps.github.io)

<hr>

## 2. Information Collection and Storage

### A. Local Application Data (On-Device Storage)

**The Screwdriver 1946** is a single-player historical 1946 laboratory precision puzzle game. It stores your game progress, unlocks, and preferences strictly locally on your device using app-private WebView `localStorage` (`screwdriver1946_progress_v1`, `screwdriver1946_archive_v1`, `screwdriver1946_locale`, `screwdriver1946_review_v1`, and local entitlement cache). This includes:

* Campaign progression across all 45 laboratory shifts (Chapters I–III, unlocked shifts, best peak flux readings, minimum gap records, and S/A/B/C precision grades)
* Endless Record Shift best score and longest streak
* Selected 3D laboratory tool/wedge (including unlocked milestone and archive tools) and Blind Mode toggle
* Interface language (supporting 78 languages), audio mute, 16mm archival film filter, and optional device gyroscope tilt-steering preferences
* Local purchase entitlement cache (`secret_archive` / `supporter_pack`) and local cooldown metadata for optional Google Play In-App Review prompts

If you explicitly tap **Share Dossier**, the game renders a local PNG summary card in your device's temporary cache directory and hands it to the native Android Share sheet — CelestialApps never uploads or collects shared images.

We do **not** transmit, store, or maintain any of your gameplay data, scores, or sensor readings on our own remote servers. There is no user registration, account creation, or login required to play. All core 3D physics and campaign gameplay operate completely offline.

### B. Automatically Collected Data & Third-Party SDKs (Google AdMob & UMP)

To support ongoing development and offer the full 45-shift campaign for free, **The Screwdriver 1946** integrates third-party software development kits (SDKs) provided by Google. Unless you purchase the **Secret Archive Pack**, the free version displays periodic cooldown-paced **interstitial advertisements** between shifts (never during onboarding Shifts #1–#3 or active gameplay) and optional, user-initiated **rewarded video advertisements** (to trial the Forged Steel Chisel after consecutive failed attempts) powered by **Google AdMob**, and uses Google's **User Messaging Platform (UMP) SDK** to manage GDPR consent preferences where required.

These services may automatically collect certain device and usage telemetry, including:

* Android Advertising ID (AAID / Google Advertising ID)
* IP address (used to determine approximate coarse geographic location for regional ad delivery and consent jurisdiction)
* Device model, operating system version, and unique hardware identifiers
* Performance, diagnostic, and crash metrics

Third-party advertising and consent providers process data in accordance with their respective privacy policies:

* **Google Play Services:** [https://policies.google.com/privacy](https://policies.google.com/privacy)
* **Google AdMob:** [https://support.google.com/admob/answer/6128543?hl=en](https://support.google.com/admob/answer/6128543?hl=en)
* **How Google Uses Information From Apps:** [https://policies.google.com/technologies/partner-sites](https://policies.google.com/technologies/partner-sites)
* **Google Advertising Policies:** [https://policies.google.com/technologies/ads](https://policies.google.com/technologies/ads)

<hr>

## 3. In-App Purchases & Payment Processing (Google Play Billing)

**The Screwdriver 1946** offers optional one-time non-consumable purchases (**"Secret Archive Pack"**, product ID `com.celestialapps.screwdriver1946.secret_archive`, and **"Support the Lab"**, product ID `com.celestialapps.screwdriver1946.supporter_pack`) and an in-app **Restore Purchases** option processed exclusively through the official **Google Play Billing** infrastructure.

* **No Financial Data Collection:** CelestialApps does **not** collect, view, process, or store sensitive financial details, including credit card numbers, debit card details, bank credentials, or billing addresses. All billing information is collected and managed securely by Google LLC.
* **Purchase Verification & Entitlement:** The application interacts with Google Play services to query purchase tokens, product identifiers, and order status (`PURCHASED` / `PENDING`). This data is processed solely to verify your entitlement and allow you to restore purchases across devices using the same Google Play account. If you purchase the **Secret Archive Pack**, all advertisements (both interstitial and rewarded video prompts) are permanently disabled, alongside unlocking instant access to Chapters II–III, Endless Record Shift, Blind Mode (×2), and rare 3D wedges.

For more details on how Google processes payment transactions, please review:

* **Google Play Terms of Service:** [https://play.google.com/about/play-terms/](https://play.google.com/about/play-terms/)
* **Google Privacy Policy:** [https://policies.google.com/privacy](https://policies.google.com/privacy)

<hr>

## 4. How to Control Ads and Opt-Out

You have full control over advertising consent, preferences, and identifiers on your Android device:

1. **In-App Ad Removal:** You can make a one-time in-app purchase (**Secret Archive Pack**) directly inside the Logbook's **Archive** tab to permanently disable all advertisements.
2. **GDPR Consent (EEA / UK / Switzerland):** Eligible users are presented with Google's official UMP consent form to choose between personalized and non-personalized advertising.
3. **Resetting or Deleting Advertising ID:**
   * Open your device **Settings**.
   * Navigate to **Google → Ads** (or **Settings → Privacy → Ads** depending on your Android version).
   * Tap **Reset advertising ID** or **Delete advertising ID**.
   * You can also toggle **Opt out of Ads Personalization** where available.

Uninstalling the application or clearing app data in Android settings immediately deletes all locally stored game saves, scores, and preferences.

<hr>

## 5. Google Play In-App Review

The application integrates the official **Google Play In-App Review API** to allow players to optionally submit ratings and feedback directly through Google Play services. Interaction with the review dialog is handled securely and natively by Google Play in accordance with Google's Privacy Policy.

<hr>

## 6. Security & Data Retention

* **Data Encryption in Transit:** All network requests initiated by integrated Google SDKs (Google AdMob, Google UMP, Google Play Billing, Play Review) use standard Transport Layer Security (TLS/HTTPS).
* **Local Storage Security:** All player progress, preferences, and records remain exclusively on the user's physical device and are never exported to developer-controlled servers.
* **Data Retention:** CelestialApps does not host user databases or personal profiles. Third-party providers (Google) retain transaction and advertising telemetry in accordance with their established data retention schedules and statutory obligations.

<hr>

## 7. Children's Privacy (COPPA & GDPR-K)

**The Screwdriver 1946** is designed for general audiences aged 13 and older. The application is not intended for or directed at children under the age of 13, and we do not knowingly collect any personal information from children under 13.

If you are a parent or guardian and believe that personal data has inadvertently been provided through integrated third-party services, please contact us at [celestialappstutanota@gmail.com](mailto:celestialappstutanota@gmail.com), and we will take immediate steps to address the request.

<hr>

## 8. Your Privacy Rights (GDPR / CCPA)

Under international data protection regulations, including the European General Data Protection Regulation (GDPR) and the California Consumer Privacy Act (CCPA), you hold rights regarding your personal data:

* **Right to Access / Know:** You have the right to know what personal data is processed regarding your device.
* **Right to Erasure / Deletion:** You can delete all locally stored data at any time by uninstalling the application or clearing app data in Android settings, or contact us regarding third-party inquiries.
* **Right to Opt-Out / Withdraw Consent:** Restrict personalized advertising via your Android settings, via the Google UMP consent dialog, or via in-app ad removal.
* **Non-Discrimination:** Exercising your privacy rights will not result in any penalty or denial of core gameplay functionality.

To exercise any of these rights, contact our Data Controller at [celestialappstutanota@gmail.com](mailto:celestialappstutanota@gmail.com).

<hr>

## 9. Changes to This Policy

We may update this Privacy Policy periodically to reflect changes in game features, monetization models, or legal requirements. The latest version will always be published on our official website with an updated effective date.

<hr>

## 10. Contact Information

For any questions, requests, or concerns regarding this Privacy Policy, please reach out directly:

* **Developer:** CelestialApps
* **Email:** [celestialappstutanota@gmail.com](mailto:celestialappstutanota@gmail.com)
* **Official Website:** [https://celestialapps.github.io](https://celestialapps.github.io)
