[Return to home](Home)

In this page we try to explain the entire process for extract sprites and tiles for 'Almost' every neogeo game using winkawaks emulator.

### Tools we need:

1. [Winkawaks](http://cps2shock.emu-france.info/download/winkawaks165.zip) , cps1,cps2 and neogeo emulator. [_Official Website_](http://cps2shock.emu-france.info/). [**Cheats**](https://nofile.io/f/mxdg3kKxATR/lresort.dat) for Last Resort (copy on the cheats folder inside the emulator root path, and after in-game go to Game->Cheats, or ALT+C).
2. [AnimGet](http://spritedatabase.net/download), to improve screen capture.
3. Photoshop, what i need to say.
4. [TexturePacker](https://www.codeandweb.com/texturepacker) (free version) we use this, we like basic algorithm for sprites distribution order, or [SpriteSheet packer](https://github.com/nickgravelyn/SpriteSheetPacker) (open-source), for create automatic spriteSheets.
5. A big excercise of patience.
6. A brain!
<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/rick.jpg" width="320">
</p>

### Process:

1. Winkawaks, go to video -> Set background color -> green && correct window ratio -> none && select video blitter -> normal && game -> neogeo settings -> console (to hide the insert coins sprites, etc).
2. Search sprite to rip and !save state just before his first aparittion!. 
3. Pause game and open tools -> shot factory.

![alt text](https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/01.PNG)

4. Select blink selected and navigate into the list deselecting wich i dont needed. If you want **to extract backgrounds** or another sprite covered by the 8bit layer(UI, etc) deactivate the 8x8 buttonbox on layers section.

![alt text](https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/03.PNG)

5. Step frame and iterate throught scene/animation to rip. Repeat a couple of times before just i think i got it, some times the animation start on other memory direction and swaps to the next and is very easy you lose the first frames.
6. Load state and pause (intro).
7. Open animget and Observe -> start. And return to emulator and press intro (to resume game previously saved).
8. When the animation/sprite that we needed finish, return to animget and screenshots->save.

![alt text](https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/04.PNG)

If you make some screenshot cleanup, preserve the file time.txt who creates animget (is possible we need the frame time relation when we need to code, and with this file it is possible to speed up the process).

![alt text](https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/05.PNG)

9. Open photoshop and load every screenshot we need.
10. Go to image -> image resolution and select -> nearest neighbour(preserve hard edges) (por aproximación(bordes definidos)).
11. Select magic wand and cleanup to aislate the sprite, repeat for every frame. IMPORTANT NOTE: turn off soft selection (suavizar) of magic wand or selection tool you are using (magic wand works like a charm).

Other method is selection -> color range, select the green background and ok. (works faster with "transparency" sprites or sprites wich contains "holes".

![alt text](https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/06.PNG)
![alt text](https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/07.png)
![alt text](https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/08.PNG)
![alt text](https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/09.PNG)

12. Go to file -> export -> layers to file, select png24 transparency and crop layers, press execute and you're done!
On especific photoshop versions, this option is on File -> "Secuencias de comandos -> capas a archivos..."

![alt text](https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/11.PNG)
![alt text](https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/11_2.PNG)

13. Open TexturePacker, if you open for first time, select 'No i just want to create spriteSheets' and drag & drop to it the files created on the last step.

![alt text](https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/12.PNG)

14. In advanced settings select all the same options of this screenshot (important power of 2).

![alt text](https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/13.PNG)

15. Press publish Sprite Sheet and ¡you're done!

<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/letter_A.png" width="512">
</p>

16. Iterate between steps 2 and 14, and may the force be with you, good luck!

<!--To center an image-->
<p align="center">
<img src="https://github.com/dusthandler/CITM_Proyecto_1/blob/master/howTo/screenshots/hanSoloMayTheForce.jpg" width="320">
</p>




## Index

[Welcome page](Home)

[General analysis](Analysis)

[Design](Design)

[User interface](UI)

[Audio](Audio)

[Art](Art)


