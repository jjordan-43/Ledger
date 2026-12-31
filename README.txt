LEDGER — INSTALLING ON ANDROID
================================

This folder is a complete, self-contained web app. It needs to be hosted
somewhere with HTTPS before Android will offer a real "Install app" — Chrome
won't treat a file opened directly from your phone's storage as installable.
Two free, no-fuss ways to get that HTTPS hosting:

OPTION A — GitHub Pages (free, needs a GitHub account)
  1. Create a new repository on github.com (public is fine, no need to make it private).
  2. Upload every file in this folder to that repository (drag-and-drop on
     github.com works, or use git if you're comfortable with it).
  3. In the repository, go to Settings > Pages, set Source to your main
     branch, and save.
  4. GitHub gives you a URL like https://<username>.github.io/<repo>/ —
     that's your app's address.

OPTION B — Netlify Drop (free, no account needed for a quick link)
  1. Go to https://app.netlify.com/drop in a browser on your computer.
  2. Drag this whole folder onto the page.
  3. Netlify gives you an HTTPS URL immediately.

INSTALLING ON YOUR PHONE
  1. Open that HTTPS URL in Chrome on your Android phone.
  2. Chrome will either show an "Install app" banner, or you can tap the
     three-dot menu and choose "Install app" / "Add to Home screen".
  3. It installs like a normal app: its own icon, opens full-screen with no
     browser bar, and shows up in Android's Settings > Apps so it can be
     uninstalled the normal way if you ever want to.

FIRST RUN
  The app will ask you to set your name and your own access code the first
  time it opens — there's no default PIN built in.

PHONE AND TABLET LAYOUT
  On screens under 768 px wide, Ledger switches to an Android-style layout:
  a top bar with the season label, a bottom navigation bar with icons, large
  touch targets and stacked forms. On laptops it keeps the sidebar layout.
  All styling is bundled, so the app also opens offline after the first visit.

UPDATING AN INSTALLED COPY
  After uploading this build, close and reopen the installed app twice. The
  first open fetches the new files, the second runs them.

SYNCING ACROSS DEVICES (PHONE, TABLET, LAPTOP) WITH A GOOGLE ACCOUNT
  This stores your data in a private, hidden folder in your own Google
  account's Drive, not your visible files and not email. To turn it on you
  need a Google OAuth Client ID, which only you can create (it is tied to
  your Google account and your app's web address):

  1. Go to https://console.cloud.google.com and sign in with the Gmail
     account where you want the data kept.
  2. Create a new project (any name).
  3. Find and enable the "Google Drive API".
  4. Open the OAuth consent screen (also labelled Google Auth Platform).
     Choose External and fill in an app name and your email. Under
     Audience, add your own Gmail as a Test user. Under Data Access, add
     the scope .../auth/drive.appdata.
  5. Go to Credentials > Create OAuth client ID > Web application. Under
     Authorized JavaScript origins, add the ORIGIN of your app's address:
     for example https://yourname.github.io  (no path, no trailing slash,
     so not https://yourname.github.io/ledger/).
  6. Copy the Client ID (it ends in .apps.googleusercontent.com).
  7. On your first device, enter some data, then open Settings > "Sync
     across devices with a Google account". Name the device (Phone,
     Tablet or Laptop), paste the Client ID and tap "Connect Google
     account". Google will warn that the app is unverified: that is your
     own test project, so choose Advanced and continue.
  8. On each other device, install the app, do the first-run setup, then
     repeat step 7 with the same Client ID and a different device name.

  HOW SYNC BEHAVES
  Nothing syncs on its own. When you connect, tap "Check cloud", or open
  the app while connected, the app compares the file in Drive with the
  data on the device you are holding and shows a confirmation screen:
  which device the file came from, when it was last updated, and its
  size, beside the same details for this device. Nothing changes until
  you tap Confirm sync.

  A file is only offered when it is BOTH more recently updated AND larger.
  If neither copy is both (for example the newer file is smaller because
  entries were deleted), the app pauses and changes nothing. You can still
  override and choose which copy to keep, but the other copy is replaced
  completely, so only do that when you are sure.

  Pulling a file onto a device replaces everything on it, including the
  name and access code. A yellow bar reminds you when this device has
  changes that have not been synced. There is no merging of edits, so
  sync before you start editing on a different device.

  This needs an internet connection; without one the app keeps working
  from what is already saved on that device.

WHAT THIS ISN'T
  This is a Progressive Web App, not a native Android package (.apk). It
  won't appear on the Google Play Store, and it can't ask for fingerprint or
  face unlock — that needs a real native build (React Native or Flutter),
  which is a separate, larger project from this file.
