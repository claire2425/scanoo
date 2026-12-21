# Scanoo Privacy Policy

[中文](privacy.md)

Effective date: December 21, 2026

Scanoo (“the app”) is built on one idea: **your documents belong to you and stay on your device. To back up, you export a backup file and keep it wherever you choose.**

## We don’t collect any data

- The app doesn’t need an account and never asks for your name, email, phone number or other personal information.
- The app has no ads and uses no analytics, tracking or measurement tools.
- We don’t run any servers that store user data, so we can’t see or access any of your documents.

## Where your data is stored

- The pages you scan, the PDFs you import, categories, memos, paper copy locations, due dates, receipt records (number, date, amount, store, items), and any PDF passwords you ask the app to remember are stored only in the app’s storage on your device.
- When App lock is on, all of this is encrypted with the passcode you set. If you forget the passcode, the data can’t be recovered.
- If you’ve turned on your phone’s own backup, the app’s data is backed up along with it the way your phone’s system does it, kept by the system and your own account. It never goes through us.
- Text recognition (OCR), wrinkle flattening, compression, redaction and every PDF tool run on your device. Your files aren’t sent anywhere.

## What permissions are used for

- **Camera**: used only while you scan. Captured images stay on your device.
- **Files**: used only when you choose to import or export, to read or save the files you pick.
- **Notifications (optional)**: used only to show how many documents are due soon on the app icon. The count is created on your device.

## When data leaves your device

Only when you do it yourself, or when you use receipts:

- **Sharing**: when you tap Share, the file goes through your phone’s share sheet to the app or person you choose.
- **Adding to your calendar or exporting a backup**: the file is handed to the calendar or storage location you choose (your own cloud storage, for example), and it’s yours to keep. The backup file isn’t encrypted and contains all your documents. The app never sends a backup file anywhere by itself.
- **Receipt lottery and store names**: once you have saved receipts, the app connects to Scanoo’s server to get the winning numbers published by Taiwan’s Ministry of Finance, and looks up store names using the store’s (seller’s) tax ID printed on the receipt. This information comes from the Ministry of Finance’s open data. Only the store’s tax ID is sent; your receipt numbers, amounts and items are not. The server only keeps the results (store names, winning numbers) for a while to answer faster next time, and doesn’t store who asked.
- **Google Drive (turned off)**: see “Google Drive” below.
- **Answer with Claude (optional)**: only if you enter your own Anthropic API key in Settings and tap “Answer with Claude” in Ask your library, the app sends your question and the passages search found (with document names and page numbers, up to 8) to Anthropic’s API to write an answer. Anthropic’s privacy policy applies to that part. Without a key, the app never connects to Anthropic.

## Google Drive (turned off)

The app used to be able to back up your documents automatically to your own Google Drive. This feature was turned off on December 21, 2026: the app no longer connects to Google accounts and no longer uploads any files to Google Drive.

If you connected before:

- **Download only**: if your phone still has documents kept “only in the cloud”, the app only downloads those documents back to your device and reads the files it created itself. It doesn’t upload, change or delete anything in your Drive, and it can’t see any other files in your Drive.
- **Ending the connection**: once every document is back on your device, the app asks Google to revoke the access it was given and deletes the sign-in credentials stored on your device. You can also remove the app’s access at any time in your Google Account’s security settings.
- **Files in your Drive**: the files already in the “Scanoo” folder in your Drive stay there, and they’re yours to keep or delete.
- **How the data is used**: data from Google is used only to download your documents back to your device. It’s never used for ads, never sold, and never used to train AI models. The app’s use of information received from Google APIs adheres to the Google API Services User Data Policy, including the Limited Use requirements.

## Deleting your data

- Deleting a document in the app deletes it from your device (it goes to the app’s trash first and is permanently deleted after 30 days or when you empty the trash). Files backed up earlier in your Google Drive aren’t deleted along with it.
- Removing the app from your phone, or clearing the website data in your browser, deletes everything in the app’s storage. Backup files you exported yourself and any files left in your Google Drive from before aren’t affected, so keep or delete them as you like.

## Children

The app isn’t designed for children and doesn’t knowingly collect children’s personal information (it doesn’t collect anyone’s personal information).

## Changes to this policy

If this policy changes, we’ll update this page and the effective date above.

## Contact

If you have questions about this policy, please open an issue at <https://github.com/claire2425/scanoo/issues>.
