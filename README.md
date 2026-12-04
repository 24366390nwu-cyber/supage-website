# SuPage Technology | Website v1

Responsive standalone corporate website. HTML, CSS and JavaScript; no package installation, build step or database required. All website imagery is stored locally and optimised as WebP. No external image requests, web fonts or tracking scripts.

## Preview locally
Open `index.html` in a browser, or run `python -m http.server 8000` in this folder and visit `http://localhost:8000`. A local server is recommended for the clipboard action.

## Deploy on Cloudflare Pages
1. Create a new GitHub repository (e.g. `supage-website`). Upload the **contents** of this directory, not the enclosing folder. Commit to `main`.
2. In Cloudflare, go to Workers & Pages, create a Pages project using Git integration, and connect the repository. Select `main`, framework preset None, no build command, and build output directory `.`. Deploy. Alternatively create a Pages project with Direct Upload and upload the site files.
3. Review the generated `pages.dev` preview, test links, mobile layout, email and phone contacts, and the enquiry form.
4. Before changing DNS, back up the existing website, store data, product records and DNS zone. Confirm whether the old store is to be replaced or preserved elsewhere. Do not delete or change MX, SPF, DKIM or DMARC records used for business email.
5. In Pages > Custom domains, add `www.supage.co.za` and `supage.co.za` as appropriate, following Cloudflare's displayed DNS guidance. Make sure both resolve correctly and redirect to the chosen canonical URL. The apex may require the domain's DNS to be managed by Cloudflare. Preserve existing mail and other service records.
6. Once live, check HTTPS, indexing and the sitemap, and use Search Console if desired.

## Enquiries
The validated form constructs a mailto link to info@supage.co.za and offers copy-to-clipboard. Visitors must send the email in their email client. It does not store or deliver submissions automatically. A server-side form service or Cloudflare Function with an email provider can be added if direct submissions are needed. No credentials are included.

## Pre-launch sign-off
- Confirm B-BBEE registration/status, validity, level if applicable, and approved wording. The B-BBEE registration statement is based on the supplied business brief and has not been independently verified. Confirm the precise status wording before publication. The site does not assert a contributor level, ownership percentage or display an official certification mark.
- Confirm the actual product range, standards, supply scope, lead times and current certificate coverage. The technical values are specification references, not certified SuPage inventory or guarantees. Images are illustrative, not evidence of real SuPage projects.
- Confirm whether the existing portable power products will remain in the portfolio. No checkout, stock or price claims are included in this corporate site.
- Confirm company details and review the privacy information against actual business data-handling practices. If a contact form backend, analytics or new third-party service is added, update privacy information and security headers.
- The website uses the supplied contact details and branding; no unrelated corporate assets or documents are included.

## Editing
- `index.html`: page content, products, contact, SEO metadata.
- `assets/site.css`: visual styling and responsive layout.
- `assets/site.js`: navigation, expandable technical sections, enquiry preparation and subtle motion.
- `privacy.html`: privacy information.
- `robots.txt`, `sitemap.xml`, `_headers`: search and hosting settings.
