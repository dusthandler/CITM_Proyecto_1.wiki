# General Analysis
## Page Content:
1. [Genre](#genre)
1. [Similar Games](#similar-games)
1. [Curiosities](#curiosities)
1. [Technical Profile](#technical-profile)
1. [History of the game](#history-of-the-game)
1. [Sources](#sources)

## Genre
[Last Resort](https://github.com/dusthandler/CITM_Proyecto_1/wiki) is a Science Fiction Shot 'Em Up and Bullet Hell Horizontal Side-Scroller Arcade Game. The game is developed on a futuristic enviorement where humans have Flying War Machines. As a Shot 'Em Up game, you'll have to fight lots of enemys, most of them dying in one or two hits, and as a Bullet Hell, you'll have to have a lot of reflexes and be dodging all the time if you want to survive.

## Similar games
Last Resort was mainly inspired on one of the previous big exists of the industry, R-Type.
R-Type was a Arcade Game released by **Irem** 5 years before Last Resort and had very similar mechanics and Genre. 

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/rtype1.png" width="320">
</p>
<p align="center">
<img src="https://images-na.ssl-images-amazon.com/images/I/71l8Z1hOZKL.png" width="320">
</p>

However the journey it doesn't start with the R-type always known alone, so we have to go back to the Commodore 64 to positioning us in the market.
* The king Denaris is one of the first games of this kind and use the same formula. The pod system is borrowed too, and the game on general aspects is simply the best side scroller shooter of C64 and Rtype clone.
<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/denaris.jpg" width="320">
</p>
<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/denaris-c64-shot.jpg" width="320">
</p>

* After, arrives Blood Money on the Amiga platform at 1989, a shooter side scroller too, wich the development team of DMA Design(and published by Psygnosis) work too hard to put in scene all the technology advantatges of the time. The game also success in sales selling over 40.000 copies. After being released on Amiga architecture, the game also arrives at Atari ST, MsDos and later on 1990 at Commodore 64 too. The animations of the game would later inspire the development of game Lemmings! Other curiosity is one of the bosses are copy pasted of the RtypeII.

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/blood_money3.jpg" width="320">
</p>

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/blood_money2.jpg" width="320">
</p>

* Other similar game wich its have succesful recognition too, is Andro Dunos, relesed on 1992 for the NeoGeo platform, in this you assume the role of a Bio-Cyborg with his power and accessories.

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/androdunos2.jpg" width="320">
</p>
<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/androdunos2.jpg" width="320">
</p>

* X-Multiply, other of the genre masters. Released on September 1989 for the arcade machines in japanese region, after arrives to sega saturn (1998) and playstation too. In this game literally inject alien parasites inside a living human host and a minitaturized spaceship must stop the infection. However, instead of the "unit, or wich its named in Rtype Option "ball" in this we have two flexible tentacles invulnerable to all enemy attacks.

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/xmultiply1.jpg" width="320">
</p>
<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/xmultiply2.png" width="320">
</p>

* And here we attach some interesting screenshots of more similar games:

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/similar_games1.jpg" width="320">
</p>

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/similar_games2.jpg" width="320">
</p>

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/similar_games3.jpg" width="320">
</p>

## Curiosities

In this legendary side scroller shooter, we found direct influencies of the manga and anime Akira. The developers drinks directly of its influence.
 
* In its first level is clearly inspired in its city, the skylines, lights and the color palette we remember us its city of the very known anime.

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/akira1.png" width="480">
</p>

* At the end of the same level, our spaceship travels over the same movie crater, they share the same crater shadow too.

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/akira2.png" width="480">
</p>

* For last, on the second level of the game we can see a destroyec city, identical of Neo-Tokyo after Tetstuo explosion, 
like on the first level, the implemented color palette its the same.

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/akira3.png" width="480">
</p>


# Technical profile
## CPU
* Main Processor: Motorola 68000 (12 MHz)
* Secondary Processor: Zilog Z80 (4 MHz)

## Memory
### RAM:
* RAM: 214 KB SRAM

    * Main 68000 RAM: 64 KB (32 KB SRAM ×2)
   *  Video RAM: 84 KB SRAM
       *  Main VRAM: 64 KB (32 KB SRAM ×2)
       *  Palette memory: 16 KB (8 KB SRAM ×2)
       *  Fast video sprite RAM: 4 KB (2 KB SRAM ×2)
    * Z80 sound RAM: 2 KB SRAM
    * Battery-backup save NVRAM: 64 KB SRAM

* On-board ROM: 512 KB

    * Zoom look-up table: 128 KB
    * Fix layer graphics: 128 KB
    * Z80 sound: 128 KB
    * 68000 BIOS: 128 KB


## Video Settings

The custom chipset implemented by SNK allow to draw sprites in vertical strips of 16 pixels wide, can draw 96 sprites per scanline and 380 sprites at a time on screen. The neogeo system does not use tilemap backgrounds layers, instead it has a non scrolling tilemap called "the fix layer", by laying multiple sprites side by side, the sistem simulates a tilemap background. The sprite systems represents one more step between sprites and tilemaps. This subject we make us crazy on the extraction process of the sprites and "tilemaps".

* GPU chipset:[27]
       *  SNK LSPC2-A2 (line sprite generator & VRAM interface) @ 24 MHz
        * SNK PRO-B0 (palette arbiter)
        * SNK PRO-A0, NEO-B1, NEO-GRC
    * GPU graphics data bus: 24-bit 
    * Display resolution: 320×224 px (many games only use the centermost 304 px), progressive scan
   *  Color palette: 65,536 (16-bit) (not RGB565, but RGB666, where the lowest bit of each channel is shared with one bit)[26]
    * Maximum colors on screen: 4096 (12-bit)
    * Maximum sprites on screen: 380
    * Minimum sprite size: 16×16 px
    * Maximum sprite size: 16×512 px
    * Maximum sprites per scanline: 96
    * Maximum sprite pixels per scanline: 1536 px
    * Static tilemap plane: 1 (512×256 px fix layer)
    * Scrolling tilemap planes: 1-3 (optional, using sprites), with line & column scroll effects[26][32]
    * Aspect ratio: 4:3
    * A/V output: RF, composite video/RCA audio, RGB (with separate 21 pin RGB cable FCG-9, or European standard RGB SCART cable).

## Sound

Utilises a onboard Yamaha YM2610 sound chip and can achieve 15 channels of sound.

* 4 concurrent FM channels (voices), four operators per channel
* 3 SSG channels
* 1 programmable noise channel
* ADPCM-A: 6 ADPCM channels, 18.5 kHz sampling rate, 12-bit audio depth
* ADPCM-B: 1 ADPCM channel, 1.85–55.5 kHz sampling rate, 16-bit audio depth
* 2 interval timers
* 1 low frequency oscillator (LFO)
* Sound/Work RAM: 2KB
* Sound ROM: 128 KB on-board (only less than 32 KB used), up to 512 KB sound ROM on cartridges

## Other Specs

* Power

    Source: separate DC 5 V (older systems) and DC 9 V adapter (newer systems).
    Consumption: 8 W older Systems, 5 W newer Systems

* Dimensions

    Console: 325 mm (width) × 237 mm (depth) × 60 mm (height).
    Controller: 280 mm (width) × 190 mm (depth) × 95 mm (height).

* Neo Geo Memory Card

    Removable memory card: 2KB or 68-pin JEIDA ver. 3 spec memory. Any 68-pin memory that fits the JEIDA ver. 3 spec will work.

* Arcade storage

    Removable memory card: 68-pin. Cartridge is composed of 2 PCBs.

## Cartridges

The specifications for the size of the roms are 330megabits, for this reason at init the system is displayed a splash screen showing this message:

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/330megaIntro.png" width="320">
</p>
However, the Last Resort for the NeoGeo game console, utilises a cartridge of 45MB for the game, this is because later the storage was improved throught new technology of memory called "Bank Switching", increasing the original storage to one maximum of 1 gigabit (128MB). This news cartridges shows after splash screen a new message displaying "Giga Power" denoting its improved performance. 

 and is the first console to implement a removable memory card for saved games.
* Memory Card
<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/neogeoMemoryCard.jpg" width="320">
</p>

* Game cartridge (and unbox)

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/last_resort_cartridge_jap.jpg" width="320">
</p>

## Controls
### NeoGeo Arcade Console
![](data:image/jpeg;base64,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)

### NeoGeo Home AES console controls
<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/docs/wiki/images/neogeoController.jpg" width="320">
</p>

# History of the game 
Last Resort was released by SNK, created in 1978. ![](https://www.snkplaymore.co.jp/us/wp/wp-content/uploads/2016/11/snk_logo.jpg)
It was created by a team formed by the designers Yoshio Shimizo, Mitsuo Kodama, Tatsuya Shinkai, Toshimi Tanaka, Khozoh Nagashima, Hajime Itoh, Senaroh Hotta, Sahori Etoh and Eri Kohjitani; Toshio Shimizm and tate Norio at Sound Team, Takefumi Yamamoto on the programming sector and Yasumi Tozo as producer. Snk also published the game
Versions:
* Its first release was in March 23rd of 1992 in USA, and in April 24th of the same year in Japan on Neo Geo System.
* Afterwards, it was ported to PS2, PSP and Wii on 2008 and 2009. 
* And the last year, in 2017, it was released worldwide for PS4, Xbox One and Nintendo Switch.

The game's plot address about a computer revolution attack in a far future. Humans have developed technology for space colonization but a virus infects all computers, including the Earth's defence, to make a war againts humans.

# Sources
[Last Resort Wikipedia](https://en.wikipedia.org/wiki/Last_Resort_(video_game))

[Last Resort Arcade History](https://www.arcade-history.com/?n=last-resort&page=detail&id=1361)

# Index

[Welcome page](Home)

[Design](Design)

[User interface](UI)

[Audio](Audio)

[Art](Art)

[How to extract sprites](HowTo)