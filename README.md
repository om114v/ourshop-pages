# OurShop Pages (`com.ourshop.app`)

Static website hosting the official overview, Privacy Policy, Terms of Use, and Support pages for the **OurShop** Android barcode scanning & billing app (`com.ourshop.app`).

## Files

- `index.html` — App overview and navigation hub
- `privacy-policy.html` — Privacy Policy for Google Play Console
- `terms.html` — Terms of Use and merchant verification disclaimer
- `support.html` — Support email, FAQ, and local data deletion guide
- `assets.html` — Unlisted Play Store Asset Studio (`1024×500` Feature Graphic, `512×512` App Icon, `1080×1920` Phone UI slides)
- `404.html` — Fallback error page
- `styles.css` — Responsive shared stylesheet (no external CDNs)
- `.nojekyll` — Disables Jekyll processing on GitHub Pages

---

## GitHub Pages Setup

> **Note:** On GitHub Free, GitHub Pages requires the repository to be **public**, and Google Play requires the Privacy Policy URL to be publicly accessible without login.

1. Create an empty **public** repository named `ourshop-pages` under `https://github.com/om114v` (do **not** initialize with a README or license on GitHub).
2. Push this local `main` branch:

```powershell
git -C D:\projects\Akshar\OurShop_pages remote add origin https://github.com/om114v/ourshop-pages.git
git -C D:\projects\Akshar\OurShop_pages push -u origin main
```

3. Open the repository on GitHub and go to **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` and folder `/ (root)`
   - Click **Save**
4. Wait ~1 minute for GitHub Actions (`pages-build-deployment`) to finish, then verify the live URLs:
   - Home: `https://om114v.github.io/ourshop-pages/`
   - Privacy Policy: `https://om114v.github.io/ourshop-pages/privacy-policy.html`
   - Terms of Use: `https://om114v.github.io/ourshop-pages/terms.html`
   - Support: `https://om114v.github.io/ourshop-pages/support.html`
   - Store Assets Studio (unlisted): `https://om114v.github.io/ourshop-pages/assets.html`

---

## Google Play Console Checklist (`com.ourshop.app`)

| Play Console Section | Recommended Value |
| --- | --- |
| **App content → Privacy policy** | `https://om114v.github.io/ourshop-pages/privacy-policy.html` |
| **Store settings → Email address** | `om114vanara@gmail.com` |
| **Store settings → Website** | `https://om114v.github.io/ourshop-pages/support.html` (or `https://om114v.github.io/ourshop-pages/`) |
| **App content → App access** | All functionality in the app is available without any access restrictions (no login/account). |
| **App content → Ads** | No, my app does not contain ads. |
| **App content → Data safety** | Developer collects/shares **No** user data (`AsyncStorage` draft bill stays purely on-device; camera frames stay in memory). Note: verify Play Console's automated APK/AAB SDK scan after uploading `app-release.aab`, since `com.google.mlkit:barcode-scanning` and Play Services base libraries merge `INTERNET` / `ACCESS_NETWORK_STATE`. |
| **Camera Permission (`CAMERA`)** | Used solely for live on-device Code-128 price barcode scanning (`scanBarcode`); users can still dismiss the camera (`✕`) and tap `+ Add Manual`. |
