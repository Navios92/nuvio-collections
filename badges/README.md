# Nuvio badges

Badge packs and artwork for Nuvio. Everything a pack needs lives in this repository — the packs no longer reference images in other repositories.

## Packs

| Device | Badge slot | File | Dolby Vision look |
| --- | --- | --- | --- |
| TV | Stream list (Fusion badge URL) | `packs/tv/streams.json` | logo + “Vision” for every DV file, with or without HDR |
| TV | Player badges | `packs/tv/player.json` | logo + “Vision” for every DV file, with or without HDR |
| TV | Player badges (v2) | `packs/tv/player-v2.json` | logo + “Vision” for every DV file, with or without HDR |
| Phone | Stream list (Fusion badge URL) | `packs/phone/streams.json` | logo + “Vision” and the HDR variant after it (HDR / HDR10 / HDR10+) |
| Phone | Player badges | `packs/phone/player.json` | logo + “Vision” and the HDR variant after it (HDR / HDR10 / HDR10+) |
| Phone | Player badges (v2) | `packs/phone/player-v2.json` | logo + “Vision” and the HDR variant after it (HDR / HDR10 / HDR10+) |

All packs start from the same 43 badges, groups and stamp patterns as the original Kingsize v2 packs, with three changes: the `imageURL` on the four Dolby Vision filters, `proper-release` and `repack-release` moved to the end of the stream-list packs (and removed from the player v2 packs), and the 20 audio/channel badges appended to the player v2 packs (see below).

- `tv/streams.json` and `phone/streams.json` are coloured stream-list packs.
- `tv/player.json` and `phone/player.json` are white mono player packs.
- `tv/player-v2.json` and `phone/player-v2.json` are white mono player packs with the audio codec and audio channel badges added (see below).

### Player packs v2 (audio codec + audio channels)

`packs/tv/player-v2.json` and `packs/phone/player-v2.json` are new versions of the white mono player packs, for the player badge slot only. They keep 41 of the 43 badges of `player.json` (`proper-release` and `repack-release` are left out of the player; see below) and append the Kingsize audio codec and channel badges at the end:

- **Audio** (`ga`): 16 badges from Kingsize's white v2 pack — `a-atmos-truehd`, `a-dtsx-hdma`, `a-atmos-ddplus`, `a-dtsx-hd`, `a-at`, `a-dtsx`, `a-th`, `a-dtsma`, `a-flac`, `a-dtshd`, `a-dp`, `gv-dts-es`, `a-dts`, `a-opus`, `a-dd`, `a-aac`
- **Channels** (`gc`): 4 badges — `ch-71`, `ch-61`, `ch-51`, `ch-20`

That makes 61 filters in 6 groups. Channels and the plain codec badges (DTS, DTS:X, DTS-ES, FLAC, OPUS, AAC) use the white (unsuffixed) images from `images/kingsizew/`. The six Dolby audio badges and the four HD DTS badges (DTS-HD, DTS-HD MA, DTS:X HD, DTS:X HD MA) use the reworked artwork in `images/custom/audio/` — the "Dolby" word removed, the DTS lockups set on one line, and a middle dot instead of the hyphen. All keep the same white bordered style as the other player badges.

Both player packs use the stacked `-stacked` artwork for the two combined Dolby badges (`ATMOS · TRUEHD`, `ATMOS · DIGITAL+`): the double-D mark at the same size as the plain ATMOS badge, with the two text lines stacked inside the mark's height. The one-line `dolby-atmos-truehd.png` / `dolby-atmos-digital-plus.png` stay in the folder as rollback.

### Badge order and PROPER / REPACK

- `proper-release` and `repack-release` are the last two filters of `tv/streams.json` and `phone/streams.json`, so they appear after every other badge in the stream list; the other Special Tags stay at the start.
- Both filters are removed from `tv/player-v2.json` and `phone/player-v2.json`, so PROPER / REPACK never appear in the player (the 43-badge `player.json` files still contain them).
- Their images stay in `images/kingsizew/special-tags/proper.png` and `repack.png`.

The new patterns match the words Nuvio reports for the playing track, not Kingsize's invisible audio/channel stamps: the player's own audio codec tokens (`DD+` / `DDP` / `EAC3`, `DD` / `AC-3`, `TrueHD`, `Atmos`, `DTS`, `DTS-HD`, `DTS-HD MA`, `DTS:X`, `FLAC`, `OPUS`, `AAC`) and channel tokens (`2.0`, `5.1`, `7.1`), with the release filename as fallback. The formatter in use emits stamps for resolution, quality and visual tags only, so stamp-based audio rules would never match.

## Image folder

- `images/kingsizew/` — full copy of the `badge-images/` tree from [kingsizew/badges](https://github.com/kingsizew/badges) (636 images), at commit `fdd3479bacf2232e431acda4b59b2858b509d2df`. Category folders are kept as upstream (`audio/`, `channels/`, `encoder/`, `imax/`, `language/`, `media-source/`, `quality/`, `resolution/`, `special-tags/`, `streaming/`, `subtitle/`, `visual/`).
- `images/sweatycab/` — full copy of the `badges/` SVG set from [sweatycab/nuvio-minimalist-badges](https://github.com/sweatycab/nuvio-minimalist-badges) (88 files), at commit `8be5abd1660cc1a1e7c1a85ca3c646c5f15dbf8d`.
- `images/custom/audio/` — reworked audio badges used by the player v2 packs (white, transparent background, composed from the kingsizew artwork):
  - `dolby-atmos.png`, `dolby-atmos-truehd.png`, `dolby-atmos-digital-plus.png`, `dolby-truehd.png`, `dolby-digital.png`, `dolby-digital-plus.png` — the "Dolby" word removed: double-D mark plus the format lettering on one line, cropped from the matching kingsizew audio badges.
  - `dts-x-hd.png`, `dts-x-hd-ma.png` — one-line versions of the two-line kingsizew badges: rings + "dts" + the stylized X from `dts-x.png`, then a middle dot, HD and the light MA from the kingsizew `audio/dts-hd.png` / `audio/dts-hd-ma.png`.
  - `dts-hd.png`, `dts-hd-ma.png` — the kingsizew badges with the hyphen replaced by the same middle dot: rings + "dts", dot, HD (and the light MA).
  - `dolby-atmos-truehd-stacked.png`, `dolby-atmos-digital-plus-stacked.png` — stacked versions used by both player packs: the double-D mark at the plain ATMOS badge's size, with "ATMOS" over "TRUEHD" / "DIGITAL+" fitted inside the mark's height. The one-line `dolby-atmos-truehd.png` / `dolby-atmos-digital-plus.png` stay in the folder as rollback.
- `images/custom/dolby-vision/` — badges made for these packs (our own artwork, not copied from an upstream repo; white, transparent background):
  - `vision.png` — double-D mark + “VISION”
  - `vision-hdr.png` — double-D mark + stacked “VISION” over “HDR”
  - `vision-hdr10.png` — double-D mark + stacked “VISION” over “HDR10”
  - `vision-hdr10plus.png` — double-D mark + stacked “VISION” over “HDR10+”

  The three HDR variants are stacked (double-D mark at the plain `vision.png` size, both words inside the mark's height): as single lines they were 6.2–7.5:1 and went past the badge width cap (92 dp at 16 dp = 5.75:1), which shrank the lettering. The stacked versions are ~3:1 and fill the full 16 dp height.

  Composed from the original kingsizew artwork: the double-D mark and the “VISION · HDR…” lettering are cropped from the corresponding `images/kingsizew/visual/dolby-vision*.png` badges (so the typography matches the original pack exactly), with the top “Dolby” line left out.
