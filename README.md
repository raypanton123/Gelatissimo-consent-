# Gelatissimo ad consent app

A one-page, offline-friendly consent form for people appearing in a Gelatissimo advertisement.
Open `index.html` in a browser on a tablet or phone and hand it to people. It takes about 30 seconds per person.

- Name, email/mobile, 18+ check (a parent or guardian signs for under-18s), optional selfie
- Opt-in switches for TV, social media, in-store and website use
- Finger signature and an "I agree" tick
- Staff screen: tap the logo 5 times and enter the PIN (default `1234`, change it in `CONFIG`)
- Export to CSV, a full JSON backup with signatures, or print/PDF

Records are saved only in the browser on the device that collected them. Export them at the end of each day.
The terms are a starting point and should be checked by your legal or marketing team.

## Under-18s: email the parent

If someone is under 18 they can choose **"Email my parent"**. The tablet opens a ready-to-send email
with a link. The parent opens it on their phone, signs, and taps **Send my approval**, which emails the
signed approval to `CONFIG.teamEmail`. Staff open the link in that email on the tablet (in Safari, not a
home-screen shortcut) and tap **Save to records**. The record changes from "Waiting for parent" to "Parent approved".

The details travel inside the link itself (after the `#`), so no server or database is needed.
