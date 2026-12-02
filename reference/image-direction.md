# Image direction: style, colors and checks for every Limora image

Every hero image this skill draws with Limora must be **striking, on-brand and meaningful**. This file says how:

1. **Colors** come from the brand.
2. **Style** comes from the industry.
3. **Scene** comes from the promise and passes the meaning test.
4. **Quality** passes the art-direction checks before the user sees the image.

## 1. Colors: draw in the brand's palette

Start from the palette captured in step 1 (primary, secondary, neutrals, accent). Map it onto the image:

| Brand color | Becomes, in the image |
|---|---|
| **Primary** | The dominant color: the light, the sky, the main object or the ink (in engraving) |
| **Neutrals** | The ground: background, paper, walls, shadows |
| **Secondary** | Supporting areas and depth |
| **Accent** | One small highlight that draws the eye: a reflection, a single object, a sunrise |

Name the colors in the prompt by word and hex ("deep navy #0B1F3A light with a single lime #C6F432 highlight"). Pass the `project_id` too, so Limora weaves the brand kit in.

- **Photographic styles:** colors come through **light, grading and props**, not paint. For example, "cool navy dusk light, warm amber lamps matching #E8A23A".
- **No real brand colors** (a template blue, plain black and white): use the industry's palette tendency from the map below, and confirm it with the user first.

## 2. Style: pick from the industry

### The rule behind the map

- **When customers buy something physical, show the real thing.** Hotels, restaurants, real estate, fashion, photographers, fitness, nonprofits and law firms sell a real place, dish, product, person or result.
  - **Photographs win** in these industries.
  - **A generated "photo" can mislead:** visitors may take it for the real hotel room, dish or team.
  - **So the Limora image draws atmosphere only:** landscape, light, texture, material, an abstract detail. The skill also tells the user to use their real photos for the subject, and the meaning test still applies.
  - **Never generate photos of a business's own people, food, rooms or work and present them as real.**
- **When there is nothing to photograph, use 3D or illustration.** Software, finance, AI, crypto and education sell something abstract, so 3D, illustration, gradients and engraving make the value tangible.
- **Add texture.** Grain, paper, film and print texture beat the plastic "AI-polished" look in almost every industry.

### Industry map

The first style listed is the strongest default. "Never" lists the clichés to refuse even if asked casually: say why and offer an alternative.

