This document contains a map of the Final Fantasy II US v1.1 unheadered ROM, which will be updated as more is discovered or shared by various hackers. Please see Notes at the bottom of this document as applicable.
<br><br>
Due to the nature of this document, notes will tend to be out of order (Note 2 may show up in the ROM map table before Note 1, for example).
<br><br>
A large portion of this map was produced by Aexoden, for which he has the following notes:
<br>
> The following is a provisional ROM map of Final Fantasy IV. It is currently automatically generated from the source files of an incomplete disassembly of the game. As such, things may be mislabeled or otherwise incorrect. Use this information at your own risk.

> Labels prefixed by underscores are subroutines expected to be used within the same bank (JSR/RTS). Other subroutines should be accessed with JSL/RTL. Most data blocks are suffixed with data, but there are some scragglers that slipped through. Labels that start with CODE or DATA_ are ones that I have not bothered to accurately label yet beyond their use as code or data.

<br><br>

## ROM Map

|Binary Address|Mapped Address|Description|Type|Discovered By|
|-----------|-----------|-----------|-----------|-----------|
|0x000000 - 0x00028F|	$00:8000 - $00:828F|	main|	Code|	Aexoden|
|0x000290 - 0x000301|	$00:8290 - $00:8301|	CODE 008290|	Code|	Aexoden|
|0x000302 - 0x00030B|	$00:8302 - $00:830B|	_set movement speed|	Code|	Aexoden|
|0x00030C - 0x000312|	$00:830C - $00:8312|	vehicle speed data|	Data|	Aexoden|
|0x000313 - 0x00034D|	$00:8313 - $00:834D|	CODE 008313|	Code|	Aexoden|
|0x00034E - 0x0003A3|	$00:834E - $00:83A3|	_init map|	Code|	Aexoden|
|0x0003A4 - 0x000501|	$00:83A4 - $00:8501|	_change map dungeon|	Code|	Aexoden|
|0x000502 - 0x00053B|	$00:8502 - $00:853B|	_change map overworld|	Code|	Aexoden|
|0x00053C - 0x000573|	$00:853C - $00:8573|	_change map underworld|	Code|	Aexoden|
|0x000574 - 0x0005AA|	$00:8574 - $00:85AA|	_change map moon|	Code|	Aexoden|
|0x0005AB - 0x0005DA|	$00:85AB - $00:85DA|	_load map outdoor|	Code|	Aexoden|
|0x0005DB - 0x0005EE|	$00:85DB - $00:85EE|	_remove float status|	Code|	Aexoden|
|0x0005EF - 0x0005F9|	$00:85EF - $00:85F9|	_disable interrupts|	Code|	Aexoden|
|0x0005FA - 0x00068F|	$00:85FA - $00:868F|	_show title screen|	Code|	Aexoden|
|0x000690 - 0x0006A7|	$00:8690 - $00:86A7|	_copy title screen tiles|	Code|	Aexoden|
|0x0006C2 - 0x0006CA|	$00:86C2 - $00:86CA|	_increment indexes by four|	Code|	Aexoden|
|0x0006F8 - 0x000723|	$00:86F8 - $00:8723|	CODE 0086F8|	Code|	Aexoden|
|0x000724 - 0x000738|	$00:8724 - $00:8738|	DATA 008724|	Data|	Aexoden|
|0x000739 - 0x0007CE|	$00:8739 - $00:87CE|	CODE 008739|	Code|	Aexoden|
|0x0007CF - 0x0007E9|	$00:87CF - $00:87E9|	init nmi irq handlers|	Code|	Aexoden|
|0x000840 - 0x000875|	$00:8840 - $00:8875|	_load waterway lake tiles|	Code|	Aexoden|
|0x000876 - 0x0008A5|	$00:8876 - $00:88A5|	_copy lake tiles to vram|	Code|	Aexoden|
|0x00090C - 0x000917|	$00:890C - $00:8917|	_init dma bank 0 to vram|	Code|	Aexoden|
|0x000918 - 0x00091D|	$00:8918 - $00:891D|	_enable dma 0|	Code|	Aexoden|
|0x000A97 - 0x000AB5|	$00:8A97 - $00:8AB5|	CODE 008A97|	Code|	Aexoden|
|0x000AB6 - 0x000AD1|	$00:8AB6 - $00:8AD1|	_calculate battle background|	Code|	Aexoden|
|0x000B2B - 0x000B34|	$00:8B2B - $00:8B34|	CODE 008B2B|	Code|	Aexoden|
|0x000B3F - 0x000B70|	$00:8B3F - $00:8B70|	_play map song|	Code|	Aexoden|
|0x000B71 - 0x000B73|	$00:8B71 - $00:8B73|	map area song data|	Data|	Aexoden|
|0x000B74 - 0x000B7A|	$00:8B74 - $00:8B7A|	vehicle song data|	Data|	Aexoden|
|0x000B7B - 0x000B91|	$00:8B7B - $00:8B91|	_play sound effect|	Code|	Aexoden|
|0x000B92 - 0x000BB2|	$00:8B92 - $00:8BB2|	_ppu fade in|	Code|	Aexoden|
|0x000BB3 - 0x000BDD|	$00:8BB3 - $00:8BDD|	_ppu fade out|	Code|	Aexoden|
|0x000BDE - 0x000BE6|	$00:8BDE - $00:8BE6|	_wait for joypad clear|	Code|	Aexoden|
|0x000BE7 - 0x000BEF|	$00:8BE7 - $00:8BEF|	_wait for joypad press|	Code|	Aexoden|
|0x000BF0 - 0x000C28|	$00:8BF0 - $00:8C28|	_copy ocean tile line|	Code|	Aexoden|
|0x000C39 - 0x000C48|	$00:8C39 - $00:8C48|	_copy water tiles|	Code|	Aexoden|
|0x000C49 - 0x000CA5|	$00:8C49 - $00:8CA5|	_copy overworld water tiles|	Code|	Aexoden|
|0x000CA6 - 0x000CC4|	$00:8CA6 - $00:8CC4|	_copy magma tiles from vram|	Code|	Aexoden|
|0x000CC5 - 0x000D15|	$00:8CC5 - $00:8D15|	_animate underworld water tiles|	Code|	Aexoden|
|0x000D16 - 0x000D4A|	$00:8D16 - $00:8D4A|	_copy underworld water tiles|	Code|	Aexoden|
|0x000D4B - 0x000D82|	$00:8D4B - $00:8D82|	_copy water tiles from vram|	Code|	Aexoden|
|0x000D83 - 0x000E7B|	$00:8D83 - $00:8E7B|	_animate overworld water tiles|	Code|	Aexoden|
|0x000E7C - 0x000E8B|	$00:8E7C - $00:8E8B|	waterfall cycle data|	Data|	Aexoden|
|0x000E8C - 0x000E9B|	$00:8E8C - $00:8E9B|	ocean cycle data|	Data|	Aexoden|
|0x000EE6 - 0x000F0E|	$00:8EE6 - $00:8F0E|	_set mode 7 transform|	Code|	Aexoden|
|0x000F0F - 0x000F1D|	$00:8F0F - $00:8F1D|	_wait for nmi complete field|	Code|	Aexoden|
|0x000F1E - 0x000F2C|	$00:8F1E - $00:8F2C|	_wait for nmi complete|	Code|	Aexoden|
|0x000F2D - 0x000F58|	$00:8F2D - $00:8F58|	_do tile animations|	Code|	Aexoden|
|0x000F59 - 0x01098E|	$00:8F59 - $02:898E|	_init oam|	Code|	Aexoden|
|0x000F77 - 0x000F94|	$00:8F77 - $00:8F94|	_init oam lower|	Code|	Aexoden|
|0x000F95 - 0x000FAB|	$00:8F95 - $00:8FAB|	_load tile palettes|	Code|	Aexoden|
|0x000FAC - 0x000FE5|	$00:8FAC - $00:8FE5|	_transition irq handler|	Code|	Aexoden|
|0x000FE6 - 0x001020|	$00:8FE6 - $00:9020|	_calculate transition effects|	Code|	Aexoden|
|0x001021 - 0x00104A|	$00:9021 - $00:904A|	_do out transition|	Code|	Aexoden|
|0x00104B - 0x00107D|	$00:904B - $00:907D|	_do in transition|	Code|	Aexoden|
|0x001085 - 0x0103E0|	$00:9085 - $02:83E0|	nmi handler|	Code|	Aexoden|
|0x001260 - 0x010A50|	$00:9260 - $02:8A50|	irq handler|	Code|	Aexoden|
|0x0012A2 - 0x0012CF|	$00:92A2 - $00:92CF|	_draw outdoor field sprites|	Code|	Aexoden|
|0x0012D0 - 0x001314|	$00:92D0 - $00:9314|	init cecil proxy|	Code|	Aexoden|
|0x00151D - 0x001573|	$00:951D - $00:9573|	_copy outdoor field sprites to vram|	Code|	Aexoden|
|0x001574 - 0x001583|	$00:9574 - $00:9583|	_copy player and outdoor field sprites to vram|	Code|	Aexoden|
|0x001584 - 0x001594|	$00:9584 - $00:9594|	_copy player and whirlpool field sprites to vram|	Code|	Aexoden|
|0x001595 - 0x0015E0|	$00:9595 - $00:95E0|	_do walking poison|	Code|	Aexoden|
|0x0015E1 - 0x00162D|	$00:95E1 - $00:962D|	_do walking damage|	Code|	Aexoden|
|0x0018EF - 0x001900|	$00:98EF - $00:9900|	_check treasure open|	Code|	Aexoden|
|0x001924 - 0x00193C|	$00:9924 - $00:993C|	_get treasure indexes|	Code|	Aexoden|
|0x00193D - 0x00195F|	$00:993D - $00:995F|	_get current trigger offset|	Code|	Aexoden|
|0x001960 - 0x0019B0|	$00:9960 - $00:99B0|	_replace open treasure tiles|	Code|	Aexoden|
|0x001ACD - 0x001B15|	$00:9ACD - $00:9B15|	_push map history|	Code|	Aexoden|
|0x001C1D - 0x001D4D|	$00:9C1D - $00:9D4D|	_check vehicle change|	Code|	Aexoden|
|0x001D4E - 0x001DA1|	$00:9D4E - $00:9DA1|	_update current tile properties|	Code|	Aexoden|
|0x001DA2 - 0x001DF5|	$00:9DA2 - $00:9DF5|	_get tile properties|	Code|	Aexoden|
|0x001DF6 - 0x001E0A|	$00:9DF6 - $00:9E0A|	_wait for frame divisible by four|	Code|	Aexoden|
|0x001E0B - 0x001E1F|	$00:9E0B - $00:9E1F|	_wait for frame divisible by eight|	Code|	Aexoden|
|0x001E20 - 0x001E2A|	$00:9E20 - $00:9E2A|	_ride yellow chocobo|	Code|	Aexoden|
|0x001E2B - 0x001E4A|	$00:9E2B - $00:9E4A|	_ride black chocobo|	Code|	Aexoden|
|0x001E4B - 0x001E5C|	$00:9E4B - $00:9E5C|	_raise black chocobo|	Code|	Aexoden|
|0x001E5D - 0x001F01|	$00:9E5D - $00:9F01|	_dismount yellow chocobo|	Code|	Aexoden|
|0x001F02 - 0x001F3F|	$00:9F02 - $00:9F3F|	_land black chocobo|	Code|	Aexoden|
|0x001F40 - 0x001F49|	$00:9F40 - $00:9F49|	_board ship|	Code|	Aexoden|
|0x001F4A - 0x001F79|	$00:9F4A - $00:9F79|	_board hovercraft|	Code|	Aexoden|
|0x001F7A - 0x001FBF|	$00:9F7A - $00:9FBF|	_animate random smoke explosion|	Code|	Aexoden|
|0x001FC0 - 0x001FF4|	$00:9FC0 - $00:9FF4|	_land hovercraft|	Code|	Aexoden|
|0x001FF5 - 0x002036|	$00:9FF5 - $00:A036|	_board enterprise|	Code|	Aexoden|
|0x002037 - 0x002064|	$00:A037 - $00:A064|	_raise enterprise|	Code|	Aexoden|
|0x002065 - 0x00209E|	$00:A065 - $00:A09E|	_board falcon|	Code|	Aexoden|
|0x00209F - 0x0020CC|	$00:A09F - $00:A0CC|	_raise falcon|	Code|	Aexoden|
|0x0020CD - 0x0020E0|	$00:A0CD - $00:A0E0|	_board big whale|	Code|	Aexoden|
|0x0020E1 - 0x002105|	$00:A0E1 - $00:A105|	_activate big whale|	Code|	Aexoden|
|0x002106 - 0x0021E8|	$00:A106 - $00:A1E8|	_raise big whale|	Code|	Aexoden|
|0x0021E9 - 0x002218|	$00:A1E9 - $00:A218|	_big whale depart earth moon|	Code|	Aexoden|
|0x002219 - 0x002231|	$00:A219 - $00:A231|	_lower big whale high|	Code|	Aexoden|
|0x002232 - 0x002246|	$00:A232 - $00:A246|	_raise big whale high|	Code|	Aexoden|
|0x002247 - 0x0022D0|	$00:A247 - $00:A2D0|	_animate origin planet receding|	Code|	Aexoden|
|0x0022D1 - 0x0022FB|	$00:A2D1 - $00:A2FB|	_animate destination planet approaching|	Code|	Aexoden|
|0x0022FC - 0x002308|	$00:A2FC - $00:A308|	_set big whale high altitude|	Code|	Aexoden|
|0x002309 - 0x002312|	$00:A309 - $00:A312|	_set ppu brightness|	Code|	Aexoden|
|0x002313 - 0x002323|	$00:A313 - $00:A323|	_draw moon sprite|	Code|	Aexoden|
|0x002324 - 0x002334|	$00:A324 - $00:A334|	_draw earth sprite|	Code|	Aexoden|
|0x002335 - 0x00235F|	$00:A335 - $00:A35F|	_load earth moon transition sprites|	Code|	Aexoden|
|0x002360 - 0x00238D|	$00:A360 - $00:A38D|	_draw random stars|	Code|	Aexoden|
|0x00238E - 0x0023EC|	$00:A38E - $00:A3EC|	_load earth moon transition background|	Code|	Aexoden|
|0x0023ED - 0x0024C3|	$00:A3ED - $00:A4C3|	_land enterprise|	Code|	Aexoden|
|0x0024C4 - 0x0024D3|	$00:A4C4 - $00:A4D3|	hook height data|	Data|	Aexoden|
|0x0024D4 - 0x00250E|	$00:A4D4 - $00:A50E|	_unhook hovercraft|	Code|	Aexoden|
|0x00250F - 0x00253B|	$00:A50F - $00:A53B|	_hook hovercraft|	Code|	Aexoden|
|0x00253C - 0x0025C3|	$00:A53C - $00:A5C3|	_land falcon|	Code|	Aexoden|
|0x0025C4 - 0x002652|	$00:A5C4 - $00:A652|	_land big whale|	Code|	Aexoden|
|0x002653 - 0x002722|	$00:A653 - $00:A722|	_do outdoor movement|	Code|	Aexoden|
|0x002723 - 0x002821|	$00:A723 - $00:A821|	_calculate dungeon movement direction|	Code|	Aexoden|
|0x002822 - 0x002839|	$00:A822 - $00:A839|	_open door|	Code|	Aexoden|
|0x00283A - 0x002875|	$00:A83A - $00:A875|	_check direction blocked|	Code|	Aexoden|
|0x002876 - 0x0028B9|	$00:A876 - $00:A8B9|	_get adjacent npc|	Code|	Aexoden|
|0x0028BA - 0x0028EA|	$00:A8BA - $00:A8EA|	_set player sprite position|	Code|	Aexoden|
|0x0028EB - 0x0028EF|	$00:A8EB - $00:A8EF|	x coordinate delta data|	Data|	Aexoden|
|0x0028F0 - 0x0028F4|	$00:A8F0 - $00:A8F4|	y coordinate delta data|	Data|	Aexoden|
|0x0028F5 - 0x002910|	$00:A8F5 - $00:A910|	_clear player sprite position|	Code|	Aexoden|
|0x002911 - 0x002941|	$00:A911 - $00:A941|	_calculate dungeon vram address|	Code|	Aexoden|
|0x002942 - 0x002965|	$00:A942 - $00:A965|	_load open door tiles|	Code|	Aexoden|
|0x002966 - 0x002A5E|	$00:A966 - $00:AA5E|	_calculate outdoor movement direction|	Code|	Aexoden|
|0x002A5F - 0x002AE5|	$00:AA5F - $00:AAE5|	_check direction vehicle blocking|	Code|	Aexoden|
|0x002AE6 - 0x002AEC|	$00:AAE6 - $00:AAEC|	vehicle tile property mask data|	Data|	Aexoden|
|0x002AED - 0x002AED|	$00:AAED - $00:AAED|	map area coordinate mask data|	Data|	Aexoden|
|0x002AF4 - 0x002AF7|	$00:AAF4 - $00:AAF7|	movement speed pixels per frame data|	Data|	Aexoden|
|0x002E8E - 0x002EB0|	$00:AE8E - $00:AEB0|	_set lower dialog timer|	Code|	Aexoden|
|0x002EB1 - 0x002EFB|	$00:AEB1 - $00:AEFB|	_lower dialog irq handler|	Code|	Aexoden|
|0x002EFC - 0x002F55|	$00:AEFC - $00:AF55|	_draw dialog cursor|	Code|	Aexoden|
|0x002F56 - 0x002FF9|	$00:AF56 - $00:AFF9|	_draw lower dialog text if pending|	Code|	Aexoden|
|0x0030D1 - 0x003163|	$00:B0D1 - $00:B163|	_show upper dialog|	Code|	Aexoden|
|0x003164 - 0x00317E|	$00:B164 - $00:B17E|	_close upper dialog|	Code|	Aexoden|
|0x0031C8 - 0x0031E0|	$00:B1C8 - $00:B1E0|	_load message bank 1 lo offset|	Code|	Aexoden|
|0x0031E1 - 0x0031F9|	$00:B1E1 - $00:B1F9|	_load message bank 1 hi offset|	Code|	Aexoden|
|0x0031FA - 0x003212|	$00:B1FA - $00:B212|	_load message bank 2 offset|	Code|	Aexoden|
|0x003213 - 0x00321E|	$00:B213 - $00:B21E|	_get message offset index|	Code|	Aexoden|
|0x00321F - 0x003287|	$00:B21F - $00:B287|	_load dialog|	Code|	Aexoden|
|0x003288 - 0x003298|	$00:B288 - $00:B298|	_load dialog opcode next|	Code|	Aexoden|
|0x003299 - 0x0032B6|	$00:B299 - $00:B2B6|	_load dialog opcode done|	Code|	Aexoden|
|0x0032B7 - 0x0032BD|	$00:B2B7 - $00:B2BD|	_load dialog character next|	Code|	Aexoden|
|0x0032BE - 0x0032DB|	$00:B2BE - $00:B2DB|	_load dialog character|	Code|	Aexoden|
|0x0032DC - 0x0032F5|	$00:B2DC - $00:B2F5|	_load dialog opcode dte|	Code|	Aexoden|
|0x0032F6 - 0x003307|	$00:B2F6 - $00:B307|	_load dialog opcode play song|	Code|	Aexoden|
|0x003308 - 0x003337|	$00:B308 - $00:B337|	_load dialog opcode character name|	Code|	Aexoden|
|0x003338 - 0x00336F|	$00:B338 - $00:B36F|	_load dialog opcode current item name|	Code|	Aexoden|
|0x003370 - 0x0033A5|	$00:B370 - $00:B3A5|	_load dialog opcode current number|	Code|	Aexoden|
|0x0033A6 - 0x0033C3|	$00:B3A6 - $00:B3C3|	_load dialog opcode set delay|	Code|	Aexoden|
|0x0033C4 - 0x0033DE|	$00:B3C4 - $00:B3DE|	_load dialog opcode insert blanks|	Code|	Aexoden|
|0x0033DF - 0x0033FD|	$00:B3DF - $00:B3FD|	_load dialog opcode new line|	Code|	Aexoden|
|0x0033FE - 0x00341E|	$00:B3FE - $00:B41E|	_load dialog opcode end line|	Code|	Aexoden|
|0x00341F - 0x003430|	$00:B41F - $00:B430|	_load dialog opcode end message|	Code|	Aexoden|
|0x003431 - 0x003442|	$00:B431 - $00:B442|	_load dialog opcode end message auto|	Code|	Aexoden|
|0x003443 - 0x003465|	$00:B443 - $00:B465|	_set upper dialog timer|	Code|	Aexoden|
|0x003466 - 0x0034B0|	$00:B466 - $00:B4B0|	_upper dialog irq handler|	Code|	Aexoden|
|0x0034B1 - 0x00351A|	$00:B4B1 - $00:B51A|	_draw dialog if pending|	Code|	Aexoden|
|0x00351B - 0x00355E|	$00:B51B - $00:B55E|	_erase dialog if pending|	Code|	Aexoden|
|0x00355F - 0x0035E9|	$00:B55F - $00:B5E9|	_draw upper dialog text if pending|	Code|	Aexoden|
|0x0035EA - 0x003617|	$00:B5EA - $00:B617|	_erase map title if pending|	Code|	Aexoden|
|0x003618 - 0x00367C|	$00:B618 - $00:B67C|	_load map title|	Code|	Aexoden|
|0x00367D - 0x003751|	$00:B67D - $00:B751|	_draw map title if pending|	Code|	Aexoden|
|0x0038B0 - 0x003AF7|	$00:B8B0 - $00:BAF7|	_draw field sprite npcs|	Code|	Aexoden|
|0x003AF8 - 0x003B3D|	$00:BAF8 - $00:BB3D|	_get npc pixel coordinates|	Code|	Aexoden|
|0x003B3E - 0x003B41|	$00:BB3E - $00:BB41|	npc dancing speed data|	Data|	Aexoden|
|0x003B42 - 0x003B45|	$00:BB42 - $00:BB45|	npc dancing mask data|	Data|	Aexoden|
|0x003B46 - 0x003B4D|	$00:BB46 - $00:BB4D|	npc spinning direction data|	Data|	Aexoden|
|0x003B4E - 0x003B55|	$00:BB4E - $00:BB55|	npc jumping spin direction data|	Data|	Aexoden|
|0x003E89 - 0x004003|	$00:BE89 - $00:C003|	_load npcs|	Code|	Aexoden|
|0x004004 - 0x004034|	$00:C004 - $00:C034|	_load npc field sprite palette|	Code|	Aexoden|
|0x004035 - 0x004044|	$00:C035 - $00:C044|	_init sprite positioning|	Code|	Aexoden|
|0x004045 - 0x004052|	$00:C045 - $00:C052|	_clear sprite position|	Code|	Aexoden|
|0x00408D - 0x00409C|	$00:C08D - $00:C09C|	_update field sprite positioning|	Code|	Aexoden|
|0x00409D - 0x0040B6|	$00:C09D - $00:C0B6|	_get field sprite positioning index|	Code|	Aexoden|
|0x0040B7 - 0x0040D2|	$00:C0B7 - $00:C0D2|	_copy npc field sprite to vram|	Code|	Aexoden|
|0x0040D3 - 0x004136|	$00:C0D3 - $00:C136|	_copy field sprite to vram|	Code|	Aexoden|
|0x004137 - 0x00416F|	$00:C137 - $00:C16F|	_check npc visible|	Code|	Aexoden|
|0x004170 - 0x00417B|	$00:C170 - $00:C17B|	_get field rng|	Code|	Aexoden|
|0x00417C - 0x004194|	$00:C17C - $00:C194|	CODE 00C17C|	Code|	Aexoden|
|0x004195 - 0x004216|	$00:C195 - $00:C216|	DATA 00C195|	Data|	Aexoden|
|0x004217 - 0x004245|	$00:C217 - $00:C245|	CODE 00C217|	Code|	Aexoden|
|0x004246 - 0x004257|	$00:C246 - $00:C257|	CODE 00C246|	Code|	Aexoden|
|0x004258 - 0x00425D|	$00:C258 - $00:C25D|	CODE 00C258|	Code|	Aexoden|
|0x004268 - 0x00426D|	$00:C268 - $00:C26D|	CODE 00C268|	Code|	Aexoden|
|0x004278 - 0x0042B7|	$00:C278 - $00:C2B7|	CODE 00C278|	Code|	Aexoden|
|0x0042B8 - 0x0042C5|	$00:C2B8 - $00:C2C5|	CODE 00C2B8|	Code|	Aexoden|
|0x0042C6 - 0x0042D3|	$00:C2C6 - $00:C2D3|	CODE 00C2C6|	Code|	Aexoden|
|0x0042D4 - 0x0042E1|	$00:C2D4 - $00:C2E1|	CODE 00C2D4|	Code|	Aexoden|
|0x0042F5 - 0x004358|	$00:C2F5 - $00:C358|	CODE 00C2F5|	Code|	Aexoden|
|0x004365 - 0x00441E|	$00:C365 - $00:C41E|	CODE 00C365|	Code|	Aexoden|
|0x004458 - 0x0044B7|	$00:C458 - $00:C4B7|	CODE 00C458|	Code|	Aexoden|
|0x0044B8 - 0x004602|	$00:C4B8 - $00:C602|	CODE 00C4B8|	Code|	Aexoden|
|0x004603 - 0x004629|	$00:C603 - $00:C629|	CODE 00C603|	Code|	Aexoden|
|0x00462A - 0x00462F|	$00:C62A - $00:C62F|	CODE 00C62A|	Code|	Aexoden|
|0x004630 - 0x004633|	$00:C630 - $00:C633|	CODE 00C630|	Code|	Aexoden|
|0x004634 - 0x004656|	$00:C634 - $00:C656|	CODE 00C634|	Code|	Aexoden|
|0x004657 - 0x004684|	$00:C657 - $00:C684|	CODE 00C657|	Code|	Aexoden|
|0x004685 - 0x0046D5|	$00:C685 - $00:C6D5|	CODE 00C685|	Code|	Aexoden|
|0x004767 - 0x004786|	$00:C767 - $00:C786|	circular explosion coordinate data|	Data|	Aexoden|
|0x00481D - 0x00487C|	$00:C81D - $00:C87C|	CODE 00C81D|	Code|	Aexoden|
|0x004897 - 0x0048E9|	$00:C897 - $00:C8E9|	CODE 00C897|	Code|	Aexoden|
|0x004912 - 0x00495A|	$00:C912 - $00:C95A|	CODE 00C912|	Code|	Aexoden|
|0x00496B - 0x0049B4|	$00:C96B - $00:C9B4|	CODE 00C96B|	Code|	Aexoden|
|0x004A1D - 0x004A68|	$00:CA1D - $00:CA68|	CODE 00CA1D|	Code|	Aexoden|
|0x004A69 - 0x004AB7|	$00:CA69 - $00:CAB7|	CODE 00CA69|	Code|	Aexoden|
|0x004B30 - 0x004B7B|	$00:CB30 - $00:CB7B|	CODE 00CB30|	Code|	Aexoden|
|0x004B7C - 0x004B92|	$00:CB7C - $00:CB92|	CODE 00CB7C|	Code|	Aexoden|
|0x004B93 - 0x004BED|	$00:CB93 - $00:CBED|	CODE 00CB93|	Code|	Aexoden|
|0x004BEE - 0x004C3C|	$00:CBEE - $00:CC3C|	CODE 00CBEE|	Code|	Aexoden|
|0x004C9B - 0x004D0F|	$00:CC9B - $00:CD0F|	CODE 00CC9B|	Code|	Aexoden|
|0x004D3C - 0x004D47|	$00:CD3C - $00:CD47|	CODE 00CD3C|	Code|	Aexoden|
|0x004D48 - 0x004D5A|	$00:CD48 - $00:CD5A|	CODE 00CD48|	Code|	Aexoden|
|0x004D5B - 0x004D6D|	$00:CD5B - $00:CD6D|	CODE 00CD5B|	Code|	Aexoden|
|0x004D6E - 0x004D86|	$00:CD6E - $00:CD86|	CODE 00CD6E|	Code|	Aexoden|
|0x004D87 - 0x004D96|	$00:CD87 - $00:CD96|	CODE 00CD87|	Code|	Aexoden|
|0x004D97 - 0x004DA6|	$00:CD97 - $00:CDA6|	CODE 00CD97|	Code|	Aexoden|
|0x004DBA - 0x004EA0|	$00:CDBA - $00:CEA0|	CODE 00CDBA|	Code|	Aexoden|
|0x004EA1 - 0x004F5B|	$00:CEA1 - $00:CF5B|	CODE 00CEA1|	Code|	Aexoden|
|0x004F5C - 0x004FBD|	$00:CF5C - $00:CFBD|	CODE 00CF5C|	Code|	Aexoden|
|0x0050BA - 0x0050C7|	$00:D0BA - $00:D0C7|	CODE 00D0BA|	Code|	Aexoden|
|0x0050C8 - 0x0050D8|	$00:D0C8 - $00:D0D8|	CODE 00D0C8|	Code|	Aexoden|
|0x0050D9 - 0x0050E4|	$00:D0D9 - $00:D0E4|	CODE 00D0D9|	Code|	Aexoden|
|0x005137 - 0x005169|	$00:D137 - $00:D169|	CODE 00D137|	Code|	Aexoden|
|0x00516A - 0x005253|	$00:D16A - $00:D253|	CODE 00D16A|	Code|	Aexoden|
|0x005254 - 0x0052D2|	$00:D254 - $00:D2D2|	CODE 00D254|	Code|	Aexoden|
|0x0052D3 - 0x00536D|	$00:D2D3 - $00:D36D|	CODE 00D2D3|	Code|	Aexoden|
|0x00536E - 0x0054CF|	$00:D36E - $00:D4CF|	CODE 00D36E|	Code|	Aexoden|
|0x005525 - 0x005565|	$00:D525 - $00:D565|	CODE 00D525|	Code|	Aexoden|
|0x0055A9 - 0x0055B8|	$00:D5A9 - $00:D5B8|	CODE 00D5A9|	Code|	Aexoden|
|0x0055B9 - 0x0055C8|	$00:D5B9 - $00:D5C8|	CODE 00D5B9|	Code|	Aexoden|
|0x0055C9 - 0x005624|	$00:D5C9 - $00:D624|	CODE 00D5C9|	Code|	Aexoden|
|0x005625 - 0x0056CA|	$00:D625 - $00:D6CA|	CODE 00D625|	Code|	Aexoden|
|0x005711 - 0x00574D|	$00:D711 - $00:D74D|	CODE 00D711|	Code|	Aexoden|
|0x00574E - 0x005756|	$00:D74E - $00:D756|	CODE 00D74E|	Code|	Aexoden|
|0x005757 - 0x005798|	$00:D757 - $00:D798|	CODE 00D757|	Code|	Aexoden|
|0x00581B - 0x005878|	$00:D81B - $00:D878|	_decode event opcode red wings north over ordeals|	Code|	Aexoden|
|0x005879 - 0x0058E8|	$00:D879 - $00:D8E8|	CODE 00D879|	Code|	Aexoden|
|0x0058E9 - 0x005923|	$00:D8E9 - $00:D923|	_draw opening red wings|	Code|	Aexoden|
|0x005924 - 0x005935|	$00:D924 - $00:D935|	_ppu decrease brightness|	Code|	Aexoden|
|0x005936 - 0x005949|	$00:D936 - $00:D949|	_ppu increase brightness|	Code|	Aexoden|
|0x00594A - 0x005971|	$00:D94A - $00:D971|	_show enterprise on overworld|	Code|	Aexoden|
|0x005972 - 0x00597B|	$00:D972 - $00:D97B|	opening red wings coordinate data|	Data|	Aexoden|
|0x00597C - 0x005985|	$00:D97C - $00:D985|	CODE 00D97C|	Code|	Aexoden|
|0x005986 - 0x0059B0|	$00:D986 - $00:D9B0|	CODE 00D986|	Code|	Aexoden|
|0x0059B1 - 0x0059D9|	$00:D9B1 - $00:D9D9|	CODE 00D9B1|	Code|	Aexoden|
|0x0059DA - 0x005A49|	$00:D9DA - $00:DA49|	CODE 00D9DA|	Code|	Aexoden|
|0x005A4A - 0x005A7C|	$00:DA4A - $00:DA7C|	CODE 00DA4A|	Code|	Aexoden|
|0x005A7D - 0x005AB1|	$00:DA7D - $00:DAB1|	CODE 00DA7D|	Code|	Aexoden|
|0x005B00 - 0x005B39|	$00:DB00 - $00:DB39|	CODE 00DB00|	Code|	Aexoden|
|0x005B3A - 0x005B7B|	$00:DB3A - $00:DB7B|	CODE 00DB3A|	Code|	Aexoden|
|0x005BE0 - 0x005C9A|	$00:DBE0 - $00:DC9A|	CODE 00DBE0|	Code|	Aexoden|
|0x005D3C - 0x005D8A|	$00:DD3C - $00:DD8A|	_draw vehicle sprite|	Code|	Aexoden|
|0x005D8B - 0x005DEC|	$00:DD8B - $00:DDEC|	_draw field sprite shadow|	Code|	Aexoden|
|0x005DED - 0x005E2E|	$00:DDED - $00:DE2E|	_init explosion|	Code|	Aexoden|
|0x005E2F - 0x005ED1|	$00:DE2F - $00:DED1|	_draw explosion|	Code|	Aexoden|
|0x005ED2 - 0x005F2B|	$00:DED2 - $00:DF2B|	_draw explosion sprite|	Code|	Aexoden|
|0x005F2C - 0x005F33|	$00:DF2C - $00:DF33|	explosion sprite index data|	Data|	Aexoden|
|0x005F34 - 0x005F37|	$00:DF34 - $00:DF37|	explosion size mask data|	Data|	Aexoden|
|0x005F38 - 0x005F46|	$00:DF38 - $00:DF46|	_set oam lower large|	Code|	Aexoden|
|0x005F56 - 0x005F62|	$00:DF56 - $00:DF62|	_wait for x frames|	Code|	Aexoden|
|0x005F63 - 0x006019|	$00:DF63 - $00:E019|	CODE 00DF63|	Code|	Aexoden|
|0x00601A - 0x0060D2|	$00:E01A - $00:E0D2|	CODE 00E01A|	Code|	Aexoden|
|0x0060D3 - 0x0060D6|	$00:E0D3 - $00:E0D6|	_decode event opcode done|	Code|	Aexoden|
|0x0060D7 - 0x006220|	$00:E0D7 - $00:E220|	_decode event opcode npc|	Code|	Aexoden|
|0x006221 - 0x0062BE|	$00:E221 - $00:E2BE|	_decode event opcode player|	Code|	Aexoden|
|0x0062BF - 0x0062C6|	$00:E2BF - $00:E2C6|	direction joypad data|	Data|	Aexoden|
|0x0062CB - 0x0062D1|	$00:E2CB - $00:E2D1|	_decode event get next byte|	Code|	Aexoden|
|0x0062E6 - 0x006343|	$00:E2E6 - $00:E343|	DATA 00E2E6|	Data|	Aexoden|
|0x006344 - 0x006350|	$00:E344 - $00:E350|	CODE 00E344|	Code|	Aexoden|
|0x006351 - 0x00635D|	$00:E351 - $00:E35D|	CODE 00E351|	Code|	Aexoden|
|0x00635E - 0x006378|	$00:E35E - $00:E378|	CODE 00E35E|	Code|	Aexoden|
|0x006379 - 0x00638A|	$00:E379 - $00:E38A|	CODE 00E379|	Code|	Aexoden|
|0x00638B - 0x006390|	$00:E38B - $00:E390|	CODE 00E38B|	Code|	Aexoden|
|0x006391 - 0x0064C2|	$00:E391 - $00:E4C2|	CODE 00E391|	Code|	Aexoden|
|0x0064C3 - 0x006508|	$00:E4C3 - $00:E508|	CODE 00E4C3|	Code|	Aexoden|
|0x006516 - 0x00652F|	$00:E516 - $00:E52F|	DATA 00E516|	Data|	Aexoden|
|0x006530 - 0x00653D|	$00:E530 - $00:E53D|	_increment x by 64|	Code|	Aexoden|
|0x00654B - 0x006558|	$00:E54B - $00:E558|	CODE 00E54B|	Code|	Aexoden|
|0x006559 - 0x006561|	$00:E559 - $00:E561|	_decode event opcode play song|	Code|	Aexoden|
|0x006562 - 0x00656E|	$00:E562 - $00:E56E|	_play song|	Code|	Aexoden|
|0x00656F - 0x006577|	$00:E56F - $00:E577|	CODE 00E56F|	Code|	Aexoden|
|0x006578 - 0x0065E3|	$00:E578 - $00:E5E3|	CODE 00E578|	Code|	Aexoden|
|0x00665E - 0x006699|	$00:E65E - $00:E699|	_load initial equipment cecil|	Code|	Aexoden|
|0x0066AF - 0x00671C|	$00:E6AF - $00:E71C|	CODE 00E6AF|	Code|	Aexoden|
|0x006731 - 0x006746|	$00:E731 - $00:E746|	_decode event opcode toggle color subtraction|	Code|	Aexoden|
|0x006747 - 0x00678B|	$00:E747 - $00:E78B|	_enable color subtraction|	Code|	Aexoden|
|0x00678C - 0x0067C3|	$00:E78C - $00:E7C3|	_disable color subtraction|	Code|	Aexoden|
|0x0067C4 - 0x0067D7|	$00:E7C4 - $00:E7D7|	_decode event opcode ppu fade|	Code|	Aexoden|
|0x0067D8 - 0x0067FE|	$00:E7D8 - $00:E7FE|	CODE 00E7D8|	Code|	Aexoden|
|0x0067FF - 0x00685E|	$00:E7FF - $00:E85E|	CODE 00E7FF|	Code|	Aexoden|
|0x00685F - 0x0068BE|	$00:E85F - $00:E8BE|	CODE 00E85F|	Code|	Aexoden|
|0x0068BF - 0x0068CA|	$00:E8BF - $00:E8CA|	CODE 00E8BF|	Code|	Aexoden|
|0x0068CB - 0x006909|	$00:E8CB - $00:E909|	CODE 00E8CB|	Code|	Aexoden|
|0x00690A - 0x006928|	$00:E90A - $00:E928|	CODE 00E90A|	Code|	Aexoden|
|0x006929 - 0x006947|	$00:E929 - $00:E947|	CODE 00E929|	Code|	Aexoden|
|0x006948 - 0x006966|	$00:E948 - $00:E966|	CODE 00E948|	Code|	Aexoden|
|0x006967 - 0x00697D|	$00:E967 - $00:E97D|	CODE 00E967|	Code|	Aexoden|
|0x00697E - 0x0069B5|	$00:E97E - $00:E9B5|	CODE 00E97E|	Code|	Aexoden|
|0x0069B6 - 0x0069E5|	$00:E9B6 - $00:E9E5|	CODE 00E9B6|	Code|	Aexoden|
|0x0069E6 - 0x006A82|	$00:E9E6 - $00:EA82|	CODE 00E9E6|	Code|	Aexoden|
|0x006AB5 - 0x006AE8|	$00:EAB5 - $00:EAE8|	_decode event opcode wait|	Code|	Aexoden|
|0x006AE9 - 0x006B0D|	$00:EAE9 - $00:EB0D|	CODE 00EAE9|	Code|	Aexoden|
|0x006B0E - 0x006B64|	$00:EB0E - $00:EB64|	CODE 00EB0E|	Code|	Aexoden|
|0x006B65 - 0x006B6D|	$00:EB65 - $00:EB6D|	CODE 00EB65|	Code|	Aexoden|
|0x006B94 - 0x006B9C|	$00:EB94 - $00:EB9C|	CODE 00EB94|	Code|	Aexoden|
|0x006B9D - 0x006BAC|	$00:EB9D - $00:EBAC|	_decode event opcode flash screen|	Code|	Aexoden|
|0x006BAD - 0x006BD3|	$00:EBAD - $00:EBD3|	_copy alternate cgram to ppu|	Code|	Aexoden|
|0x006BD4 - 0x006BEE|	$00:EBD4 - $00:EBEE|	CODE 00EBD4|	Code|	Aexoden|
|0x006BEF - 0x006C16|	$00:EBEF - $00:EC16|	CODE 00EBEF|	Code|	Aexoden|
|0x006C17 - 0x006CBC|	$00:EC17 - $00:ECBC|	CODE 00EC17|	Code|	Aexoden|
|0x006D14 - 0x006DB0|	$00:ED14 - $00:EDB0|	_copy open large door to vram if pending|	Code|	Aexoden|
|0x006DB1 - 0x006EDE|	$00:EDB1 - $00:EEDE|	_decode event opcode load map|	Code|	Aexoden|
|0x006EDF - 0x006F27|	$00:EEDF - $00:EF27|	_change map area|	Code|	Aexoden|
|0x006F28 - 0x006F38|	$00:EF28 - $00:EF38|	CODE 00EF28|	Code|	Aexoden|
|0x006F39 - 0x006F4D|	$00:EF39 - $00:EF4D|	CODE 00EF39|	Code|	Aexoden|
|0x006F4E - 0x006F5E|	$00:EF4E - $00:EF5E|	_decode event opcode show message bank 1 lo|	Code|	Aexoden|
|0x006F5F - 0x006F6F|	$00:EF5F - $00:EF6F|	_decode event opcode show message bank 1 hi|	Code|	Aexoden|
|0x006F70 - 0x006F80|	$00:EF70 - $00:EF80|	_decode event opcode show message bank 2|	Code|	Aexoden|
|0x006F81 - 0x006F89|	$00:EF81 - $00:EF89|	CODE 00EF81|	Code|	Aexoden|
|0x006F8A - 0x006F92|	$00:EF8A - $00:EF92|	CODE 00EF8A|	Code|	Aexoden|
|0x006F93 - 0x006F9B|	$00:EF93 - $00:EF9B|	CODE 00EF93|	Code|	Aexoden|
|0x006F9C - 0x006FA4|	$00:EF9C - $00:EFA4|	CODE 00EF9C|	Code|	Aexoden|
|0x006FA5 - 0x00703E|	$00:EFA5 - $00:F03E|	CODE 00EFA5|	Code|	Aexoden|
|0x007165 - 0x00717E|	$00:F165 - $00:F17E|	_get plot flag|	Code|	Aexoden|
|0x00717F - 0x00718B|	$00:F17F - $00:F18B|	_get plot flag index|	Code|	Aexoden|
|0x0071AA - 0x00728F|	$00:F1AA - $00:F28F|	_calculate perspective data|	Code|	Aexoden|
|0x007290 - 0x0072AA|	$00:F290 - $00:F2AA|	_calculate perspective data update offset|	Code|	Aexoden|
|0x0072AB - 0x007370|	$00:F2AB - $00:F370|	_calculate background scroll|	Code|	Aexoden|
|0x007371 - 0x007374|	$00:F371 - $00:F374|	autoscroll frame mask data|	Data|	Aexoden|
|0x007375 - 0x00737C|	$00:F375 - $00:F37C|	autoscroll horizontal offset|	Data|	Aexoden|
|0x00737D - 0x007384|	$00:F37D - $00:F384|	autoscroll vertical offset|	Data|	Aexoden|
|0x007385 - 0x00739C|	$00:F385 - $00:F39C|	_load tile composition data|	Code|	Aexoden|
|0x00739D - 0x0073AA|	$00:F39D - $00:F3AA|	_fill tilemap|	Code|	Aexoden|
|0x0073AB - 0x0074D6|	$00:F3AB - $00:F4D6|	_update outdoor pending tiles|	Code|	Aexoden|
|0x0074D7 - 0x0075E6|	$00:F4D7 - $00:F5E6|	_update dungeon pending tiles|	Code|	Aexoden|
|0x0075E7 - 0x007626|	$00:F5E7 - $00:F626|	_load dungeon tilemap row|	Code|	Aexoden|
|0x007627 - 0x007699|	$00:F627 - $00:F699|	_update dungeon tilemap row addresses|	Code|	Aexoden|
|0x00769A - 0x0076E8|	$00:F69A - $00:F6E8|	_update dungeon background tilemap row addresses|	Code|	Aexoden|
|0x0076E9 - 0x00780B|	$00:F6E9 - $00:F80B|	_copy outdoor tilemap to vram|	Code|	Aexoden|
|0x00780C - 0x0078C0|	$00:F80C - $00:F8C0|	_copy dungeon tilemap to vram|	Code|	Aexoden|
|0x0078C1 - 0x00790A|	$00:F8C1 - $00:F90A|	_copy dungeon background tilemap to vram|	Code|	Aexoden|
|0x00790B - 0x007939|	$00:F90B - $00:F939|	_copy positive pending tiles to vram|	Code|	Aexoden|
|0x00793A - 0x0079EB|	$00:F93A - $00:F9EB|	_copy dungeon tilemap changes to vram|	Code|	Aexoden|
|0x0079EC - 0x007A97|	$00:F9EC - $00:FA97|	_copy tilemap changes to vram|	Code|	Aexoden|
|0x007A98 - 0x007AE9|	$00:FA98 - $00:FAE9|	_load outdoor tilemap row|	Code|	Aexoden|
|0x007AEA - 0x007B77|	$00:FAEA - $00:FB77|	_load overworld tilemap row|	Code|	Aexoden|
|0x007B78 - 0x007BC4|	$00:FB78 - $00:FBC4|	_load underworld tilemap row|	Code|	Aexoden|
|0x007BC5 - 0x007C2E|	$00:FBC5 - $00:FC2E|	_load moon tilemap row|	Code|	Aexoden|
|0x007C2F - 0x007C31|	$00:FC2F - $00:FC31|	outdoor tilemap coordinate mask data|	Data|	Aexoden|
|0x007C32 - 0x007D22|	$00:FC32 - $00:FD22|	_load dungeon tilemap|	Code|	Aexoden|
|0x007D23 - 0x007D29|	$00:FD23 - $00:FD29|	_load current dungeon tilemap|	Code|	Aexoden|
|0x007D2A - 0x007D30|	$00:FD2A - $00:FD30|	_load background dungeon tilemap|	Code|	Aexoden|
|0x007D31 - 0x007FAF|	$00:FD31 - $00:FFAF|	UNUSED 00FD31|	Unused|	Aexoden|
|0x007FBC - 0x007FDF|	$00:FFBC - $00:FFDF|	init cecil|	Code|	Aexoden|
|0x00800C - 0x00800F|	$01:800C - $01:800F|	CODE 01800C|	Code|	Aexoden|
|0x008010 - 0x008013|	$01:8010 - $01:8013|	CODE 018010|	Code|	Aexoden|
|0x00801C - 0x00801F|	$01:801C - $01:801F|	CODE 01801C|	Code|	Aexoden|
|0x008028 - 0x00802B|	$01:8028 - $01:802B|	CODE 018028|	Code|	Aexoden|
|0x00805E - 0x00806D|	$01:805E - $01:806D|	CODE 01805E|	Code|	Aexoden|
|0x00806E - 0x008077|	$01:806E - $01:8077|	CODE 01806E|	Code|	Aexoden|
|0x0082BB - 0x0082BF|	$01:82BB - $01:82BF|	CODE 0182BB|	Code|	Aexoden|
|0x00873A - 0x00873E|	$01:873A - $01:873E|	CODE 01873A|	Code|	Aexoden|
|0x0087B4 - 0x0087B8|	$01:87B4 - $01:87B8|	CODE 0187B4|	Code|	Aexoden|
|0x009598 - 0x0095D1|	$01:9598 - $01:95D1|	CODE 019598|	Code|	Aexoden|
|0x0097A1 - 0x0097D8|	$01:97A1 - $01:97D8|	CODE 0197A1|	Code|	Aexoden|
|0x00992A - 0x009948|	$01:992A - $01:9948|	CODE 01992A|	Code|	Aexoden|
|0x009956 - 0x009987|	$01:9956 - $01:9987|	CODE 019956|	Code|	Aexoden|
|0x009988 - 0x0099BD|	$01:9988 - $01:99BD|	CODE 019988|	Code|	Aexoden|
|0x00A3EB|$01:A3EB|Maximum quantity of any item in inventory (Note 3)|Code|Lazy Bastard|
|0x00CC34 - 0x00CC5A|	$01:CC34 - $01:CC5A|	CODE 01CC34|	Code|	Aexoden|
|0x00E8BD - 0x00E904|	$01:E8BD - $01:E904|	draw battle background|	Code|	Aexoden|
|0x00E905 - 0x00E90B|	$01:E905 - $01:E90B|	_set x to a times 256|	Code|	Aexoden|
|0x00E90C - 0x00E957|	$01:E90C - $01:E957|	_draw battle background base|	Code|	Aexoden|
|0x00E958 - 0x00E987|	$01:E958 - $01:E987|	_draw battle background section|	Code|	Aexoden|
|0x00E9D4 - 0x00E9E0|	$01:E9D4 - $01:E9E0|	flip battle background tilemap|	Code|	Aexoden|
|0x00E9E1 - 0x00EA36|	$01:E9E1 - $01:EA36|	CODE 01E9E1|	Code|	Aexoden|
|0x00EA37 - 0x00EA68|	$01:EA37 - $01:EA68|	flip tilemap rows|	Code|	Aexoden|
|0x00EAE1 - 0x00EBBE|	$01:EAE1 - $01:EBBE|	CODE 01EAE1|	Code|	Aexoden|
|0x00F2B8 - 0x00F2EA|	$01:F2B8 - $01:F2EA|	CODE 01F2B8|	Code|	Aexoden|
|0x00F2EB - 0x00F312|	$01:F2EB - $01:F312|	CODE 01F2EB|	Code|	Aexoden|
|0x010003 - 0x010005|	$02:8003 - $02:8005|	CODE 028003|	Code|	Aexoden|
|0x01000A - 0x01000D|	$02:800A - $02:800D|	CODE 02800A|	Code|	Aexoden|
|0x01000E - 0x01001E|	$02:800E - $02:801E|	CODE 02800E|	Code|	Aexoden|
|0x01001F - 0x010048|	$02:801F - $02:8048|	DATA 02801F|	Data|	Aexoden|
|0x010181 - 0x010262|	$02:8181 - $02:8262|	CODE 028181|	Code|	Aexoden|
|0x010295 - 0x0102E0|	$02:8295 - $02:82E0|	CODE 028295|	Code|	Aexoden|
|0x01031B - 0x010344|	$02:831B - $02:8344|	_update floating monster shadows|	Code|	Aexoden|
|0x0103E1 - 0x010406|	$02:83E1 - $02:8406|	_clear vram|	Code|	Aexoden|
|0x010407 - 0x010408|	$02:8407 - $02:8408|	fixed dma zero data|	Data|	Aexoden|
|0x01051E - 0x010526|	$02:851E - $02:8526|	CODE 02851E|	Code|	Aexoden|
|0x01052B - 0x018442|	$02:852B - $03:8442|	_math divide 16bit|	Code|	Aexoden|
|0x010560 - 0x018406|	$02:8560 - $03:8406|	_math multiply 8bit|	Code|	Aexoden|
|0x01057C - 0x0183DF|	$02:857C - $03:83DF|	_math multiply 16bit|	Code|	Aexoden|
|0x01060F - 0x010641|	$02:860F - $02:8641|	_battle copy 3bpp to vram|	Code|	Aexoden|
|0x010675 - 0x010699|	$02:8675 - $02:8699|	_start vram dma5|	Code|	Aexoden|
|0x01069A - 0x0106BE|	$02:869A - $02:86BE|	_start vram dma4|	Code|	Aexoden|
|0x0106BF - 0x010715|	$02:86BF - $02:8715|	_battle format number|	Code|	Aexoden|
|0x010716 - 0x01073A|	$02:8716 - $02:873A|	_battle render number|	Code|	Aexoden|
|0x01092E - 0x01097F|	$02:892E - $02:897F|	_init battle misc copy|	Code|	Aexoden|
|0x01098F - 0x0109CF|	$02:898F - $02:89CF|	CODE 02898F|	Code|	Aexoden|
|0x0109D0 - 0x0109D0|	$02:89D0 - $02:89D0|	_init|	Code|	Aexoden|
|0x010A66 - 0x010A7B|	$02:8A66 - $02:8A7B|	_init battle tilemap|	Code|	Aexoden|
|0x010A7C - 0x010A88|	$02:8A7C - $02:8A88|	_copy battle tilemap to vram|	Code|	Aexoden|
|0x010A89 - 0x010B1B|	$02:8A89 - $02:8B1B|	CODE 028A89|	Code|	Aexoden|
|0x010B1C - 0x010B43|	$02:8B1C - $02:8B43|	CODE 028B1C|	Code|	Aexoden|
|0x010B44 - 0x010B7E|	$02:8B44 - $02:8B7E|	_load status battle sprites|	Code|	Aexoden|
|0x010BC7 - 0x010BCB|	$02:8BC7 - $02:8BCB|	CODE 028BC7|	Code|	Aexoden|
|0x010D2F - 0x010D34|	$02:8D2F - $02:8D34|	CODE 028D2F|	Code|	Aexoden|
|0x010D35 - 0x010DA7|	$02:8D35 - $02:8DA7|	CODE 028D35|	Code|	Aexoden|
|0x010DA8 - 0x010EA4|	$02:8DA8 - $02:8EA4|	CODE 028DA8|	Code|	Aexoden|
|0x010EA5 - 0x010EC0|	$02:8EA5 - $02:8EC0|	_calculate battle tilemap address|	Code|	Aexoden|
|0x010EC1 - 0x010EC9|	$02:8EC1 - $02:8EC9|	_set x to a times four|	Code|	Aexoden|
|0x010ECA - 0x011057|	$02:8ECA - $02:9057|	CODE 028ECA|	Code|	Aexoden|
|0x011058 - 0x011062|	$02:9058 - $02:9062|	CODE 029058|	Code|	Aexoden|
|0x011063 - 0x011072|	$02:9063 - $02:9072|	_copy battle sprite icons to vram|	Code|	Aexoden|
|0x011073 - 0x01109F|	$02:9073 - $02:909F|	_copy bg2 dialog tiles to vram|	Code|	Aexoden|
|0x0110A0 - 0x0110C1|	$02:90A0 - $02:90C1|	_copy dialog tile to vram|	Code|	Aexoden|
|0x011137 - 0x01114F|	$02:9137 - $02:914F|	_battle copy dialog tiles to vram|	Code|	Aexoden|
|0x011150 - 0x011178|	$02:9150 - $02:9178|	CODE 029150|	Code|	Aexoden|
|0x0111A9 - 0x0111D1|	$02:91A9 - $02:91D1|	_load battle palette|	Code|	Aexoden|
|0x0111D2 - 0x011224|	$02:91D2 - $02:9224|	_copy battle background to vram|	Code|	Aexoden|
|0x011225 - 0x011285|	$02:9225 - $02:9285|	_execute battle fixed dma|	Code|	Aexoden|
|0x011286 - 0x0112C9|	$02:9286 - $02:92C9|	_execute battle dma|	Code|	Aexoden|
|0x0113C5 - 0x011419|	$02:93C5 - $02:9419|	_copy battle menu row to vram|	Code|	Aexoden|
|0x01141A - 0x011432|	$02:941A - $02:9432|	_copy needed mp to vram|	Code|	Aexoden|
|0x011433 - 0x011466|	$02:9433 - $02:9466|	CODE 029433|	Code|	Aexoden|
|0x011467 - 0x011468|	$02:9467 - $02:9468|	DATA 029467|	Data|	Aexoden|
|0x011A63 - 0x011A8A|	$02:9A63 - $02:9A8A|	CODE 029A63|	Code|	Aexoden|
|0x0121D0 - 0x0121D4|	$02:A1D0 - $02:A1D4|	battle index slot data|	Data|	Aexoden|
|0x0121D5 - 0x0121DE|	$02:A1D5 - $02:A1DE|	character battle offset data|	Data|	Aexoden|
|0x0121FB - 0x0121FF|	$02:A1FB - $02:A1FF|	DATA 02A1FB|	Data|	Aexoden|
|0x012200 - 0x012213|	$02:A200 - $02:A213|	CODE 02A200|	Code|	Aexoden|
|0x012214 - 0x0122A8|	$02:A214 - $02:A2A8|	CODE 02A214|	Code|	Aexoden|
|0x012419 - 0x012436|	$02:A419 - $02:A436|	CODE 02A419|	Code|	Aexoden|
|0x01245D - 0x012498|	$02:A45D - $02:A498|	CODE 02A45D|	Code|	Aexoden|
|0x012499 - 0x01249E|	$02:A499 - $02:A49E|	CODE 02A499|	Code|	Aexoden|
|0x01249F - 0x0124AF|	$02:A49F - $02:A4AF|	CODE 02A49F|	Code|	Aexoden|
|0x0124CC - 0x0124E9|	$02:A4CC - $02:A4E9|	DATA 02A4CC|	Data|	Aexoden|
|0x0124EA - 0x01253E|	$02:A4EA - $02:A53E|	CODE 02A4EA|	Code|	Aexoden|
|0x0125CF - 0x012600|	$02:A5CF - $02:A600|	CODE 02A5CF|	Code|	Aexoden|
|0x012624 - 0x012634|	$02:A624 - $02:A634|	CODE 02A624|	Code|	Aexoden|
|0x012635 - 0x01264B|	$02:A635 - $02:A64B|	CODE 02A635|	Code|	Aexoden|
|0x01264C - 0x01264C|	$02:A64C - $02:A64C|	CODE 02A64C|	Code|	Aexoden|
|0x01264D - 0x012654|	$02:A64D - $02:A654|	CODE 02A64D|	Code|	Aexoden|
|0x012655 - 0x0126A1|	$02:A655 - $02:A6A1|	CODE 02A655|	Code|	Aexoden|
|0x0126A2 - 0x0126A9|	$02:A6A2 - $02:A6A9|	CODE 02A6A2|	Code|	Aexoden|
|0x0126AA - 0x0126BA|	$02:A6AA - $02:A6BA|	CODE 02A6AA|	Code|	Aexoden|
|0x0126BB - 0x0126C0|	$02:A6BB - $02:A6C0|	CODE 02A6BB|	Code|	Aexoden|
|0x0126C1 - 0x0126C7|	$02:A6C1 - $02:A6C7|	CODE 02A6C1|	Code|	Aexoden|
|0x0126C8 - 0x0126CE|	$02:A6C8 - $02:A6CE|	CODE 02A6C8|	Code|	Aexoden|
|0x0126CF - 0x0126D5|	$02:A6CF - $02:A6D5|	CODE 02A6CF|	Code|	Aexoden|
|0x0126D6 - 0x0126DA|	$02:A6D6 - $02:A6DA|	CODE 02A6D6|	Code|	Aexoden|
|0x0126DB - 0x012722|	$02:A6DB - $02:A722|	_A6DB|	Code|	Aexoden|
|0x01274E - 0x012762|	$02:A74E - $02:A762|	CODE 02A74E|	Code|	Aexoden|
|0x012763 - 0x012777|	$02:A763 - $02:A777|	_render character battle number|	Code|	Aexoden|
|0x012778 - 0x01277F|	$02:A778 - $02:A77F|	CODE 02A778|	Code|	Aexoden|
|0x012780 - 0x0127AA|	$02:A780 - $02:A7AA|	CODE 02A780|	Code|	Aexoden|
|0x0127AB - 0x0127EE|	$02:A7AB - $02:A7EE|	CODE 02A7AB|	Code|	Aexoden|
|0x0127EF - 0x01280E|	$02:A7EF - $02:A80E|	CODE 02A7EF|	Code|	Aexoden|
|0x01280F - 0x012821|	$02:A80F - $02:A821|	CODE 02A80F|	Code|	Aexoden|
|0x012822 - 0x012829|	$02:A822 - $02:A829|	DATA 02A822|	Data|	Aexoden|
|0x01282A - 0x01282A|	$02:A82A - $02:A82A|	CODE 02A82A|	Code|	Aexoden|
|0x01282B - 0x012840|	$02:A82B - $02:A840|	CODE 02A82B|	Code|	Aexoden|
|0x012841 - 0x012879|	$02:A841 - $02:A879|	CODE 02A841|	Code|	Aexoden|
|0x012A78 - 0x012AAC|	$02:AA78 - $02:AAAC|	CODE 02AA78|	Code|	Aexoden|
|0x012BD0 - 0x012BDA|	$02:ABD0 - $02:ABDA|	CODE 02ABD0|	Code|	Aexoden|
|0x012BDB - 0x012BF1|	$02:ABDB - $02:ABF1|	CODE 02ABDB|	Code|	Aexoden|
|0x012BF2 - 0x012C14|	$02:ABF2 - $02:AC14|	CODE 02ABF2|	Code|	Aexoden|
|0x012C15 - 0x012C1A|	$02:AC15 - $02:AC1A|	DATA 02AC15|	Data|	Aexoden|
|0x012C1B - 0x012C1F|	$02:AC1B - $02:AC1F|	CODE 02AC1B|	Code|	Aexoden|
|0x012C20 - 0x012C20|	$02:AC20 - $02:AC20|	CODE 02AC20|	Code|	Aexoden|
|0x012C21 - 0x012C52|	$02:AC21 - $02:AC52|	CODE 02AC21|	Code|	Aexoden|
|0x012C99 - 0x012CAC|	$02:AC99 - $02:ACAC|	_get index from target|	Code|	Aexoden|
|0x012CAD - 0x012D88|	$02:ACAD - $02:AD88|	_set target cursor coordinates|	Code|	Aexoden|
|0x013AD0 - 0x013B08|	$02:BAD0 - $02:BB08|	_draw battle arrows|	Code|	Aexoden|
|0x013B18 - 0x013B26|	$02:BB18 - $02:BB26|	_mirror hand coordinate if back attack|	Code|	Aexoden|
|0x013B27 - 0x013BE0|	$02:BB27 - $02:BBE0|	_draw battle target cursors|	Code|	Aexoden|
|0x013BE1 - 0x013C37|	$02:BBE1 - $02:BC37|	_draw battle menu cursors|	Code|	Aexoden|
|0x015A3A - 0x015A6F|	$02:DA3A - $02:DA6F|	_battle copy 3bpp to ram|	Code|	Aexoden|
|0x015A70 - 0x015AD8|	$02:DA70 - $02:DAD8|	_battle update character palette|	Code|	Aexoden|
|0x015D96 - 0x015DA1|	$02:DD96 - $02:DDA1|	CODE 02DD96|	Code|	Aexoden|
|0x015DA2 - 0x015DD8|	$02:DDA2 - $02:DDD8|	CODE 02DDA2|	Code|	Aexoden|
|0x015DD9 - 0x016010|	$02:DDD9 - $02:E010|	CODE 02DDD9|	Code|	Aexoden|
|0x016037 - 0x016086|	$02:E037 - $02:E086|	CODE 02E037|	Code|	Aexoden|
|0x016104 - 0x016112|	$02:E104 - $02:E112|	_multiply x by 128|	Code|	Aexoden|
|0x016113 - 0x0161E9|	$02:E113 - $02:E1E9|	CODE 02E113|	Code|	Aexoden|
|0x0161EA - 0x016248|	$02:E1EA - $02:E248|	CODE 02E1EA|	Code|	Aexoden|
|0x016249 - 0x016418|	$02:E249 - $02:E418|	CODE 02E249|	Code|	Aexoden|
|0x01791B - 0x017936|	$02:F91B - $02:F936|	CODE 02F91B|	Code|	Aexoden|
|0x018000 - 0x018002|	$03:8000 - $03:8002|	CODE 038000|	Code|	Aexoden|
|0x018006 - 0x018008|	$03:8006 - $03:8008|	calculate character stats|	Code|	Aexoden|
|0x018009 - 0x018035|	$03:8009 - $03:8035|	CODE 038009|	Code|	Aexoden|
|0x018036 - 0x01805E|	$03:8036 - $03:805E|	_calculate character stats proxy|	Code|	Aexoden|
|0x018085 - 0x018089|	$03:8085 - $03:8089|	CODE 038085|	Code|	Aexoden|
|0x01808A - 0x018234|	$03:808A - $03:8234|	CODE 03808A|	Code|	Aexoden|
|0x018235 - 0x0182CA|	$03:8235 - $03:82CA|	CODE 038235|	Code|	Aexoden|
|0x0182CB - 0x018378|	$03:82CB - $03:8378|	_init ppu|	Code|	Aexoden|
|0x018379 - 0x0183B8|	$03:8379 - $03:83B8|	_get battle rng|	Code|	Aexoden|
|0x018443 - 0x01845D|	$03:8443 - $03:845D|	_find nth entry|	Code|	Aexoden|
|0x01845E - 0x01847A|	$03:845E - $03:847A|	_copy from array|	Code|	Aexoden|
|0x01847B - 0x01847D|	$03:847B - $03:847D|	_math multiply by 64|	Code|	Aexoden|
|0x01847E - 0x018481|	$03:847E - $03:8481|	_math multiply by 8|	Code|	Aexoden|
|0x018482 - 0x018482|	$03:8482 - $03:8482|	_math divide by 64|	Code|	Aexoden|
|0x018483 - 0x018483|	$03:8483 - $03:8483|	_math divide by 32|	Code|	Aexoden|
|0x018484 - 0x018484|	$03:8484 - $03:8484|	_math divide by 16|	Code|	Aexoden|
|0x018485 - 0x018485|	$03:8485 - $03:8485|	_math divide by 8|	Code|	Aexoden|
|0x018486 - 0x018488|	$03:8486 - $03:8488|	_math divide by 4|	Code|	Aexoden|
|0x018489 - 0x0184E2|	$03:8489 - $03:84E2|	_calculate offsets|	Code|	Aexoden|
|0x018564 - 0x018568|	$03:8564 - $03:8568|	_mask bit x|	Code|	Aexoden|
|0x018569 - 0x018578|	$03:8569 - $03:8578|	_add timer offset|	Code|	Aexoden|
|0x01858B - 0x018592|	$03:858B - $03:8592|	_get battle rng 0 98|	Code|	Aexoden|
|0x0185BC - 0x0185C7|	$03:85BC - $03:85C7|	_increment x by 128|	Code|	Aexoden|
|0x0185C8 - 0x0185D8|	$03:85C8 - $03:85D8|	_set timer value|	Code|	Aexoden|
|0x0185D9 - 0x0187D7|	$03:85D9 - $03:87D7|	CODE 0385D9|	Code|	Aexoden|
|0x018929 - 0x018EA2|	$03:8929 - $03:8EA2|	_init battle data|	Code|	Aexoden|
|0x018EA3 - 0x018ED5|	$03:8EA3 - $03:8ED5|	_set monster swooned|	Code|	Aexoden|
|0x018ED6 - 0x018FD3|	$03:8ED6 - $03:8FD3|	_update equipment data|	Code|	Aexoden|
|0x018FD4 - 0x019492|	$03:8FD4 - $03:9492|	_battle load monster|	Code|	Aexoden|
|0x019493 - 0x0194B1|	$03:9493 - $03:94B1|	_load monster derived stats|	Code|	Aexoden|
|0x0194B2 - 0x0195D7|	$03:94B2 - $03:95D7|	_init character battle|	Code|	Aexoden|
|0x0195D8 - 0x01962E|	$03:95D8 - $03:962E|	_set back row characters|	Code|	Aexoden|
|0x01962F - 0x019680|	$03:962F - $03:9680|	_set character poison timers|	Code|	Aexoden|
|0x019681 - 0x01974A|	$03:9681 - $03:974A|	CODE 039681|	Code|	Aexoden|
|0x01974B - 0x019791|	$03:974B - $03:9791|	CODE 03974B|	Code|	Aexoden|
|0x0197BD - 0x019806|	$03:97BD - $03:9806|	_get timer type|	Code|	Aexoden|
|0x019807 - 0x019840|	$03:9807 - $03:9840|	_calculate character stats|	Code|	Aexoden|
|0x019841 - 0x019DA7|	$03:9841 - $03:9DA7|	_calculate character battle|	Code|	Aexoden|
|0x019DA8 - 0x019DB4|	$03:9DA8 - $03:9DB4|	_get opposite elements|	Code|	Aexoden|
|0x019DB5 - 0x019E07|	$03:9DB5 - $03:9E07|	_add shield stats|	Code|	Aexoden|
|0x019E2A - 0x019E30|	$03:9E2A - $03:9E30|	_set upper bound 99|	Code|	Aexoden|
|0x019E31 - 0x019E35|	$03:9E31 - $03:9E35|	_set max if carry|	Code|	Aexoden|
|0x019E36 - 0x019E6E|	$03:9E36 - $03:9E6E|	_calculate timer value|	Code|	Aexoden|
|0x019E6F - 0x019E7A|	$03:9E6F - $03:9E7A|	__calculate timer value mode relative speed|	Code|	Aexoden|
|0x019E7B - 0x019E8E|	$03:9E7B - $03:9E8E|	CODE 039E7B|	Code|	Aexoden|
|0x019E8F - 0x019EA2|	$03:9E8F - $03:9EA2|	CODE 039E8F|	Code|	Aexoden|
|0x019EA3 - 0x019EB4|	$03:9EA3 - $03:9EB4|	CODE 039EA3|	Code|	Aexoden|
|0x019EB5 - 0x019ECC|	$03:9EB5 - $03:9ECC|	_9EB5|	Code|	Aexoden|
|0x019ECD - 0x019F0C|	$03:9ECD - $03:9F0C|	CODE 039ECD|	Code|	Aexoden|
|0x019F0D - 0x019F25|	$03:9F0D - $03:9F25|	CODE 039F0D|	Code|	Aexoden|
|0x019F26 - 0x019F43|	$03:9F26 - $03:9F43|	CODE 039F26|	Code|	Aexoden|
|0x019F44 - 0x019F7E|	$03:9F44 - $03:9F7E|	CODE 039F44|	Code|	Aexoden|
|0x019F7F - 0x019F94|	$03:9F7F - $03:9F94|	CODE 039F7F|	Code|	Aexoden|
|0x019F95 - 0x019FD8|	$03:9F95 - $03:9FD8|	CODE 039F95|	Code|	Aexoden|
|0x019FD9 - 0x019FE1|	$03:9FD9 - $03:9FE1|	__calculate timer value done|	Code|	Aexoden|
|0x019FE2 - 0x01A004|	$03:9FE2 - $03:A004|	_get modified timer value|	Code|	Aexoden|
|0x01A005 - 0x01A01E|	$03:A005 - $03:A01E|	calculate timer value mode ptr data|	Data|	Aexoden|
|0x01A01F - 0x01A100|	$03:A01F - $03:A100|	CODE 03A01F|	Code|	Aexoden|
|0x01A3ED - 0x01A4D7|	$03:A3ED - $03:A4D7|	CODE 03A3ED|	Code|	Aexoden|
|0x01A59D - 0x01A5C1|	$03:A59D - $03:A5C1|	_check slot active|	Code|	Aexoden|
|0x01AAF2 - 0x01ABAC|	$03:AAF2 - $03:ABAC|	CODE 03AAF2|	Code|	Aexoden|
|0x01B30D - 0x01B34E|	$03:B30D - $03:B34E|	CODE 03B30D|	Code|	Aexoden|
|0x01C977|$03:C977|Number of arrows decremented by firing an arrow (Note 2)|Code|Rynzer|
|0x01F94A - 0x01F95B|	$03:F94A - $03:F95B|	DATA 03F94A|	Data|	Aexoden|
|0x01FB5D - 0x01FB73|	$03:FB5D - $03:FB73|	CODE 03FB5D|	Code|	Aexoden|
|0x01FB74 - 0x01FB9B|	$03:FB74 - $03:FB9B|	_battle audio enable pause|	Code|	Aexoden|
|0x01FB9C - 0x01FC3D|	$03:FB9C - $03:FC3D|	CODE 03FB9C|	Code|	Aexoden|
|0x01FC3E - 0x01FD47|	$03:FC3E - $03:FD47|	CODE 03FC3E|	Code|	Aexoden|
|0x01FD48 - 0x01FD52|	$03:FD48 - $03:FD52|	CODE 03FD48|	Code|	Aexoden|
|0x01FDD0 - 0x01FE02|	$03:FDD0 - $03:FE02|	CODE 03FDD0|	Code|	Aexoden|
|0x01FE03 - 0x01FE45|	$03:FE03 - $03:FE45|	battle copy oam to ppu|	Code|	Aexoden|
|0x01FEBE - 0x01FEE2|	$03:FEBE - $03:FEE2|	battle copy cgram to ppu|	Code|	Aexoden|
|0x01FEE3 - 0x01FFFF|	$03:FEE3 - $03:FFFF|	UNUSED 03FEE3|	Unused|	Aexoden|
|0x020000 - 0x020003|	$04:8000 - $04:8003|	init apu|	Code|	Aexoden|
|0x020004 - 0x020007|	$04:8004 - $04:8007|	play audio|	Code|	Aexoden|
|0x020008 - 0x020106|	$04:8008 - $04:8106|	_init apu|	Code|	Aexoden|
|0x020107 - 0x02016E|	$04:8107 - $04:816E|	_play audio|	Code|	Aexoden|
|0x02016F - 0x0205E0|	$04:816F - $04:85E0|	CODE 04816F|	Code|	Aexoden|
|0x0205E1 - 0x020607|	$04:85E1 - $04:8607|	CODE 0485E1|	Code|	Aexoden|
|0x020608 - 0x02061D|	$04:8608 - $04:861D|	CODE 048608|	Code|	Aexoden|
|0x02061E - 0x02064D|	$04:861E - $04:864D|	CODE 04861E|	Code|	Aexoden|
|0x02064E - 0x02064E|	$04:864E - $04:864E|	CODE 04864E|	Code|	Aexoden|
|0x044000 - 0x045FFF|	$08:C000 - $08:DFFF|	title screen tile data|	Data|	Aexoden|
|0x046000 - 0x0467FF|	$08:E000 - $08:E7FF|	title screen tilemap data|	Data|	Aexoden|
|0x046800 - 0x0468FF|	$08:E800 - $08:E8FF|	title screen palette data|	Data|	Aexoden|
|0x048000 - 0x04805F|	$09:8000 - $09:805F|	battle sprite monster tinymage data|	Data|	Aexoden|
|0x048060 - 0x0480BF|	$09:8060 - $09:80BF|	battle sprite monster tinytoad data|	Data|	Aexoden|
|0x0480C0 - 0x04823F|	$09:80C0 - $09:823F|	battle sprite monster pig data|	Data|	Aexoden|
|0x048240 - 0x0483BF|	$09:8240 - $09:83BF|	battle sprite monster egg data|	Data|	Aexoden|
|0x0483C0 - 0x04853F|	$09:83C0 - $09:853F|	battle sprite monster waterbug data|	Data|	Aexoden|
|0x048540 - 0x0486BF|	$09:8540 - $09:86BF|	battle sprite monster spirit data|	Data|	Aexoden|
|0x0486C0 - 0x04883F|	$09:86C0 - $09:883F|	battle sprite monster last arm data|	Data|	Aexoden|
|0x048840 - 0x0489BF|	$09:8840 - $09:89BF|	battle sprite monster jelly data|	Data|	Aexoden|
|0x0489C0 - 0x048B3F|	$09:89C0 - $09:8B3F|	battle sprite monster evilshel data|	Data|	Aexoden|
|0x048B40 - 0x048CBF|	$09:8B40 - $09:8CBF|	battle sprite monster puppet data|	Data|	Aexoden|
|0x048CC0 - 0x048E3F|	$09:8CC0 - $09:8E3F|	battle sprite monster larva data|	Data|	Aexoden|
|0x048E40 - 0x04919F|	$09:8E40 - $09:919F|	battle sprite monster swordman data|	Data|	Aexoden|
|0x0491A0 - 0x0494FF|	$09:91A0 - $09:94FF|	battle sprite monster guard data|	Data|	Aexoden|
|0x049500 - 0x04985F|	$09:9500 - $09:985F|	battle sprite monster epeegirl data|	Data|	Aexoden|
|0x049860 - 0x049BBF|	$09:9860 - $09:9BBF|	battle sprite monster witch data|	Data|	Aexoden|
|0x049BC0 - 0x049F1F|	$09:9BC0 - $09:9F1F|	battle sprite monster panther data|	Data|	Aexoden|
|0x049F20 - 0x04A27F|	$09:9F20 - $09:A27F|	battle sprite monster juclyote data|	Data|	Aexoden|
|0x04A280 - 0x04A5DF|	$09:A280 - $09:A5DF|	battle sprite monster floateye data|	Data|	Aexoden|
|0x04A5E0 - 0x04AA5F|	$09:A5E0 - $09:AA5F|	battle sprite monster ogre data|	Data|	Aexoden|
|0x04AA60 - 0x04AEDF|	$09:AA60 - $09:AEDF|	battle sprite monster vampgirl data|	Data|	Aexoden|
|0x04AEE0 - 0x04B35F|	$09:AEE0 - $09:B35F|	battle sprite monster sandpede data|	Data|	Aexoden|
|0x04B360 - 0x04B7DF|	$09:B360 - $09:B7DF|	battle sprite monster arachne data|	Data|	Aexoden|
|0x04B7E0 - 0x04BC5F|	$09:B7E0 - $09:BC5F|	battle sprite monster weeper data|	Data|	Aexoden|
|0x04BC60 - 0x04C0DF|	$09:BC60 - $09:C0DF|	battle sprite monster centaur data|	Data|	Aexoden|
|0x04C0E0 - 0x04C55F|	$09:C0E0 - $09:C55F|	battle sprite monster traprose data|	Data|	Aexoden|
|0x04C560 - 0x04C9DF|	$09:C560 - $09:C9DF|	battle sprite monster cavenaga data|	Data|	Aexoden|
|0x04C9E0 - 0x04CE5F|	$09:C9E0 - $09:CE5F|	battle sprite monster evilmask data|	Data|	Aexoden|
|0x04CE60 - 0x04D2DF|	$09:CE60 - $09:D2DF|	battle sprite monster molbol data|	Data|	Aexoden|
|0x04D2E0 - 0x04D75F|	$09:D2E0 - $09:D75F|	battle sprite monster armadilo data|	Data|	Aexoden|
|0x04D760 - 0x04DBDF|	$09:D760 - $09:DBDF|	battle sprite monster flamedog data|	Data|	Aexoden|
|0x04DBE0 - 0x04E05F|	$09:DBE0 - $09:E05F|	battle sprite monster basilisk data|	Data|	Aexoden|
|0x04E060 - 0x04E4DF|	$09:E060 - $09:E4DF|	battle sprite monster sandmoth data|	Data|	Aexoden|
|0x04E4E0 - 0x04E95F|	$09:E4E0 - $09:E95F|	battle sprite monster aligator data|	Data|	Aexoden|
|0x04E960 - 0x04EDDF|	$09:E960 - $09:EDDF|	battle sprite monster lamia data|	Data|	Aexoden|
|0x04EDE0 - 0x04F25F|	$09:EDE0 - $09:F25F|	battle sprite monster turtle data|	Data|	Aexoden|
|0x04F260 - 0x04F6DF|	$09:F260 - $09:F6DF|	battle sprite monster hydra data|	Data|	Aexoden|
|0x04F6E0 - 0x04FB5F|	$09:F6E0 - $09:FB5F|	battle sprite monster gargoyle data|	Data|	Aexoden|
|0x04FB60 - 0x04FFDF|	$09:FB60 - $09:FFDF|	battle sprite monster medusa data|	Data|	Aexoden|
|0x04FFE0 - 0x04FFFF|	$09:FFE0 - $09:FFFF|	UNUSED 09FFE0|	Unused|	Aexoden|
|0x050000 - 0x05023F|	$0A:8000 - $0A:823F|	battle sprite monster soldier data|	Data|	Aexoden|
|0x050240 - 0x05047F|	$0A:8240 - $0A:847F|	battle sprite monster treant data|	Data|	Aexoden|
|0x050480 - 0x0506BF|	$0A:8480 - $0A:86BF|	battle sprite monster skelton data|	Data|	Aexoden|
|0x0506C0 - 0x0508FF|	$0A:86C0 - $0A:88FF|	battle sprite monster zombie data|	Data|	Aexoden|
|0x050900 - 0x050B3F|	$0A:8900 - $0A:8B3F|	battle sprite monster gremlin data|	Data|	Aexoden|
|0x050B40 - 0x050D7F|	$0A:8B40 - $0A:8D7F|	battle sprite monster machine data|	Data|	Aexoden|
|0x050D80 - 0x050FBF|	$0A:8D80 - $0A:8FBF|	battle sprite monster sand man data|	Data|	Aexoden|
|0x050FC0 - 0x0511FF|	$0A:8FC0 - $0A:91FF|	battle sprite monster marion data|	Data|	Aexoden|
|0x051200 - 0x05143F|	$0A:9200 - $0A:943F|	battle sprite monster cave bat data|	Data|	Aexoden|
|0x051440 - 0x05167F|	$0A:9440 - $0A:967F|	battle sprite monster cavetoad data|	Data|	Aexoden|
|0x051680 - 0x0518BF|	$0A:9680 - $0A:98BF|	battle sprite monster swordrat data|	Data|	Aexoden|
|0x0518C0 - 0x051AFF|	$0A:98C0 - $0A:9AFF|	battle sprite monster pike data|	Data|	Aexoden|
|0x051B00 - 0x051D3F|	$0A:9B00 - $0A:9D3F|	battle sprite monster beamer data|	Data|	Aexoden|
|0x051D40 - 0x05233F|	$0A:9D40 - $0A:A33F|	battle sprite monster chimera data|	Data|	Aexoden|
|0x052340 - 0x05293F|	$0A:A340 - $0A:A93F|	battle sprite monster green d data|	Data|	Aexoden|
|0x052940 - 0x052F3F|	$0A:A940 - $0A:AF3F|	battle sprite monster sandworm data|	Data|	Aexoden|
|0x052F40 - 0x05353F|	$0A:AF40 - $0A:B53F|	battle sprite monster d bone data|	Data|	Aexoden|
|0x053540 - 0x053B3F|	$0A:B540 - $0A:BB3F|	battle sprite monster pale dim data|	Data|	Aexoden|
|0x053B40 - 0x05413F|	$0A:BB40 - $0A:C13F|	battle sprite monster trapdoor data|	Data|	Aexoden|
|0x054140 - 0x05473F|	$0A:C140 - $0A:C73F|	battle sprite monster breath data|	Data|	Aexoden|
|0x054740 - 0x054D3F|	$0A:C740 - $0A:CD3F|	battle sprite monster stoneman data|	Data|	Aexoden|
|0x054D40 - 0x0553FF|	$0A:CD40 - $0A:D3FF|	battle sprite monster ging ryu data|	Data|	Aexoden|
|0x055400 - 0x055ABF|	$0A:D400 - $0A:DABF|	battle sprite monster macgiant data|	Data|	Aexoden|
|0x055AC0 - 0x05617F|	$0A:DAC0 - $0A:E17F|	battle sprite monster raven data|	Data|	Aexoden|
|0x056180 - 0x05683F|	$0A:E180 - $0A:E83F|	battle sprite monster d machin data|	Data|	Aexoden|
|0x056840 - 0x056EFF|	$0A:E840 - $0A:EEFF|	battle sprite monster behemoth data|	Data|	Aexoden|
|0x056F00 - 0x056FFF|	$0A:EF00 - $0A:EFFF|	UNUSED 0AEF00|	Unused|	Aexoden|
|0x057000 - 0x057FFF|	$0A:F000 - $0A:FFFF|	dialog tile data|	Data|	Aexoden|
|0x0679C0 - 0x067FFF|	$0C:F9C0 - $0C:FFFF|	battle sprite icon data|	Data|	Aexoden|
|0x068000 - 0x06803F|	$0D:8000 - $0D:803F|	player field sprite palette data|	Data|	Aexoden|
|0x068040 - 0x06807F|	$0D:8040 - $0D:807F|	generic field sprite palette data|	Data|	Aexoden|
|0x0680D0 - 0x0681EF|	$0D:80D0 - $0D:81EF|	npc field sprite palette data|	Data|	Aexoden|
|0x0681F0 - 0x0681FF|	$0D:81F0 - $0D:81FF|	explosion fire palette data|	Data|	Aexoden|
|0x068200 - 0x06820F|	$0D:8200 - $0D:820F|	explosion smoke palette data|	Data|	Aexoden|
|0x0687D0 - 0x0687D0|	$0D:87D0 - $0D:87D0|	dialog palette data|	Data|	Aexoden|
|0x068818 - 0x068997|	$0D:8818 - $0D:8997|	battle sprite monster imp data|	Data|	Aexoden|
|0x068998 - 0x068B17|	$0D:8998 - $0D:8B17|	battle sprite monster bomb data|	Data|	Aexoden|
|0x068B18 - 0x068D57|	$0D:8B18 - $0D:8D57|	battle sprite monster eagle data|	Data|	Aexoden|
|0x068D58 - 0x0690B7|	$0D:8D58 - $0D:90B7|	battle sprite monster mage data|	Data|	Aexoden|
|0x06FCCB - 0x06FD0E|	$0D:FCCB - $0D:FD0E|	battle background properties data|	Data|	Aexoden|
|0x06FD6D - 0x06FD88|	$0D:FD6D - $0D:FD88|	DATA 0DFD6D|	Data|	Aexoden|
|0x06FF5E - 0x06FFC3|	$0D:FF5E - $0D:FFC3|	DATA 0DFF5E|	Data|	Aexoden|
|0x06FFC4 - 0x06FFD3|	$0D:FFC4 - $0D:FFD3|	battle monster shadow offset data|	Data|	Aexoden|
|0x06FFD4 - 0x06FFDD|	$0D:FFD4 - $0D:FFDD|	UNKNOWN 0DFFD4|	Data|	Aexoden|
|0x06FFE5 - 0x06FFEC|	$0D:FFE5 - $0D:FFEC|	DATA 0DFFE5|	Data|	Aexoden|
|0x070000 - 0x070FFF|	$0E:8000 - $0E:8FFF|	formation property data|	Data|	Aexoden|
|0x071000 - 0x0717FF|	$0E:9000 - $0E:97FF|	monster arrangement coordinates data|	Data|	Aexoden|
|0x072380 - 0x07261F|	$0E:A380 - $0E:A61F|	monster derived stats data|	Data|	Aexoden|
|0x072620 - 0x07269F|	$0E:A620 - $0E:A69F|	monster agility range data|	Data|	Aexoden|
|0x0726A0 - 0x07285F|	$0E:A6A0 - $0E:A85F|	monster property offset data|	Data|	Aexoden|
|0x072860 - 0x073438|	$0E:A860 - $0E:B438|	monster property data|	Data|	Aexoden|
|0x073439 - 0x0736BF|	$0E:B439 - $0E:B6BF|	UNUSED 0EB439|	Unused|	Aexoden|
|0x0736C0 - 0x073989|	$0E:B6C0 - $0E:B989|	battle action alternate data|	Data|	Aexoden|
|0x07398A - 0x073ABF|	$0E:B98A - $0E:BABF|	UNUSED 0EB98A|	Unused|	Aexoden|
|0x073AC0 - 0x0742FF|	$0E:BAC0 - $0E:C2FF|	DATA 0EBAC0|	Data|	Aexoden|
|0x076030 - 0x076521|	$0E:E030 - $0E:E521|	battle script data|	Data|	Aexoden|
|0x076522 - 0x0765FF|	$0E:E522 - $0E:E5FF|	UNUSED 0EE521|	Unused|	Aexoden|
|0x076600 - 0x0766FF|	$0E:E600 - $0E:E6FF|	battle condition sets data|	Data|	Aexoden|
|0x076700 - 0x07683F|	$0E:E700 - $0E:E83F|	battle condition data|	Data|	Aexoden|
|0x076840 - 0x0768FF|	$0E:E840 - $0E:E8FF|	UNUSED 0EE840|	Unused|	Aexoden|
|0x076900 - 0x0770BA|	$0E:E900 - $0E:F0BA|	battle action standard data|	Data|	Aexoden|
|0x0770BB - 0x0771FF|	$0E:F0BB - $0E:F1FF|	UNUSED 0EF0BB|	Unused|	Aexoden|
|0x078000 - 0x078008|	$0F:8000 - $0F:8008|	item names|	Data|	Aexoden|
|0x079100 - 0x07967F|	$0F:9100 - $0F:967F|	equipment property data|	Data|	Aexoden|
|0x079680 - 0x07979F|	$0F:9680 - $0F:979F|	battle item property data|	Data|	Aexoden|
|0x0797A0 - 0x079D9F|	$0F:97A0 - $0F:9D9F|	spell property data|	Data|	Aexoden|
|0x07A590 - 0x07A70F|	$0F:A590 - $0F:A70F|	equipment element status data|	Data|	Aexoden|
|0x07A900 - 0x07AABF|	$0F:A900 - $0F:AABF|	initial stats|	Data|	Aexoden|
|0x07AB00 - 0x07AB92|	$0F:AB00 - $0F:AB92|	initial equipment|	Data|	Aexoden|
|0x07C8C0 - 0x07C9FF|	$0F:C8C0 - $0F:C9FF|	initial spell list data|	Data|	Aexoden|
|0x07CA00 - 0x07CDFF|	$0F:CA00 - $0F:CDFF|	monster sprite properties data|	Data|	Aexoden|
|0x07CE00 - 0x07CF3F|	$0F:CE00 - $0F:CF3F|	DATA 0FCE00|	Data|	Aexoden|
|0x07CF40 - 0x07D1FF|	$0F:CF40 - $0F:D1FF|	UNUSED 0FCF40|	Unused|	Aexoden|
|0x080000 - 0x09A6FF|	$10:8000 - $13:A6FF|	dialog offset data|	Data|	Aexoden|
|0x080400 - 0x09D1FF|	$10:8400 - $13:D1FF|	dialog message data|	Data|	Aexoden|
|0x090000 - 0x090000|	$12:8000 - $12:8000|	DATA 128000|	Data|	Aexoden|
|0x0903E0 - 0x090523|	$12:83E0 - $12:8523|	event 10|	Data|	Aexoden|
|0x097000 - 0x097000|	$12:F000 - $12:F000|	npc sprite mapping data|	Data|	Aexoden|
|0x097260 - 0x097260|	$12:F260 - $12:F260|	DATA 12F260|	Data|	Aexoden|
|0x098000 - 0x0982FF|	$13:8000 - $13:82FF|	npc placement offset data|	Data|	Aexoden|
|0x098300 - 0x0996FF|	$13:8300 - $13:96FF|	npc placement data|	Data|	Aexoden|
|0x099700 - 0x0997FF|	$13:9700 - $13:97FF|	dialog dte data|	Data|	Aexoden|
|0x09FD55 - 0x09FDC2|	$13:FD55 - $13:FDC2|	character battle commands data|	Data|	Aexoden|
|0x09FDC3 - 0x09FDDC|	$13:FDC3 - $13:FDDC|	battle command targeting data|	Data|	Aexoden|
|0x09FDDD - 0x09FE0C|	$13:FDDD - $13:FE0C|	class spell list data|	Data|	Aexoden|
|0x09FE0D - 0x09FE1C|	$13:FE0D - $13:FE1C|	auto battle formation data|	Data|	Aexoden|
|0x09FE1D - 0x09FE2C|	$13:FE1D - $13:FE2C|	auto battle pointer data|	Data|	Aexoden|
|0x09FE2D - 0x09FE2F|	$13:FE2D - $13:FE2F|	auto battle floateye intro data|	Data|	Aexoden|
|0x09FE30 - 0x09FE32|	$13:FE30 - $13:FE32|	auto battle raven intro data|	Data|	Aexoden|
|0x09FE33 - 0x09FE35|	$13:FE33 - $13:FE35|	auto battle bard data|	Data|	Aexoden|
|0x09FE36 - 0x09FE3A|	$13:FE36 - $13:FE3A|	auto battle imp cap yang data|	Data|	Aexoden|
|0x09FE3B - 0x09FE45|	$13:FE3B - $13:FE45|	auto battle golbez tellah data|	Data|	Aexoden|
|0x09FE46 - 0x09FE4A|	$13:FE46 - $13:FE4A|	auto battle rubicant edge data|	Data|	Aexoden|
|0x09FE4B - 0x09FE5C|	$13:FE4B - $13:FE5C|	auto battle zemus data|	Data|	Aexoden|
|0x09FE5D - 0x09FE61|	$13:FE5D - $13:FE61|	auto battle zeromus initial data|	Data|	Aexoden|
|0x09FEAC - 0x09FEBB|	$13:FEAC - $13:FEBB|	equipment stat modifier data|	Data|	Aexoden|
|0x09FEFE - 0x09FF05|	$13:FEFE - $13:FF05|	bit mask data|	Data|	Aexoden|
|0x09FF06 - 0x09FF0B|	$13:FF06 - $13:FF0B|	DATA 13FF06|	Data|	Aexoden|
|0x09FF0C - 0x09FF0E|	$13:FF0C - $13:FF0E|	battle audio track data|	Data|	Aexoden|
|0x09FF0F - 0x09FF11|	$13:FF0F - $13:FF11|	DATA 13FF0F|	Data|	Aexoden|
|0x09FF12 - 0x09FF39|	$13:FF12 - $13:FF39|	play song and verify|	Code|	Aexoden|
|0x0A0000 - 0x0A01FF|$14:8000 - $14:81FF|Overworld Tile Formations (Note 4)|Data|Entroper|
|0x0A0200 - 0x0A03FF|$14:8200 - $14:83FF|Underworld Tile Formations (Note 4)|Data|Entroper|
|0x0A0400 - 0x0A05FF|$14:8400 - $14:85FF|Lunar Tile Formations (Note 4)|Data|Entroper|
|0x0A0600 - 0x0A06FF|$14:8600 - $14:86FF|Overworld CHR Palettes (Note 4)|Data|Entroper|
|0x0A0700 - 0x0A07FF|$14:8700 - $14:87FF|Underworld CHR Palettes (Note 4)|Data|Entroper|
|0x0A0800 - 0x0A08FF|$14:8800 - $14:88FF|Lunar CHR Palettes (Note 4)|Data|Entroper|
|0x0A0900 - 0x0A097F|$14:8900 - $14:897F|Overworld Overall Palette (Note 4)|Data|Entroper|
|0x0A0980 - 0x0A09FF|$14:8980 - $14:89FF|Underworld Overall Palette (Note 4)|Data|Entroper|
|0x0A0A00 - 0x0A0A7F|$14:8A00 - $14:8A7F|Lunar Overall Palette (Note 4)|Data|Entroper|
|0x0A0A80 - 0x0A0B7F|$14:8A80 - $14:8B7F|Overworld Tile Properties (Note 4)|Data|Entroper|
|0x0A0B80 - 0x0A0C7F|$14:8B80 - $14:8C7F|Underworld Tile Properties (Note 4)|Data|Entroper|
|0x0A0C80 - 0x0A0D7F|$14:8C80 - $14:8D7F|Lunar Tile Properties (Note 4)|Data|Entroper|
|0x0A0E00 - 0x0A1DFF|	$14:8E00 - $14:9DFF|	dungeon tile property data|	Data|	Aexoden|
|0x0A1E00 - 0x0A5DFF|	$14:9E00 - $14:DDFF|	tile composition dungeon data|	Data|	Aexoden|
|0x0A5E00 - 0x0A6CFF|	$14:DE00 - $14:ECFF|	dungeon palette data|	Data|	Aexoden|
|0x0A6E00 - 0x0A6E07|	$14:EE00 - $14:EE07|	prng data|	Data|	Aexoden|
|0x0A7000 - 0x0A71BF|	$14:F000 - $14:F1BF|	airship visible tiles multiplier data|	Data|	Aexoden|
|0x0A71C0 - 0x0A737F|	$14:F1C0 - $14:F37F|	big whale visible tiles multiplier data|	Data|	Aexoden|
|0x0A7380 - 0x0A73A0|	$14:F380 - $14:F3A0|	airship visible tiles offset data|	Data|	Aexoden|
|0x0A73A1 - 0x0A73CD|	$14:F3A1 - $14:F3CD|	big whale visible tiles offset data|	Data|	Aexoden|
|0x0A73CE - 0x0A74AD|	$14:F3CE - $14:F4AD|	airship perspective data|	Data|	Aexoden|
|0x0A74AE - 0x0A758D|	$14:F4AE - $14:F58D|	big whale perspective data|	Data|	Aexoden|
|0x0A76D6 - 0x0A7715|	$14:F6D6 - $14:F715|	dialog top row tilemap data|	Data|	Aexoden|
|0x0A7716 - 0x0A7755|	$14:F716 - $14:F755|	dialog bottom row tilemap data|	Data|	Aexoden|
|0x0A7756 - 0x0A7795|	$14:F756 - $14:F795|	dialog center tilemap data|	Data|	Aexoden|
|0x0A77D6 - 0x0A77E5|	$14:F7D6 - $14:F7E5|	blue light palette data|	Data|	Aexoden|
|0x0A77E6 - 0x0A77F5|	$14:F7E6 - $14:F7F5|	red light palette data|	Data|	Aexoden|
|0x0A77F6 - 0x0A7805|	$14:F7F6 - $14:F805|	yellow light palette data|	Data|	Aexoden|
|0x0A7806 - 0x0A7825|	$14:F806 - $14:F825|	DATA 14F806|	Data|	Aexoden|
|0x0A7826 - 0x0A7845|	$14:F826 - $14:F845|	pulsing blue light palette data|	Data|	Aexoden|
|0x0A7846 - 0x0A78C5|	$14:F846 - $14:F8C5|	npc field sprite oam data|	Data|	Aexoden|
|0x0A79D6 - 0x0A7A15|	$14:F9D6 - $14:FA15|	explosion oam data|	Data|	Aexoden|
|0x0A7A16 - 0x0A7A55|	$14:FA16 - $14:FA55|	underworld magma glow palette data|	Data|	Aexoden|
|0x0A7AD6 - 0x0A7AE5|	$14:FAD6 - $14:FAE5|	earth sprite oam data|	Data|	Aexoden|
|0x0A7AE6 - 0x0A7AF5|	$14:FAE6 - $14:FAF5|	moon sprite oam data|	Data|	Aexoden|
|0x0A7AF6 - 0x0A7B1D|	$14:FAF6 - $14:FB1D|	big whale altitude data|	Data|	Aexoden|
|0x0A7B1E - 0x0A7B5D|	$14:FB1E - $14:FB5D|	transition window data|	Data|	Aexoden|
|0x0A7BC6 - 0x0A7BD5|	$14:FBC6 - $14:FBD5|	red glowing dungeon palette data 1|	Data|	Aexoden|
|0x0A7BD6 - 0x0A7BE5|	$14:FBD6 - $14:FBE5|	red glowing dungeon palette data 2|	Data|	Aexoden|
|0x0A7BE6 - 0x0A7BF5|	$14:FBE6 - $14:FBF5|	red glowing dungeon palette data 3|	Data|	Aexoden|
|0x0A7BF6 - 0x0A7C05|	$14:FBF6 - $14:FC05|	red glowing dungeon palette data 4|	Data|	Aexoden|
|0x0A7C06 - 0x0A7C15|	$14:FC06 - $14:FC15|	green glowing dungeon palette data 1|	Data|	Aexoden|
|0x0A7C16 - 0x0A7C25|	$14:FC16 - $14:FC25|	green glowing dungeon palette data 2|	Data|	Aexoden|
|0x0A7C26 - 0x0A7C35|	$14:FC26 - $14:FC35|	green glowing dungeon palette data 3|	Data|	Aexoden|
|0x0A7C36 - 0x0A7C45|	$14:FC36 - $14:FC45|	green glowing dungeon palette data 4|	Data|	Aexoden|
|0x0A7C76 - 0x0A7C85|	$14:FC76 - $14:FC85|	ending coronation sprites tile data|	Data|	Aexoden|
|0x0A7C86 - 0x0A7C95|	$14:FC86 - $14:FC95|	ending coronation sprites oam offset data|	Data|	Aexoden|
|0x0A7C96 - 0x0A7CA5|	$14:FC96 - $14:FCA5|	ending coronation sprites x data|	Data|	Aexoden|
|0x0A7CA6 - 0x0A7CB5|	$14:FCA6 - $14:FCB5|	ending coronation sprites y data|	Data|	Aexoden|
|0x0A7CB6 - 0x0A7CC5|	$14:FCB6 - $14:FCC5|	ending coronation sprites flags data|	Data|	Aexoden|
|0x0A7CC6 - 0x0A7CE5|	$14:FCC6 - $14:FCE5|	jumping npc shift data|	Data|	Aexoden|
|0x0A7D00 - 0x0A7D02|	$14:FD00 - $14:FD02|	CODE 14FD00|	Code|	Aexoden|
|0x0A7D03 - 0x0A7D05|	$14:FD03 - $14:FD05|	CODE 14FD03|	Code|	Aexoden|
|0x0A7D0F - 0x0A7D11|	$14:FD0F - $14:FD11|	CODE 14FD0F|	Code|	Aexoden|
|0x0A7D12 - 0x0A7D8F|	$14:FD12 - $14:FD8F|	CODE 14FD12|	Code|	Aexoden|
|0x0A7D90 - 0x0A7DD8|	$14:FD90 - $14:FDD8|	_read joypad|	Code|	Aexoden|
|0x0A7DD9 - 0x0A7E62|	$14:FDD9 - $14:FE62|	CODE 14FDD9|	Code|	Aexoden|
|0x0A7E63 - 0x0A7E63|	$14:FE63 - $14:FE63|	CODE 14FE63|	Code|	Aexoden|
|0x0A7F62 - 0x0A7F9C|	$14:FF62 - $14:FF9C|	CODE 14FF62|	Code|	Aexoden|
|0x0A8000 - 0x0A8001|	$15:8000 - $15:8001|	dungeon trigger offset data|	Data|	Aexoden|
|0x0A9620 - 0x0A9AEE|	$15:9620 - $15:9AEE|	map title data|	Data|	Aexoden|
|0x0A9C84 - 0x0AAFFF|	$15:9C84 - $15:AFFF|	map property data|	Data|	Aexoden|
|0x0AB000 - 0x0AB087|	$15:B000 - $15:B087|	copy 3bpp to vram|	Code|	Aexoden|
|0x0AB088 - 0x0AB103|	$15:B088 - $15:B103|	load tileset tiles|	Code|	Aexoden|
|0x0AB104 - 0x0AB113|	$15:B104 - $15:B113|	tileset bank data|	Data|	Aexoden|
|0x0AB114 - 0x0AB142|	$15:B114 - $15:B142|	clear tilemap vram high|	Code|	Aexoden|
|0x0AB143 - 0x0AB180|	$15:B143 - $15:B180|	_copy 3bpp tileset to vram|	Code|	Aexoden|
|0x0AB181 - 0x0AB1DF|	$15:B181 - $15:B1DF|	load map outdoor tiles|	Code|	Aexoden|
|0x0AB1E0 - 0x0AB2F9|	$15:B1E0 - $15:B2F9|	draw dungeon field sprite player|	Code|	Aexoden|
|0x0AB2FA - 0x0AB30B|	$15:B2FA - $15:B30B|	player field sprite palette index data|	Data|	Aexoden|
|0x0AB30C - 0x0AB3AE|	$15:B30C - $15:B3AE|	draw outdoor field sprite player|	Code|	Aexoden|
|0x0AB3AF - 0x0AB3D7|	$15:B3AF - $15:B3D7|	set oam hi x|	Code|	Aexoden|
|0x0AB3D8 - 0x0AB3DB|	$15:B3D8 - $15:B3DB|	oam hi x bit data|	Data|	Aexoden|
|0x0AB3DC - 0x0AB4B6|	$15:B3DC - $15:B4B6|	draw field sprite yellow chocobo|	Code|	Aexoden|
|0x0AB4B7 - 0x0AB4F4|	$15:B4B7 - $15:B4F4|	_draw zoomed vehicle|	Code|	Aexoden|
|0x0AB4F5 - 0x0AB4F8|	$15:B4F5 - $15:B4F8|	zoomed vehicle oam flags data|	Data|	Aexoden|
|0x0AB4F9 - 0x0AB5EE|	$15:B4F9 - $15:B5EE|	draw field sprite black chocobo|	Code|	Aexoden|
|0x0AB5EF - 0x0AB664|	$15:B5EF - $15:B664|	draw field sprite tanks|	Code|	Aexoden|
|0x0AB665 - 0x0AB669|	$15:B665 - $15:B669|	field sprite tank x coordinate data|	Data|	Aexoden|
|0x0AB66A - 0x0AB66E|	$15:B66A - $15:B66E|	field sprite tank y coordinate data|	Data|	Aexoden|
|0x0AB66F - 0x0AB70E|	$15:B66F - $15:B70E|	draw field sprite ship|	Code|	Aexoden|
|0x0AB70F - 0x0AB815|	$15:B70F - $15:B815|	draw field sprite hovercraft|	Code|	Aexoden|
|0x0AB816 - 0x0AB865|	$15:B816 - $15:B865|	field sprite hovercraft oam data|	Data|	Aexoden|
|0x0AB866 - 0x0AB8C8|	$15:B866 - $15:B8C8|	draw field sprite shadow|	Code|	Aexoden|
|0x0AB8C9 - 0x0AB8DC|	$15:B8C9 - $15:B8DC|	field sprite shadow oam data|	Data|	Aexoden|
|0x0AB8DD - 0x0AB9CB|	$15:B8DD - $15:B9CB|	draw field sprite enterprise|	Code|	Aexoden|
|0x0AB9CC - 0x0ABB13|	$15:B9CC - $15:BB13|	draw field sprite falcon|	Code|	Aexoden|
|0x0ABB14 - 0x0ABB17|	$15:BB14 - $15:BB17|	falcon drill oam offset data|	Data|	Aexoden|
|0x0ABB18 - 0x0ABB37|	$15:BB18 - $15:BB37|	falcon drill oam data|	Data|	Aexoden|
|0x0ABB38 - 0x0ABB38|	$15:BB38 - $15:BB38|	CODE 15BB38|	Code|	Aexoden|
|0x0ABB39 - 0x0ABB69|	$15:BB39 - $15:BB69|	draw big whale shadow|	Code|	Aexoden|
|0x0ABB6A - 0x0ABBE9|	$15:BB6A - $15:BBE9|	big whale shadow oam data|	Data|	Aexoden|
|0x0ABBEA - 0x0ABC1E|	$15:BBEA - $15:BC1E|	_draw zoomed big whale|	Code|	Aexoden|
|0x0ABC1F - 0x0ABC2E|	$15:BC1F - $15:BC2E|	zoomed big whale oam data|	Data|	Aexoden|
|0x0ABC2F - 0x0ABD96|	$15:BC2F - $15:BD96|	draw field sprite big whale|	Code|	Aexoden|
|0x0ABD97 - 0x0ABDB6|	$15:BD97 - $15:BDB6|	field sprite big whale oam coordinate data|	Data|	Aexoden|
|0x0ABDB7 - 0x0ABE36|	$15:BDB7 - $15:BE36|	field sprite big whale oam data|	Data|	Aexoden|
|0x0ABE37 - 0x0ABE46|	$15:BE37 - $15:BE46|	airship animation speed data|	Data|	Aexoden|
|0x0ABE47 - 0x0ABFA7|	$15:BE47 - $15:BFA7|	check coordinates visible|	Code|	Aexoden|
|0x0ABFA8 - 0x0ABFAA|	$15:BFA8 - $15:BFAA|	check coordinates visible negative x data|	Data|	Aexoden|
|0x0ABFAB - 0x0ABFAD|	$15:BFAB - $15:BFAD|	check coordinates visible total x data|	Data|	Aexoden|
|0x0ABFAE - 0x0ABFB0|	$15:BFAE - $15:BFB0|	check coordinates visible negative y data|	Data|	Aexoden|
|0x0ABFB1 - 0x0ABFB3|	$15:BFB1 - $15:BFB3|	check coordinates visible total y data|	Data|	Aexoden|
|0x0ABFB4 - 0x0AC033|	$15:BFB4 - $15:C033|	field sprite vehicle oam data|	Data|	Aexoden|
|0x0AC034 - 0x0AC0B3|	$15:C034 - $15:C0B3|	yellow chocobo oam data|	Data|	Aexoden|
|0x0AC0B4 - 0x0AC0C3|	$15:C0B4 - $15:C0C3|	player field sprite coordinate data|	Data|	Aexoden|
|0x0AC0C4 - 0x0AC103|	$15:C0C4 - $15:C103|	player field sprite oam data|	Data|	Aexoden|
|0x0AC144 - 0x0AC162|	$15:C144 - $15:C162|	copy whirlpool field sprites to vram|	Code|	Aexoden|
|0x0AC163 - 0x0AC1F8|	$15:C163 - $15:C1F8|	configure map hdma|	Code|	Aexoden|
|0x0AC1F9 - 0x0AC225|	$15:C1F9 - $15:C225|	load dungeon palette|	Code|	Aexoden|
|0x0AC226 - 0x0AC23C|	$15:C226 - $15:C23C|	load dialog palettes|	Code|	Aexoden|
|0x0AC23D - 0x0AC23D|	$15:C23D - $15:C23D|	do nothing but return|	Code|	Aexoden|
|0x0AC23E - 0x0AC275|	$15:C23E - $15:C275|	init spell lists|	Code|	Aexoden|
|0x0AC32A - 0x0AC374|	$15:C32A - $15:C374|	format number|	Code|	Aexoden|
|0x0AC375 - 0x0AC384|	$15:C375 - $15:C384|	binary to decimal lo data|	Data|	Aexoden|
|0x0AC385 - 0x0AC394|	$15:C385 - $15:C394|	binary to decimal hi data|	Data|	Aexoden|
|0x0AC395 - 0x0AC3C2|	$15:C395 - $15:C3C2|	math multiply 16bit|	Code|	Aexoden|
|0x0AC3C3 - 0x0AC3DF|	$15:C3C3 - $15:C3DF|	set big whale light color|	Code|	Aexoden|
|0x0AC3E0 - 0x0AC3EF|	$15:C3E0 - $15:C3EF|	big whale light color data|	Data|	Aexoden|
|0x0AC3F0 - 0x0AC41F|	$15:C3F0 - $15:C41F|	set tower of babil flash color|	Code|	Aexoden|
|0x0AC420 - 0x0AC4D2|	$15:C420 - $15:C4D2|	set glowing light colors|	Code|	Aexoden|
|0x0AC4D3 - 0x0AC502|	$15:C4D3 - $15:C502|	set magma glow colors|	Code|	Aexoden|
|0x0AC503 - 0x0AC50A|	$15:C503 - $15:C50A|	underworld magma glow palette index data|	Data|	Aexoden|
|0x0AC50B - 0x0AC5A8|	$15:C50B - $15:C5A8|	set zoom palette|	Code|	Aexoden|
|0x0AC5A9 - 0x0AC5BA|	$15:C5A9 - $15:C5BA|	moon zoom palette data 1|	Data|	Aexoden|
|0x0AC5BB - 0x0AC5CC|	$15:C5BB - $15:C5CC|	moon zoom palette data 2|	Data|	Aexoden|
|0x0AC5CD - 0x0AC5DE|	$15:C5CD - $15:C5DE|	moon zoom palette data 3|	Data|	Aexoden|
|0x0AC5DF - 0x0AC5F0|	$15:C5DF - $15:C5F0|	moon zoom palette data 4|	Data|	Aexoden|
|0x0AC5F1 - 0x0AC602|	$15:C5F1 - $15:C602|	moon zoom palette data 5|	Data|	Aexoden|
|0x0AC603 - 0x0AC614|	$15:C603 - $15:C614|	moon zoom palette data 6|	Data|	Aexoden|
|0x0AC615 - 0x0AC626|	$15:C615 - $15:C626|	moon zoom palette data 7|	Data|	Aexoden|
|0x0AC627 - 0x0AC638|	$15:C627 - $15:C638|	underworld plains zoom palette data 1|	Data|	Aexoden|
|0x0AC639 - 0x0AC64A|	$15:C639 - $15:C64A|	underworld plains zoom palette data 2|	Data|	Aexoden|
|0x0AC64B - 0x0AC65C|	$15:C64B - $15:C65C|	underworld dirt zoom palette data 1|	Data|	Aexoden|
|0x0AC65D - 0x0AC66E|	$15:C65D - $15:C66E|	underworld dirt zoom palette data 2|	Data|	Aexoden|
|0x0AC66F - 0x0AC680|	$15:C66F - $15:C680|	underworld dirt zoom palette data 3|	Data|	Aexoden|
|0x0AC681 - 0x0AC692|	$15:C681 - $15:C692|	underworld plateau zoom palette data 1|	Data|	Aexoden|
|0x0AC693 - 0x0AC6A4|	$15:C693 - $15:C6A4|	underworld plateau zoom palette data 2|	Data|	Aexoden|
|0x0AC6A5 - 0x0AC6B6|	$15:C6A5 - $15:C6B6|	underworld plateau zoom palette data 3|	Data|	Aexoden|
|0x0AC6B7 - 0x0AC6C8|	$15:C6B7 - $15:C6C8|	overworld water zoom palette data 1|	Data|	Aexoden|
|0x0AC6C9 - 0x0AC6DA|	$15:C6C9 - $15:C6DA|	overworld water zoom palette data 2|	Data|	Aexoden|
|0x0AC6DB - 0x0AC6F9|	$15:C6DB - $15:C6F9|	calculate alternate cgram|	Code|	Aexoden|
|0x0AC6FA - 0x0AC7EA|	$15:C6FA - $15:C7EA|	replace overworld plot tiles|	Code|	Aexoden|
|0x0AC7EB - 0x0AC82C|	$15:C7EB - $15:C82C|	copy open door to vram if pending|	Code|	Aexoden|
|0x0AC82D - 0x0AC851|	$15:C82D - $15:C851|	load player field sprite palettes|	Code|	Aexoden|
|0x0AC864 - 0x0AC880|	$15:C864 - $15:C880|	increment field sprite slot|	Code|	Aexoden|
|0x0AC881 - 0x0AC890|	$15:C881 - $15:C890|	get player field sprite offset|	Code|	Aexoden|
|0x0AC891 - 0x0AC8E4|	$15:C891 - $15:C8E4|	copy player field sprite to vram|	Code|	Aexoden|
|0x0AC8E5 - 0x0AC9AF|	$15:C8E5 - $15:C9AF|	init ppu|	Code|	Aexoden|
|0x0AC9B0 - 0x0ACA22|	$15:C9B0 - $15:CA22|	init ram|	Code|	Aexoden|
|0x0ACA64 - 0x0ACA8A|	$15:CA64 - $15:CA8A|	copy cgram to ppu|	Code|	Aexoden|
|0x0ACA8B - 0x0ACAB6|	$15:CA8B - $15:CAB6|	start vram dma|	Code|	Aexoden|
|0x0ACAB7 - 0x0ACAE1|	$15:CAB7 - $15:CAE1|	start fixed vram dma|	Code|	Aexoden|
|0x0ACAE2 - 0x0ACB06|	$15:CAE2 - $15:CB06|	copy oam to ppu|	Code|	Aexoden|
|0x0ACB07 - 0x0ACB54|	$15:CB07 - $15:CB54|	load dungeon animated tiles|	Code|	Aexoden|
|0x0ACB55 - 0x0ACB64|	$15:CB55 - $15:CB64|	dungeon animated tiles index data|	Data|	Aexoden|
|0x0ACB65 - 0x0ACBD2|	$15:CB65 - $15:CBD2|	copy animated tiles to vram|	Code|	Aexoden|
|0x0ADC00 - 0x0AFFFF|	$15:DC00 - $15:FFFF|	tileset airship ship data|	Data|	Aexoden|
|0x0B0000 - 0x0B01FF|$16:8000 - $16:81FF|Overworld Row Pointers (Note 4)|Data|Entroper|
|0x0B0200 - 0x0B03FF|$16:8200 - $16:83FF|Underworld Row Pointers (Note 4)|Data|Entroper|
|0x0B0400 - 0x0B047F|$16:8400 - $16:847F|Lunar Row Pointers (Note 4)|Data|Entroper|
|0x0B0480 - 0x0B447F|$16:8480 - $16:C47F|Overworld Tilemap (Note 4)|Data|Entroper|
|0x0B4480 - 0x0B617F|$16:C480 - $16:E17F|Underworld Tilemap (Note 4)|Data|Entroper|
|0x0B6180 - 0x0B6B7F|$16:E180 - $16:EB7F|Lunar Tilemap (Note 4)|Data|Entroper|
|0x0B6D80 - 0x0B787F|	$16:ED80 - $16:F87F|	battle background section tilemap data|	Data|	Aexoden|
|0x0B7880 - 0x0B7A3F|	$16:F880 - $16:FA3F|	battle background lower tilemap data|	Data|	Aexoden|
|0x0B7B87 - 0x0B7BAB|	$16:FB87 - $16:FBAB|	battle background dialog tiles data|	Data|	Aexoden|
|0x0B7BAC - 0x0B7BDB|	$16:FBAC - $16:FBDB|	DATA 16FBAC|	Data|	Aexoden|
|0x0B7BDC - 0x0B7C0B|	$16:FBDC - $16:FC0B|	DATA 16FBDC|	Data|	Aexoden|
|0x0B7C0C - 0x0B7C23|	$16:FC0C - $16:FC23|	DATA 16FC0C|	Data|	Aexoden|
|0x0B7C24 - 0x0B7C3B|	$16:FC24 - $16:FC3B|	DATA 16FC24|	Data|	Aexoden|
|0x0B7C3C - 0x0B7C3F|	$16:FC3C - $16:FC3F|	battle arrow oam data|	Data|	Aexoden|
|0x0B7C7E - 0x0B7C7E|	$16:FC7E - $16:FC7E|	index to target data|	Data|	Aexoden|
|0x0B7D06 - 0x0B7D0F|	$16:FD06 - $16:FD0F|	DATA 16FD06|	Data|	Aexoden|
|0x0B7D10 - 0x0B7D14|	$16:FD10 - $16:FD14|	DATA 16FD10|	Data|	Aexoden|
|0x0B7D1F - 0x0B7D23|	$16:FD1F - $16:FD23|	DATA 16FD1F|	Data|	Aexoden|
|0x0B7D24 - 0x0B7D28|	$16:FD24 - $16:FD28|	DATA 16FD24|	Data|	Aexoden|
|0x0B7DB4 - 0x0B7DD5|	$16:FDB4 - $16:FDD5|	battle background offset data|	Data|	Aexoden|
|0x0B7F43 - 0x0B7F5A|	$16:FF43 - $16:FF5A|	DATA 16FF43|	Data|	Aexoden|
|0x0B7F7B - 0x0B7F89|	$16:FF7B - $16:FF89|	DATA 16FF7B|	Data|	Aexoden|
|0x0B8000 - 0x0B82FF|	$17:8000 - $17:82FF|	dungeon tilemap offset data|	Data|	Aexoden|
|0x0B8300 - 0x0B85E7|	$17:8300 - $17:85E7|	dungeon tilemap unknown000|	Data|	Aexoden|
|0x0B85E8 - 0x0B877E|	$17:85E8 - $17:877E|	dungeon tilemap unknown001|	Data|	Aexoden|
|0x0B877F - 0x0B8976|	$17:877F - $17:8976|	dungeon tilemap unknown002|	Data|	Aexoden|
|0x0B8977 - 0x0B8C95|	$17:8977 - $17:8C95|	dungeon tilemap unknown003|	Data|	Aexoden|
|0x0B8C96 - 0x0B8F1E|	$17:8C96 - $17:8F1E|	dungeon tilemap unknown004|	Data|	Aexoden|
|0x0B8F1F - 0x0B91AC|	$17:8F1F - $17:91AC|	dungeon tilemap unknown005|	Data|	Aexoden|
|0x0B91AD - 0x0B94B4|	$17:91AD - $17:94B4|	dungeon tilemap unknown006|	Data|	Aexoden|
|0x0B94B5 - 0x0B954E|	$17:94B5 - $17:954E|	dungeon tilemap unknown007|	Data|	Aexoden|
|0x0B954F - 0x0B95B7|	$17:954F - $17:95B7|	dungeon tilemap unknown008|	Data|	Aexoden|
|0x0B95B8 - 0x0B9618|	$17:95B8 - $17:9618|	dungeon tilemap unknown009|	Data|	Aexoden|
|0x0B9619 - 0x0B9689|	$17:9619 - $17:9689|	dungeon tilemap unknown00A|	Data|	Aexoden|
|0x0B968A - 0x0B97CE|	$17:968A - $17:97CE|	dungeon tilemap unknown00B|	Data|	Aexoden|
|0x0B97CF - 0x0B9874|	$17:97CF - $17:9874|	dungeon tilemap unknown00C|	Data|	Aexoden|
|0x0B9875 - 0x0B9912|	$17:9875 - $17:9912|	dungeon tilemap unknown00D|	Data|	Aexoden|
|0x0B9913 - 0x0B998C|	$17:9913 - $17:998C|	dungeon tilemap unknown00E|	Data|	Aexoden|
|0x0B998D - 0x0B9A96|	$17:998D - $17:9A96|	dungeon tilemap unknown00F|	Data|	Aexoden|
|0x0B9A97 - 0x0B9B87|	$17:9A97 - $17:9B87|	dungeon tilemap unknown010|	Data|	Aexoden|
|0x0B9B88 - 0x0B9C27|	$17:9B88 - $17:9C27|	dungeon tilemap unknown011|	Data|	Aexoden|
|0x0B9C28 - 0x0B9CC9|	$17:9C28 - $17:9CC9|	dungeon tilemap unknown012|	Data|	Aexoden|
|0x0B9CCA - 0x0B9D6D|	$17:9CCA - $17:9D6D|	dungeon tilemap unknown013|	Data|	Aexoden|
|0x0B9D6E - 0x0B9DF3|	$17:9D6E - $17:9DF3|	dungeon tilemap unknown014|	Data|	Aexoden|
|0x0B9DF4 - 0x0B9E5D|	$17:9DF4 - $17:9E5D|	dungeon tilemap unknown015|	Data|	Aexoden|
|0x0B9E5E - 0x0B9F2F|	$17:9E5E - $17:9F2F|	dungeon tilemap unknown016|	Data|	Aexoden|
|0x0B9F30 - 0x0B9FCC|	$17:9F30 - $17:9FCC|	dungeon tilemap unknown017|	Data|	Aexoden|
|0x0B9FCD - 0x0BA097|	$17:9FCD - $17:A097|	dungeon tilemap unknown018|	Data|	Aexoden|
|0x0BA098 - 0x0BA13E|	$17:A098 - $17:A13E|	dungeon tilemap unknown019|	Data|	Aexoden|
|0x0BA13F - 0x0BA255|	$17:A13F - $17:A255|	dungeon tilemap unknown01A|	Data|	Aexoden|
|0x0BA256 - 0x0BA2D1|	$17:A256 - $17:A2D1|	dungeon tilemap unknown01C|	Data|	Aexoden|
|0x0BA2D2 - 0x0BA35E|	$17:A2D2 - $17:A35E|	dungeon tilemap unknown01D|	Data|	Aexoden|
|0x0BA35F - 0x0BA3DA|	$17:A35F - $17:A3DA|	dungeon tilemap unknown01E|	Data|	Aexoden|
|0x0BA3DB - 0x0BA43D|	$17:A3DB - $17:A43D|	dungeon tilemap unknown01F|	Data|	Aexoden|
|0x0BA43E - 0x0BA5DA|	$17:A43E - $17:A5DA|	dungeon tilemap unknown020|	Data|	Aexoden|
|0x0BA5DB - 0x0BA78C|	$17:A5DB - $17:A78C|	dungeon tilemap unknown021|	Data|	Aexoden|
|0x0BA78D - 0x0BA796|	$17:A78D - $17:A796|	dungeon tilemap unknown022|	Data|	Aexoden|
|0x0BA797 - 0x0BA7A0|	$17:A797 - $17:A7A0|	dungeon tilemap unknown023|	Data|	Aexoden|
|0x0BA7A1 - 0x0BAA8F|	$17:A7A1 - $17:AA8F|	dungeon tilemap unknown024|	Data|	Aexoden|
|0x0BAA90 - 0x0BAD10|	$17:AA90 - $17:AD10|	dungeon tilemap unknown025|	Data|	Aexoden|
|0x0BAD11 - 0x0BAFD8|	$17:AD11 - $17:AFD8|	dungeon tilemap unknown026|	Data|	Aexoden|
|0x0BAFD9 - 0x0BB311|	$17:AFD9 - $17:B311|	dungeon tilemap unknown027|	Data|	Aexoden|
|0x0BB312 - 0x0BB510|	$17:B312 - $17:B510|	dungeon tilemap unknown028|	Data|	Aexoden|
|0x0BB511 - 0x0BB51A|	$17:B511 - $17:B51A|	dungeon tilemap unknown029|	Data|	Aexoden|
|0x0BB51B - 0x0BB5DF|	$17:B51B - $17:B5DF|	dungeon tilemap unknown02A|	Data|	Aexoden|
|0x0BB5E0 - 0x0BB6AB|	$17:B5E0 - $17:B6AB|	dungeon tilemap unknown02B|	Data|	Aexoden|
|0x0BB6AC - 0x0BB7C6|	$17:B6AC - $17:B7C6|	dungeon tilemap unknown02C|	Data|	Aexoden|
|0x0BB7C7 - 0x0BB81D|	$17:B7C7 - $17:B81D|	dungeon tilemap unknown02D|	Data|	Aexoden|
|0x0BB81E - 0x0BB8D7|	$17:B81E - $17:B8D7|	dungeon tilemap unknown02E|	Data|	Aexoden|
|0x0BB8D8 - 0x0BB90F|	$17:B8D8 - $17:B90F|	dungeon tilemap unknown02F|	Data|	Aexoden|
|0x0BB910 - 0x0BB985|	$17:B910 - $17:B985|	dungeon tilemap unknown030|	Data|	Aexoden|
|0x0BB986 - 0x0BB9E7|	$17:B986 - $17:B9E7|	dungeon tilemap unknown031|	Data|	Aexoden|
|0x0BB9E8 - 0x0BBA40|	$17:B9E8 - $17:BA40|	dungeon tilemap unknown032|	Data|	Aexoden|
|0x0BBA41 - 0x0BBA99|	$17:BA41 - $17:BA99|	dungeon tilemap unknown033|	Data|	Aexoden|
|0x0BBA9A - 0x0BBAF4|	$17:BA9A - $17:BAF4|	dungeon tilemap unknown034|	Data|	Aexoden|
|0x0BBAF5 - 0x0BBB50|	$17:BAF5 - $17:BB50|	dungeon tilemap unknown035|	Data|	Aexoden|
|0x0BBB51 - 0x0BBBAD|	$17:BB51 - $17:BBAD|	dungeon tilemap unknown036|	Data|	Aexoden|
|0x0BBBAE - 0x0BBC0D|	$17:BBAE - $17:BC0D|	dungeon tilemap unknown037|	Data|	Aexoden|
|0x0BBC0E - 0x0BBC5D|	$17:BC0E - $17:BC5D|	dungeon tilemap unknown038|	Data|	Aexoden|
|0x0BBC5E - 0x0BBCCA|	$17:BC5E - $17:BCCA|	dungeon tilemap unknown039|	Data|	Aexoden|
|0x0BBCCB - 0x0BBF34|	$17:BCCB - $17:BF34|	dungeon tilemap unknown03A|	Data|	Aexoden|
|0x0BBF35 - 0x0BC260|	$17:BF35 - $17:C260|	dungeon tilemap unknown03B|	Data|	Aexoden|
|0x0BC261 - 0x0BC30B|	$17:C261 - $17:C30B|	dungeon tilemap unknown03C|	Data|	Aexoden|
|0x0BC30C - 0x0BC3BD|	$17:C30C - $17:C3BD|	dungeon tilemap unknown03D|	Data|	Aexoden|
|0x0BC3BE - 0x0BC4B4|	$17:C3BE - $17:C4B4|	dungeon tilemap unknown03E|	Data|	Aexoden|
|0x0BC4B5 - 0x0BC5B4|	$17:C4B5 - $17:C5B4|	dungeon tilemap unknown03F|	Data|	Aexoden|
|0x0BC5B5 - 0x0BC69C|	$17:C5B5 - $17:C69C|	dungeon tilemap unknown040|	Data|	Aexoden|
|0x0BC69D - 0x0BC7DD|	$17:C69D - $17:C7DD|	dungeon tilemap unknown041|	Data|	Aexoden|
|0x0BC7DE - 0x0BC86D|	$17:C7DE - $17:C86D|	dungeon tilemap unknown042|	Data|	Aexoden|
|0x0BC86E - 0x0BC8E1|	$17:C86E - $17:C8E1|	dungeon tilemap unknown043|	Data|	Aexoden|
|0x0BC8E2 - 0x0BC960|	$17:C8E2 - $17:C960|	dungeon tilemap unknown044|	Data|	Aexoden|
|0x0BC961 - 0x0BCA2F|	$17:C961 - $17:CA2F|	dungeon tilemap unknown047|	Data|	Aexoden|
|0x0BCA30 - 0x0BCAC8|	$17:CA30 - $17:CAC8|	dungeon tilemap unknown048|	Data|	Aexoden|
|0x0BCAC9 - 0x0BCBCB|	$17:CAC9 - $17:CBCB|	dungeon tilemap unknown049|	Data|	Aexoden|
|0x0BCBCC - 0x0BCD4C|	$17:CBCC - $17:CD4C|	dungeon tilemap unknown04A|	Data|	Aexoden|
|0x0BCD4D - 0x0BCDAE|	$17:CD4D - $17:CDAE|	dungeon tilemap unknown04B|	Data|	Aexoden|
|0x0BCDAF - 0x0BCE69|	$17:CDAF - $17:CE69|	dungeon tilemap unknown04C|	Data|	Aexoden|
|0x0BCE6A - 0x0BCED6|	$17:CE6A - $17:CED6|	dungeon tilemap unknown04D|	Data|	Aexoden|
|0x0BCED7 - 0x0BCF44|	$17:CED7 - $17:CF44|	dungeon tilemap unknown04E|	Data|	Aexoden|
|0x0BCF45 - 0x0BCFB1|	$17:CF45 - $17:CFB1|	dungeon tilemap unknown04F|	Data|	Aexoden|
|0x0BCFB2 - 0x0BD01D|	$17:CFB2 - $17:D01D|	dungeon tilemap unknown050|	Data|	Aexoden|
|0x0BD01E - 0x0BD081|	$17:D01E - $17:D081|	dungeon tilemap unknown051|	Data|	Aexoden|
|0x0BD082 - 0x0BD0EF|	$17:D082 - $17:D0EF|	dungeon tilemap unknown052|	Data|	Aexoden|
|0x0BD0F0 - 0x0BD187|	$17:D0F0 - $17:D187|	dungeon tilemap unknown053|	Data|	Aexoden|
|0x0BD188 - 0x0BD201|	$17:D188 - $17:D201|	dungeon tilemap unknown054|	Data|	Aexoden|
|0x0BD202 - 0x0BD300|	$17:D202 - $17:D300|	dungeon tilemap unknown055|	Data|	Aexoden|
|0x0BD301 - 0x0BD3C5|	$17:D301 - $17:D3C5|	dungeon tilemap unknown056|	Data|	Aexoden|
|0x0BD3C6 - 0x0BD456|	$17:D3C6 - $17:D456|	dungeon tilemap unknown058|	Data|	Aexoden|
|0x0BD457 - 0x0BD4AB|	$17:D457 - $17:D4AB|	dungeon tilemap unknown059|	Data|	Aexoden|
|0x0BD4AC - 0x0BD52E|	$17:D4AC - $17:D52E|	dungeon tilemap unknown05A|	Data|	Aexoden|
|0x0BD52F - 0x0BD57B|	$17:D52F - $17:D57B|	dungeon tilemap unknown05B|	Data|	Aexoden|
|0x0BD57C - 0x0BD612|	$17:D57C - $17:D612|	dungeon tilemap unknown05C|	Data|	Aexoden|
|0x0BD613 - 0x0BD669|	$17:D613 - $17:D669|	dungeon tilemap unknown05D|	Data|	Aexoden|
|0x0BD66A - 0x0BD728|	$17:D66A - $17:D728|	dungeon tilemap unknown05E|	Data|	Aexoden|
|0x0BD729 - 0x0BD7A4|	$17:D729 - $17:D7A4|	dungeon tilemap unknown05F|	Data|	Aexoden|
|0x0BD7A5 - 0x0BD84C|	$17:D7A5 - $17:D84C|	dungeon tilemap unknown060|	Data|	Aexoden|
|0x0BD84D - 0x0BD8D2|	$17:D84D - $17:D8D2|	dungeon tilemap unknown061|	Data|	Aexoden|
|0x0BD8D3 - 0x0BD94A|	$17:D8D3 - $17:D94A|	dungeon tilemap unknown062|	Data|	Aexoden|
|0x0BD94B - 0x0BD9D4|	$17:D94B - $17:D9D4|	dungeon tilemap unknown063|	Data|	Aexoden|
|0x0BD9D5 - 0x0BDA4D|	$17:D9D5 - $17:DA4D|	dungeon tilemap unknown064|	Data|	Aexoden|
|0x0BDA4E - 0x0BDAFD|	$17:DA4E - $17:DAFD|	dungeon tilemap unknown065|	Data|	Aexoden|
|0x0BDAFE - 0x0BDB59|	$17:DAFE - $17:DB59|	dungeon tilemap unknown066|	Data|	Aexoden|
|0x0BDB5A - 0x0BDB63|	$17:DB5A - $17:DB63|	dungeon tilemap unknown06A|	Data|	Aexoden|
|0x0BDB64 - 0x0BDB6D|	$17:DB64 - $17:DB6D|	dungeon tilemap unknown06B|	Data|	Aexoden|
|0x0BDB6E - 0x0BDEAA|	$17:DB6E - $17:DEAA|	dungeon tilemap unknown06C|	Data|	Aexoden|
|0x0BDEAB - 0x0BDED0|	$17:DEAB - $17:DED0|	dungeon tilemap unknown06D|	Data|	Aexoden|
|0x0BDED1 - 0x0BE1B4|	$17:DED1 - $17:E1B4|	dungeon tilemap unknown06E|	Data|	Aexoden|
|0x0BE1B5 - 0x0BE50E|	$17:E1B5 - $17:E50E|	dungeon tilemap unknown06F|	Data|	Aexoden|
|0x0BE50F - 0x0BE861|	$17:E50F - $17:E861|	dungeon tilemap unknown070|	Data|	Aexoden|
|0x0BE862 - 0x0BEB33|	$17:E862 - $17:EB33|	dungeon tilemap unknown071|	Data|	Aexoden|
|0x0BEB34 - 0x0BED68|	$17:EB34 - $17:ED68|	dungeon tilemap unknown072|	Data|	Aexoden|
|0x0BED69 - 0x0BF00D|	$17:ED69 - $17:F00D|	dungeon tilemap unknown073|	Data|	Aexoden|
|0x0BF00E - 0x0BF121|	$17:F00E - $17:F121|	dungeon tilemap unknown074|	Data|	Aexoden|
|0x0BF122 - 0x0BF3D9|	$17:F122 - $17:F3D9|	dungeon tilemap unknown075|	Data|	Aexoden|
|0x0BF3DA - 0x0BF738|	$17:F3DA - $17:F738|	dungeon tilemap unknown076|	Data|	Aexoden|
|0x0BF739 - 0x0BFA17|	$17:F739 - $17:FA17|	dungeon tilemap unknown077|	Data|	Aexoden|
|0x0BFA18 - 0x0BFD09|	$17:FA18 - $17:FD09|	dungeon tilemap unknown078|	Data|	Aexoden|
|0x0BFD0A - 0x0BFFCE|	$17:FD0A - $17:FFCE|	dungeon tilemap unknown079|	Data|	Aexoden|
|0x0BFFCF - 0x0BFFD6|	$17:FFCF - $17:FFD6|	dungeon tilemap unknown07A|	Data|	Aexoden|
|0x0C004F - 0x0C00DD|	$18:804F - $18:80DD|	dungeon tilemap unknown07B|	Data|	Aexoden|
|0x0C00DE - 0x0C00E7|	$18:80DE - $18:80E7|	dungeon tilemap unknown07C|	Data|	Aexoden|
|0x0C00E8 - 0x0C00F1|	$18:80E8 - $18:80F1|	dungeon tilemap unknown07D|	Data|	Aexoden|
|0x0C00F2 - 0x0C035C|	$18:80F2 - $18:835C|	dungeon tilemap unknown07E|	Data|	Aexoden|
|0x0C035D - 0x0C0583|	$18:835D - $18:8583|	dungeon tilemap unknown07F|	Data|	Aexoden|
|0x0C0584 - 0x0C07E6|	$18:8584 - $18:87E6|	dungeon tilemap unknown080|	Data|	Aexoden|
|0x0C07E7 - 0x0C0A21|	$18:87E7 - $18:8A21|	dungeon tilemap unknown081|	Data|	Aexoden|
|0x0C0A22 - 0x0C0D3F|	$18:8A22 - $18:8D3F|	dungeon tilemap unknown082|	Data|	Aexoden|
|0x0C0D40 - 0x0C0DA8|	$18:8D40 - $18:8DA8|	dungeon tilemap unknown083|	Data|	Aexoden|
|0x0C0DA9 - 0x0C100A|	$18:8DA9 - $18:900A|	dungeon tilemap unknown084|	Data|	Aexoden|
|0x0C100B - 0x0C121B|	$18:900B - $18:921B|	dungeon tilemap unknown085|	Data|	Aexoden|
|0x0C121C - 0x0C1500|	$18:921C - $18:9500|	dungeon tilemap unknown086|	Data|	Aexoden|
|0x0C1501 - 0x0C1739|	$18:9501 - $18:9739|	dungeon tilemap unknown087|	Data|	Aexoden|
|0x0C173A - 0x0C1805|	$18:973A - $18:9805|	dungeon tilemap unknown088|	Data|	Aexoden|
|0x0C1806 - 0x0C186B|	$18:9806 - $18:986B|	dungeon tilemap unknown089|	Data|	Aexoden|
|0x0C186C - 0x0C199F|	$18:986C - $18:999F|	dungeon tilemap unknown08A|	Data|	Aexoden|
|0x0C19A0 - 0x0C1ABA|	$18:99A0 - $18:9ABA|	dungeon tilemap unknown08B|	Data|	Aexoden|
|0x0C1ABB - 0x0C1D43|	$18:9ABB - $18:9D43|	dungeon tilemap unknown08C|	Data|	Aexoden|
|0x0C1D44 - 0x0C2033|	$18:9D44 - $18:A033|	dungeon tilemap unknown08D|	Data|	Aexoden|
|0x0C2034 - 0x0C20E2|	$18:A034 - $18:A0E2|	dungeon tilemap unknown08E|	Data|	Aexoden|
|0x0C20E3 - 0x0C2430|	$18:A0E3 - $18:A430|	dungeon tilemap unknown08F|	Data|	Aexoden|
|0x0C2431 - 0x0C24C3|	$18:A431 - $18:A4C3|	dungeon tilemap unknown090|	Data|	Aexoden|
|0x0C24C4 - 0x0C2587|	$18:A4C4 - $18:A587|	dungeon tilemap unknown091|	Data|	Aexoden|
|0x0C2588 - 0x0C262D|	$18:A588 - $18:A62D|	dungeon tilemap unknown092|	Data|	Aexoden|
|0x0C262E - 0x0C28B4|	$18:A62E - $18:A8B4|	dungeon tilemap unknown093|	Data|	Aexoden|
|0x0C28B5 - 0x0C28BE|	$18:A8B5 - $18:A8BE|	dungeon tilemap unknown095|	Data|	Aexoden|
|0x0C28BF - 0x0C28DF|	$18:A8BF - $18:A8DF|	dungeon tilemap unknown096|	Data|	Aexoden|
|0x0C28E0 - 0x0C2971|	$18:A8E0 - $18:A971|	dungeon tilemap unknown097|	Data|	Aexoden|
|0x0C2972 - 0x0C2C0A|	$18:A972 - $18:AC0A|	dungeon tilemap unknown098|	Data|	Aexoden|
|0x0C2C0B - 0x0C2EAC|	$18:AC0B - $18:AEAC|	dungeon tilemap unknown099|	Data|	Aexoden|
|0x0C2EAD - 0x0C314F|	$18:AEAD - $18:B14F|	dungeon tilemap unknown09A|	Data|	Aexoden|
|0x0C3150 - 0x0C3159|	$18:B150 - $18:B159|	dungeon tilemap unknown09B|	Data|	Aexoden|
|0x0C315A - 0x0C3405|	$18:B15A - $18:B405|	dungeon tilemap unknown09C|	Data|	Aexoden|
|0x0C3406 - 0x0C3660|	$18:B406 - $18:B660|	dungeon tilemap unknown09D|	Data|	Aexoden|
|0x0C3661 - 0x0C37A8|	$18:B661 - $18:B7A8|	dungeon tilemap unknown09E|	Data|	Aexoden|
|0x0C37A9 - 0x0C38FE|	$18:B7A9 - $18:B8FE|	dungeon tilemap unknown09F|	Data|	Aexoden|
|0x0C38FF - 0x0C3A28|	$18:B8FF - $18:BA28|	dungeon tilemap unknown0A0|	Data|	Aexoden|
|0x0C3A29 - 0x0C3A82|	$18:BA29 - $18:BA82|	dungeon tilemap unknown0A6|	Data|	Aexoden|
|0x0C3A83 - 0x0C3CEE|	$18:BA83 - $18:BCEE|	dungeon tilemap unknown0A7|	Data|	Aexoden|
|0x0C3CEF - 0x0C3F73|	$18:BCEF - $18:BF73|	dungeon tilemap unknown0A8|	Data|	Aexoden|
|0x0C3F74 - 0x0C41F4|	$18:BF74 - $18:C1F4|	dungeon tilemap unknown0A9|	Data|	Aexoden|
|0x0C41F5 - 0x0C4446|	$18:C1F5 - $18:C446|	dungeon tilemap unknown0AA|	Data|	Aexoden|
|0x0C4447 - 0x0C461F|	$18:C447 - $18:C61F|	dungeon tilemap unknown0AB|	Data|	Aexoden|
|0x0C4620 - 0x0C4868|	$18:C620 - $18:C868|	dungeon tilemap unknown0AC|	Data|	Aexoden|
|0x0C4869 - 0x0C4872|	$18:C869 - $18:C872|	dungeon tilemap unknown0AD|	Data|	Aexoden|
|0x0C4873 - 0x0C49DD|	$18:C873 - $18:C9DD|	dungeon tilemap unknown0AE|	Data|	Aexoden|
|0x0C49DE - 0x0C49E7|	$18:C9DE - $18:C9E7|	dungeon tilemap unknown0AF|	Data|	Aexoden|
|0x0C49E8 - 0x0C4A44|	$18:C9E8 - $18:CA44|	dungeon tilemap unknown0B0|	Data|	Aexoden|
|0x0C4A45 - 0x0C4B2F|	$18:CA45 - $18:CB2F|	dungeon tilemap unknown0B1|	Data|	Aexoden|
|0x0C4B30 - 0x0C4C10|	$18:CB30 - $18:CC10|	dungeon tilemap unknown0B2|	Data|	Aexoden|
|0x0C4C11 - 0x0C4DE9|	$18:CC11 - $18:CDE9|	dungeon tilemap unknown0B5|	Data|	Aexoden|
|0x0C4DEA - 0x0C4EAE|	$18:CDEA - $18:CEAE|	dungeon tilemap unknown0B6|	Data|	Aexoden|
|0x0C4EAF - 0x0C51B4|	$18:CEAF - $18:D1B4|	dungeon tilemap unknown0B7|	Data|	Aexoden|
|0x0C51B5 - 0x0C53F8|	$18:D1B5 - $18:D3F8|	dungeon tilemap unknown0B9|	Data|	Aexoden|
|0x0C53F9 - 0x0C56A0|	$18:D3F9 - $18:D6A0|	dungeon tilemap unknown0BA|	Data|	Aexoden|
|0x0C56A1 - 0x0C5879|	$18:D6A1 - $18:D879|	dungeon tilemap unknown0BC|	Data|	Aexoden|
|0x0C587A - 0x0C59EA|	$18:D87A - $18:D9EA|	dungeon tilemap unknown0BD|	Data|	Aexoden|
|0x0C59EB - 0x0C5BED|	$18:D9EB - $18:DBED|	dungeon tilemap unknown0BE|	Data|	Aexoden|
|0x0C5BEE - 0x0C5CDE|	$18:DBEE - $18:DCDE|	dungeon tilemap unknown0C0|	Data|	Aexoden|
|0x0C5CDF - 0x0C5E0E|	$18:DCDF - $18:DE0E|	dungeon tilemap unknown0C1|	Data|	Aexoden|
|0x0C5E0F - 0x0C5E18|	$18:DE0F - $18:DE18|	dungeon tilemap unknown0C2|	Data|	Aexoden|
|0x0C5E19 - 0x0C5F0B|	$18:DE19 - $18:DF0B|	dungeon tilemap unknown0C3|	Data|	Aexoden|
|0x0C5F0C - 0x0C60EB|	$18:DF0C - $18:E0EB|	dungeon tilemap unknown0C4|	Data|	Aexoden|
|0x0C60EC - 0x0C61DC|	$18:E0EC - $18:E1DC|	dungeon tilemap unknown0C5|	Data|	Aexoden|
|0x0C61DD - 0x0C62E0|	$18:E1DD - $18:E2E0|	dungeon tilemap unknown0C6|	Data|	Aexoden|
|0x0C62E1 - 0x0C6582|	$18:E2E1 - $18:E582|	dungeon tilemap unknown0C7|	Data|	Aexoden|
|0x0C6583 - 0x0C66C0|	$18:E583 - $18:E6C0|	dungeon tilemap unknown0C8|	Data|	Aexoden|
|0x0C66C1 - 0x0C6965|	$18:E6C1 - $18:E965|	dungeon tilemap unknown0C9|	Data|	Aexoden|
|0x0C6966 - 0x0C6BFB|	$18:E966 - $18:EBFB|	dungeon tilemap unknown0CA|	Data|	Aexoden|
|0x0C6BFC - 0x0C6CC2|	$18:EBFC - $18:ECC2|	dungeon tilemap unknown0CB|	Data|	Aexoden|
|0x0C6CC3 - 0x0C6D4B|	$18:ECC3 - $18:ED4B|	dungeon tilemap unknown0CC|	Data|	Aexoden|
|0x0C6D4C - 0x0C6DE5|	$18:ED4C - $18:EDE5|	dungeon tilemap unknown0CE|	Data|	Aexoden|
|0x0C6DE6 - 0x0C6E6B|	$18:EDE6 - $18:EE6B|	dungeon tilemap unknown0CF|	Data|	Aexoden|
|0x0C6E6C - 0x0C6F31|	$18:EE6C - $18:EF31|	dungeon tilemap unknown0D0|	Data|	Aexoden|
|0x0C6F32 - 0x0C6F3B|	$18:EF32 - $18:EF3B|	dungeon tilemap unknown0D6|	Data|	Aexoden|
|0x0C6F3C - 0x0C6FE7|	$18:EF3C - $18:EFE7|	dungeon tilemap unknown0DB|	Data|	Aexoden|
|0x0C6FE8 - 0x0C7051|	$18:EFE8 - $18:F051|	dungeon tilemap unknown0DC|	Data|	Aexoden|
|0x0C7052 - 0x0C7108|	$18:F052 - $18:F108|	dungeon tilemap unknown0DE|	Data|	Aexoden|
|0x0C7109 - 0x0C712D|	$18:F109 - $18:F12D|	dungeon tilemap unknown0DF|	Data|	Aexoden|
|0x0C712E - 0x0C71C6|	$18:F12E - $18:F1C6|	dungeon tilemap unknown100|	Data|	Aexoden|
|0x0C71C7 - 0x0C73DD|	$18:F1C7 - $18:F3DD|	dungeon tilemap unknown101|	Data|	Aexoden|
|0x0C73DE - 0x0C74B6|	$18:F3DE - $18:F4B6|	dungeon tilemap unknown102|	Data|	Aexoden|
|0x0C74B7 - 0x0C7525|	$18:F4B7 - $18:F525|	dungeon tilemap unknown103|	Data|	Aexoden|
|0x0C7526 - 0x0C75E7|	$18:F526 - $18:F5E7|	dungeon tilemap unknown104|	Data|	Aexoden|
|0x0C75E8 - 0x0C7706|	$18:F5E8 - $18:F706|	dungeon tilemap unknown105|	Data|	Aexoden|
|0x0C7707 - 0x0C7780|	$18:F707 - $18:F780|	dungeon tilemap unknown106|	Data|	Aexoden|
|0x0C7781 - 0x0C7A8C|	$18:F781 - $18:FA8C|	dungeon tilemap unknown107|	Data|	Aexoden|
|0x0C7A8D - 0x0C7B87|	$18:FA8D - $18:FB87|	dungeon tilemap unknown108|	Data|	Aexoden|
|0x0C7B88 - 0x0C7C90|	$18:FB88 - $18:FC90|	dungeon tilemap unknown109|	Data|	Aexoden|
|0x0C7C91 - 0x0C7D32|	$18:FC91 - $18:FD32|	dungeon tilemap unknown10A|	Data|	Aexoden|
|0x0C7D33 - 0x0C7EA3|	$18:FD33 - $18:FEA3|	dungeon tilemap unknown10B|	Data|	Aexoden|
|0x0C7EA4 - 0x0C7EAD|	$18:FEA4 - $18:FEAD|	dungeon tilemap unknown10C|	Data|	Aexoden|
|0x0C7EAE - 0x0C7FC9|	$18:FEAE - $18:FFC9|	dungeon tilemap unknown10D|	Data|	Aexoden|
|0x0C7FCA - 0x0C7FD1|	$18:FFCA - $18:FFD1|	dungeon tilemap unknown10E|	Data|	Aexoden|
|0x0C808B - 0x0C8185|	$19:808B - $19:8185|	dungeon tilemap unknown10F|	Data|	Aexoden|
|0x0C8186 - 0x0C8233|	$19:8186 - $19:8233|	dungeon tilemap unknown110|	Data|	Aexoden|
|0x0C8234 - 0x0C82F4|	$19:8234 - $19:82F4|	dungeon tilemap unknown111|	Data|	Aexoden|
|0x0C82F5 - 0x0C8363|	$19:82F5 - $19:8363|	dungeon tilemap unknown112|	Data|	Aexoden|
|0x0C8364 - 0x0C8410|	$19:8364 - $19:8410|	dungeon tilemap unknown113|	Data|	Aexoden|
|0x0C8411 - 0x0C848E|	$19:8411 - $19:848E|	dungeon tilemap unknown114|	Data|	Aexoden|
|0x0C848F - 0x0C84E0|	$19:848F - $19:84E0|	dungeon tilemap unknown115|	Data|	Aexoden|
|0x0C84E1 - 0x0C8582|	$19:84E1 - $19:8582|	dungeon tilemap unknown119|	Data|	Aexoden|
|0x0C8583 - 0x0C8623|	$19:8583 - $19:8623|	dungeon tilemap unknown11A|	Data|	Aexoden|
|0x0C8624 - 0x0C874B|	$19:8624 - $19:874B|	dungeon tilemap unknown11B|	Data|	Aexoden|
|0x0C874C - 0x0C8755|	$19:874C - $19:8755|	dungeon tilemap unknown11C|	Data|	Aexoden|
|0x0C8756 - 0x0C87F2|	$19:8756 - $19:87F2|	dungeon tilemap unknown120|	Data|	Aexoden|
|0x0C87F3 - 0x0C8B15|	$19:87F3 - $19:8B15|	dungeon tilemap unknown121|	Data|	Aexoden|
|0x0C8B16 - 0x0C8DEC|	$19:8B16 - $19:8DEC|	dungeon tilemap unknown122|	Data|	Aexoden|
|0x0C8DED - 0x0C9104|	$19:8DED - $19:9104|	dungeon tilemap unknown123|	Data|	Aexoden|
|0x0C9105 - 0x0C9364|	$19:9105 - $19:9364|	dungeon tilemap unknown124|	Data|	Aexoden|
|0x0C9365 - 0x0C9613|	$19:9365 - $19:9613|	dungeon tilemap unknown125|	Data|	Aexoden|
|0x0C9614 - 0x0C9852|	$19:9614 - $19:9852|	dungeon tilemap unknown126|	Data|	Aexoden|
|0x0C9853 - 0x0C9B5C|	$19:9853 - $19:9B5C|	dungeon tilemap unknown127|	Data|	Aexoden|
|0x0C9B5D - 0x0C9DF8|	$19:9B5D - $19:9DF8|	dungeon tilemap unknown128|	Data|	Aexoden|
|0x0C9DF9 - 0x0C9F61|	$19:9DF9 - $19:9F61|	dungeon tilemap unknown12C|	Data|	Aexoden|
|0x0C9F62 - 0x0CA016|	$19:9F62 - $19:A016|	dungeon tilemap unknown12D|	Data|	Aexoden|
|0x0CA017 - 0x0CA08A|	$19:A017 - $19:A08A|	dungeon tilemap unknown12E|	Data|	Aexoden|
|0x0CA08B - 0x0CA094|	$19:A08B - $19:A094|	dungeon tilemap unknown130|	Data|	Aexoden|
|0x0CA095 - 0x0CA153|	$19:A095 - $19:A153|	dungeon tilemap unknown131|	Data|	Aexoden|
|0x0CA154 - 0x0CA1B6|	$19:A154 - $19:A1B6|	dungeon tilemap unknown132|	Data|	Aexoden|
|0x0CA1B7 - 0x0CA253|	$19:A1B7 - $19:A253|	dungeon tilemap unknown133|	Data|	Aexoden|
|0x0CA254 - 0x0CA25D|	$19:A254 - $19:A25D|	dungeon tilemap unknown134|	Data|	Aexoden|
|0x0CA25E - 0x0CA267|	$19:A25E - $19:A267|	dungeon tilemap unknown135|	Data|	Aexoden|
|0x0CA268 - 0x0CA446|	$19:A268 - $19:A446|	dungeon tilemap unknown136|	Data|	Aexoden|
|0x0CA447 - 0x0CA600|	$19:A447 - $19:A600|	dungeon tilemap unknown137|	Data|	Aexoden|
|0x0CA601 - 0x0CA888|	$19:A601 - $19:A888|	dungeon tilemap unknown138|	Data|	Aexoden|
|0x0CA889 - 0x0CA892|	$19:A889 - $19:A892|	dungeon tilemap unknown139|	Data|	Aexoden|
|0x0CA893 - 0x0CA9F8|	$19:A893 - $19:A9F8|	dungeon tilemap unknown13A|	Data|	Aexoden|
|0x0CA9F9 - 0x0CAA88|	$19:A9F9 - $19:AA88|	dungeon tilemap unknown13B|	Data|	Aexoden|
|0x0CAA89 - 0x0CACAA|	$19:AA89 - $19:ACAA|	dungeon tilemap unknown13C|	Data|	Aexoden|
|0x0CACAB - 0x0CAD4A|	$19:ACAB - $19:AD4A|	dungeon tilemap unknown13D|	Data|	Aexoden|
|0x0CAD4B - 0x0CADDB|	$19:AD4B - $19:ADDB|	dungeon tilemap unknown13E|	Data|	Aexoden|
|0x0CADDC - 0x0CAE52|	$19:ADDC - $19:AE52|	dungeon tilemap unknown13F|	Data|	Aexoden|
|0x0CAE53 - 0x0CAEB1|	$19:AE53 - $19:AEB1|	dungeon tilemap unknown140|	Data|	Aexoden|
|0x0CAEB2 - 0x0CAF43|	$19:AEB2 - $19:AF43|	dungeon tilemap unknown141|	Data|	Aexoden|
|0x0CAF44 - 0x0CAFB5|	$19:AF44 - $19:AFB5|	dungeon tilemap unknown142|	Data|	Aexoden|
|0x0CAFB6 - 0x0CB087|	$19:AFB6 - $19:B087|	dungeon tilemap unknown143|	Data|	Aexoden|
|0x0CB088 - 0x0CB0F8|	$19:B088 - $19:B0F8|	dungeon tilemap unknown144|	Data|	Aexoden|
|0x0CB0F9 - 0x0CB385|	$19:B0F9 - $19:B385|	dungeon tilemap unknown145|	Data|	Aexoden|
|0x0CB386 - 0x0CB624|	$19:B386 - $19:B624|	dungeon tilemap unknown146|	Data|	Aexoden|
|0x0CB625 - 0x0CB8D7|	$19:B625 - $19:B8D7|	dungeon tilemap unknown147|	Data|	Aexoden|
|0x0CB8D8 - 0x0CB959|	$19:B8D8 - $19:B959|	dungeon tilemap unknown148|	Data|	Aexoden|
|0x0CB95A - 0x0CBA26|	$19:B95A - $19:BA26|	dungeon tilemap unknown149|	Data|	Aexoden|
|0x0CBA27 - 0x0CBCF0|	$19:BA27 - $19:BCF0|	dungeon tilemap unknown14A|	Data|	Aexoden|
|0x0CBCF1 - 0x0CBDB8|	$19:BCF1 - $19:BDB8|	dungeon tilemap unknown14B|	Data|	Aexoden|
|0x0CBDB9 - 0x0CBE97|	$19:BDB9 - $19:BE97|	dungeon tilemap unknown14C|	Data|	Aexoden|
|0x0CBE98 - 0x0CC1A7|	$19:BE98 - $19:C1A7|	dungeon tilemap unknown14D|	Data|	Aexoden|
|0x0CC1A8 - 0x0CC242|	$19:C1A8 - $19:C242|	dungeon tilemap unknown14E|	Data|	Aexoden|
|0x0CC243 - 0x0CC31F|	$19:C243 - $19:C31F|	dungeon tilemap unknown14F|	Data|	Aexoden|
|0x0CC320 - 0x0CC3A7|	$19:C320 - $19:C3A7|	dungeon tilemap unknown150|	Data|	Aexoden|
|0x0CC3A8 - 0x0CC469|	$19:C3A8 - $19:C469|	dungeon tilemap unknown151|	Data|	Aexoden|
|0x0CC46A - 0x0CC709|	$19:C46A - $19:C709|	dungeon tilemap unknown152|	Data|	Aexoden|
|0x0CC70A - 0x0CC7B6|	$19:C70A - $19:C7B6|	dungeon tilemap unknown153|	Data|	Aexoden|
|0x0CC7B7 - 0x0CC85C|	$19:C7B7 - $19:C85C|	dungeon tilemap unknown154|	Data|	Aexoden|
|0x0CC85D - 0x0CCA03|	$19:C85D - $19:CA03|	dungeon tilemap unknown155|	Data|	Aexoden|
|0x0CCA04 - 0x0CCAD6|	$19:CA04 - $19:CAD6|	dungeon tilemap unknown156|	Data|	Aexoden|
|0x0CCAD7 - 0x0CCC32|	$19:CAD7 - $19:CC32|	dungeon tilemap unknown157|	Data|	Aexoden|
|0x0CCC33 - 0x0CCCE7|	$19:CC33 - $19:CCE7|	dungeon tilemap unknown158|	Data|	Aexoden|
|0x0CCCE8 - 0x0CCCF1|	$19:CCE8 - $19:CCF1|	dungeon tilemap unknown159|	Data|	Aexoden|
|0x0CCCF2 - 0x0CCEF6|	$19:CCF2 - $19:CEF6|	dungeon tilemap unknown15A|	Data|	Aexoden|
|0x0CCEF7 - 0x0CD117|	$19:CEF7 - $19:D117|	dungeon tilemap unknown15B|	Data|	Aexoden|
|0x0CD118 - 0x0CD2FD|	$19:D118 - $19:D2FD|	dungeon tilemap unknown15C|	Data|	Aexoden|
|0x0CD2FE - 0x0CD572|	$19:D2FE - $19:D572|	dungeon tilemap unknown160|	Data|	Aexoden|
|0x0CD573 - 0x0CD7A5|	$19:D573 - $19:D7A5|	dungeon tilemap unknown161|	Data|	Aexoden|
|0x0CD7A6 - 0x0CD7AF|	$19:D7A6 - $19:D7AF|	dungeon tilemap unknown162|	Data|	Aexoden|
|0x0CD7B0 - 0x0CD906|	$19:D7B0 - $19:D906|	dungeon tilemap unknown163|	Data|	Aexoden|
|0x0CD907 - 0x0CD9C3|	$19:D907 - $19:D9C3|	dungeon tilemap unknown164|	Data|	Aexoden|
|0x0CD9C4 - 0x0CDB00|	$19:D9C4 - $19:DB00|	dungeon tilemap unknown165|	Data|	Aexoden|
|0x0CDB01 - 0x0CDB0A|	$19:DB01 - $19:DB0A|	dungeon tilemap unknown166|	Data|	Aexoden|
|0x0CDB0B - 0x0CDDA5|	$19:DB0B - $19:DDA5|	dungeon tilemap unknown167|	Data|	Aexoden|
|0x0CDDA6 - 0x0CE077|	$19:DDA6 - $19:E077|	dungeon tilemap unknown168|	Data|	Aexoden|
|0x0CE078 - 0x0CE337|	$19:E078 - $19:E337|	dungeon tilemap unknown169|	Data|	Aexoden|
|0x0CE338 - 0x0CE61F|	$19:E338 - $19:E61F|	dungeon tilemap unknown16A|	Data|	Aexoden|
|0x0CE620 - 0x0CE975|	$19:E620 - $19:E975|	dungeon tilemap unknown16B|	Data|	Aexoden|
|0x0CE976 - 0x0CEC67|	$19:E976 - $19:EC67|	dungeon tilemap unknown16C|	Data|	Aexoden|
|0x0CEC68 - 0x0CEE31|	$19:EC68 - $19:EE31|	dungeon tilemap unknown16D|	Data|	Aexoden|
|0x0CEE32 - 0x0CEF70|	$19:EE32 - $19:EF70|	dungeon tilemap unknown16E|	Data|	Aexoden|
|0x0CEF71 - 0x0CF0E0|	$19:EF71 - $19:F0E0|	dungeon tilemap unknown16F|	Data|	Aexoden|
|0x0CF0E1 - 0x0CF22E|	$19:F0E1 - $19:F22E|	dungeon tilemap unknown170|	Data|	Aexoden|
|0x0CF22F - 0x0CF3F5|	$19:F22F - $19:F3F5|	dungeon tilemap unknown171|	Data|	Aexoden|
|0x0CF3F6 - 0x0CF54C|	$19:F3F6 - $19:F54C|	dungeon tilemap unknown172|	Data|	Aexoden|
|0x0CF54D - 0x0CF5A3|	$19:F54D - $19:F5A3|	dungeon tilemap unknown173|	Data|	Aexoden|
|0x0CF5A4 - 0x0CF727|	$19:F5A4 - $19:F727|	dungeon tilemap unknown174|	Data|	Aexoden|
|0x0CF728 - 0x0CF893|	$19:F728 - $19:F893|	dungeon tilemap unknown175|	Data|	Aexoden|
|0x0CF894 - 0x0CF94C|	$19:F894 - $19:F94C|	dungeon tilemap unknown176|	Data|	Aexoden|
|0x0CF94D - 0x0CF9AC|	$19:F94D - $19:F9AC|	dungeon tilemap unknown177|	Data|	Aexoden|
|0x0CF9AD - 0x0CFA16|	$19:F9AD - $19:FA16|	dungeon tilemap unknown178|	Data|	Aexoden|
|0x0CFA17 - 0x0CFAC7|	$19:FA17 - $19:FAC7|	dungeon tilemap unknown179|	Data|	Aexoden|
|0x0CFAC8 - 0x0CFB2B|	$19:FAC8 - $19:FB2B|	dungeon tilemap unknown17A|	Data|	Aexoden|
|0x0CFB2C - 0x0CFBAB|	$19:FB2C - $19:FBAB|	dungeon tilemap unknown17B|	Data|	Aexoden|
|0x0CFBAC - 0x0CFC0F|	$19:FBAC - $19:FC0F|	dungeon tilemap unknown17C|	Data|	Aexoden|
|0x0CFC10 - 0x0CFC17|	$19:FC10 - $19:FC17|	dungeon tilemap unknown17D|	Data|	Aexoden|
|0x0CFE60 - 0x0CFFFF|$19:FE60 - $19:FFFF|World map triggers (Note 1)|Data|Yousei|
|0x0D8000 - 0x0DB2FF|	$1B:8000 - $1B:B2FF|	field sprite player data|	Data|	Aexoden|
|0x0DB300 - 0x0DC67F|	$1B:B300 - $1B:C67F|	field sprite moving npc data|	Data|	Aexoden|
|0x0DC680 - 0x0DC7FF|	$1B:C680 - $1B:C7FF|	field sprite chocobo data|	Data|	Aexoden|
|0x0DC800 - 0x0DE17F|	$1B:C800 - $1B:E17F|	field sprite monk data|	Data|	Aexoden|
|0x0DE180 - 0x0DF1FF|	$1B:E180 - $1B:F1FF|	field sprite standing npc data|	Data|	Aexoden|
|0x0DF200 - 0x0DF200|	$1B:F200 - $1B:F200|	field sprite static npc data|	Data|	Aexoden|
|0x0E0000 - 0x0E1DFF|	$1C:8000 - $1C:9DFF|	field sprite data|	Data|	Aexoden|
|0x0E1E00 - 0x0E20FF|	$1C:9E00 - $1C:A0FF|	field sprite whirlpool data|	Data|	Aexoden|
|0x0E2100 - 0x0E26FF|	$1C:A100 - $1C:A6FF|	field sprite miscellaneous data|	Data|	Aexoden|
|0x0E2800 - 0x0E2BBF|	$1C:A800 - $1C:ABBF|	tileset battle background grassland data|	Data|	Aexoden|
|0x0E2BC0 - 0x0E2F07|	$1C:ABC0 - $1C:AF07|	tileset battle background forest data|	Data|	Aexoden|
|0x0E2F08 - 0x0E324F|	$1C:AF08 - $1C:B24F|	tileset battle background mountain data|	Data|	Aexoden|
|0x0E3250 - 0x0E351F|	$1C:B250 - $1C:B51F|	tileset battle background town castle data|	Data|	Aexoden|
|0x0E3520 - 0x0E387F|	$1C:B520 - $1C:B87F|	tileset battle background waterway ground data|	Data|	Aexoden|
|0x0E3880 - 0x0E3B37|	$1C:B880 - $1C:BB37|	tileset battle background moon data|	Data|	Aexoden|
|0x0E3B38 - 0x0E3D8F|	$1C:BB38 - $1C:BD8F|	tileset battle background ship data|	Data|	Aexoden|
|0x0E3D90 - 0x0E402F|	$1C:BD90 - $1C:C02F|	tileset battle background waterway water data|	Data|	Aexoden|
|0x0E4030 - 0x0E42CF|	$1C:C030 - $1C:C2CF|	tileset battle background cavern data|	Data|	Aexoden|
|0x0E42D0 - 0x0E456F|	$1C:C2D0 - $1C:C56F|	tileset battle background desert data|	Data|	Aexoden|
|0x0E4570 - 0x0E480F|	$1C:C570 - $1C:C80F|	tileset battle background beach data|	Data|	Aexoden|
|0x0E4810 - 0x0E4AAF|	$1C:C810 - $1C:CAAF|	tileset battle background magical cave data|	Data|	Aexoden|
|0x0E4AB0 - 0x0E4D4F|	$1C:CAB0 - $1C:CD4F|	tileset battle background tower data|	Data|	Aexoden|
|0x0E4D50 - 0x0E4FEF|	$1C:CD50 - $1C:CFEF|	tileset battle background lunar subterrane data|	Data|	Aexoden|
|0x0E4FF0 - 0x0E528F|	$1C:CFF0 - $1C:D28F|	tileset battle background lunar core data|	Data|	Aexoden|
|0x0E5290 - 0x0E552F|	$1C:D290 - $1C:D52F|	tileset battle background underworld data|	Data|	Aexoden|
|0x0E5530 - 0x0E58EF|	$1C:D530 - $1C:D8EF|	tileset battle background zeromus data|	Data|	Aexoden|
|0x0E7D00 - 0x0E7D01|	$1C:FD00 - $1C:FD01|	battle character palette data|	Data|	Aexoden|
|0x0E8000 - 0x0E9FFF|$1D:8000 - $1D:9FFF|Overworld CHR Graphics (Note 4)|Data|Entroper|
|0x0EA000 - 0x0EBFFF|$1D:A000 - $1D:BFFF|Underworld CHR Graphics (Note 4)|Data|Entroper|
|0x0EC000 - 0x0EDFFF|$1D:C000 - $1D:DFFF|Lunar CHR Graphics (Note 4)|Data|Entroper|
|0x0EED40 - 0x0EFFFF|	$1D:ED40 - $1D:FFFF|	tileset castle exterior data|	Data|	Aexoden|
|0x0F0000 - 0x0F001F|	$1E:8000 - $1E:801F|	tileset offset data|	Data|	Aexoden|
|0x0F0020 - 0x0F1567|	$1E:8020 - $1E:9567|	tileset cavern data|	Data|	Aexoden|
|0x0F1568 - 0x0F2CBF|	$1E:9568 - $1E:ACBF|	tileset town exterior data|	Data|	Aexoden|
|0x0F2CC0 - 0x0F38BF|	$1E:ACC0 - $1E:B8BF|	tileset town interior data|	Data|	Aexoden|
|0x0F38C0 - 0x0F4FE7|	$1E:B8C0 - $1E:CFE7|	tileset castle interior data|	Data|	Aexoden|
|0x0F4FE8 - 0x0F5FA7|	$1E:CFE8 - $1E:DFA7|	tileset crystal room data|	Data|	Aexoden|
|0x0F7EE0 - 0x0F7FDF|	$1E:FEE0 - $1E:FFDF|	sprite earth moon data|	Data|	Aexoden|
|0x0F7FE0 - 0x0F7FE0|	$1E:FFE0 - $1E:FFE0|	earth moon transition palette data|	Data|	Aexoden|
|0x0F8000 - 0x0F94FF|	$1F:8000 - $1F:94FF|	tileset underworld cave data|	Data|	Aexoden|
|0x0F9500 - 0x0FB8FF|	$1F:9500 - $1F:B8FF|	tileset big whale tower giant data|	Data|	Aexoden|
|0x0FB900 - 0x0FB9BF|	$1F:B900 - $1F:B9BF|	UNUSED 1FB900|	Unused|	Aexoden|
|0x0FB9C0 - 0x0FD207|	$1F:B9C0 - $1F:D207|	dungeon animated tiles data|	Data|	Aexoden|
|0x0FD208 - 0x0FE887|	$1F:D208 - $1F:E887|	tileset mountain data|	Data|	Aexoden|
|0x0FE888 - 0x0FEECF|	$1F:E888 - $1F:EECF|	tileset waterway data|	Data|	Aexoden|
|0x0FEED0 - 0x0FEF2F|	$1F:EED0 - $1F:EF2F|	tileset waterway lake data|	Data|	Aexoden|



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