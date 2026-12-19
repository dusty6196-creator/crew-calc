# Crew Calc

Zero-build, offline-first PWA for iPhone Safari work phones combining **PitchPad** (phone tilt sensor + rise/run calculator) and **NFA Vent Calc** (attic ventilation sizing).

## Files

- `index.html` — Single-file app (HTML, CSS, and JS)
- `manifest.json` — Web App Manifest for standalone Home Screen mode
- `sw.js` — Cache-first offline Service Worker
- `icon.svg` — Vector roof-line app icon
- `apple-touch-icon.png` — 180×180 PNG Home Screen icon for iOS Safari

---

## 1. Create a GitHub Repo & Push

1. Go to <https://github.com/new> and create a new repository named `crew-calc` (public or private). Do **not** initialize it with a README, `.gitignore`, or license.
2. From this project folder, run:

```powershell
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/crew-calc.git
git push -u origin main
```

---

## 2. Deploy as a Static Site on Vercel (HTTPS)

iOS Safari requires **HTTPS** for Service Workers and `DeviceOrientationEvent` motion permissions.

1. Go to <https://vercel.com/new> and sign in with GitHub.
2. Click **Import** next to your `crew-calc` repository.
3. Leave all build settings at their defaults (no build command needed — **Framework Preset: Other**).
   - **Build Command:** *(empty)*
   - **Output Directory:** `.` *(or leave blank)*
4. Click **Deploy**.
5. Wait ~15 seconds and open the generated `https://crew-calc-xxxx.vercel.app` URL on your iPhone.

Every future push to `main` automatically redeploys.

---

## 3. Bump the Service Worker Cache Version on Updates

Because `sw.js` uses a **cache-first** strategy, phones won't download updated code until the cache name changes.

1. Open `sw.js`.
2. Increment the `CACHE` version string on line 2:

```js
const CACHE = 'crew-calc-v2'; // was 'crew-calc-v1'
```

3. Commit and push to `main`:

```powershell
git add index.html sw.js
git commit -m "Update app and bump cache to v2"
git push
```

4. On the iPhone, open the app once while online, close it completely, and reopen it to load the new cached version.

---

## 4. iPhone Install & Airplane Mode Offline Checklist

- [ ] Open the Vercel `https://...` URL in **Safari** on the iPhone (not Chrome or in-app browser).
- [ ] Confirm the green top banner appears: *"Tap Share → Add to Home Screen to install offline."*
- [ ] Wait 1–2 seconds and confirm the subtle **OFFLINE READY • CACHED** pill appears in the header.
- [ ] Tap the **Share** icon → **Add to Home Screen** → **Add**.
- [ ] Close Safari, then launch **Crew Calc** from the Home Screen icon.
- [ ] Confirm the app opens full-screen (no Safari address bar) and the install banner is hidden.
- [ ] On **PitchPad**, tap **Enable Sensor**, allow Motion & Orientation access, tilt the phone, and test **Freeze / Resume**.
- [ ] Turn on **Airplane Mode** (Wi-Fi & Cellular off).
- [ ] Force-close **Crew Calc** from the iPhone app switcher, then reopen it from the Home Screen.
- [ ] Verify both **PitchPad** (Rise/Run + Sensor) and **NFA Vent Calc** load and calculate normally with no internet connection.
