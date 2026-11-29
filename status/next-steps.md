---
title: Next steps
parent: Status & next steps
nav_order: 1
---

# Next steps
{: .no_toc }

In order. Each step can ship on its own.

1. TOC
{:toc}

## 1. Email alerts for enquiries

*About an evening*

- Add an email adapter (Resend or Postmark) and a sending domain on `eddysgallery.co.uk`.
- Email Edwin when a new enquiry arrives (to `notifyEmail`, or else `contactEmail`, in Home page & settings).
- This also makes **Forgot password?** work.

## 2. Draft preview

*About an evening*

- Use Next.js draft mode so the admin's preview button shows unpublished paintings and posts to a signed-in user.

## 3. Online test site

*Done, 28 November 2026*

- Running on the NAS at `eddysgallery.stephenwilliams.net` through the Cloudflare Tunnel, behind Cloudflare Access. See [Deploying to the NAS](../deploy/nas/).
- New versions install themselves within 5 minutes of a build.
- Still to do: **nightly backups** of the database and images, and the housekeeping below.

## 3a. Housekeeping

*About an evening*

- Fix the lint configuration, replace the template tests with a few real ones (pages render, lightbox, enquiry form), and run them on GitHub before each image build.

## 4. Edwin's review

*At Edwin's pace, on the test site*

- Work through the **82 paintings that need checking**: medium, size, year, availability.
- Upload separate before and after files for favourite restorations.
- Read and publish edits to **About** and **Workshops**.
- Write a first journal post.
- Decide (see below).

## 5. Go live

*An evening, plus a day for DNS to settle*

- Decide where the live site runs: the NAS (remove the Access lock, add backups off the NAS), or a hosting service with cloud image storage.

- Point `eddysgallery.co.uk` at the new site. **Leave the email (MX) records untouched**, so info@ keeps working.
- Check every old URL redirects. Submit the sitemap to Google Search Console.
- Keep the WordPress site on a hidden address for 30 days, then cancel the WordPress hosting and the Elementor Pro licence.
- Optional: redirect old `/wp-content/uploads/…` image URLs to their new addresses.

## 6. Shop (later)

- Payload's ecommerce plugin with Stripe Checkout. Originals have a stock of 1. Prints could come from a print-on-demand lab.
- The painting page already has room for buy options next to "Enquire".
- Orders in the admin, shipping zones, and a returns page.

## Decisions for Edwin

| Question | Options |
|:---------|:--------|
| Name on the site | "Eddy's Gallery" as the brand with "Edwin Williams" as the artist (current design), or lead with his full name |
| What to sell | Originals only, or prints and cards too. This decides whether the shop needs a print partner |
| Restoration commissions | Offer paid restorations with photo upload in the enquiry form, or only show the work |
| Workshops | List dates on the Workshops page, or keep it as "get in touch" |
| Family photographs | Confirm that people named in restorations are happy to stay on the site |
| Logo | Ideas for a mark to replace the blue blot |
