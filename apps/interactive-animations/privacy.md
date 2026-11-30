[# Privacy Policy

**Effective Date:** November 30, 2026

This privacy policy applies to the mobile application **Interactive Animations** (Package Name: `com.celestialapps.interactiveanimations`), developed and published by **CelestialApps** ("we", "us", or "Service Provider").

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

**Interactive Animations** stores all application preferences and user state locally on your device using Android `SharedPreferences` and WebView `localStorage`. This includes:

* Selected interface language (22 supported languages), audio, and visual preferences (e.g., Zen Mode)
* Bookmarked simulations, unlocked story chapters/eras, and virtual coin balance
* Local purchase verification status (ad-free entitlement)
* Randomly generated local app-instance identifier (`ia_install_id`) and feedback cooldown/draft state
* Optional custom folder URI selected via Android's Storage Access Framework (SAF) for saving canvas snapshots

There is no user registration, account creation, or login required to use the application. All 184 scientific simulations, interactive stories, and visualizations function offline on your device without background tracking.

### B. Voluntary Feedback & Bug Reports (CelestialApps Server)

Only when you **explicitly submit** a rating or bug report through the in-app Feedback dialog, the application sends a one-time encrypted HTTPS (`TLS`) request to CelestialApps' feedback endpoint (`https://api.celestialapps.org/interactive-animations/v1/feedback`). The transmitted payload contains strictly:

* Feedback type (`rating` or `bug`), optional numerical rating (`1–10`), and the text you entered
* Technical context needed to fix bugs: active simulation/page identifier, app version, selected app language, device locale, platform, and viewport dimensions
* A randomly generated anonymous installation UUID (created locally and not linked to your name, email, Google account, or hardware identifiers), used solely for rate-limiting and spam prevention

We do **not** collect your name, email address, contacts, or background usage analytics on our server.

### C. Device Storage & Snapshots (Gallery / SAF / Share)

When you explicitly tap the snapshot/camera button or choose a custom destination folder, the application uses Android's system **MediaStore API** or **Storage Access Framework (`ACTION_OPEN_DOCUMENT_TREE`)** solely to save generated PNG snapshots to your chosen gallery folder, or **Android FileProvider** when you choose to share an image via the system share sheet. The application never scans, indexes, or uploads unrelated photos or files from your device.

### D. Automatically Collected Data & Third-Party SDKs

To provide free access supported by advertising, process optional digital purchases, and support optional store ratings, **Interactive Animations** integrates official third-party software development kits (SDKs) provided by Google (`Google Mobile Ads`, `User Messaging Platform`, `Google Play Billing`, and `Google Play In-App Review`). These services may automatically collect certain device and usage telemetry, including:

* Android Advertising ID (AAID / Google Advertising ID)
* IP address (used to determine approximate coarse geographic location for regional ad delivery and consent compliance)
* Device model, operating system version, and app interaction / ad diagnostics
* Performance, diagnostic, and crash metrics

<hr>

## 3. In-App Purchases & Financial Data (Google Play Billing)

**Interactive Animations** offers optional digital in-app purchases, including consumable virtual coin packs and a one-time non-consumable "Remove Ads" purchase to permanently remove interstitial advertisements and unlock bonus hints:

* **Payment Processing:** All financial transactions and payment processing are handled exclusively through **Google Play In-App Billing** (`com.android.billingclient`).
* **No Financial Data Collection:** CelestialApps does **not** collect, view, process, or store sensitive financial details, including credit card numbers, debit card details, bank credentials, or billing addresses. All billing information is collected and managed securely by Google LLC.
* **Purchase Verification & Entitlement:** The application interacts with Google Play services to query purchase tokens, product identifiers, and order status (`PURCHASED`). This data is processed solely to verify your entitlements, credit purchased coin packs, and allow you to restore your ad-free entitlement across devices using the same Google Play account.

For more details on how Google processes payment transactions, please review:
* **Google Play Terms of Service:** [https://play.google.com/about/play-terms/](https://play.google.com/about/play-terms/)
* **Google Privacy Policy:** [https://policies.google.com/privacy](https://policies.google.com/privacy)

<hr>

## 4. Advertising, Consent & Ratings (Google AdMob, UMP & Play Review)

The free version of **Interactive Animations** displays **interstitial** and optional **rewarded** advertisements powered by **Google AdMob**. If you purchase the "Remove Ads" option, all interstitial advertisements are permanently disabled, ad-serving SDK calls are halted, and rewarded hint unlocks are granted without viewing ads.

Where required by regional law (including the EEA, UK, and Switzerland), the application uses **Google's User Messaging Platform (UMP) SDK** to obtain and manage your advertising consent preferences before requesting ads. The application may also invoke the native **Google Play In-App Review API** (`com.google.android.play:review`) to let Google Play optionally display an in-app rating prompt without transmitting personal data to CelestialApps.

Third-party service providers process data in accordance with their respective privacy policies:

* **Google Play Services:** [https://policies.google.com/privacy](https://policies.google.com/privacy)
* **Google AdMob:** [https://support.google.com/admob/answer/6128543?hl=en](https://support.google.com/admob/answer/6128543?hl=en)
* **How Google Uses Information From Apps:** [https://policies.google.com/technologies/partner-sites](https://policies.google.com/technologies/partner-sites)
* **Google Advertising Policies:** [https://policies.google.com/technologies/ads](https://policies.google.com/technologies/ads)

<hr>

## 5. How to Control Ads and Opt-Out

You have full control over advertising preferences and identifiers on your Android device:

1. **In-App Ad Removal:** You can make a one-time in-app purchase ("Remove Ads") directly within the application to permanently disable interstitial advertisements.
2. **Consent Preferences (UMP):** Where applicable (EEA/UK/Switzerland), you can manage consent preferences through Google's UMP consent prompt on initial launch.
3. **Resetting or Deleting Advertising ID:**
   * Open your device **Settings**.
   * Navigate to **Google → Ads** (or **Settings → Privacy → Ads** depending on your Android version).
   * Tap **Reset advertising ID** or **Delete advertising ID**.
   * You can also toggle **Opt out of Ads Personalization** where available.

Uninstalling the application immediately ceases all future data processing and removes local app preferences on your device. (Saved PNG snapshots in your device gallery remain under your control until you delete them.)

<hr>

## 6. Security & Data Retention

* **Data Encryption in Transit:** All network requests initiated by **Interactive Animations** (feedback submissions to `api.celestialapps.org`) and integrated Google SDKs (AdMob, UMP, Google Play Billing, and Google Play In-App Review) are encrypted in transit using standard Transport Layer Security (TLS/HTTPS).
* **Data Retention:** CelestialApps does not maintain user accounts or behavioral profiles. Voluntary bug reports and ratings sent to `api.celestialapps.org` are retained only as long as necessary to diagnose issues, review user feedback, and enforce anti-spam rate limits, and may be deleted upon request. Third-party providers (Google) retain transaction and advertising data in accordance with their established data retention schedules and statutory obligations.

<hr>

## 7. Children's Privacy (COPPA & GDPR-K)

**Interactive Animations** is designed for general audiences aged 13 and older. The Application is not intended for or directed at children under the age of 13.

We do not knowingly collect or solicit personal information from children under 13. If you believe that a child under 13 has provided personal data through integrated third-party services or the feedback form, please contact us at [celestialappstutanota@gmail.com](mailto:celestialappstutanota@gmail.com), and we will take immediate steps to address the request.

<hr>

## 8. Your Privacy Rights (GDPR / CCPA)

Under applicable international data protection regulations (including the European General Data Protection Regulation and the California Consumer Privacy Act), you hold rights regarding your personal data:

* **Right to Know / Access:** Inquire about data processed regarding your device or submitted feedback.
* **Right to Deletion / Erasure:** Request deletion of any identifiable information or submitted feedback records.
* **Right to Opt-Out:** Restrict the sharing of data for personalized advertising.
* **Non-Discrimination:** Exercising your privacy rights will not result in any penalty or denial of application functionality.

To exercise any of these rights, contact our Data Controller at [celestialappstutanota@gmail.com](mailto:celestialappstutanota@gmail.com).

<hr>

## 9. Changes to This Policy

We may update this Privacy Policy periodically to reflect changes in application features, monetization models, or legal requirements. The latest version will always be published on our official website with an updated effective date.

<hr>

## 10. Contact Information

For any questions, requests, or concerns regarding this policy, please reach out directly:

* **Developer:** CelestialApps
* **Email:** [celestialappstutanota@gmail.com](mailto:celestialappstutanota@gmail.com)
* **Official Website:** [https://celestialapps.github.io](https://celestialapps.github.io)
](https://api.celestialapps.org/interactive-animations/v1/feedback)
