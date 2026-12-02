# Hero research: the evidence behind the checks

Use this to explain a recommendation in one sentence with a source. The strength column says how much weight a finding can carry: **strong** is peer-reviewed or large eyetracking work, **medium** is a respected research firm, **practice** is a widely shared practitioner rule with no controlled study behind it. Never present a practice rule as a proven fact, and never quote a conversion uplift percentage you can't source.

## First impressions happen in a blink

| Finding | Strength | Source |
|---|---|---|
| People rate a page's visual appeal after 50 ms, and those ratings closely match ratings made after 500 ms. Designers have about 50 ms to make a good first impression. | strong | Lindgaard, Fernandes, Dudek & Brown (2006), *Behaviour & Information Technology* 25(2). [Nature news summary](https://www.nature.com/news/2006/060109/full/news060109-13.html) |
| Visual complexity and prototypicality shape that judgment within 17 to 50 ms. Pages that are **simple and familiar-looking** are rated most appealing, and unfamiliar layouts are judged uglier even when simple. | strong | Tuch et al. (2012), *Int. J. of Human-Computer Studies* 70(11). [Google Research summary](https://research.google/blog/users-love-simple-and-familiar-designs-why-websites-need-to-make-a-great-first-impression/) |

**What it means for the hero:** one focal point, few elements, and a familiar structure (logo top-left, nav on top, button where people expect it). Put the originality in the image and the type, not in the layout.

## The first screen gets most of the attention

| Finding | Strength | Source |
|---|---|---|
| Users spent about 57% of their viewing time above the fold, and 74% in the first two screens (2018). In 2010 it was 80% above the fold. | strong | Nielsen Norman Group, [Scrolling and Attention](https://www.nngroup.com/articles/scrolling-and-attention/) |
| The 100 pixels just above the fold were viewed 102% more than the 100 pixels just below it. | strong | Nielsen Norman Group, [The Fold Manifesto](https://www.nngroup.com/articles/page-fold-manifesto/) |

**What it means:** the headline, the subheadline and the button must all be visible in the first screen, on desktop and on phones. People do scroll, but they scroll because the first screen convinced them.

## Images: information beats decoration

| Finding | Strength | Source |
|---|---|---|
| Users ignore big feel-good decorative images and stock photos of generic people. They look closely at images that carry information: real products, real people. | strong | Nielsen Norman Group eyetracking, [Photos as Web Content](https://www.nngroup.com/articles/photos-as-web-content/) |
| Users dislike huge images that get in the way of their task. Decorative images can set tone and emotion, but must not block the task. | medium | Nielsen Norman Group, [Decorative Images](https://www.nngroup.com/videos/decorative-images/) |

**What it means:** a large image is fine when it carries meaning (the myth is a metaphor for the product's promise) and leaves the message readable. A purple glow or a fake dashboard carries nothing. The metaphor only works if the headline makes the link obvious ("Calm releases" over Poseidon calming the sea).

## Carousels and sliders

| Finding | Strength | Source |
|---|---|---|
| Auto-forwarding carousels are often ignored as ads (banner blindness), hide most of their panels, annoy users and are error-prone. A static hero is usually better. | medium | Nielsen Norman Group, [Designing Effective Carousels](https://www.nngroup.com/articles/designing-effective-carousels/); [Baymard](https://baymard.com/blog/homepage-carousel) |

**What it means:** never auto-advance. If the hero lets visitors switch images, they switch by clicking, and the first image carries the whole message.

## The message: clarity, positioning, one offer

| Finding | Strength | Source |
|---|---|---|
| Positioning is how a product is the best at delivering value that a well-defined set of customers cares about, measured against the **alternatives** they would otherwise use. Messaging comes from positioning, and the homepage hero is where it should show. | medium | April Dunford, *Obviously Awesome*; [Lenny's Newsletter summary](https://www.lennysnewsletter.com/p/summary-april-dunford-on-product); [Growth Unhinged](https://www.growthunhinged.com/p/product-positioning-part-one) |
| A landing page works around one big idea (the value proposition), one offer and one clear action. | practice | [VWO, landing page copywriting](https://vwo.com/blog/landing-page-copywriting/) |
| State one clear value proposition in plain language. Vague messaging makes visitors work harder and leave. | practice | [MarketingSherpa / MECLABS landing page optimization](https://marketingsherpa.com/article/how-to/LPO) |
| The headline is the highest-leverage element of the hero, and keeping it to about 10 words is a common rule. | practice | [Omniconvert hero examples](https://www.omniconvert.com/blog/hero-section-examples/); [Demand Curve hero lesson](https://gp.demandcurve.com/lessons/lp-section---hero) |

**What it means:** the hero answers what, who, why care, why this one, and what next, in that order of weight. One primary button. The proof sits next to the button, where the decision happens.

## Readability

| Rule | Strength | Source |
|---|---|---|
| Text contrast of at least 4.5:1, and 3:1 for large text (about 24px, or 18.5px bold). | standard | [WCAG 2.2, 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) |
| The hero image is usually the Largest Contentful Paint. Load it eagerly with high fetch priority and real dimensions. Aim for LCP under 2.5 s. | standard | [web.dev, Optimize LCP](https://web.dev/articles/optimize-lcp) |
| Animation must respect people who turn on reduced motion. | standard | [WCAG 2.2, 2.3.3 Animation from Interactions](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html) |
