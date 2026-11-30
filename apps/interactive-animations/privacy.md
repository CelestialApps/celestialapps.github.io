# Privacy Policy

**Effective Date:** November 30, 2026

This privacy policy applies to the mobile application **Interactive Animations** (Package Name: `com.celestialapps.interactiveanimations`), developed and published by **CelestialApps** ("we", "us", or "Service Provider").

---

## 1. Data Controller Information

CelestialApps acts as the Data Controller responsible for the processing of your personal data:

* **Developer / Publisher:** CelestialApps
* **Address:** Universytetskyi Avenue, Kryvyi Rih, 50086, Ukraine
* **Contact Email:** [celestialappstutanota@gmail.com](mailto:celestialappstutanota@gmail.com)
* **Official Website:** [https://celestialapps.github.io](https://celestialapps.github.io)

---

## 2. Information Collection and Storage

### A. Local Application Data (On-Device Storage)

**Interactive Animations** stores all app preferences and user state locally on your device using Android `SharedPreferences` and WebView `localStorage`. This includes:

* Selected interface language (22 supported languages) and audio/zen preferences
* Bookmarked simulations, unlocked chapters/eras, and virtual coin balance
* Local purchase entitlement state (`no_ads`) synchronized with Google Play Billing
* Optional custom device folder URI chosen via Android's system Storage Access Framework (SAF) when saving canvas snapshots

We do **not** require user registration, account creation, or login, and we do **not** transmit your local preferences, saved images, or usage history to our own servers. All 184 scientific simulations, interactive stories, and visualizations run completely offline on your device.

### B. Device Storage & Snapshots

When you explicitly tap the snapshot/camera button or choose a custom save folder, the app uses Android's system MediaStore API or Storage Access Framework (`ACTION_OPEN_DOCUMENT_TREE`) solely to save generated PNG images to your chosen gallery folder or share them via Android's share sheet (`FileProvider`). The app never scans or reads unrelated photos or files on your device.

### C. Automatically Collected Data & Third-Party SDKs

To support free access via advertising, process optional in-app purchases, and request optional store ratings, the app integrates official Google SDKs:

* **Google Mobile Ads (AdMob) & User Messaging Platform (UMP):** May collect Advertising ID, IP address, coarse location, device characteristics, and ad interaction diagnostics in accordance with [Google's Privacy & Terms](https://policies.google.com/privacy) and regional consent rules (GDPR / EEA / UK via UMP).
* **Google Play Billing Library:** Processes optional digital purchases (coin packs and Ad-Free entitlement). Payment credentials and billing information are handled exclusively by Google Play; CelestialApps only receives a purchase token/status from Google Play.
* **Google Play In-App Review API:** Allows Google Play to optionally display an in-app rating prompt without transmitting personal data to CelestialApps.

---

## 3. Children's Privacy

We do not knowingly collect personally identifiable information from children under the age of 13 (or applicable age of digital consent in your jurisdiction). If you believe a child has provided personal data through third-party ad services, please contact us so we can assist.

---

## 4. Your Rights & Controls

* **Ad Consent & Opt-Out:** Where required by law (e.g., EEA/UK), you are presented with a UMP consent dialog on first launch. You can also reset or limit your Advertising ID at any time in your Android device settings (*Settings → Google → Ads*).
* **Local Data Deletion:** Clearing app storage or uninstalling **Interactive Animations** immediately removes all locally stored preferences and state on your device. Saved PNG snapshots remain in your gallery until you delete them.

---

## 5. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Changes will be posted on this page with an updated Effective Date.

## 6. Contact Us

If you have any questions about this Privacy Policy, please contact us at [celestialappstutanota@gmail.com](mailto:celestialappstutanota@gmail.com).
