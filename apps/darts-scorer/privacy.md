# Privacy Policy

**Effective Date:** December 13, 2026

This privacy policy applies to the mobile application **Darts Scorer: 501 Checkout Helper** (Package Name: `com.celestialapps.dartsscorer`), developed and published by **CelestialApps** ("we", "us", or "Service Provider").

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

**Darts Scorer: 501 Checkout Helper** is an offline darts scoreboard, checkout calculator, and training companion supporting 501/301/701, Cricket, DartBot, and practice drills. It stores your match records, statistics, and preferences strictly locally on your device using **Android Room (SQLite)**, **Jetpack DataStore Preferences**, and app-private **SharedPreferences**. This includes:

* Completed match history and per-player statistics (game rules, player names, legs and sets won, 3-dart and first-9 averages, 100+/140+/180 counts, highest checkout, best leg darts, and double-out percentages)
* Active match recovery snapshot (enabling you to resume an interrupted match if the app is closed)
* Setup and feedback preferences (preferred mode, Double-In/Out rules, player names, DartBot target average, keypad vs. canvas dartboard input mode, sound effects, on-device Text-to-Speech caller toggle, and haptic vibration toggle)
* Training mode personal bests (121 Ladder peak level, checkout streak, Around the Clock lowest darts, and Bob's 27 high score)
* Local purchase verification cache (`ads_removed` entitlement status), interstitial pacing counter, and In-App Review prompt cooldown metadata (`darts_review_prefs`)

We do **not** transmit, store, upload, or maintain any of your player names, match histories, statistics, or training scores on our own remote servers. There is no user registration, account creation, or login required to use the application. All scoring, algorithmic checkout suggestions, DartBot simulation, Cricket rules, training modes, audio tones, and voice calls operate completely offline.

### B. Automatically Collected Data & Third-Party SDKs (Google AdMob, UMP & Play Review)

To support ongoing development and offer the application for free, **Darts Scorer: 501 Checkout Helper** integrates third-party software development kits (SDKs) provided by Google. Unless you purchase the ad-free option, the free version displays an anchored adaptive bottom **banner** advertisement on the Home and Statistics screens only (never during active scoring or training) and cooldown-paced **interstitial** advertisements between completed matches powered by **Google AdMob** (at most once every 3 games and subject to a minimum 90-second cooldown). The app also uses Google's **User Messaging Platform (UMP) SDK** to manage GDPR consent preferences where required, and the **Google Play In-App Review SDK** to present optional Play Store rating prompts.

These services may automatically collect certain device and usage telemetry, including:

* Android Advertising ID (AAID / Google Advertising ID)
* IP address (used to determine approximate coarse geographic location for regional ad delivery and consent jurisdiction)
* Device model, operating system version, and unique hardware identifiers
* Performance, diagnostic, and crash metrics

Third-party advertising, consent, and Play services process data in accordance with their respective privacy policies:

* **Google Play Services:** [https://policies.google.com/privacy](https://policies.google.com/privacy)
* **Google AdMob:** [https://support.google.com/admob/answer/6128543?hl=en](https://support.google.com/admob/answer/6128543?hl=en)
* **How Google Uses Information From Apps:** [https://policies.google.com/technologies/partner-sites](https://policies.google.com/technologies/partner-sites)
* **Google Advertising Policies:** [https://policies.google.com/technologies/ads](https://policies.google.com/technologies/ads)

<hr>

## 3. In-App Purchases & Payment Processing (Google Play Billing)

**Darts Scorer: 501 Checkout Helper** offers an optional one-time non-consumable purchase (**"Remove Ads"**, product ID `remove_ads`) and an in-app **Restore Purchase** option processed exclusively through the official **Google Play Billing** infrastructure.

* **No Financial Data Collection:** CelestialApps does **not** collect, view, process, or store sensitive financial details, including credit card numbers, debit card details, bank credentials, or billing addresses. All billing information is collected and managed securely by Google LLC.
* **Purchase Verification & Entitlement:** The application interacts with Google Play services to query purchase tokens, product identifiers, and order status (`PURCHASED`). This data is processed solely to verify your entitlement to the ad-free version and to allow you to restore your purchase across devices using the same Google Play account. If you purchase "Remove Ads", all banner and interstitial advertisements are permanently disabled.

For more details on how Google processes payment transactions, please review:

* **Google Play Terms of Service:** [https://play.google.com/about/play-terms/](https://play.google.com/about/play-terms/)
* **Google Privacy Policy:** [https://policies.google.com/privacy](https://policies.google.com/privacy)

<hr>

## 4. How to Control Ads and Opt-Out

You have full control over advertising consent, preferences, and identifiers on your Android device:

1. **In-App Ad Removal:** You can make a one-time in-app purchase ("Remove Ads") directly on the Home screen to permanently disable all advertisements.
2. **Managing Consent Preferences (EEA / UK / Switzerland):** Where required by regional law, you can update or withdraw your advertising consent choices at any time using the **Privacy Settings** option on the Home screen.
3. **Resetting or Deleting Advertising ID:**
   * Open your device **Settings**.
   * Navigate to **Google → Ads** (or **Settings → Privacy → Ads** depending on your Android version).
   * Tap **Reset advertising ID** or **Delete advertising ID**.
   * You can also toggle **Opt out of Ads Personalization** where available.

Uninstalling the application or clearing app data in Android settings immediately deletes all locally stored match history, player statistics, preferences, and training records.

<hr>

## 5. Security & Data Retention

* **Data Encryption in Transit:** All network requests initiated by integrated Google SDKs (Google AdMob, Google UMP, Google Play Billing, Google Play In-App Review) use standard Transport Layer Security (TLS/HTTPS).
* **Local Storage Security:** All player names, match logs, statistics, and preferences remain exclusively on the user's physical device and are never transmitted to developer-controlled servers.
* **Data Retention:** CelestialApps does not host user databases or personal profiles. Third-party providers (Google) retain transaction and advertising telemetry in accordance with their established data retention schedules and statutory obligations.

<hr>

## 6. Children's Privacy (COPPA & GDPR-K)

**Darts Scorer: 501 Checkout Helper** is designed for general audiences aged 13 and older. The application is not intended for or directed at children under the age of 13, and we do not knowingly collect any personal information from children under 13.

If you are a parent or guardian and believe that personal data has inadvertently been provided through integrated third-party services, please contact us at [celestialappstutanota@gmail.com](mailto:celestialappstutanota@gmail.com), and we will take immediate steps to address the request.

<hr>

## 7. Your Privacy Rights (GDPR / CCPA)

Under international data protection regulations, including the European General Data Protection Regulation (GDPR) and the California Consumer Privacy Act (CCPA), you hold rights regarding your personal data:

* **Right to Access / Know:** You have the right to know what personal data is processed regarding your device.
* **Right to Erasure / Deletion:** You can clear saved match history inside the Statistics screen or delete all locally stored data at any time by uninstalling the application or clearing app data in Android settings, or contact us regarding third-party inquiries.
* **Right to Opt-Out / Withdraw Consent:** Restrict personalized advertising via your Android settings or by updating your choice via the Google Consent dialog / **Privacy Settings** / in-app ad removal.
* **Non-Discrimination:** Exercising your privacy rights will not result in any penalty or denial of core application functionality.

To exercise any of these rights, contact our Data Controller at [celestialappstutanota@gmail.com](mailto:celestialappstutanota@gmail.com).

<hr>

## 8. Changes to This Policy

We may update this Privacy Policy periodically to reflect changes in application features, monetization models, or legal requirements. The latest version will always be published on our official website with an updated effective date.

<hr>

## 9. Contact Information

For any questions, requests, or concerns regarding this Privacy Policy, please reach out directly:

* **Developer:** CelestialApps
* **Email:** [celestialappstutanota@gmail.com](mailto:celestialappstutanota@gmail.com)
* **Official Website:** [https://celestialapps.github.io](https://celestialapps.github.io)
