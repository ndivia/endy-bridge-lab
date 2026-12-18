# ENDY Bridge Lab

Isolated synthetic browser lab, copied from `ndivia/endy-studio-bridge` branch `dev` on 2026-12-17. No production creative content.

To publish, in this repository open Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save. GitHub Pages will deploy the root without changing any other repository.

Open `https://ndivia.github.io/endy-bridge-lab/` after Pages deployment succeeds. Choose Character, open Image, send five synthetic contributions and verify sixth rejection. Image can open a second Character tab. This tests connected Window relationships, not bookmarked-tab discovery. Desktop and Android must be checked separately.

**Security scope:** same-origin pages can potentially access one another; this is not a proof of hostile same-origin confidentiality. Never use real prompts or Cards in this lab.

Update 2026-12-18: the sixth Character contribution now reports `SLOT_FULL` instead of `HANDLER_ERROR`. Refresh both Image and Character tabs to load the updated module; refreshing resets the synthetic Image state. Independent bookmarked tabs remain unsupported.
