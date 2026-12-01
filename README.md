# Aquamarine Holidays Goa – Website Package

Responsive multi-page static website package, ready for GitHub Pages or Hostinger shared hosting.

## Pages included
- Home (`index.html`)
- Our Stays (`stays.html`)
- About Us (`about.html`)
- Experiences (`experiences.html`)
- Gallery (`gallery.html`)
- Contact & WhatsApp enquiry (`contact.html`)
- Individual property pages: 1BHK Apartment, 2BHK Apartment, 3BHK Villa, 4BHK Villa, 6BHK Villa, Villa De Aquamarine 3BHK

## Before going live
1. Confirm the phone/WhatsApp number in `assets/site.js`, `assets` links and HTML. Current package uses +91 97670 67476 based on public business listing.
2. Replace illustrative Unsplash photos with your own property photographs. The gallery clearly labels its photos as illustrative.
3. Confirm current prices, taxes, amenities, check-in/out details and property availability. Listed rates are indicative historical starting rates from the public site and are not guaranteed.
4. Add your preferred analytics, privacy notice and any booking engine/payment integration if required.

## Hostinger deployment
1. Download and unzip the package.
2. In Hostinger hPanel open Websites → Manage → File Manager.
3. Open `public_html` for the domain. Upload the contents of this folder (not the enclosing folder) so `index.html` is directly inside `public_html`.
4. Visit the domain and test navigation, WhatsApp and enquiry form.

## GitHub Pages deployment
1. Create a GitHub repository, for example `aquamarine-holidays-goa`.
2. Upload all files and folders in this package to the repository root.
3. Open Settings → Pages. Choose Deploy from a branch, select `main` and `/ (root)`, then Save.
4. GitHub will provide a `*.github.io` address. For a custom domain, add the domain in Pages settings and configure the DNS records shown by GitHub.
5. If using the same custom domain on Hostinger and GitHub Pages, only one platform can serve the domain at a time. Use a subdomain (for example `preview.aquamarineholidaysgoa.com`) for one deployment, or switch DNS when changing the live host.

## Technical notes
- Static HTML/CSS/JavaScript; no build step or server required.
- Booking enquiry opens WhatsApp with a prefilled message; it does not store form submissions.
- Photos load from Unsplash and Google Fonts load externally, so an internet connection is required for those assets.
