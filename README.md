# Radwan Partners website: upload instructions and placeholder checklist

## Files
index.html, vacation-packages.html, ttp-membership.html, about.html, contact.html,
privacy-policy.html, terms-of-service.html, refund-cancellation-policy.html,
why-did-radwan-partners-call-me.html, styles.css, sitemap.xml, robots.txt,
images/ (logo-mark.webp, logo-mark-128.webp, logo-full.webp, favicon.png, og-image.jpg)

Plain static HTML and CSS. No JavaScript, no tracking, no external requests.

## Upload to a static host
1. Fill in every placeholder below. Do NOT publish while any highlighted [FILL IN] or [CONFIRM] text remains.
2. Upload ALL files to the root of the host, keeping the images/ folder. Any static host works (Cloudflare Pages, Netlify, GitHub Pages, S3 + CDN, or plain web hosting).
3. Point radwanpartners.com at the host and turn on HTTPS.
4. Redirect www.radwanpartners.com to radwanpartners.com (the site's canonical URLs use the non-www version).
5. Visit /robots.txt and /sitemap.xml to confirm they load, then submit the sitemap in Google Search Console.
6. Test the contact form once with a real submission.

## Placeholders to fill in (search all files for "FILL IN" and "CONFIRM")
Business details (appear on every page footer and in the JSON-LD data)
- [x] Address filled in: 915 Middle River Rd. Suite 501, Fort Lauderdale, FL 33304 (confirm the street suffix against your USPS address)
- [x] Hours: Mon-Sat 10 AM-9 PM Eastern (done)
- [x] Legal entity: LLC (done; confirm it matches your EIN letter exactly)
- [ ] Domain: the site assumes https://radwanpartners.com (non-www). Change it if different.

Contact form
- [ ] Form endpoint: replace https://example.com/YOUR-FORM-ENDPOINT in contact.html (the form action)

TTP page
- [ ] What TTP includes
- [ ] What differs between the $54.95 and $74.95 options
- [ ] Confirmation that there are no enrollment/activation/other fees (or list them)
- [ ] Billing date rule and first-charge timing
- [ ] How to cancel, notice before renewal, whether the current month is refunded

Refund & Cancellation, Terms, Privacy
- [ ] Refund eligibility, deadlines, non-refundable amounts, refund timing
- [ ] Deposit rule, balance due date, accepted payment methods
- [ ] Who handles changes and problems after booking, and any Travel Now fees or supplier rules
- [ ] Payment processor and contact-form service names
- [ ] Whether calls are recorded
- [ ] Web host name
- [ ] Data retention periods
- [ ] How fast you answer access/deletion requests
- [ ] Limitation-of-liability text (lawyer)
- [ ] CONFIRM: "We do not sell your personal information"
- [ ] CONFIRM: "We do not share mobile phone numbers or text consent with third parties for marketing"
- [ ] CONFIRM: Florida governing law

Home page images
- [ ] Replace the 3 placeholder images with real photos you have the right to use, same file names, about 800x500, compressed (under about 100 KB each): images/dest-mexico.webp, images/dest-dominican-republic.webp, images/dest-caribbean.webp. Update the alt text in index.html if a photo shows something different. Do not use photos copied from other travel sites. Use generic beach/scenery, not a specific resort you don't have rights to show.

Vacation Packages page
- [ ] CONFIRM: the six trip types listed are ones you actually sell
- [ ] CONFIRM: Travel Now can book every destination listed (the list was taken from luxuryescapeoffers.com, which is a different company name from Travel Now)

"Why did Radwan Partners call me?" page
- [ ] The true reason people get contacted and the lead source
- [ ] How quickly opt-outs take effect

Other
- [ ] Florida seller-of-travel registration: ask your lawyer. If required, add the number in the footer (HTML comment marks the spot in every page) and in the JSON-LD.
- [ ] Have a lawyer review the privacy, terms and refund pages (comment at the top of each file).

Carrier / Telnyx registration (not site content, but they review the site)
- [ ] The site must be LIVE at a real working URL with no [FILL IN]/[CONFIRM] text before you submit anything. Placeholder or "coming soon" sites get rejected.
- [ ] Business name and address on the site must match the brand registration (legal name on your EIN/IRS letter) exactly. Add the LLC/Inc. suffix if it is part of the legal name.
- [ ] In the campaign, give the exact URL of the opt-in: https://radwanpartners.com/contact.html, and link the Privacy Policy and Terms URLs.
- [ ] Only text people who checked the text box on the form (or gave written consent another way). Verbal consent on a call is not enough for marketing texts.
- [ ] Do not text numbers from purchased or traded lead lists.

## Notes
- The business name is written "Radwan Partners" everywhere (matches your legal name, logo and caller ID "RADWAN PARTNERS").
- Do not add analytics or tracking until a cookie notice and consent are added and the privacy policy is updated.
- Prices: only the TTP price ($54.95 / $74.95) is shown. No package prices are listed.
