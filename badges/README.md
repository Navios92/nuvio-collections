# Nuvio badges

Badge packs and artwork for Nuvio. Everything a pack needs lives in this repository — the packs no longer reference images in other repositories.

## Packs

| Device | Badge slot | File | Dolby Vision look |
| --- | --- | --- | --- |
| TV | Stream list (Fusion badge URL) | `packs/tv/streams.json` | logo + “Vision” for every DV file, with or without HDR |
| TV | Player badges | `packs/tv/player.json` | logo + “Vision” for every DV file, with or without HDR |
| Phone | Stream list (Fusion badge URL) | `packs/phone/streams.json` | logo + “Vision” and the HDR variant after it (HDR / HDR10 / HDR10+) |
| Phone | Player badges | `packs/phone/player.json` | logo + “Vision” and the HDR variant after it (HDR / HDR10 / HDR10+) |

All four packs carry the same 43 badges, groups and stamp patterns as `../mine_minimal_v2.json` / `../mine_minimal_v2_white.json`. The only filter change is the `imageURL` on the four Dolby Vision filters (`a-dv`, `v-dv-hdr`, `v-dv-hdr10`, `v-dv-hdr10p`).

- `tv/streams.json` and `phone/streams.json` are coloured stream-list packs (same colours/styles as `mine_minimal_v2.json`).
- `tv/player.json` and `phone/player.json` are white mono player packs (same styles as `mine_minimal_v2_white.json`).

## Image folder

- `images/kingsizew/` — full copy of the `badge-images/` tree from [kingsizew/badges](https://github.com/kingsizew/badges) (636 images), at commit `fdd3479bacf2232e431acda4b59b2858b509d2df`. Category folders are kept as upstream (`audio/`, `channels/`, `encoder/`, `imax/`, `language/`, `media-source/`, `quality/`, `resolution/`, `special-tags/`, `streaming/`, `subtitle/`, `visual/`).
- `images/sweatycab/` — full copy of the `badges/` SVG set from [sweatycab/nuvio-minimalist-badges](https://github.com/sweatycab/nuvio-minimalist-badges) (88 files), at commit `8be5abd1660cc1a1e7c1a85ca3c646c5f15dbf8d`.
- `images/custom/dolby-vision/` — the compact Dolby Vision badges made for these packs (white, transparent background):
  - `vision.png` — double-D mark + “VISION”
  - `vision-hdr.png` — double-D mark + “VISION · HDR”
  - `vision-hdr10.png` — double-D mark + “VISION · HDR10”
  - `vision-hdr10plus.png` — double-D mark + “VISION · HDR10+”

  Composed from the original kingsizew artwork: the double-D mark and the “VISION · HDR…” lettering are cropped from the corresponding `images/kingsizew/visual/dolby-vision*.png` badges (so the typography matches the original pack exactly), with the top “Dolby” line left out.

## Legacy files

The older JSON packs directly under `badges/` (e.g. `mine_minimal_v1.json`, `mine_minimal_v2.json`, `mine_minimal_v2_white.json`, `mine_mixed_*.json`) and `badges-main.zip` are left untouched so existing URLs keep working as a rollback. They still point at the upstream kingsizew image URLs.
