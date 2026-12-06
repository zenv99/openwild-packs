# OpenWild region packs

Public, free downloads of the region packs used by **OpenWild**, a free offline plant and mushroom identification app for Android, provided by Archon Aerospace Inc.

This repository holds **pack files only**. The OpenWild app source stays in a private repository. App builds and source are available on request at [zenv9@proton.me](mailto:zenv9@proton.me).

## What a pack is

Each `.owpack` file is a region pack the app can download and use on the phone: species names, optional reference photos, and safety notes when they are in the pack. Some regions also have a smaller `.essentials.owpack` and an optional `.owboost` recognition file.

Packs start with Bali, Indonesia (`ID-BA`) and include country and other regional packs listed in `index.json`.

The app reads this index:

`https://github.com/zenv99/openwild-packs/releases/download/packs/index.json`

Files are also attached to the [packs release](https://github.com/zenv99/openwild-packs/releases/tag/packs). Each index entry has a SHA-256 checksum; the app verifies it after download.

## Free and non-commercial

OpenWild is free to download and use. There is no purchase price, paid tier or in-app purchase.

**These packs are free, non-commercial data.** Many reference photos are licensed only for non-commercial use (for example CC BY-NC and CC BY-NC-SA). That is a condition of the data, not just a product choice.

- Do not add ads, paid tiers, or sell these packs or the photos in them.
- Credit the photographer (and keep the licence notice) whenever you use a photo.
- Where a licence is share-alike (for example CC BY-SA or CC BY-NC-SA), follow those terms if you adapt or redistribute the photo.
- Public-domain and CC0 photos do not require credit, but credit is still listed when we have it.

See [LICENSE](LICENSE) for the pack licence terms, and [ATTRIBUTION.md](ATTRIBUTION.md) for photographer credits and licence counts generated from the packs.

## Licence summary

| Source | What is in the packs | Licence / terms |
|---|---|---|
| iNaturalist Open Dataset | Reference photos and observation metadata | Per-photo Creative Commons (CC0, CC BY, CC BY-NC, CC BY-SA, CC BY-NC-SA, and others). No-derivatives (ND) photos are not used. iNaturalist terms restrict commercial AI training. |
| GBIF | Species lists per region, some media | Per-dataset CC0 / CC BY / CC BY-NC. Dataset citations are stored in pack metadata. |
| Wikimedia Commons | Reference photos | Per-file Creative Commons or public domain, as recorded on each photo. |
| Wikipedia / Wikidata | Descriptions and common names | CC BY-SA 4.0 / CC0 |
| Kew, World Checklist of Useful Plant Species | Food / medicine / poison flags | CC BY 4.0 |
| BioCLIP 2 (Imageomics) | Teacher model used when building recognition data | MIT |
| Curated safety notes | Edibility, toxicity, uses | CC BY-SA 4.0, volunteer contributions; not expert reviewed unless an entry says otherwise |

Some food and hazard facts from Plants For A Future are used with permission as facts only (not PFAF images or pages). Safety notes in the packs are **not expert reviewed** unless an entry says otherwise. Never eat, drink, touch, smoke or use any plant or mushroom based on OpenWild or these packs alone.

## Contact

Archon Aerospace Inc · [zenv9@proton.me](mailto:zenv9@proton.me)
