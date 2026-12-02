# The hero on phones and tablets

Most visitors meet the hero on a phone. The first phone screen is about half the height of a desktop's, so everything the hero needs has to fit in it and stay readable. The image can't push the message and the action out of view. Use this file in step 10 of SKILL.md.

## What the research says

| Finding | Strength | Source |
|---|---|---|
| Attention sits on the first screen: users spend about 57% of viewing time above the fold. On a phone that first screen is roughly half the desktop's height. | strong | [NN/g, Scrolling and Attention](https://www.nngroup.com/articles/scrolling-and-attention/) |
| The first phone screen should answer what this is, why it matters and what to do next, with one headline, one subheadline, one action and light proof. | practice | [Omniconvert, above-the-fold design](https://www.omniconvert.com/blog/above-the-fold-design/); [Progress, hero best practices](https://www.progress.com/blogs/web-design-best-practices-hero-section) |
| People hold phones in one hand. The lower part of the screen is the easiest to reach with the thumb, and the top corners are the hardest. | practice | [Heyflow, the thumb zone](https://heyflow.com/blog/mastering-the-thumb-zone/); [DEV, mobile-first UX for thumbs](https://dev.to/prateekshaweb/mobile-first-ux-designing-for-thumbs-not-just-screens-339m) |
| A hero image placed first on a phone can eat the whole first screen and push the action out of view. | practice | [Fudge, mobile landing page patterns](https://www.fudge.ai/guides/mobile-shopify-landing-page/) |
| Serve a different crop on phones with `<picture>` (art direction), so the browser downloads only the image it shows, with `fetchpriority="high"` on the hero image. Hiding one of two images with CSS still downloads it and slows the Largest Contentful Paint. | standard | [web.dev, responsive images](https://web.dev/articles/serve-responsive-images); [Shopify, picture for art-directed heroes](https://shopify.dev/docs/storefronts/themes/best-practices/performance/use-picture-for-art-directed-heroes); [MDN, responsive images](https://developer.mozilla.org/en-US/docs/Web/HTML/Responsive_images) |
| Touch targets: WCAG 2.2 AA requires at least 24×24 CSS px. Apple recommends 44pt and Material 48dp, so aim for 44 to 48 px. | standard | [W3C, Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html); [Smashing Magazine](https://smashingmagazine.com/2024/07/getting-bottom-minimum-wcag-conformant-interactive-element-size/) |
| Contrast stays at 4.5:1 for body text and 3:1 for the headline at every size. | standard | [WCAG 2.2, Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) |

## The rules

**Sizes to test.** Check 390×844 (a modern iPhone), 360×740 (a small Android), 768×1024 (a tablet in portrait) and 1440×900 (a laptop). Also check landscape on a phone (844×390). The hero must not break there, even if it's cramped.

**The first phone screen holds the whole message.** At 390×844, the headline, the subheadline and the action must all be visible without scrolling. If they don't fit, shorten the subheadline for phones before you shrink the type.

**Height.** Use `min-height: 100svh` (the small viewport height, which stays stable while the browser bar shows and hides), with a `100vh` fallback for older browsers. Never use a fixed `height: 100vh` that can cut the text off. In landscape on a phone, let the hero grow taller than the screen rather than squeezing the text.

**The image on phones.**
- Use a phone crop through `<picture>`: a portrait or 4:5 crop of the same Limora image, centered on the subject. Don't just shrink the 16:9 desktop image. Generate it with `limora_iterate_image` in 9:16 or 4:5 only if a crop can't keep the subject (4 credits, ask first). Otherwise crop the existing image.
- Keep the subject clear of the text. On phones, the text usually sits over the bottom third of the image on a stronger scrim, or below the image.
- `fetchpriority="high"` on the hero image, real `width` and `height`, no `loading="lazy"`.

**Type.**
- Headline: 36 to 48px on phones, set with `clamp()` so it scales smoothly (for example `clamp(40px, 6vw + 16px, 108px)`). Use `text-wrap: balance` and no more than 3 or 4 lines.
- Subheadline: at least 16px, about 3 to 4 lines on a phone.
- Never let a word overflow the screen. Test the longest word of the headline at 360px wide.

**Action and proof.**
- The primary button is at least 48px tall with a label that fits on one line, and sits in the lower half of the first phone screen where the thumb reaches it.
- If the action lives in the header on desktop, show it as a full-size button in the hero body on phones too (a header button in the top corner is the hardest place to tap).
- The secondary link and the proof line stay, smaller. A logo bar becomes a smaller strip or a slow scroll, never a wrapping grid that pushes the action down.

**Navigation.** Collapse the nav links into a menu button of at least 44×44px. Keep the logo, and keep the primary action visible.

**Extras.**
- Switcher thumbnails shrink to about 56px wide and stay tappable (at least 44px tall with padding), or are hidden on phones, which is fine since the first image carries the message.
- Motion: keep the entrance short on phones. The headline must still be readable within about a second.
- Nothing scrolls sideways: `overflow-x: clip` on the hero and no fixed widths wider than the screen.
