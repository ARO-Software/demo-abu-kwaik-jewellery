# مجوهرات أبو كويك — Abu Kwaik Jewellery (Demo)

A single-page, static demo website built as a paid-agency pitch by **ARO Solutions**.

| | |
|---|---|
| **Business** | Abu Kwaik Jewellery · مجوهرات أبو كويك |
| **Category** | Jewelry store |
| **Pitch type** | `site` |
| **Build date** | 2026-06-25 |
| **Demo URL** | https://aro-software.github.io/demo-abu-kwaik-jewellery/ |
| **Location** | Gold Souq, Swefieh, Amman — Jordan |

## About this build
- **Arabic-first, full RTL** (`<html lang="ar" dir="rtl">`) with fluent MSA copy throughout.
- Art direction: warm antique gold + espresso walnut + black marble — drawn from the store's real interior/exterior, evoking heritage goldsmith craftsmanship.
- Typographic logotype from «أبو كويك» (Aref Ruqaa display) + AK monogram.
- Mobile-first, 375px-safe, ≥44px tap targets, fluid `clamp()` type, no horizontal scroll.
- Tasteful 60fps motion (transform/opacity only): hero entrance, IntersectionObserver reveals, sticky condensing header, smooth-scroll nav, gentle gallery zoom + hero parallax. Respects `prefers-reduced-motion`.
- Sections: hero · about (نبذة) · collections (المجموعات) · gallery (المعرض) · hours + map (ساعات العمل والموقع) · contact (تواصل معنا).
- **WhatsApp CTA** → https://wa.me/962797178280 · phone (`tel:`) · Instagram · Facebook.
- Uses the 2 real store photos in `assets/` (no hotlinking).

## Tech
Static single-page `index.html`. Inline CSS/JS only. No backend, no build step. Google Fonts (Aref Ruqaa, Amiri, IBM Plex Sans Arabic). Google Maps embed via iframe.

## Structure
```
index.html        # the site
assets/photo-1.jpg # storefront (exterior)
assets/photo-2.jpg # showroom (interior)
build_spec.json   # source data
README.md
```

---
Demo by ARO Solutions · https://aro.solutions
