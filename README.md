# Obscure Systems Games DB for MiSTer - ColecoVision

**Testing candidate.** Physical gameplay validation is pending.

504 ColecoVision cued cartridges for the [official core](https://github.com/MiSTer-devel/ColecoVision_MiSTer), including 223 of the 237 MAME standard catalog entries and 95 of 228 MAME homebrew entries plus preserved variants. Cartridge chips were verified by SHA-1 and assembled at MAME offsets. Standard and supported MegaCart 64 KiB through 1 MiB bank geometries are included. Unsupported or ambiguous mappers, bad dumps and unclear additional images remain in the review. SGM software requires the games compatible with the SGM RAM setting. Additional homebrew and compatibility candidates need MiSTer gameplay testing.

### Installation

```ini
[ajgowans/osgdb-colecovision]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-colecovision/db/db.json.zip
```
