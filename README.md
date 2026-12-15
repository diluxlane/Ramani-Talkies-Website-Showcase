# Ramani Talkies — Showcase

![Ramani Talkies home page](screenshot.jpg)

A concept website for **Ramani Talkies**, a film production studio. Built from a single full-page design reference and rebuilt as a real, responsive site: same name, same content, same layout intent.

Live: [ramani-talkies-website-zyberlane.vercel.app](https://ramani-talkies-website-zyberlane.vercel.app)

## What it is

- Home page with a hero marquee wordmark, service tabs, studio statement with counters, a behind the scene gallery, a testimonial, a contact call to action, and a footer credits card.
- Inner pages for privacy, terms and credits, plus a 404.
- Static HTML, CSS and JavaScript. No framework, no build step.

## Motion

Scroll is smoothed with Lenis and driven by the GSAP ticker, so every scroll-linked tween reads off one clock.

| Element | Motion |
| --- | --- |
| Page intro | Hero camera settles from a slight scale-up, hero labels fade up, wordmark rises into place |
| Hero wordmark | Infinite marquee loop, 30s linear, slows on hover |
| Section headings | Word mask reveal with a 0.045s stagger |
| Paragraphs and blocks | Fade and rise on enter, staggered within a group |
| Behind the scene figures | Clip-path reveal, 1.15s power4.inOut |
| Parallax layers | ±12% scrub across the section |
| Statement counters | Count up, fired once at 88% of the viewport |
| Service tabs | Panel fade with a clip-path image wipe |
| Testimonial | Quote swaps out and back in, driven by prev/next |
| Nav | Hides on scroll down, returns on scroll up, solid past the hero |

All motion is disabled under `prefers-reduced-motion: reduce`, and the page renders complete without JavaScript.

## Weight

- Phone (390 px): 627 KB over 20 requests.
- Desktop (1470 px): 860 KB over 22 requests.

Images are webp ladders served through `srcset`, so each device fetches the size it needs.

## Credits

Adapted by Zyberlane. Presented by [zyberlane.com](https://zyberlane.com).

Photography is free-licence stock (Pexels). Type is Archivo and Inter Tight from Google Fonts. Motion uses GSAP, ScrollTrigger and Lenis, all vendored.

This is a concept project. It is not affiliated with any existing studio of the same name, and it links to no other site besides the presentation credit.
