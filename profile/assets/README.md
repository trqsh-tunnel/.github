# Profile banners

- `hero.svg` is the desktop banner (1280 × 460).
- `hero-mobile.svg` is the compact banner (640 × 656), selected by the README's `<picture>` element below 600px.

Both are self-contained SVGs with editable text, accessible titles and descriptions, and the owner-supplied [`trqsh.png`](../../trqsh.png) embedded without changing its bytes. The black logo canvas is clipped to rounded corners. The logo is not redrawn.

Keep the main tagline and console commands in sync between both banners. The console is illustrative; actual public URLs are assigned by trqsh. Preserve equivalent text and runnable commands in `profile/README.md` for readers using assistive technology or browsing with images disabled.

Both READMEs use absolute `raw.githubusercontent.com` image URLs pinned to the commit containing the current banners. This gives each banner revision a distinct URL so GitHub's image cache does not keep showing an older logo, and lets images resolve on the organization page outside this repository. SVGs contain no scripts, external fonts, or external image dependencies.

The `profile/logo*` files use the same source logo: `logo.png` is the 1024px export, `logo-128.png`, `logo-256.png`, and `logo-512.png` are resized exports, and `logo.svg` embeds the original PNG. When replacing `trqsh.png`, refresh both banners and all logo exports together, then update the image URLs in both READMEs to the commit containing the refreshed banners.
