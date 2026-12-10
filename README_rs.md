# Larkfield Homes: animated real estate website

**Live preview:** https://claude.ai/artifact/6XN7W71PHw5tDf3DxLZVgo

A five-page animated website for a real estate agency, with a built-in FAQ chat bot. It ships as **one self-contained file, `index.html`**, that runs on any static host.

> **Placeholder content.** "Larkfield Homes", the listings, team, phone numbers, emails, address and licence number are all samples. Replace them with the client's real details before going live (see "Editing content" below).

## Pages

The site is a single page that switches views by URL hash, so each page has its own link.

| Page | Link | What's on it |
|---|---|---|
| Home | `#home` | 3D miniature street hero (houses rise in, tap one to make it hop), quick search, featured listings, services, selling call-to-action |
| Listings | `#listings` | Filter by buy/rent, area and bedrooms; sort by price or newest; details panel with "Book a viewing" and "Ask the helper" |
| About | `#about` | Agency story, values, team, areas served (tap an area to see its listings) |
| Buy & sell | `#buy-sell` | Step-by-step guides for buyers and sellers with a progress line that fills as you scroll, plus a mortgage calculator |
| Contact | `#contact` | Phone, WhatsApp, email, office address, opening hours, social links, licence number, map, message form |

**FAQ bot:** the round chat button in the bottom-right corner opens it on every page. It is rule-based: it matches keywords against a fixed list of questions and answers. There is no AI service, no API key and no running cost. It has quick-reply buttons, a typing indicator, and links to the right page.

## Tech

- **GSAP + ScrollTrigger:** scroll reveals, staggered cards, the progress line on Buy & sell, the sign and map pin.
- **Three.js via React Three Fiber:** the 3D street in the hero. It pauses when off screen or on another page.
- **React 19, esbuild:** bundles everything into one HTML file (about 1.3 MB).
- Fonts: Outfit and Inter from Google Fonts.
- Mobile first: tested at 390px and 1280px wide. Tap targets are at least 44px. All motion turns off for visitors who set "reduce motion".

## Files

```
template.html   HTML and CSS for all five pages; ends with <script>/*APP*/</script>
app.jsx         All script: data, routing, animations, listings, calculator, FAQ bot, 3D scene
build.mjs       Bundles app.jsx into template.html and writes index.html
package.json    Dependencies
index.html      The built site (this is the only file you deploy)
```

## Building

Needs Node.js 18 or newer.

```bash
npm install
node build.mjs      # writes index.html
```

Open `index.html` in a browser to check it. Rebuild after every edit to `template.html` or `app.jsx`.

## Editing content

| What | Where |
|---|---|
| Business name, logo text | `template.html`: header `.logo`, footer, `<title>`, and the bot's header |
| Hero headline and intro | `template.html`, inside `#p-home` |
| Listings | `app.jsx`, the `L` array. Each home has: `t` title, `a` area, `d` `"sale"` or `"rent"`, `p` price (monthly for rent), `b` beds, `ba` baths, `s` square feet, `k` illustration style (`house`, `flat`, `town`, `modern`), `c` two colours `[walls, roof]`, `x` description |
| Featured homes on Home | `app.jsx`: `$("#featured").innerHTML = [L[0], L[1], L[3]]...` |
| Neighbourhoods | `app.jsx`, the `AREAS` array (used by the filters, the About page and the bot) |
| Team | `app.jsx`, the `TEAM` array: `[name, role, initials]` |
| Buying and selling steps | `app.jsx`, the `STEPS` object |
| Contact details, hours, socials, licence | `template.html`, inside `#p-contact`, and the footer |
| Map link | `template.html`: the "Open in maps" link inside `#p-contact` |
| FAQ answers | `app.jsx`, the `FAQ` array. Each entry is `{ k: [keywords], a: "answer" }`. Answers can contain links like `<a href='#contact'>contact page</a>`. Update the fee, valuation and timing answers to match the client's real policy. |
| Bot quick-reply buttons | `app.jsx`, the `QUICK` array |
| Colours | `template.html`, `:root` variables: `--brick` (main), `--char`, `--sky` |

Remember to also update the phone number and email inside the `FAQ` answers when contact details change.

Listing pictures are drawn as simple illustrations. To use real photos instead, change the `art()` function in `app.jsx` to return an `<img>` tag with the photo's path, and deploy the photos next to `index.html`.

Remove the "Sample content" and "Placeholder team" notes from `template.html` once the real details are in.

## Contact form

The form is a sample: it shows a thank-you note and sends nothing. To make it deliver email, pick one option:

- **Netlify Forms:** add `name="contact" data-netlify="true"` to the `<form id="cform">` tag and remove the submit handler in `app.jsx`.
- **Formspree or similar:** set `action="https://formspree.io/f/YOUR_ID" method="POST"` on the form and remove the `e.preventDefault()` handler, or send the data with `fetch` inside it.

## Hosting on the client's own domain

Upload `index.html` (plus any photo files you added). No server code is needed.

- **Netlify:** drag the folder onto app.netlify.com/drop, then add the custom domain under Domain settings.
- **Vercel:** `npx vercel` in the folder, then add the domain in the project settings.
- **Any web host or cPanel:** upload `index.html` to `public_html/`.

Then point the domain's DNS at the host as it instructs, and turn on HTTPS (free on all three).
