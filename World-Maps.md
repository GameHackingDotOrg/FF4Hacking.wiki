**Note: All ROM offsets in this document are hexadecimal offsets into an unheadered v1.1 ROM.**

## Tile Formations

## Tilemap Encoding

The Overworld, Underworld, and Moon maps are encoded and rendered the same way, and are thus referred to as "World Maps".

World Maps use Run-Length Encoding (RLE), but unlike Dungeon Maps, they are compressed one row at a time, as the SNES does not have enough memory to decompress the entire map at once.  Pointers to the beginning of each row are stored at the beginning of the map data for each World Map.  Each 2-byte row pointer is an offset from the beginning of the tilemap data itself, i.e. `0x0000` is the very beginning of the tilemap (this differs from the FF1 World Map, where the pointers are actual addresses into the world map's ROM bank).

Since a tileset contains 128 tiles, tile values range from `0x00` through `0x7F`.  A byte containing any of these values represents one tile.  A byte from `0x80` through `0xFE` represents a run of tiles, with the tile index being the value of the byte - `0x80` (i.e. with the high bit masked out).  The following byte is the length of the run - 1, so `92 05` would be a run of 6 of tile `0x12`.  Rows are terminated with `0xFF`, and as such, there is no way to encode a run of the `0x7F` tile.

The Overworld has a special case for compressing snow-capped mountains.  The `0x00`, `0x10`, `0x20`, and `0x30` values all represent a run of 4 distinct tiles:

* `0x00`: `00 70 71 72`
* `0x10`: `10 73 74 75`
* `0x20`: `20 76 77 78`
* `0x30`: `30 79 7A 7B`

These special tiles are always placed adjacent to each other vertically, so they represent a 4x4 area of snow-capped mountain tiles in just 4 bytes.  This tile formation is only found on the Overworld, and the Underworld and Moon maps do not use this encoding rule.

The Overworld and Underworld maps are 256x256 tiles, and the Moon map is 64x64.  Though the Underworld has the same dimensions as the Overworld, it only really uses about half of the available horizontal and vertical space, so it compresses down to about half the size.

### Tilemap Offsets
| Map | Row Pointers | Start of Tilemap | Allocated Space |
| --- | ------------ | ---------------- | --------------- |
| Overworld  | `0x0B0000` | `0x0B0480` | `0x4000` bytes (16 KiB)   |
| Underworld | `0x0B0200` | `0x0B4480` | `0x1D00` bytes (7.25 KiB) |
| Moon       | `0x0B0400` | `0x0B6180` | `0x0A00` bytes (2.25 KiB) |