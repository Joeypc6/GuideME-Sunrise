# GuideME 0.1.6 for Sunrise

- Targets Sunrise Dev 814d486 for Minecraft 26.3.
- Item lookups reuse the page paths already stored in the guide. Tooltips and rendered links can check for a page without allocating a new item ID or copying a page path.
- R and U over an item in a guide open recipe and usage lookups through built-in JEI when enabled.

W opens guide pages from inventory slots. The built-in JEI panel and recipe view keep their hovered item private, so W over those surfaces is unavailable on this build.
