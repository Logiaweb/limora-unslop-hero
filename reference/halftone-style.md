# The engraving style (signature look)

This is one of the styles in `image-direction.md`, and the most distinctive one: a **vintage halftone engraving** with fine engraved lines, visible halftone dot screens, slight misregistration and aged paper grain, in a limited palette of one or two inks on paper. It's the look of old banknotes, stamps and travel posters. Offer it when it fits the industry (editorial, creative, heritage, luxury, culture, bold SaaS brands) or when the brand wants to stand out strongly. Its scenes are classical myths chosen as metaphors for the promise.

Draw it in the **brand's colors**: the primary brand color becomes the ink or the ground, the neutrals become the paper, and the accent becomes the second ink. The palette table below is only for brands without real colors of their own.

## Pick the scene: a myth for the promise

Choose the scene from what the product **promises**, not from what it is. The headline then makes the link obvious.

| The product promises | Scene | Why it reads |
|---|---|---|
| Calm, control over chaos | Poseidon raising his trident over a stilling sea | The god who commands the waves |
| Speed, shipping, launching | A Greek trireme under full sail, sun rising behind | Leaving port, momentum |
| Insight, forecasting, AI answers | The Oracle at Delphi, temple ruins among cypress trees | Knowing what comes next |
| Strategy, analytics, good decisions | Athena in a crested helmet holding a spear | Wisdom and strategy |
| Reliability, security, things that last | A temple on a hill, columns lit by a sunburst | Built to stand for centuries |
| Automation, heavy lifting | Atlas holding up the sky | Carrying the weight for you |
| Attention, a brand that stops the scroll | Medusa's head with snakes for hair | A look that freezes people |
| Untangling messy work, complexity | Laocoön wrestling the serpents | The tangle you escape (good for a "before") |
| Finding your way, onboarding, docs | Theseus with the thread in the labyrinth | A guide through the maze |
| Messages, speed of communication | Hermes with winged sandals, mid-flight | The messenger |
| Craft, beauty, design | A kouros statue, ideal proportions | Classical proportion and care |
| Creativity, ideas | The Muses among columns | Inspiration |
| Breakthrough, energy | Prometheus carrying fire down the mountain | Bringing fire to people |
| Travel, hospitality, places | A whitewashed island village with blue domes above the sea | The destination itself |

If the product's own world is more striking than any myth (a bakery at 3am, a surf school at dawn), draw that world in the same engraving style. The style is the signature, and the subject serves the promise.

## The meaning test

Every engraving must pass the meaning test in `image-direction.md`. For a myth, the story has to be visible in the picture: Poseidon raising his trident over a stilling sea, not only a portrait of Poseidon.

## Optional: extra scenes for the Switcher

Only when the user adds the Switcher. The first image carries the message alone, so give it the strongest metaphor from the table. The other images show other sides of the same promise, in the same print tradition and palette. Each one shows a different scene, never the lead image again with small changes.

Example set for a product that promises lasting, reliable releases (Inscription, red sun palette):
1. **Lead:** Poseidon raising his trident, in cobalt and orange. Control over the storm.
2. Medusa's head, snakes in red ink. The look that stops people.
3. Laocoön wrestling the serpents, in magenta. The tangle the product saves you from.
4. A temple on a hill under a red halftone sky. Things that last.

Keep the same calm areas in every image (the bottom-left for the headline, the right of the top half for the subheadline), so the text sits right whichever image is showing.

## Pick the palette: one print tradition

| Palette | Ink | Paper / ground | Accent for the button | Mood |
|---|---|---|---|---|
| **Red sun** | deep red and black | warm cream | the red | Bold, energetic |
| **Aegean blue** | cobalt blue | cream, with orange-flesh accents | burnt orange | Confident, classic |
| **Gold leaf** | navy and red dots | cream with a gold halftone | navy | Premium, minted |
| **Magenta print** | magenta and violet | pale pink paper | violet | Expressive, creative |
| **Brass and teal** | dark teal | mustard yellow | teal | Warm, nautical |
| **Olive stone** | forest green | pale cream | green | Calm, natural |
| **Blue statue** | cobalt | off-white paper | cobalt | Clean, airy |

## Pick the type: match the print tradition

Fonts are free on Google Fonts. The display face goes on the headline only, and the text face goes on everything else.

| Direction | Display | Text | Use it with | Why |
|---|---|---|---|---|
| **Banknote** | Bodoni Moda (500, italic for one word) | Hanken Grotesk | Light, paper-toned scenes: temples, statues. Dark ink text. | A Didone is the face of money and stamps, and its hairlines echo the engraved lines. |
| **Inscription** (house default) | Forum, caps, +3 to 4% tracking | Karla | Saturated scenes: red temple, Medusa, Laocoön, Poseidon. White text. | Roman capitals cut into stone match carved temples and statues. |
| **Voyage** | GFS Neohellenic 700, italic for the turn | GFS Neohellenic 400 | Ships, the sea, islands. | Made by the Greek Font Society from early-1900s Greek printing. It's authentically Greek without "Greek-style" clichés. |
| **Poster** | Archivo at 68 to 72% width, 800, caps | Instrument Sans | Any bold, full-bleed scene. White text. | Condensed grotesk caps feel like a vintage travel poster. |

Avoid fake-Greek display faces with triangle A's or Greek-letter substitutions. They read as a theme-park sign.

## The prompt template

Fill the brackets. Keep the last sentence as is.

> A vintage halftone engraving illustration of [scene], [where the subject sits, e.g. "on the right half of the frame"]. [Where the calm areas are, e.g. "The bottom-left quarter and the upper right are open sky and ground with little detail, calm enough for text."] Printed look: fine engraved line work and cross-hatching, visible halftone dot screens, slight color misregistration and aged paper grain. Limited palette: [ink color] ink on [paper color], with [accent] accents. Dramatic classical light. No text, no letters, no numbers, no frame, no border, no watermark.

Settings: `aspect_ratio: "16:9"` (use `"21:9"` for a short, wide hero), no transparent background. Without a style, leave the model unset (4 credits). With the user's halftone style, pass its `style_id` (Recraft, 8 credits).

## Checks before you show the image

- **The empty side is calm.** Run `scripts/sample-color.mjs` on it. If it isn't flat, a scrim or the split layout fixes it.
- **The print look is there.** You can see halftone dots and engraved lines, not a smooth painting.
- **No lettering anywhere,** including fake inscriptions on temples.
- **The subject reads as a small thumbnail.** The phone crop will be much smaller.
- **The meaning is visible.** Put the image beside the headline. Someone who hasn't read your meaning sentence should still see the link.
