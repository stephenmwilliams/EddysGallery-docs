---
title: Status & next steps
nav_order: 4
has_children: true
permalink: /status/
---

# Status
{: .no_toc }

*Last updated 28 November 2026.*

**In short:** the new website is built and all the content from the old site has been copied across. It runs on Stephen's computer, but it isn't on the internet yet. The old site at eddysgallery.co.uk is unchanged and still live.

1. TOC
{:toc}

## Where we are

| Stage | Status |
|:------|:-------|
| Review of the old site and design proposal | ✅ Done |
| Content model and admin area | ✅ Done |
| Public website (all pages from the mockups) | ✅ Done |
| Content copied from the old site | ✅ Done |
| Edwin checks the copied details | 🟡 Ready to start |
| Email alerts for enquiries | ⬜ Next |
| Online test site (on the NAS, eddysgallery.stephenwilliams.net) | 🟡 Packaged, being deployed |
| Switch eddysgallery.co.uk to the new site | ⬜ Planned |
| Shop | ⬜ Later |

## What's on the new site

| Content | Count | Notes |
|:--------|------:|:------|
| Paintings | 82 | 78 published. 4 photos of events kept as drafts. All marked *Needs checking* |
| Categories | 8 | Lake District, Around Britain, Greece & the islands, Further afield, People, Flora & still life, Sketches, Commissions & gifts |
| Restorations | 48 | Side-by-side images from the old site. Upload separate before/after images to get the slider |
| Photo albums | 7 | 147 travel photographs |
| Guides | 6 | With their original pictures |
| Pages | 2 | About, Workshops |
| Journal posts | 1 | The Journal is new. The old site had no blog |

### The new site

![Home page](images/site-home.png)

![Paintings, filterable by place and subject](images/site-paintings.png)

![A painting's own page](images/site-painting.png)

![A restoration](images/site-restoration.png)

![A watercolour guide](images/site-guide.png)

![The home page on a phone](images/site-home-phone.png){: width="320" }

## Known gaps

These are known and planned, not bugs:

- **No email alerts.** Enquiries are saved in the admin area, but nobody is emailed. The *Forgot password?* link doesn't work for the same reason.
- **No draft preview.** The preview button only works for published items.
- **Restoration sliders** need Edwin's separate before and after files. The old site only had combined images.
- **Old image links.** Links to old image addresses (`/wp-content/uploads/…`) from other websites will break at switch-over. Page links are redirected.
- **Images are stored on Stephen's computer** (about 1.2 GB). They need to move to cloud storage before going live.
- **Housekeeping:** the linting configuration and tests from the project template need fixing, and there's no automatic testing on GitHub yet.

See [Next steps](next-steps.html) for the plan.
