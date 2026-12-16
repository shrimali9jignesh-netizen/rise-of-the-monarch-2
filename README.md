# Rise of the Monarch — Phase 2

Mobile-first bilingual (English/Hindi) PWA starter, styled in Cream + Sage Green + White.

## Phase 2 features
- Habit tracker: add, complete, remove daily habits
- Goals planner: add goals and update progress
- Creator Studio: idea bank and quick script planner
- Daily journal with saved reflections
- Progress dashboard, daily completion and basic achievement badges
- Daily reminder setting and browser notifications (while app is open)
- Hindi / English interface toggle
- Export / import JSON backup
- Local browser storage and service-worker offline shell

## Use on Android phone
1. Extract the ZIP on your phone.
2. For a quick preview, open `index.html` in Chrome or a compatible browser. Some browsers restrict local-file features.
3. For install/offline support, upload the extracted folder to a static HTTPS host (such as GitHub Pages or Netlify), or use a local development server.
4. Open the HTTPS URL in Chrome → menu (⋮) → Install app / Add to Home screen.

## Important limitations
- This is a prototype, not a Play Store APK.
- Data is stored locally in this browser on this device. Export a backup before clearing site/browser data.
- Browser notifications are best-effort and currently work while the app page is open; they are not guaranteed after the browser is closed or the phone restricts background activity.
- No login, cloud sync, AI API, or server database is included yet.

## Next development stage
Cloud backup and account sync, reliable Android reminders, full streak calendar, custom habit schedules, accessibility and security review, then packaging/testing for Android.
