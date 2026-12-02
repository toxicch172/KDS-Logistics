# KDS Logistics website refresh

This is a static HTML/CSS/JavaScript website prepared for `www.kdslogistics.online`.

## Included
- Updated KDS Logistics brand copy and modern technology-led styling.
- Page-specific titles, descriptions, canonical URLs and social-sharing metadata.
- Organization JSON-LD on the homepage.
- `sitemap.xml`, `robots.txt`, `CNAME`, and a custom `404.html`.
- Equipment support content for Dry Van, Reefer, Flatbed, Hotshot, Power Only, Box Truck and Step Deck.
- Simplified carrier inquiry form that does NOT request sensitive file uploads.
- Draft privacy notice.

## Before publishing — required checks
1. Confirm the displayed phone number `+1 469 207 3761` is the correct public business number.
2. Replace `kevinleejacob@gmail.com` in `contact.html` and `getstarted.html` with the approved company inbox, if different.
3. FormSubmit must be activated/verified for the destination email before relying on form delivery. Test both forms using non-sensitive sample data.
4. Review and adapt `privacy.html` to actual company data practices and applicable law.
5. Verify the business's legal/public identity, service claims, dispatch fee terms, operating hours and all claims before publication.
6. Do not restore W-9, insurance, banking or authority document uploads to this static site. Use a secure backend/document portal with authentication, access controls, encryption, retention rules and server-side validation.
7. Check whether the domain DNS is managed at your registrar. Set GitHub Pages custom domain to `www.kdslogistics.online`, configure the DNS records GitHub displays, then enable HTTPS after DNS verification.

## GitHub Pages deployment
- Upload the contents of this folder to the root of the repository (so `index.html` is at repository root).
- Repository Settings → Pages → Deploy from a branch → `main` / `/(root)`.
- Set custom domain to `www.kdslogistics.online`.
- At the DNS provider, configure the `www` CNAME exactly as GitHub Pages instructs for your repository. For the apex `kdslogistics.online`, use GitHub's documented A/AAAA records or configure a redirect to `www`.
- Wait for DNS verification, then enable Enforce HTTPS.
- After publishing, open `https://www.kdslogistics.online/robots.txt` and `/sitemap.xml` to verify they load.
- Add the domain property in Google Search Console and submit `/sitemap.xml`.

## Important technical note
GitHub Pages serves static files only. It does not execute the old `php/send-contact.php`. The public forms currently use FormSubmit for basic inquiries. Do not use the form for sensitive carrier documents.
