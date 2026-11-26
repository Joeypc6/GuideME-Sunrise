# GuideME for Sunrise: status

Working copy: this folder (source of truth). Repo: Joeypc6/GuideME-Sunrise (public, LGPL-3.0).

## Registry

- Registered 2026-11-26: sunrise-mods#581 (issue) / #582 (registration PR, merged 06:54 UTC).
- 0.1.1 (Dev f8aa80e): release PR sunrise-mods#585, merged 07:10 UTC. Fits Dev ebd2d22, 3d34bbe and f8aa80e only.
- Release flow: bump `version` in `sunrise-mod.toml` and `Cargo.toml`, commit, tag `v<version>`, push the tag: the
  `Sunrise release` workflow builds, attests and releases; the registry bot opens the "Publish UpatDB0g <version>"
  PR on sunrise-mods. Needs the user's OK before tagging.

## 0.1.2 (in progress, not released)

- Pinned to Dev 2026-11-26 ba1f24e (like HNN; AE2 asked).
- Pictures drawn straight from `assets/<ns>/ae2guide/` with `GuiCanvas::texture` (sizes from the PNG header):
  no copy under `textures/gui/` needed, no 256x256 cap.
- Scene annotations (`<BoxAnnotation>`, `<LineAnnotation>`, `<DiamondAnnotation>`) drawn over scenes with their
  text as tooltips; 27 AE2 pages use them. Placed with `SceneView`'s documented transform (`view::scene_point`,
  unit-tested against Sunrise's `scene_matrix`), always on top (no scene depth from the API).
- Unit tests: `src/tests.rs` (annotations, scene_point, PNG header added).

## Next

- Build + unit tests on ba1f24e (`Z:\AE2Converter-build\pin-guideme.sh`, under the build lock).
- In-game check of an AE2 page with annotations and a Tinkers page with pictures (user starts the game).
- Ask for the release OK via the main session (`QUESTION GuideME | ... | options + recommendation`), never the
  user directly. With the OK: commit locally, then `UPLOAD REQUEST GuideME | push + tag v0.1.2 | Joeypc6/GuideME-Sunrise main | <notes file>`
  to the main session (nested sessions never push, tag, release or post; `cargo sunrise-mod release` pushes). Then
  follow the registry PR to merge. Builds need `BUILD APPROVED GuideME` from the main session first.
