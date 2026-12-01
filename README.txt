# ShapeUp 30 — Android-installable fitness tracker

This is a local-first Progressive Web App (PWA). It is designed to be installed from Chrome on Android and stores your profile, meals, workouts, weigh-ins and measurements in the browser's local IndexedDB database.

## Important: Android installation
This package is a PWA, not a signed APK. Android Chrome can install it as an app once it is hosted on an HTTPS website. A native APK would require an Android build/signing environment.

### Easiest install route
1. Extract this ZIP on your computer.
2. Upload the contents of this folder to a static HTTPS host (for example, a private GitHub Pages site or a static hosting provider).
3. Open the HTTPS address in Chrome on your Android phone.
4. Open Chrome's menu (⋮) and choose **Install app** or **Add to Home screen**.
5. Open ShapeUp 30 from your home screen. After the first load, its app shell is cached for offline use.

You can also test locally on a computer with Python:
`python -m http.server 8000`
Then open `http://localhost:8000`. Service worker installation requires localhost or HTTPS.

## Data safety
- App records are saved in IndexedDB on the device/browser where you use the app.
- Use **Profile & backup → Download backup** regularly.
- To move to another phone, open ShapeUp 30 there and use **Restore backup**.
- Clearing Chrome site data, uninstalling/resetting browser data, or changing browser profiles may delete local records. Backups are essential.
- This version does not automatically sync across devices and does not upload health data to a server.

## Included
- Adult calorie and macro estimate (Mifflin–St Jeor + activity multiplier + modest starting surplus)
- Protein, carbohydrate and fat targets
- Indian food list with approximate nutrition values and portion-based logging
- Monday / Wednesday / Friday strength plan
- Daily exercise completion tracking
- Weight and optional body-measurement history
- Simple trend-based weight projections (not a guaranteed forecast)
- JSON backup export and restore

## Health note
Nutrition values are estimates and vary by recipe, brand and portion. The calorie calculator is a starting estimate, not medical advice. If you are underweight for your height, have unexplained weight loss, missed/irregular periods, a medical condition, or concerns about eating enough, consult a qualified clinician or registered dietitian before pursuing a weight-gain target. Stop exercise for sharp pain, dizziness or unusual symptoms.
