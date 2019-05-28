This document will contain a map of the Final Fantasy II US v1.1 unheadered ROM, which will be updated as more is discovered or shared by various hackers. Please see Notes at the bottom of this document as applicable.
<br><br>
Due to the nature of this document, notes will tend to be out of order (Note 2 may show up in the ROM map table before Note 1, for example).
<br><br>
## ROM Map

|Binary Address|LoROM Address|Description|Discovered By|
|-----------|-----------|-----------|-----------|
|0x000302|$00:8302|_set_movement_speed|Aexoden
|0x00030C|$00:830C|vehicle_speed_data|Aexoden
|0x00034E|$00:834E|_init_map|Aexoden
|0x0003A4|$00:83A4|_change_map_dungeon|Aexoden
|0x00A3EB|$01:A3EB|Maximum quantity of any item in inventory (Note 3)|Lazy Bastard
|0x01C977|$03:C977|Number of arrows decremented by firing an arrow (Note 2)|Rynzer
|0x0A0000 - 0x0A01FF|$14:8000 - $14:81FF|Overworld Tile Formations (Note 4)|Entroper
|0x0A0200 - 0x0A03FF|$14:8200 - $14:83FF|Underworld Tile Formations (Note 4)|Entroper
|0x0A0400 - 0x0A05FF|$14:8400 - $14:85FF|Lunar Tile Formations (Note 4)|Entroper
|0x0A0600 - 0x0A06FF|$14:8600 - $14:86FF|Overworld CHR Palettes (Note 4)|Entroper
|0x0A0700 - 0x0A07FF|$14:8700 - $14:87FF|Underworld CHR Palettes (Note 4)|Entroper
|0x0A0800 - 0x0A08FF|$14:8800 - $14:88FF|Lunar CHR Palettes (Note 4)|Entroper
|0x0A0900 - 0x0A097F|$14:8900 - $14:897F|Overworld Overall Palette (Note 4)|Entroper
|0x0A0980 - 0x0A09FF|$14:8980 - $14:89FF|Underworld Overall Palette (Note 4)|Entroper
|0x0A0A00 - 0x0A0A7F|$14:8A00 - $14:8A7F|Lunar Overall Palette (Note 4)|Entroper
|0x0A0A80 - 0x0A0B7F|$14:8A80 - $14:8B7F|Overworld Tile Properties (Note 4)|Entroper
|0x0A0B80 - 0x0A0C7F|$14:8B80 - $14:8C7F|Underworld Tile Properties (Note 4)|Entroper
|0x0A0C80 - 0x0A0D7F|$14:8C80 - $14:8D7F|Lunar Tile Properties (Note 4)|Entroper
|0x0B0000 - 0x0B01FF|$16:8000 - $16:81FF|Overworld Row Pointers (Note 4)|Entroper
|0x0B0200 - 0x0B03FF|$16:8200 - $16:83FF|Underworld Row Pointers (Note 4)|Entroper
|0x0B0400 - 0x0B047F|$16:8400 - $16:847F|Lunar Row Pointers (Note 4)|Entroper
|0x0B0480 - 0x0B447F|$16:8480 - $16:C47F|Overworld Tilemap (Note 4)|Entroper
|0x0B4480 - 0x0B617F|$16:C480 - $16:E17F|Underworld Tilemap (Note 4)|Entroper
|0x0B6180 - 0x0B6B7F|$16:E180 - $16:EB7F|Lunar Tilemap (Note 4)|Entroper
|0x0CFE60 - 0x0CFFFF|$19:FE60 - $19:FFFF|World map triggers (Note 1)|Yousei
|0x0E8000 - 0x0E9FFF|$1D:8000 - $1D:9FFF|Overworld CHR Graphics (Note 4)|Entroper
|0x0EA000 - 0x0EBFFF|$1D:A000 - $1D:BFFF|Underworld CHR Graphics (Note 4)|Entroper
|0x0EC000 - 0x0EDFFF|$1D:C000 - $1D:DFFF|Lunar CHR Graphics (Note 4)|Entroper|


--------------------------
<br><br>
## Notes:
<br>

1. See the page on [World Map Triggers](https://github.com/GameHackingDotOrg/FF4Hacking/wiki/World-Map-Triggers) for details.
<br><br>
2. Changing this from its default value of 1 to a value of 0 will make any acquired arrows infinite.
<br><br>
3. Increasing this from its default value will allow you to carry more than 99 of a given item in any inventory slot, but you'll need to alter the routine responsible for displaying the correct character tiles if you want to be able to read any quantities over 99 in-game (otherwise they'll show up as a garbled mess).
<br><br>
4. See the page on [World Maps](https://github.com/GameHackingDotOrg/FF4Hacking/wiki/World-Maps) for details.
<br><br>