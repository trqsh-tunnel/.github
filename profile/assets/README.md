# Profile banners

- `hero.svg` is the desktop banner (1280 × 460).
- `hero-mobile.svg` is the compact banner (640 × 656), selected by the README's `<picture>` element below 600px.

Both are self-contained SVGs with editable text, accessible titles and descriptions, and the original owner-supplied `trqsh-logo.png` embedded without changing its bytes. The white logo canvas is clipped to rounded corners, following the project's [existing brand asset](https://github.com/trqsh-tunnel/trqsh/blob/main/assets/brand/README.md). The logo is not redrawn.

Keep the main tagline and console commands in sync between both banners. The console is illustrative; actual public URLs are assigned by trqsh. Preserve equivalent text and runnable commands in `profile/README.md` for readers using assistive technology or browsing with images disabled.

The organization profile uses absolute `raw.githubusercontent.com` image URLs because it is rendered outside this repository. The repository README uses relative paths. SVGs contain no scripts, external fonts, or external image dependencies.

The older `profile/logo*` files belong to the previous brand and are retained as existing assets; the current profile uses these banners.
