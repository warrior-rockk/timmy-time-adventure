# Maps
* Map screen resolution: 256px x 160px (16 tiles width @ 10 tiles height)
* Auto scroll zone: 32px (2 tiles)

# Player
* Max tile jump width: 4 tiles
* Max tile jump height: 2 tiles

# Resources

* Game resources:       res/game/*.wav *mid *.bmp       -> GAME.DAT
* Player resources:     res/player/*.wav *mid *.bmp     -> PLAYER.DAT
* Object resources:     res/objects/*.wav *mid *.bmp    -> OBJECT.DAT
* Enemies resources:    res/enemies/*.wav *mid *.bmp    -> ENEMY.DAT
* Jurassic level:       res/levels/jurassic/.bmp *.mid  -> LVLJU.DAT
				        dev/maps/jurassic.tmx 		    -> LVLJU.BIN
# Build structure				 
	BUILD\DEBUG\BIN\
				GAME.EXE
				---.DAT
				---.BIN

# Menu structure
## Main Menu
	|--PLAY: go to play
	|--CONTINUE: continue last saved game?
	|--OPTIONS
		|--LANG: ENGLISH / ESPAÑOL
		|--CONTROLS--
					|--UP:
					|--DOWN:
					|--LEFT:
					|--RIGHT:
					|--ACTION:
					+--JUMP:
		|--SFX VOLUME: 0...100
		+--MUSIC VOLUME: 0...100
	+--EXIT: exit game
## In-game menu
	|--CONTINUE: go to play
	|--OPTIONS
		|--LANG: ENGLISH / ESPAÑOL
		|--CONTROLS--
					|--UP:
					|--DOWN:
					|--LEFT:
					|--RIGHT:
					|--ACTION:
					+--JUMP:
		|--SFX VOLUME: 0...100
		+--MUSIC VOLUME: 0...100
	|--EXIT TO TITLE: exit to tile
	+--EXIT TO DOS: exit game

# Test gameplay
* Automatically atack the enemies when jump or get more visual feedback when press action. It's not very visible and confuse (OK)
* Too difficult the perodayctile jump (OK)
* Less time to pick a stone (OK)
* Too much friction and inertia (OK = 0.92 to 0.88)
* Bug on time when repeat game overs (OK)
* reduce collision hitbox on hurt tiles (spikes, lava..) (OK = hit only with center down point)

* jurassic level: first spikes first gap when falls too small to jump (OK)
* too difficult first jump with piranha. Maybe a little more power on lateral jump ¿horizontal acceleration?
* hurt on wagon not back impulse?
* west: first ceil spikes on mine difficult jump (OK)
* bug: when fall to spikes, no second hurt (OK: must be solid and half tile)
* too much inertia!
* velocyraptor stops on front on you without attacking
* respawn lives to easy game?

# Puzzles
* Use two persistent solid objects to move trought spikes like floor is lava
* Egypt: some kind of puzzle with buttons and eyes symbol closes... (bring eye, bettle, symbol object and throw on each piece to unlock area)
* Egypt: more traps

# Compiler flags

I have a segmentation fault using -O3 flag on real machine (or 86box). Testing disabling the unitary optimization flags found that the fault is caused by strict-aliasing, that prevents casting of pointer of different types. Maybe this it's a problem with our dynamic local data structs pointers on entities. Solved by adding the flag -fno-strict-aliasing

# Credits

* Programming: Warrior
* Graphics: Warrior
* Music: Warrior
* Sound: Warrior
* Level Design: Warrior
* Betatesting: Lolocop / Marc (onepopcorn) / Pedro (RandomShaper)

# End stadistics

* Play Time: 3h 30min 12seg
* Score: 12312
* HighScore: 12312
* Lives used: 23
* Lives remain: 12
* Continues used: 10

# Dos installation disks

## Compress game data to build dir
```dos
md c:\timmy
cd DOS-IN~1
cd II204

COMPRESS.EXE c:\TIMMY-~1\BUILD\RELEASE\BIN\*.* c:\timmy\ /s
```
If want to distribute on floppies, distributed the compressed files on folders (named e.g DISK1, DISK2) with size <= 1.44MB (Disk 1 needs 400KB for the installation .EXE)

## Create floppies images

To do next step, we need to create a floppy disk images, copy the data distributed on DISK1, DISK2, etc.. and set disk label with a number (TIMMY#1, TIMMY#2, ..)
For that, we use 86box with a 1.34MB emulated, create new image and executed:

```dos
FORMAT A:
LABEL TIMMY#1
```
Later, copy the DISKn data to each disk

## Create installation with II204
```dos
IICFG.EXE
```

Load each floppy image when requested

## Copy installation to first floppy (or installation dir)
```dos
move INSTALL.EXE c:\timmy
copy R.EXE c:\timmy 
```
Copy R.EXE if you use a final menu and want to reader explorer the manual.txt

# Save/Load game
* Autosave. Not need for dedicated menu
* Continue menu entry on title (disabled when no game saved data?)
* Autosave game on: select level after level complete, exit to title and exit to dos

# Useful commands

## Debug objdump
```ps
..\..\..\..\..\cross-compile\djgpp\bin\i586-pc-msdosdjgpp-objdump.exe -S -l -C game.exe > code.txt`
```

## Compress web version (pshell)

```ps
Compress-Archive -Path ..\build\release\bin\*.* -DestinationPath timmy.zip
Compress-Archive -Path .\.jsdos\ -Update .\timmy.zip
ren .\timmy.zip .\timmy.jsdos
Compress-Archive -Path .\*.* -DestinationPath .\release\'Timmy Time Adventure.zip' -Force
```

## resource icon on executable (windows build)

execute on msys2 terminal:
```sh
windres resources.rc -O coff -o resources.res --preprocessor="cat"

cp resources.res ../src/
```
on gcc linking the .o,  add ./src/resources.res

## generate linux app image (.suco)

```sh
sudo --login
cd /
cd home/warrior/suco/msdos/timmy
rm *.* -rf
cp /media/sf_D_DRIVE/Instalables/Proyectos/Programacion\ DOS/proyectos/timmy-time-adventure/build/release/bin/*.* .
cd ..
cd ..
export ARCH=x86_64
./sucomsdos.sh timmy TIMMY.EXE

cd games
cp timmy-x86_64.suco /media/sf_D_DRIVE/'Timmy_Time_Adventure.suco'
```