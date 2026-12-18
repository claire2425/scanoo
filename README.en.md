<p align="center"><img src="docs/icon.png" width="88" alt=""></p>

<h1 align="center">Scanoo</h1>

<p align="center">
A document scanner for your phone, with a private PDF library built in.<br>
Your files, passwords and text recognition all stay on your device. No account, and nothing gets uploaded unless you choose to back up to your own Google Drive.
</p>

<p align="center"><b>In development and launching soon</b></p>

<p align="center">Try it now: <b><a href="https://app.scanoo.workers.dev">app.scanoo.workers.dev</a></b><br>
No sign-up. Just open it and start scanning. Add it to your Home Screen and it works offline too.</p>

<div align="center" markdown="1">

[中文](README.md) · **English**

</div>

<table align="center">
<tr>
<td align="center"><img src="docs/screenshots/en/library.png" width="190" alt="Your library"><br><sub>Library: sorted for you, with what’s due soon</sub></td>
<td align="center"><img src="docs/screenshots/en/reader.png" width="190" alt="Reading with highlights"><br><sub>Read, highlight and take notes</sub></td>
<td align="center"><img src="docs/screenshots/en/share.png" width="190" alt="Redact before sharing"><br><sub>Share: personal info redacted for you</sub></td>
<td align="center"><img src="docs/screenshots/en/tools.png" width="190" alt="PDF tools"><br><sub>18 PDF tools, nothing uploaded</sub></td>
</tr>
</table>

## Highlights

Scanoo does everything you’d expect from a scanner app: auto-cropping, multi-page scanning, color filters and PDF export. It also does a few things most scanner apps don’t:

| Feature | What it does |
|---|---|
| **Enter a PDF password once** | Bank statements and insurance policies often come password-protected. Type the password once when you import, and Scanoo remembers it. You never have to enter it again to open or search the file. |
| **Share without the password** | When you share, Scanoo can remove the password so the other person can open the file right away. Text and links still work, and your own copy stays encrypted. |
| **Redact before you share** | Scanoo finds Social Security numbers, ID numbers, phone numbers, emails, addresses, account and card numbers, and birthdays. Pick what to black out. The hidden text is actually removed, not just covered with a black box. |
| **Flatten wrinkles (no AI)** | For paper that got wet or crumpled: Scanoo removes crease shadows and water stains, straightens curved lines of text, and leaves photos alone. |
| **Taiwan receipt lottery, checked for you** | Scan the QR code on a Taiwanese paper receipt (統一發票). Scanoo keeps the number, date, amount and store, sorted by draw period. After each draw, open the app and it checks every receipt for you, then tells you which ones won and when and where to claim. |
| **Warranties in one place** | Keep the receipt and warranty card for your appliances and gadgets together, with the end date, model and where the original is kept. You get a reminder before the warranty ends, and can share it all when you send something for repair. |
| **18 PDF tools, all on your phone** | Merge, split, sign, page numbers, watermarks, passwords, repair, searchable PDFs, PDF to Word and more. You get the same kind of tools as iLovePDF, and your files never leave your phone. |
| **Compression that doesn’t touch quality** | In lossless mode, every page comes out pixel-for-pixel identical to the original. Only the file gets smaller. For long scans that are mostly text, “Text document” turns the text crisp black and the paper white, and makes the file much smaller (an 8-page, 25 MB scan comes out around 1.2 MB) while staying sharp when you zoom in. Need to email or upload under a size limit? “Smallest file” shrinks scans and photos much further. If a file won’t get smaller, Scanoo tells you whether photos or fonts are taking up the space. |
| **Due dates, found for you** | Scanoo spots payment due dates and expiration dates in your documents and lists them under “Due soon”. One tap adds a reminder to your phone’s calendar. US dates, written-out dates and Taiwan’s ROC dates all work. |
| **Remember where the paper is** | Note where you keep the paper copy, like “second drawer in the study”, and find it with search later. |
| **See what changed** | Two versions of the same document, like this year’s lease and next year’s, are paired automatically so you can see every changed sentence. |
| **Offline, and only on your phone** | Scan, search and share with no connection. (Text recognition, compression and a few other features download what they need over the internet the first time you use them.) Turn on App lock to encrypt everything with your own passcode. |
| **Back up to your own Google Drive (optional)** | Connect it in Settings and your documents are backed up as regular PDFs in a “Scanoo” folder in your Drive, so you can open them on a computer too. Short on space? Keep documents only in Drive and they download when you open them. On a new phone, connect the same account to add them back. Files go straight from your phone to your Drive, never through us. |

