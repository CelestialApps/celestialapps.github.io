# Privacy Policy

**Effective Date:** December 9, 2026

This privacy policy applies to the mobile application **Tile & Deck Layout** (Package Name: `com.celestialapps.tiledeck`), developed and published by **CelestialApps** ("we", "us", or "Service Provider").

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

**Tile & Deck Layout** is a visual layout planner and material calculator for tile, decking, and fencing. It stores your saved projects, layout configurations, and preferences strictly locally on your device using Android `SharedPreferences` and app-private internal storage. This includes:

* Room, terrace, and fence project workspaces (dimensions, cutouts, obstacle coordinates, custom polygon vertices, material sizes, offsets, waste margin, and pricing/labor settings)
* Display and localization preferences (selected measurement units, currency option, sunlight high-contrast toggle)
* Optional contractor branding profile (company/crew name, contact text, and a locally scaled copy of an optional logo image selected via the Android file/photo picker, stored only on your device)
* Locally generated export blueprints (PDF / PNG files created strictly when you initiate an export and shared only via the Android system share sheet)
* Local purchase verification cache (`is_ad_free` entitlement status) and In-App Review prompt cooldown metadata

We do **not** transmit, store, upload, or maintain any of your projects, floorplans, quotes, logos, or exported blueprints on our own remote servers. There is no user registration, account creation, or login required to use the application. All core layout calculations, 2D/3D previews, sensor slope/angle tools, and PDF/PNG exports operate completely offline.

### B. Optional Hardware Sensors & Permissions

Certain optional field-measurement tools in **Tile & Deck Layout** request device permissions **only** when you explicitly choose to open them:

* **Camera (`CAMERA`) for AR Measure:** Used exclusively to measure walls and surfaces in real time on your device using **Google Play Services for AR (ARCore)**. Camera frames and spatial hit data are processed strictly in volatile memory during the measurement session and are **never** recorded, stored, or uploaded by CelestialApps.
* **Bluetooth Low Energy (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT` with `neverForLocation`; legacy `BLUETOOTH`, `BLUETOOTH_ADMIN`, `ACCESS_FINE_LOCATION` on Android 11 and earlier) for Laser (BLE):** Used exclusively to scan for and receive distance readings from compatible external laser distance meters (such as Bosch GLM or Leica DISTO). Precise location data is never collected, accessed, or stored.
* **Motion Sensors (Accelerometer & Magnetometer):** Used in real time on-device when opening the Wall Angle & Slope tool, requiring no runtime permission and creating no stored logs.

### C. Automatically Collected Data & Third-Party SDKs (Google AdMob, UMP & Play Review)

To support ongoing development and offer the application for free, **Tile & Deck Layout** integrates third-party software development kits (SDKs) provided by Google. Unless you purchase the ad-free **PRO** upgrade, the free version displays an anchored adaptive bottom **banner** advertisement and cooldown-paced pre-export **interstitial** advertisements powered by **Google AdMob** (at most once every 90 seconds), and uses Google's **User Messaging Platform (UMP) SDK** to manage GDPR consent preferences where required. The application also uses the **Google Play In-App Review SDK** to present optional Play Store rating prompts.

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

**Tile & Deck Layout** offers an optional one-time non-consumable purchase (**"PRO & Remove Ads"**, product ID `remove_ads`) processed exclusively through the official **Google Play Billing** infrastructure.

* **No Financial Data Collection:** CelestialApps does **not** collect, view, process, or store sensitive financial details, including credit card numbers, debit card details, bank credentials, or billing addresses. All billing information is collected and managed securely by Google LLC.
* **Purchase Verification & Entitlement:** The application interacts with Google Play services to query purchase tokens, product identifiers, and order status (`PURCHASED`). This data is processed solely to verify your entitlement to the ad-free PRO version (along with unlocking unlimited saved projects, multi-room consolidated PDF quotes, PDF crew branding, and contractor labor cost calculations) and to allow you to restore purchases across devices using the same Google Play account. If you purchase "PRO & Remove Ads", all banner and interstitial advertisements are permanently disabled.

For more details on how Google processes payment transactions, please review:

* **Google Play Terms of Service:** [https://play.google.com/about/play-terms/](https://play.google.com/about/play-terms/)
* **Google Privacy Policy:** [https://policies.google.com/privacy](https://policies.google.com/privacy)

<hr>

## 4. How to Control Ads, Permissions, and Opt-Out

You have full control over advertising consent, preferences, hardware permissions, and identifiers on your Android device:

1. **In-App Ad Removal:** You can make a one-time in-app purchase ("PRO & Remove Ads") directly within the application to permanently disable all advertisements.
2. **Resetting or Deleting Advertising ID:**
   * Open your device **Settings**.
   * Navigate to **Google → Ads** (or **Settings → Privacy → Ads** depending on your Android version).
   * Tap **Reset advertising ID** or **Delete advertising ID**.
   * You can also toggle **Opt out of Ads Personalization** where available.
3. **Revoking Hardware Permissions:** You can grant or revoke Camera or Bluetooth permissions at any time via **Settings → Apps → Tile & Deck Layout → Permissions**.

Uninstalling the application or clearing app data in Android settings immediately deletes all locally stored projects, preferences, contractor logos, and cached files.

<hr>

## 5. Security & Data Retention

* **Data Encryption in Transit:** All network requests initiated by integrated Google SDKs (Google AdMob, Google UMP, Google Play Billing, Google Play In-App Review) use standard Transport Layer Security (TLS/HTTPS).
* **Local Storage Security:** All user projects, measurements, contractor branding profiles, and exported layouts remain exclusively on the user's physical device and are never transmitted to developer-controlled servers.
* **Data Retention:** CelestialApps does not host user databases or personal profiles. Third-party providers (Google) retain transaction and advertising telemetry in accordance with their established data retention schedules and statutory obligations.

<hr>

## 6. Children's Privacy (COPPA & GDPR-K)

**Tile & Deck Layout** is designed for general audiences aged 13 and older. The application is not intended for or directed at children under the age of 13, and we do not knowingly collect any personal information from children under 13.

If you are a parent or guardian and believe that personal data has inadvertently been provided through integrated third-party services, please contact us at [celestialappstutanota@gmail.com](mailto:celestialappstutanota@gmail.com), and we will take immediate steps to address the request.

<hr>

## 7. Your Privacy Rights (GDPR / CCPA)

Under international data protection regulations, including the European General Data Protection Regulation (GDPR) and the California Consumer Privacy Act (CCPA), you hold rights regarding your personal data:

* **Right to Access / Know:** You have the right to know what personal data is processed regarding your device.
* **Right to Erasure / Deletion:** You can delete all locally stored data at any time by uninstalling the application or clearing app data in Android settings, or contact us regarding third-party inquiries.
* **Right to Opt-Out / Withdraw Consent:** Restrict personalized advertising via your Android settings or by opting out via the Google Consent dialog / in-app ad removal.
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
