# Meta Ads AI Workflow · VS Marketing

An AI workflow for e-commerce brands: give it an ad you admire, and it rebuilds that ad for **your** brand, ready for Instagram and Facebook.

Built as a Claude plugin by [Vitória Simões / VS Marketing](https://vsmarketing.framer.ai).

## How it works

1. **Brand setup** (`nova-marca`): reads the brand's guidelines, site and product photos and saves colours, fonts, logo, tone of voice and legal rules as a reusable brand profile.
2. **Ad brief** (`anuncio-meta`): objective, product, offer and a reference ad.
3. **Layout breakdown**: maps every element of the reference (headline, offer badge, CTA, product position) and reserves clean zones for text, including Stories safe areas.
4. **Base image** with fal.ai: the product placed in the reference composition, no text, with a cost check before every paid generation.
5. **Final artwork** in Paper: headline, offer and CTA set in the brand's fonts, exported in 4:5, 9:16 and 1:1.
6. **Ads Manager copy**: primary text, headline, description and CTA ready to paste.

## Skills

| Skill | What it does |
|---|---|
| `configurar` | First-time setup: work folder and connections to fal.ai and Paper |
| `nova-marca` | Creates the brand profile and a brand-specific skill |
| `anuncio-meta` | Produces the ad, from reference to final PNG and copy |

The full guide in Portuguese is in [README.pt-BR.md](README.pt-BR.md).

**Topics:** Meta Ads · Facebook Ads · Instagram Ads · e-commerce · ad creative · AI image generation · Claude
