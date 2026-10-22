# Profile banners

- `hero.svg` is the desktop banner (1280 × 460).
- `hero-mobile.svg` is the compact banner (640 × 656), selected by the README's `<picture>` element below 600px.

Both are self-contained SVGs with editable text, accessible titles and descriptions, and the owner-supplied [`trqsh.png`](../../trqsh.png) embedded without changing its bytes. The black logo canvas is clipped to rounded corners. The logo is not redrawn.

Banner colors follow the monochrome design tokens shared by the [marketing site](https://github.com/trqsh-tunnel/trqsh/blob/main/web/site/app/globals.css) and [dashboard](https://github.com/trqsh-tunnel/trqsh/blob/main/web/dashboard/app/globals.css):

| Role | Colors |
| :--- | :--- |
| Background | `#0c0c0e` page, `#18181c` elevated surface |
| Text and brand accents | `#f5f5f7` foreground, `#d4d4db` secondary brand |
| Supporting text | `#bebec6` secondary, `#9d9da8` muted |
| Borders and grid | `#303038` border, `#aaaab6` grid at low opacity |
| Console | `#18181b` body, `#202024` header, `#3f3f46` border, matching the site's product terminal |

Keep the main tagline and console commands in sync between both banners. The console is illustrative; actual public URLs are assigned by trqsh. Preserve equivalent text and runnable commands in `profile/README.md` for readers using assistive technology or browsing with images disabled.

Both READMEs use absolute `raw.githubusercontent.com` image URLs pinned to the commit containing the current banners. This gives each banner revision a distinct URL so GitHub's image cache does not keep showing an older logo, and lets images resolve on the organization page outside this repository. SVGs contain no scripts, external fonts, or external image dependencies.

The `profile/logo*` files use the same source logo: `logo.png` is the 1024px export, `logo-128.png`, `logo-256.png`, and `logo-512.png` are resized exports, and `logo.svg` embeds the original PNG. When replacing `trqsh.png`, refresh both banners and all logo exports together, then update the image URLs in both READMEs to the commit containing the refreshed banners.
