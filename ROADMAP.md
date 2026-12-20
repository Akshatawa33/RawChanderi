# Raw Chanderi: roadmap

Live site: https://rawchanderi.com (Firebase Hosting + Cloud Function + Firestore, project `rawchanderi`).
Tick items as they are done. Each phase builds on the ones before it.

## Done (October 2026)
- [x] Site on own domain with HTTPS, rebranded to Raw Chanderi
- [x] Google sign-in, phone OTP sign-in (Firebase SMS), email sign-in
- [x] Razorpay checkout (test mode), cash on delivery
- [x] Accounts, addresses, wishlist, orders saved in Firestore
- [x] Animations served from own domain (fixed phones on mobile data)
- [x] Security pass: rate limits (global, login, writes), unspoofable visitor IP, auth logging, Google takeover of unverified accounts, HSTS, enforced Content-Security-Policy

## Phase 0: Finish the basics (now)
- [x] 0.1 Undo history for the code (git), so any change can be rolled back
- [ ] 0.2 Razorpay KYC → live keys: **on hold until launch** (owner wants no real payments until the whole site is ready)
- [ ] 0.3 Order confirmation emails: **moved to Launch** (not needed while checkout is closed)
- [x] 0.4 Shut down the old setup: Netlify, Render, Turso (deleted 2026-11-02)

## Phase 1: Run the shop (admin + tracking)
- [x] 1.1 Move products from the code file (catalog.js) into Firestore, so they can be added without code changes
- [x] 1.2 Admin panel (private, owners only): all orders, confirm, mark packed / shipped / delivered, add courier tracking number, view customers, read "Write to us" messages (Firestore: messages)
- [x] 1.3 Order tracking for customers: status timeline on their account page, plus a "Track order" page by order number
- [x] 1.4 MCP server for the shop, so the store can be managed by talking to Claude (list orders, update status, add products)

## Phase 2: AI product listing
Built and live in the admin panel ("New sari" tab, 2026-11-02). Paused: Gemini needs prepaid credit (min $5, AI Studio > Billing > Buy credits, as nakulhanu3, Neelkora project). Until then the tab says the AI has no credit. Then: test text + one photo, ship the clearer "no credit" message (committed, not deployed), tick 2.1–2.4.
- [ ] 2.1 In the admin panel: upload a plain saree photo
- [ ] 2.2 AI writes the name, description, fabric, occasion and price suggestion
- [ ] 2.3 AI generates model photos wearing the saree (front / pallu / back), in the current site style
- [ ] 2.4 Review screen: edit anything, approve, and the listing goes live (photos compressed automatically)

## Phase 3: Premium UI
- [x] 3.1 Reviewed with the owner, change by change (Nov 2026)
- [x] 3.2 Done so far: one type scale and spacing pass, fabric zoom, phone-first page transitions (iPhone and Android), new header (cherry blossom by day; marigold and silk sheen by night), 3 colour themes (Chalk, Night, Gulabi), full Hindi mode with Devanagari fonts and रॉ चंदेरी under the logo
- [ ] 3.3 Anything else the owners want to polish

## Security and privacy (Nov 2026)
- [x] Privacy Policy (DPDP Act 2023), Terms, Returns and Refunds, Shipping pages, in English and Hindi, linked everywhere
- [ ] Fill in the business details on those pages (legal name, address, GSTIN, contacts, grievance officer): **waiting on owners**
- [x] Customers can download their data and delete their account (Account > Profile)
- [x] Daily clean-up at 3:30 am IST: abandoned checkouts after 30 days, unpaid cancelled orders and handled messages after a year, every order after 8 years (tax), email copies after 90 days, expired sign-ins and codes; owners can preview at /api/admin/cleanup
- [ ] Payment hardening before launch: Razorpay webhook, refunds from the admin panel, failure tests
- [x] Stronger CSP: every inline script moved to files (head.js, js/<page>.js), script-src no longer allows inline code; npm audit fix (0 vulnerabilities)
- [ ] Firebase App Check: deferred (adds reCAPTCHA to every page for little gain with rate limits in place); add if bots become a problem
- [ ] Owners: turn on daily Firestore backups (Firebase console > Firestore > Disaster recovery > schedule, daily, keep 7 days)
- [ ] Owners: 2-step verification on Google, Firebase, Razorpay, GoDaddy, GitHub; GoDaddy domain lock

## Phase 4: Get found (SEO, GEO, AEO, listings, content)
- [x] 4.1 SEO: every sari at its own address (/saree/kesar) with title, description, WhatsApp/Instagram preview and Google product data filled in by the server; sitemap.xml (updates itself), robots.txt, preview tags on home/shop/help, private pages kept out of search
- [x] 4.1b Google Search Console: https://rawchanderi.com/ verified by the HTML tag on the home page (keep that tag), sitemap.xml submitted. Later, with GoDaddy access: add the Domain property too (one DNS record)
- [x] 4.2 GEO / AEO: FAQ page (/faq, 18 answers, FAQPage data), sari guide (/guide: occasions, weaves compared, care), "At a glance" facts on every sari (also in its Google data), llms.txt; all in Hindi too, in the sitemap and every footer
- [ ] 4.3 Google Business Profile: **on hold until the first studio opens** (Google does not allow online-only shops; a profile without a place customers visit risks suspension). Meanwhile the site's Organization data covers the brand; add Instagram to it in 4.6
- [ ] 4.4 Google Merchant Center: free product listings in Google Shopping
- [ ] 4.5 ChatGPT shopping / merchant listing
- [ ] 4.6 Content: lookbooks, the story of Chanderi weaving, care guides, Instagram

## Launch (when everything above is ready)
- [ ] Razorpay KYC, then live keys (the secret goes through the terminal prompt, never chat); turns on real UPI, cards and netbanking
- [ ] Order confirmation emails: Resend account, its DNS records in GoDaddy, a reply-to inbox, then the RESEND_API_KEY secret
- [ ] Set SALES_OPEN=true in server/.env.rawchanderi, so Google shows the saris as in stock instead of pre-order
- [ ] Remove the "pre-launch" notice, if one is added, and test one real ₹1 order end to end

## Decisions still open
- Which AI makes the model photos (cost per image, quality, rights to use)
- Who can open the admin panel (which Google accounts)
- Courier partner for shipping and tracking numbers
