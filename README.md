# Madhav Palace & hotel, Mau - concept page

Live: https://mriarc-08.github.io/madhav-palace/
Also deployed as: https://madhav-palace.netlify.app (older, badge in the corner)

One page, one file (index.html), no build step. Open index.html in any browser at 390px wide.

## What this is
A design concept for the venue, not its website. The footer says so on the page.

## The form is demo grade
On submit the form shows a confirmation state and stops. There is no backend, no endpoint and no
third party: nothing is sent anywhere and no data leaves the browser. With JavaScript off the form
falls back to its action, which opens a WhatsApp chat with the venue's number.

## Facts on the page, and where each came from
- Name, address (Officer Colony, Bharkundl, Mau, Uttar Pradesh 275101), phone (+91 75650 16239),
  4.0 stars from 498 reviews, listed as a wedding venue, open 24 hours: the venue's own Google
  listing, read on 11 December 2026.
- A lawn, 700 guests seating, 15 rooms (air-conditioned and non-AC), a bridal room, 50 cars with
  no valet, power backup, outside decorators and outside DJ allowed, outside food and outside
  alcohol not allowed, established 2022: the venue's own listing on Mandap.com.
- One Google review quoted verbatim.

Left out on purpose:
- Price. The Mandap.com listing shows Rs 1,65,000 a day, but a booking-marketplace figure can be
  stale and a wrong price in a document sent to the venue is worse than no price.
- Anything not published for this venue: hall dimensions, seating style, catering detail, an email
  address, availability, and any claim about a stage or mandap. Nothing was copied from another
  venue's page.

## Photographs
Five, all of the venue, all from its own listing on Mandap.com, in colour, at the listing's full
size. The preview sizes on that site carry a small "mandap" watermark across the middle; the full
sizes do not, so the full sizes are what is used here. The hero is the lit frontage with the lawn
set out in front of it.

## Fonts
Fraunces and Space Grotesk, latin subsets, self-hosted woff2, preloaded. 90KB total. No Google
Fonts request, no third-party request at all.

## Motion
The hero settles, text rises on load, blocks fade up on entry through one IntersectionObserver, CSS
press states. The gallery is a native horizontal snap-scroll strip, so swiping it costs no
JavaScript. Without JavaScript the page is fully readable.

## Hosting
GitHub Pages under the owner's account. noindex is set by the meta robots tag and by robots.txt.
The _headers file is kept for hosts that honour it; GitHub Pages does not, which is why the meta
tag and robots.txt carry it here.
