# DEYVRIX Website

A responsive, multi-page static website starter for DEYVRIX.

## Pages
- `index.html` — Home
- `about.html` — About
- `services.html` — Services (six service sections)
- `solutions.html` — Solutions
- `pricing.html` — Pricing and comparison
- `process.html` — Six-stage process
- `contact.html` — Enquiry form
- `privacy.html`, `terms.html`, `404.html`

## Preview
Open `index.html` in a browser, or deploy the folder to a static host such as GitHub Pages, Netlify or Cloudflare Pages.

## Required before launch
1. Open `assets/config.js`.
2. Set `formEndpoint` to a real backend endpoint that accepts JSON POST requests. The form validates locally but does not send enquiries until this is configured.
3. Add verified business contact details and official social URLs to the footer/contact page when available.
4. Review and replace the draft Privacy Policy and Terms & Conditions with legally reviewed versions appropriate to the business and operating jurisdictions.
5. Configure your hosting provider to serve `404.html` for missing routes if supported.

## Notes
- No fake testimonials, client counts, certifications, awards, prices or performance guarantees are included.
- Typography uses Google Fonts; a network connection is needed to load the selected fonts. The site falls back to system fonts.
- The form is deliberately transparent about its unconfigured backend.