| Industry | Styles (strongest first) | Never | Palette tendency | Look at |
|---|---|---|---|---|
| **Fintech / banking** | Glossy or soft 3D object (glass card, coin, vault detail); grain gradient or fluid abstract; cinematic landscape photo | Cartoon characters, handshakes, piles of cash, dollar signs | Deep navy, black or forest green, one bright accent, lots of off-white | stripe.com, mercury.com |
| **Crypto / web3** | Abstract 3D (glass, chrome, iridescent); playful soft 3D or mascot; generative fluid shapes | Neon space, rockets, blockchain cubes, coin clipart | Dark base with one iridescent or neon accent, or soft pastels for consumer apps | phantom.com, uniswap.org |
| **SaaS / dev tools** | Abstract light or grid render; isometric 3D; engraving for brands that want to stand out | Stock teams at laptops, random blobs, fake dashboards | Near-black or white, one gradient accent | linear.app, vercel.com |
| **AI products** | Painterly or grain-gradient art; halftone, engraving or hand-drawn editorial illustration; atmospheric nature photo | Robots, glowing brains, neural nodes, code rain, purple-blue glow | Warm neutrals (cream, clay, terracotta) or soft pastels | anthropic.com, openai.com |
| **Fashion e-commerce** | Editorial or cinematic photo atmosphere (set, light, texture); collage; flash-lit studio still life | 3D garments, vector illustration, generated models presented as real | Neutral or cream base, with color from the image | jacquemus.com, aimeleondore.com |
| **Beauty / skincare** | Macro texture (cream swirl, droplets, amber glass); glossy product still life; soft editorial light | Cartoon, harsh clinical blue, plastic 3D | Blush, sand, sage, amber, warm white | aesop.com, glossier.com |
| **Restaurants / food** | Cinematic atmosphere (warm room light, table texture, macro ingredient); moody natural light | Generated dishes presented as the real menu, illustrated food | Earthy and warm; dark for fine dining, fresh greens for casual | noma.dk, sweetgreen.com |
| **Coffee / bakery** | Macro texture (crumb, crema, flour dust) in warm natural light; vintage print or engraving accents | Glossy 3D, corporate stock | Cream, kraft brown, terracotta, one muted accent | bluebottlecoffee.com, tartinebakery.com |
| **Hotels / travel** | Cinematic wide landscape at golden hour or dusk (the destination, not the room); editorial lifestyle atmosphere | Generated rooms presented as the property, illustrated heroes | Sand, stone, ocean, minimal UI | aman.com, acehotel.com |
| **Real estate / architecture** | Architectural atmosphere (light on concrete, dusk skyline); photoreal render only for off-plan projects, labelled as a render | Cartoons, isometric clipart, renders passed off as real properties | Black, white, concrete grey, one warm accent | big.dk, snohetta.com |
| **Photo / video studios** | Abstract film atmosphere only (light leak, grain, darkroom red, lens flare); the user's own work carries the hero | Any generated "portfolio" image | Black or white canvas, color from the work | magnumphotos.com |
| **Creative agencies** | Collage or mixed media; bold generative or textured visual; risograph | Stock teams, safe corporate gradients | High-contrast black and white plus one loud color | pentagram.com, locomotive.ca |
| **Personal portfolios** | Collage or scrapbook; risograph or grain; engraving | Generic 3D blobs, stock photos | Paper white plus one or two signature colors | |
| **Health / medical** | Soft, gentle illustration; calm nature atmosphere; warm documentary light | Needles, blood, cold sterile blue, scary 3D anatomy, generated patients presented as real | Soft greens, warm neutrals, muted blue | onemedical.com, calm.com |
| **Wellness / mental health** | Soft vector or painterly illustration; dreamy nature; soft clay 3D | Aggressive contrast, clinical imagery | Pastel orange, yellow, lavender | headspace.com |
| **Fitness** | High-energy cinematic atmosphere (dramatic light, motion blur, chalk dust, macro of equipment) | Cute illustration, generated athletes presented as members | Black plus one high-energy accent | equinox.com, whoop.com |
| **Education / edtech** | Soft 3D or clay; friendly character or flat illustration; isometric for concepts | Stock classrooms, dense diagrams | Bright friendly primaries or one brand hue | duolingo.com, brilliant.org |
| **Legal / consulting / B2B** | Restrained abstract texture (paper, stone, light through a window); architectural atmosphere; engraving for heritage firms | Gavels, scales, handshakes, cartoons, flashy 3D | Navy, charcoal, deep green or burgundy, cream | mckinsey.com |
| **Nonprofits** | Landscape or place atmosphere tied to the cause; collage built around the user's real photos | Generated people presented as beneficiaries, staged smiles | Brand color plus a natural palette | charitywater.org |
| **Music / events** | Collage; risograph or grain poster; generative visuals; cinematic stage light | Corporate stock, polished SaaS gradients | Saturated, high contrast | coachella.com, boilerroom.tv |
| **Gaming** | Cinematic key art (painterly or 3D world); character render | Flat corporate vector, stock photos | Dark base with saturated glow | riotgames.com |
| **Automotive / mobility** | Photoreal render of the vehicle in a cinematic landscape (only for the user's own product design); studio product light | Cartoons, clutter, cheap renders | Monochrome plus the landscape palette | polestar.com, rivian.com |
| **Sustainability / climate** | Cinematic nature or landscape; botanical engraving or illustration | Green clipart leaves, 3D globes, greenwashing gradients | Earth green, sky blue, stone, off-white | patagonia.com, climeworks.com |
| **Kids / family** | Soft 3D or clay; playful flat illustration | Dark moody palettes, edgy collage | Bright primaries, or soft naturals for premium brands | lego.com, lovevery.com |
| **Luxury goods** | Cinematic still life or macro material (leather grain, gold, silk); whimsical hand-drawn illustration; engraving | Busy layouts, generic 3D, discount energy | Black, ivory, gold or one signature color | hermes.com, cartier.com |
| **Publishing / editorial** | Editorial illustration; halftone or engraving; documentary atmosphere | Stock photos, glossy 3D | Paper white, black type, one accent | newyorker.com, kinfolk.com |

If an industry isn't listed, pick the closest row and say which one you used.

## 3. Style recipes

Each recipe gives the model, the prompt pattern and the type pairing. Fill the brackets and always add the calm areas and the closing line from step 5 of SKILL.md ("No text, no letters, no logos, no watermark"). Credits are per image.

### Cinematic photo atmosphere
- **Model:** `flux-2-pro` (3 credits). Use `krea-3` (4 credits) for a more artistic, filmic look.
- **Prompt:** "Cinematic photograph of [place, material or moment from the promise], [time of day] light, [brand colors through light and grading], shot on a 35mm lens, shallow depth of field, natural film grain, editorial color grading, a sense of scale and calm."
- **Type:** a refined serif display face (Fraunces, Cormorant) with a clean sans (Inter, Karla), or the brand's own.

### Macro texture
- **Model:** `flux-2-pro` (3 credits).
- **Prompt:** "Extreme macro photograph of [material: cream swirl, coffee crema, flour dust, leather grain, brushed metal], [brand colors] in soft directional light, tactile detail, shallow depth of field, the texture fills the frame and softens toward [calm side]."
- **Type:** an elegant serif (Cormorant, Gloock) with a light sans (Hanken Grotesk).

### Soft 3D / clay
- **Model:** default GPT Image (leave `model` unset, 4 credits).
- **Prompt:** "Soft matte 3D render of [the promise as an object or small scene], rounded forms, clay-like surface, soft global illumination, gentle shadows, [primary] as the main color on a [neutral] ground with one [accent] detail, calm studio set, high detail."
- **Type:** a friendly rounded or geometric sans (Bricolage Grotesque, Outfit).

### Glossy 3D object
- **Model:** default GPT Image (4 credits).
- **Prompt:** "Premium 3D render of [hero object: frosted glass card, coin turning into a plant, vault door opening], glass and brushed metal materials, caustic light, [primary] tones with a [accent] reflection, dark or [neutral] seamless backdrop, product-photography lighting, ultra clean."
- **Type:** a sharp grotesk (Inter Tight, Manrope) or a modern serif for premium finance (Instrument Serif).

### Isometric 3D
- **Model:** default GPT Image (4 credits).
- **Prompt:** "Isometric 3D illustration of [a small world that shows the product working], clean geometry, soft shadows, [brand palette], miniature diorama feel, one clear focal point, lots of empty [neutral] space on [calm side]."
- **Type:** a geometric sans (Space Grotesk, Outfit).

### Abstract light or grid render
- **Model:** default GPT Image (4 credits).
- **Prompt:** "Abstract 3D render of [light beams, a glowing horizon line, a perspective grid, folded light planes] suggesting [the promise], [primary] light on a near-black ground, subtle [accent] glow, volumetric haze, fine film grain, minimal and precise."
- **Type:** a technical grotesk (Geist, Inter) with a mono for small labels (JetBrains Mono).

### Grain gradient / fluid abstract
- **Model:** default GPT Image (4 credits).
- **Prompt:** "Fluid abstract composition of soft flowing forms [shaped like the promise: a rising wave, an opening, a path], mesh gradient in [primary], [secondary] and [neutral], heavy film grain and noise texture, soft light, calm and premium."
- **Type:** a clean grotesk (Inter Tight) or a soft serif (Fraunces).

### Flat or soft vector illustration
- **Model:** `recraft-4-1` (8 credits) for a crisp vector look, or the default GPT Image (4 credits) for a softer painted vector look.
- **Prompt:** "Flat editorial illustration of [a scene from the buyer's life that shows the outcome], simple shapes, subtle paper grain, [brand palette] only, friendly and calm, generous negative space on [calm side]."
- **Type:** a warm humanist sans (Karla, Nunito Sans) or a playful display face (Bricolage Grotesque).

### Hand-drawn editorial illustration
- **Model:** default GPT Image (4 credits).
- **Prompt:** "Hand-drawn editorial illustration of [a scene from the promise], ink linework with loose watercolor or gouache fills, [brand palette], visible paper texture, thoughtful and human, like a magazine cover illustration."
- **Type:** an editorial serif (Newsreader, Fraunces) with Karla.

### Painterly
- **Model:** default GPT Image (4 credits), or `krea-3` (4 credits).
- **Prompt:** "Painterly digital artwork of [an atmospheric scene from the promise], visible brush strokes, soft light, [brand palette], dreamy but composed, gallery-quality."
- **Type:** a soft serif (Fraunces, Gloock).

### Collage / mixed media
- **Model:** default GPT Image (4 credits).
- **Prompt:** "Mixed-media collage of [elements that tell the promise], torn paper edges, halftone photo cut-outs, tape and grain, [brand palette] with one loud [accent], balanced and intentional, bold focal point."
- **Type:** a bold display face (Archivo at 70% width, Syne) with a mono (IBM Plex Mono).

### Risograph / grain poster
- **Model:** default GPT Image (4 credits).
- **Prompt:** "Risograph print of [a simple, bold image from the promise], two-ink overprint in [primary] and [accent], visible grain and slight misregistration, poster composition, paper texture."
- **Type:** a condensed grotesk (Archivo at 70% width) with Instrument Sans.

### Engraving (the signature look)
- **Model:** default GPT Image (4 credits).
- **Prompt and type:** see `halftone-style.md` for the myth table, the prompt template and the four print-tradition type pairings (Inscription is the house default).
- **Colors:** draw it in the brand's colors, with the primary as the ink or the ground.

### Cinematic key art (gaming)
- **Model:** default GPT Image (4 credits).
- **Prompt:** "Cinematic key art of [the world or a hero moment from the game], dramatic rim light, depth and atmosphere, [brand palette] with saturated glow accents, epic but readable silhouette."
- **Type:** a strong display face (Big Shoulders Display, Chakra Petch) with Inter.

## 4. The meaning test (every image must pass)

A Limora image in this skill is never decoration. Before you generate it, write its meaning sentence:

> [Scene] shows [idea], which is what [product] does for [who]: [the headline's promise].

Then check all four:

1. **It's about the promise.** The idea comes from the headline's promise, not from the industry's clichés or from what looks nice. A deploy tool doesn't get a ship because it "ships code". It gets one because its promise is a calm, confident launch.
2. **A stranger would get it.** With the headline beside it, the link is obvious in a second. If you need two sentences to explain it, choose a more direct scene.
3. **The story is in the picture.** The idea has to be visible: the storm calming, the coin growing into a plant, the door opening onto light. Put the action, the before and after, or the turning point into the prompt.
4. **It fits this product only.** Swap in a competitor's headline. If the image works just as well for them, make it more specific to this promise and this buyer's world.

If no scene passes in the chosen style, try another style from the industry's list before falling back to an abstract image.

## 5. The art-direction checks (before the user sees it)

Run these on the lead image, and on every extra scene.

**Striking**
- One clear subject or focal point, not a busy scene.
- Real light: a direction, a time of day, depth and shadows. Flat, even light looks generated.
- A confident crop and camera: low angle, close macro, wide landscape, never a dull straight-on middle shot.
- Texture: grain, paper, material or film. No plastic sheen.

**On-brand**
- At a glance, the image's main colors are the brand's colors. If you'd guess another brand, iterate.

**Right style, no AI tells**
- No melted hands, extra fingers, warped objects, garbled text or fake logos.
- No uncanny skin, no symmetric "AI face", no random glowing particles.
- The style is clearly the chosen one (a photo looks like a photo, an engraving shows lines and dots).

**Usable as a hero**
- The calm areas (bottom-left for the headline, top-right for the subheadline) are quiet enough for text.
- The subject still reads as a small thumbnail and on the phone crop.

If one check fails, iterate once with a precise instruction ("warmer dusk light from the left, more empty sky on the left, add fine film grain") and say so. A second iteration needs the user's yes.
