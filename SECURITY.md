# Security review: Penguin Heating & Cooling websites

Reviewed on 2026-12-07. Covers `site/`, `design-preview/` and `directory/`.

## Result: no critical issues

The sites are static HTML. There is no server, no database and no login, and no visitor data is sent or stored anywhere.

| Check | Result |
|---|---|
| Secret keys, passwords or tokens in the code | None found |
| External scripts | None; all JavaScript is in the pages themselves |
| Unsafe `eval` / `new Function` | Not used |
| XSS: data inserted into the page | Only fixed content is inserted. What visitors type into the booking form is escaped before it is shown in the summary. Search in the directory filters cards and is never inserted as HTML |
| Links that open in a new tab | All have `rel="noopener"` |
| Photo metadata (GPS, camera, dates) | Removed from every image |
| Insecure `http://` resources | None loaded by the page |
| Forms | Do not send data and say so on screen. They never pretend a request was sent |
| Browser storage | Removed: the old language setting from the RU/HE switcher is no longer saved |

## Added: security headers (`vercel.json`)

These apply when the site is hosted on Vercel. There is a `vercel.json` in the repository root and one in `site/`, because Vercel reads the file from whichever folder is set as the project root.

- **Content-Security-Policy**: the page may load only its own files and Google Fonts. Embedding in other sites is blocked, and so are forms sent to other addresses.
- **X-Frame-Options: DENY**: blocks clickjacking (the site cannot be placed inside a frame on another site).
- **X-Content-Type-Options: nosniff**, **Referrer-Policy**, **Permissions-Policy** (camera, microphone, location and payments turned off), **Strict-Transport-Security** (HTTPS only), **Cross-Origin-Opener-Policy**.

The policy was tested on all three pages with no violations.

## To do before launch

1. **Photos of people**: get permission from the people in the showroom photo and the technician photos before publishing.
2. **Google Fonts**: each visit sends the visitor's IP address to Google. To avoid this, the fonts can be hosted with the site. Recommended under PIPEDA, but not required.
3. **When forms are connected** (Supabase + email), add:
   - server-side validation and a CAPTCHA (spam protection);
   - limits on the type and size of uploaded photos, and storage in a private bucket;
   - API keys only in environment variables on the server, never in the page code;
   - consent to be contacted (CASL), a Privacy Policy, and rules for how long data is kept (PIPEDA);
   - after connecting, add the Supabase address to `connect-src` in `vercel.json`.
4. **Repository access**: keep `penguin-heating-and-cooling` private. Enable two-factor authentication on your GitHub and Vercel accounts.
5. **Vercel Deployment Protection**: it is now turned off so the site is public. That is fine for a public site, but test versions with unfinished pages are then visible to anyone who has the link.
