# AccoladeVentures – Sri Lanka Expo 2027 · Visitor Feedback Page

Single-page mobile/PC feedback form, same file layout as the Digital Invitation: `index.html` + `assets/`. No installation, no build, no Firebase.
- **Event:** 14–17 January 2027 · BMICH, Colombo

## Publish free (GitHub Pages)
1. Create a repository on GitHub and upload everything in this folder (keep `assets` next to `index.html`).
2. Settings → Pages → Branch: `main` / root → Save.
3. Your link: `https://<your-username>.github.io/<repo-name>/` – share it in WhatsApp, or make it a QR code for the stall.

## Where do responses go?
- **WhatsApp (default):** when a visitor taps Submit, WhatsApp opens with the feedback filled in, sent to the number in `index.html` (`whatsapp:'94765656555'`). The visitor taps Send.
- **Google Sheet (optional, automatic):** create a Google Sheet → Extensions → Apps Script, paste:
  `function doPost(e){var d=JSON.parse(e.postData.contents);SpreadsheetApp.getActiveSheet().appendRow([d.submitted,d.name,d.organization,d.email,d.contact,d.country,d.company,d.category,d.rating,d.message]);return ContentService.createTextOutput('ok')}`
  Deploy → New deployment → Web app → Execute as *Me*, access *Anyone* → copy the web-app URL into `sheetUrl:''` in `index.html`. Set `whatsapp:''` if you want the sheet only.

## Before you send it
- **WhatsApp preview picture:** replace `YOUR-LINK` in the `og:image` line near the top of `index.html` with your live address.

## Edit
Everything is in the `/* EDIT HERE */` block: company, event, company list, categories, WhatsApp number, sheet URL. Logo: overwrite `assets/accolade-logo.png`.
Winter rain: the page always opens in the icy blue winter theme with falling rain (no buttons or options). To remove it, delete the `/* winter rain */` block at the end of the script and the `body.winter` / `.rn` lines in the style.
Spam protection built in: hidden honeypot field and a 4-second minimum fill time.
