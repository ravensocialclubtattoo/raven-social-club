# Raven Social Club website: notes for Claude

This repository is the live website for Raven Social Club, a tattoo shop at 11327 Starkey Rd, Largo, FL 33773.
The people asking for changes are shop staff, not developers. Use plain English, no code or jargon, and do the technical work yourself.

This repository is public. Never put passwords, login codes, customer details or private messages in it.

## How it works

- `index.html` is the whole site: text, styles and scripts. There is no build step.
- GitHub Pages publishes the `main` branch to https://ravensocialclubtattoo.com, usually about a minute after a change reaches `main`.
- `CNAME` holds the domain. Do not delete or edit it. The site goes down without it.
- The domain is registered at Namecheap, with 4 A records to GitHub (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) and a `www` CNAME to `ravensocialclubtattoo.github.io`.
- The three forms (appointment request, email sign-up, photo upload) email tattooravenclub@gmail.com through FormSubmit. There is no database or stored list. Changing that address means changing it everywhere in `index.html`, then clicking the activation email FormSubmit sends to the new inbox.
- Instagram does not let a website send DMs. The booking form emails the shop and offers buttons that open Instagram.

## Making a change

1. Read the relevant part of `index.html` first. Change only what was asked.
2. Check the page in a browser at desktop and phone width, and look for script errors. Show a screenshot when you can.
3. Say in plain English what will change, and wait for a yes before publishing, unless the person already said to publish.
4. Publish by merging into `main`. If you can't merge, open a pull request and tell the person exactly which buttons to click.
5. To undo a change, revert that commit. Do not rewrite history.

If a detail is missing, such as a price, date, spelling or which artist did a tattoo, ask. Never make up reviews, events, prices or facts.

## Where things are in index.html

| What | Where |
| --- | --- |
| Hours | Three places that must match: the `days` list (24-hour numbers, `0,0` is closed), the `application/ld+json` block near the top, and the fallback text in `#today`. If the closed day changes, also fix the "Closed today, back Tuesday at 11a" line |
| Phone | Search for both `7272725852` and `272-5852`. It is in the meta description, the `ld+json` block and several links |
| Address | The `.addr` lines, the Get Directions link, the meta description and the `ld+json` block |
| Events | The `evs` list: `["YYYY-MM-DD","Name","Time","Short description"]`. Past events hide themselves |
| Standing promotions | `.promo` boxes above `#evs`. Copy the punch card box for a new one |
| Reviews | The `revs` list: `[stars, "quote", "First name and last initial", "Google"]`. Quote word for word |
| Photos slider | `<img>` tags inside `#gal`, with files in `photos/` |
| Artist portfolios | The `portfolio` list: file name without `.webp`, then a description |
| Artist cards | The `.artist` blocks: name and years, tags, bio, Portfolio button, Instagram link |
| Shop policies | The `#pold` pop-up. `/#policies` opens it directly |

Adding or removing an artist touches the card, `portfolio`, the booking form's Artist choices, the photo form's Artist list, `handles`, and the "First available" line in `showDMs`.

## Photos

- Save as `.webp` in `photos/`, at most about 1000px on the long side and ideally under 100 KB. Remove location data.
- Use a new file name whenever an image changes, because browsers keep the old one.
- Write a plain description in `alt`, including the artist when known.
- Customer photos: post only if the email shows `permission: Yes`. If it says `post_anonymously`, leave the name and Instagram off, including from the file name and `alt`.
- `photos/shop-front.webp` is a Google Street View image. Leave the Google mark on it. Replace it with the shop's own photo when there is one.

## Writing style

- Plain, direct and factual. No slogans, puns or cheesy lines.
- Title Case for headings, buttons, tags, labels and other single lines. Normal sentences stay in sentence case.
- Do not describe the shop's work as "traditional". That is one specific style, and the shop does all styles. "Traditional coil machines" and an artist's own specialty are fine.
- Do not say how many artists there are. Do highlight veteran owned and over 35 years of combined experience.
- Do not ask for 5-star reviews. Google and Yelp have rules against it, so keep review wording neutral.
- The punch card promotion says only "One punch per tattoo." Do not add session-work pricing.

## Look

- Black and bone, engraved style, IM Fell English titles, double-line frames, purple accents (`--acc`, `--acc2`). Nothing cartoony or bright.
- Centered layout. Form fields stay left-aligned.
- `raven-logo.webp`, the official purple logo, goes in the menu bar, footer and browser tab. `wood-logo-v3.webp`, the wood-burned sign, is the big image at the top. Do not redraw either one.