## Scanning

- **Auto-crop**: Scanoo finds the four corners of the page and fixes the perspective, so crooked shots come out straight. Your fingers on the edge won’t throw it off, and several receipts in one photo each become their own page.
- **Live camera**: it takes the shot by itself when the picture is steady, sharp and on a new page, so scanning a stack never gives you duplicates.
- **Quality check right away**: you get a heads-up if a page is blurry, too dark, has glare, shows your finger or is cut off.
- **Color**: Original, Auto-enhance, Remove shadows, Grayscale, Black & white, Warm, Cool and Vintage, plus brightness and contrast. Auto-enhance keeps the color of colored paper, and Black & white keeps even thin serif strokes crisp. When text is small or a little blurry, Black & white enlarges the page first, so letters stay sharp when you zoom in.
- **Remove shadows**: gets rid of hand and phone shadows and uneven lighting, while small text stays solid black and photos and red stamps keep their color.
- **Remove colored ink**: removes blue and red pen and highlighter, and keeps printed black text, pencil and the text under the highlighter.
- **Edit page by page**: retake, crop, rotate, reorder or delete, and mark up with pen, highlighter or text.
- **Save as**: PDF (original size, A4 or Letter) or JPG.
- **Tested in detail**: 9 common kinds of documents (receipts, notebooks, colored forms, highlighted pages, Chinese book pages and more) were each checked with all 8 color filters. Even text under a highlighter can be recognized.

### Flatten wrinkles

<table>
<tr>
<td align="center"><img src="docs/screenshots/flat-before.png" width="300" alt="Before flattening"><br><sub>Before: creases, water stains, curved lines</sub></td>
<td align="center"><img src="docs/screenshots/flat-after.png" width="300" alt="After flattening"><br><sub>After (actual output)</sub></td>
</tr>
</table>

It needs no AI and no internet. On our soaked-and-crumpled test pages, text recognition accuracy went from 82.4% to 99.5% (83.1% → 98.4% on pages with photos, and the photos were left almost unchanged). Pages that are already flat aren’t touched.

## Your library

- **Sorted for you**: Bills & receipts, Banking & investments, Taxes, Insurance, Health & medical, Contracts & legal, School & work and Travel & tickets. You can add your own categories and folders too, and when you have lots of folders, just type to find one.
- **Search everything**: forgot what you named a file? Type any words from inside it. Scans are read on your phone (English and Traditional Chinese), so their text is searchable too. Each result shows the page and the lines around your words, and one tap opens the document right on that page. You can search for several words at once, and amounts match with or without thousands separators (1234 finds 1,234).
- **Due soon**: payment due dates and expiration dates, with one-tap calendar reminders.
- **No duplicates**: Scanoo lets you know if you import the same file twice.
- **Same name? It asks first**: keep both, replace the old one (its category, memo and the reminders you added carry over) or skip it.
- **Ask your library**: ask in plain words, like “How much was the security deposit?”, and get the matching passages with the document and page.

## Reading and marking up

<table>
<tr>
<td align="center"><img src="docs/screenshots/en/reader.png" width="200" alt="Reader"><br><sub>Highlights, pen and notes on the page</sub></td>
<td align="center"><img src="docs/screenshots/en/marks.png" width="200" alt="My marks"><br><sub>All your marks in one list</sub></td>
</tr>
</table>

- **Read like a real PDF reader**: scroll page by page, pinch or double-tap to zoom, and tap the page number to jump to any page.
- **Choose your page layout**: scroll vertically, scroll horizontally, or view one whole page at a time and swipe to turn pages. Scanoo remembers your choice.
- **Bookmarks, highlights, pen and notes**: swipe across text to highlight it, draw with a pen or highlighter, and stick notes on the page.
- **Find it later**: highlighted text and notes show up in library search, and “My marks” takes you straight to the page.
- **Marks stay with their page**: delete, reorder or rotate pages with “Organize pages”, and your highlights, drawings and notes move with the page they’re on.
- **Share with your marks**: you can include your highlights, drawings and notes on the pages when you share.

## Sharing

- **Remove the password**: the other person can open it right away. Text stays selectable and links keep working.
- **Redact personal info**: tick items one by one or draw boxes on the page yourself. Redacted text is really gone, so it can’t be copied or searched.
- **Compress at the same time**: smaller file, same content.

