# Scanoo Privacy Policy

[中文](privacy.md)

Effective date: December 18, 2026

Scanoo (“the app”) is built on one idea: **your documents belong to you and stay on your device. They’re also stored in your own Google Drive only if you choose to back them up.**

## We don’t collect any data

- The app doesn’t need an account and never asks for your name, email, phone number or other personal information.
- The app has no ads and uses no analytics, tracking or measurement tools.
- We don’t run any servers that store user data, so we can’t see or access any of your documents.

## Where your data is stored

- The pages you scan, the PDFs you import, categories, memos, paper copy locations, due dates, receipt records (number, date, amount, store, items), and any PDF passwords you ask the app to remember are stored only in the app’s storage on your device.
- When App lock is on, all of this is encrypted with the passcode you set. If you forget the passcode, the data can’t be recovered.
- If you connect Google Drive (optional), your documents are also backed up to your own Drive. When you use “Free up phone space” to keep documents only in the cloud, those PDFs are stored only in your Drive, and your device keeps the thumbnails, recognized text and marks.
- Text recognition (OCR), wrinkle flattening, compression, redaction and every PDF tool run on your device. Your files aren’t sent anywhere.

## What permissions are used for

- **Camera**: used only while you scan. Captured images stay on your device.
- **Files**: used only when you choose to import or export, to read or save the files you pick.
- **Notifications (optional)**: used only to show how many documents are due soon on the app icon. The count is created on your device.

## When data leaves your device

Only when you do it yourself, or when you use receipts:

- **Sharing**: when you tap Share, the file goes through your phone’s share sheet to the app or person you choose.
- **Adding to your calendar or exporting a backup**: the file is handed to the calendar or storage location you choose, and it’s yours to keep.
- **Receipt lottery and store names**: once you have saved receipts, the app connects to Scanoo’s server to get the winning numbers published by Taiwan’s Ministry of Finance, and looks up store names using the store’s (seller’s) tax ID printed on the receipt. This information comes from the Ministry of Finance’s open data. Only the store’s tax ID is sent; your receipt numbers, amounts and items are not. The server only keeps the results (store names, winning numbers) for a while to answer faster next time, and doesn’t store who asked.
- **Google Drive backup (optional)**: see “Google Drive” below.
- **Answer with Claude (optional)**: only if you enter your own Anthropic API key in Settings and tap “Answer with Claude” in Ask your library, the app sends your question and the passages search found (with document names and page numbers, up to 8) to Anthropic’s API to write an answer. Anthropic’s privacy policy applies to that part. Without a key, the app never connects to Anthropic.

## Google Drive (optional)

This feature is used only after you tap “Connect Google Drive” in Settings, then sign in and agree on Google’s web page. You sign in on Google’s page, so the app never sees your Google password.

- **What the app can access**: only the files the app itself creates in your Drive. It can’t see any other files in your Drive.
- **What gets uploaded**: your document PDFs, plus the information needed to add them back on a new phone (document names, categories, folders, memos, paper copy locations, dates, recognized text, thumbnails and marks). Everything goes in a “Scanoo” folder in your Drive; the document information and folder list go in an “App data (don’t delete)” folder inside it. **PDF passwords you asked the app to remember are never uploaded**: a password-protected PDF is backed up as it is (still protected), and after you add it back on a new phone you’ll enter the password once the first time you open it.
- **What the app reads**: the files above that the app created (to download documents kept only in the cloud and to add documents back on a new phone), and your Google account email or name (only to show in Settings which account is connected).
- **How it’s sent**: files go straight from your device to your own Google Drive, never through us, and we can’t see them. Google’s privacy policy also applies to this part.
- **Sign-in credentials**: the credentials Google gives the app are stored only on your device, and encrypted when App lock is on.
- **Used only for backup**: data from Google is used only to back up, download and add back your documents. It’s never used for ads, never sold, and never used to train AI models, and it’s never given to anyone except when you use Share or “Answer with Claude” yourself (see above). The app’s use of information received from Google APIs adheres to the Google API Services User Data Policy, including the Limited Use requirements.
- **Disconnecting**: tap “Disconnect” in Settings. The app first downloads any documents kept only in the cloud back to your device, then revokes the access Google gave it. You can also remove the app’s access at any time in your Google Account’s security settings. Files already in your Drive stay there for you to keep or delete.

## Deleting your data

- Deleting a document in the app deletes it from your device. If Google Drive is connected, that PDF in your Drive is moved to Drive’s trash (Google deletes it permanently after 30 days), and its document information is deleted too.
- Removing the app from your phone, or clearing the website data in your browser, deletes everything in the app’s storage. Backup files you exported yourself and the backup in your Google Drive aren’t affected, so keep or delete them as you like.

## Children

The app isn’t designed for children and doesn’t knowingly collect children’s personal information (it doesn’t collect anyone’s personal information).

## Changes to this policy

If this policy changes, we’ll update this page and the effective date above.

## Contact

If you have questions about this policy, please open an issue at <https://github.com/claire2425/scanoo/issues>.
