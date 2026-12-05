# Changelog

## 0.1.6-alpha.1

- Targets Sunrise Dev 814d486 for Minecraft 26.3.
- Item lookups reuse the page paths already stored in the guide. Tooltips and rendered links can check for a page
  without allocating a new item ID or copying a page path.

Known issues:
- R and U over an item in a guide do nothing on this build: built-in JEI does not read GuideME's request, and the
  Sunrise launcher cannot build a mod linked against built-in JEI
  ([sunrise-launcher#729](https://github.com/sunrise-org/sunrise-launcher/issues/729)).
- W over items in the built-in JEI panel or recipe view does nothing: JEI keeps its hovered item private.
- Not yet tried in game on Dev 814d486; build, checks and unit tests only.
- Differences from Java GuideME are listed in [PARITY.md](PARITY.md).

## 0.1.5 and earlier

See the `RELEASE-NOTES-0.1.*.md` files.