## PDF tools

| Group | Tools |
|---|---|
| Organize | Merge, Split, Organize pages, Rotate |
| Add to pages | Sign & fill, Page numbers, Watermark, Crop pages |
| Passwords & repair | Add password (AES-256), Remove password, Compress, Repair PDF |
| Convert | Searchable PDF (text recognition), Extract text, PDF to Word (editable, with an “Easy to edit” and a “Closest to the original” option), PDF to images, Images to PDF, Compress & convert images |

- Everything runs on your phone. Nothing is uploaded.
- Page numbers, watermarks and signatures are layered on top, so the original text stays selectable and searchable.
- Every result is checked before you get it. If something’s wrong, Scanoo stops and your original stays as it was.

## Taiwan receipt lottery

Scan your paper receipts whenever you get them and Scanoo keeps the record. You don’t have to check them one by one after the draw.

<table>
<tr>
<td align="center"><img src="docs/screenshots/en/invoice.png" width="220" alt="Taiwan receipt lottery"><br><sub>Sorted by draw period, checked after each draw</sub></td>
</tr>
</table>

- **Scan once**: point the camera at the QR code on the left of the receipt. The number, date, amount, store and items are saved. You can also pick photos or type a receipt in.
- **Sorted by draw period**: one period every two months, with how many receipts and how much you spent.
- **Checked after each draw**: open the app after the draw date and it checks every receipt. Winners are marked, and the Receipts tab shows a red dot.
- **How to claim**: the last day to claim, and where. NT$200 and NT$1,000 prizes can be claimed at convenience stores; NT$4,000 and up at a bank.
- Store names and winning numbers come from the Ministry of Finance’s open data. Your receipts stay on your phone.

## Warranties

Bought an appliance or a gadget? Photograph the receipt, warranty card and manual and keep them in Warranties, so you don’t have to dig for them when something breaks.

<table>
<tr>
<td align="center"><img src="docs/screenshots/en/warranty.png" width="220" alt="Warranties"><br><sub>The ones ending soon come first</sub></td>
</tr>
</table>

- **Add it your way**: take photos, pick them from your library, choose a PDF (like an emailed receipt), or use a document that’s already in Scanoo. You can also add one from a receipt’s details.
- **End date worked out for you**: enter the purchase date and how long the warranty lasts (6 months to 5 years), or type the end date yourself.
- **Reminders**: warranties show up under “Due soon” 45 days before they end. Add one to your phone’s calendar and you’re reminded 30 days and 7 days ahead.
- **Where the original is**: most brands accept a copy of the receipt, but some need the original warranty card. Mark “Keep the original warranty card” and note where you put it.

## Your data and privacy

- Your documents live only on your device (and in your own Google Drive, if you choose to back up). We don’t run servers that store user data, and we can’t see any of your files.
- When you use receipts, the app gets the winning numbers from Scanoo’s server and looks up store names by the store’s tax ID. Your receipt numbers and amounts never leave your phone.
- No account, no ads, no tracking.
- Data leaves your phone only when you share or export something yourself, back up to Google Drive, or add your own Anthropic API key in Settings and use the optional “Answer with Claude”.
- See the [privacy policy](privacy.en.md).

## Language

Scanoo comes in English and Traditional Chinese. It follows your phone’s language, and you can switch in Settings.

## Limitations

- Flatten wrinkles only fixes text lines that curve up and down. It can’t undo folded-over corners, holes or ink that ran in water.
- Text recognition runs on your phone, so handwriting and very small or blurry text may not come out right.
- Categories and dates are detected by rules. They won’t always be right, and you can change them anytime.
- Receipts are checked when you open the app. Scanoo can’t notify you while it’s closed, and e-receipts saved to a mobile barcode or membership card aren’t imported.
- “Sign & fill” adds a visible signature image. It isn’t a certificate-based digital signature.
- There’s no Word to PDF, PDF to PowerPoint/Excel, PDF/A or translation.
- PDF to Word keeps the layout as close as it can, but fonts are swapped for ones Word has and complex layouts won’t match exactly. Diagrams, charts and rotated text stay as pictures, and scanned pages rely on text recognition, which can make mistakes.

---

© 2026 claire2425. All rights reserved. This page describes the product and contains no code. Please don’t copy or redistribute its text or images without permission.
