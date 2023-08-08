This is not an exhaustive list but should give a rough idea of common problems with native games (for non-native games please use the [Steam Play list](https://github.com/flathub/com.valvesoftware.Steam/wiki/Tested-games-from-Steam-Play)). Anybody can extend this list but try to keep sorted and add notes why a game doesn't work or reference issues opened over it.

Nvidia users can get the driver version from `flatpak --gl-drivers`. Intel/AMD users can just use `intel` and `amd` for now.

| Game | Works | Driver | Tester | Notes |
| ---- | :---: | ------ | ------ | ----- |
| Alien Isolation | **N**, **Y** (nvidia) | amdgpu, nvidia-396-24, nvidia-410-78 | gerry, Pshemas, @har9862 | Doesn't Open `error while loading shared libraries: libjpeg.so.8: cannot open shared object file: No such file or directory`
| Amnesia: A Machine for Pigs | **Y** | amdgpu | gerry | Perfect
| Amnesia: The Dark Descent | **Y** | amdgpu | gerry | Perfect
| Among Us | **Y** | amdgpu | @4ndyZ | Perfect
| Antichamber | **Y** | intel | @joaquimrocha | Took a bit to load (GNOME warned about the irresponsiveness), but then it loaded and was fine.
| Arma 3 | **Y** | amdgpu, nvidia-410-78 | gerry, @har9862 | Perfect
| Audiosurf 2 | **Y** | nvidia-381-22 | @TingPing |
| Audiosurf 2 | **N** | amdgpu | gerry | Doesn't Open `Error in ./Audiosurf2.x86_64': munmap_chunk(): invalid pointer: 0x00007f5dfdd8ef40`
| Avicii Invector | **N** | nvidia-495-44 | CTristan | Initial intro level plays fine, but when at the main menu selecting either Singleplayer or Multiplayer just shows a constantly-looping background and controls lock up. [Issue #847](https://github.com/flathub/com.valvesoftware.Steam/issues/847)
| Awesomenauts | **N** | amdgpu | gerry | Doesn't Open `error while loading shared libraries: libGLU.so.1: cannot open shared object file: No such file or directory`
| Baba is You | **Y** | amdgpu | @moviuro | Perfect
| Badland | **Y** | amdgpu | gerry | Perfect
| Ballistic Overkill | **Y**(nvidia) | nvidia-396-51 | @Amosar | (nvidia) no issue
| Bastion | **Y**, **Y** (nvidia) | amdgpu, intel, nvidia | gerry, @jurf, Pshemas | 
| Battle Chasers: Nightwar | **Y** | nvidia-390-77 | Pshemas |
| Battleblock Theater | **N**, **Y** (nvidia) | amdgpu, nvidia | gerry, user5145 | (nvidia) Perfect. (amdgpu) Doesn't Open `error while loading shared libraries: libsteam_api.so: cannot open shared object file: No such file or directory`
| The Binding of Isaac: Rebirth | **Y** | nvidia-381-22 | @TingPing |
| The Binding of Isaac: Rebirth | **Y** | amdgpu | gerry | Perfect
| Black Mesa | **Y** | amdgpu | gerry | Perfect
| Black Mesa | **Y** | intel | @XenoBino | UI is flickery and dynamic tone mapping is not adjusting properly (always on lowest). Can be fixed by running a few commands see [this thread](https://steamcommunity.com/app/362890/discussions/0/1621724915780751351/#c1744483505470636239).
| Blaze Rush | **Y** | amdgpu | gerry | Perfect
| Bioshock Infinite | **Partial**, **Y** | amdgpu, nvidia-390-77 | gerry, Pshemas | Game loads but fps is unplayable. Works ok on nvidia
| Borderlands 2 | **Partial** | nvidia-381-22 | @taea00 | Crashing during download at the start screen, but if it is offline the game seems to run fine
| Borderlands 2 | **Partial** | amdgpu | gerry | Crashes at checking for game updates part of game load up. Offline Perfect
| Borderlands 2 | **Y** | nvidia-387.22, amdgpu | @Clind99, @moviuro | Perfect. @moviuro didn't try multiplayer game
| Borderlands: The Pre-Sequel | **Partial** | nvidia-381-22 | @taea00 | Crashing during download at the start screen, but if it is offline the game seems to run fine
| Borderlands: The Pre-Sequel | **Y** | amdgpu | @moviuro | Perfect, not tested multiplayer game
| Broforce | **Y**, **Y** (nvidia) | intel, nvidia-390-77 | @lexruee, Pshemas |
| Broforce | **N** | amdgpu | gerry | Doesn't Open ``Error in `./Broforce.x86_64': free(): invalid size: 0x00007fac8fd5e520``
| Broken Sword 5 - the Serpent's Curse | **Y** | amdgpu | @AsciiWolf | Perfect
| The Cave | **Y** | amdgpu | gerry | Perfect
| Chaos Reborn | **N** | amdgpu | gerry | Doesn't Open `Unable to preload the following plugins: ScreenSelector.so`
| Cities: Skylines | **N**,  **Y** (nvidia) | amdgpu, nvidia-396-24 | gerry, Pshemas | Doesn't Open ``*** Error in `./Cities.x64': munmap_chunk(): invalid pointer: 0x00007f32f38e8170 ***``. Perfect on Nvidia 396.24 (OpenSUSE Leap15)
| Civilization V | **Partial**, **Partial** | intel, nvidia | @jurf, @cheese, user5145 | (nvidia) Crackling sound at first run. (intel) No text in GUI. (No text at fisrt run. Text appears since second run. @cheese)
| Civilization VI| **Y** | nvidia-460-73-01 | @david-waterworth | Perfect
| Civilization Beyond Earth| **Y** | nvidia | djviking775 | Perfect
| ClusterTruck | **Y** | nvidia-381-22 | @TingPing |
| ClusterTruck | **N** | amdgpu | gerry | Doesn't Open ``*** Error in `./Clustertruck.x86_64': free(): invalid size: 0x00007ff82401a140 ***``
| Company of Heroes 2 | **Y** | amdgpu | gerry | Perfect
| Cube Escape Collection | **Y** | intel | @XenoBino | Only works with official Proton <5.13 or community builds (without pressure-vessle).
| CS:GO | **Y** | amdgpu, intel | gerry (amdgpu), ernestask (intel) | Perfect
| CS2D | **Y** | intel | @akosiaris | Perfect
| Crash Drive 3 | **Y** | amdgpu | @AsciiWolf | Perfect
| Crusader Kings II | **Y** | amdgpu | gerry | Perfect
| Dead Cells | **Y** | intel | @johnchristopher | Perfect
| Descent: Underground | **N** | amdgpu | gerry | Doesn't Open
| Deus Ex: Mankind Divided | **Y**, **Y** | amdgpu, nvidia-390-77 | gerry, Pshemas | Perfect
| DiRT 4 | **Y** | amdgpu | @AsciiWolf | Perfect
| DiRT Rally | **Y** | amdgpu | gerry | Perfect
| Distance | **Y** | amdgpu | etam | Perfect
| Divinity: Original Sin | **Partial** | amdgpu | gerry | It works but requires hacks regardless of flatpak or not. Might be wise to ignore testing this.
| Don't Starve | **Y** | amdgpu | gerry | Perfect
| Door Kickers | **Y** | amdgpu | gerry | Perfect
| Dota 2 | **Y** | amdgpu, nvidia-530-41-03 | gerry, @eyenpi | Perfect
| Dota: Underlords | **Y** | amdgpu | @kdeleteme | Might not work with the radeon module on some older cards.
| Dreamfall Chapters | **Y** | nvidia-410-78 | @har9862 | Perfect
| Dying Light | **N**, **Y** (nvidia) | amdgpu, nvidia-396-24 | gerry, Pshemas | Seems broken on amdgpu regardless.
| Dustforce | **Y** | nvidia-381-22 | @mople71 |
| Empire: Total War | **Partial** | amdgpu | gerry | Everything is fine but fonts aren't legible
| Europa Universalis IV | **Y** | amdgpu | gerry | Perfect
| Endless Sky | **Y** | intel | @akosiaris | Perfect
| Faeria | **N** | amdgpu | gerry | Doesn't Open `Unable to preload the following plugins: ScreenSelector.so`
| FTL: Faster Than Light | **Y** | amdgpu, nvidia | gerry, user5145 | Perfect
| Game Dev Tycoon | **N** | nvidia | user5145 | libgtk-x11-2.0.so.0: cannot open shared object file: No such file or directory, [fix](../issues/206#issuecomment-423432219)
| GRID Autosport | **Y** | amdgpu, nvidia-435-17 | gerry, @qcloutier | 
| GoldSource games (Half-Life 1, Counter-Strike 1.6, etc.) | **Y** | amd, intel | @ster (amd), @lexruee (intel) |
| Grim Fandango remastered | **Y** | amd | @nanonyme | 
| Grow Home | **N** | amdgpu | gerry | Doesn't Open `error while loading shared libraries: libGLU.so.1: cannot open shared object file: No such file or directory`
| Half-Life | **Y** | intel | @jurf |
| Half-Life 2 | **Y** | amdgpu, nvidia | gerry, user5145 | Perfect
| Hearts of Iron IV | **Y** | amdgpu | sat3ll |
| Insurgency | **Partial** | amdgpu | gerry | Seems to work ok but fps seems lower. 
| Ironclad Tactics | **Y** | intel | @pablox-cl | Perfect
| Invisible Inc. | **Y** | nvidia-390-77 | Pshemas | 
| HIVESWAP: ACT 1 | **Y** | intel | @pablox-cl | Perfect
| Hotline Miami | **Y** | amd | @sterdev |
| Hotline Miami 2: Wrong Number | **Y** | amd | @sterdev |
| Keep talking and ... | **Y** | nvidia-387.22 | @Clind99 | Perfect 
| Ken Follett's The Pillars of Earth | **Y** | intel | @pablox-cl | Perfect
| Kerbal Space Program | **Y** | intel | @akosiaris | Perfect
| Left 4 Dead 2 | **Y** | amdgpu | @AsciiWolf | Perfect
| Left 4 Dead 2 | **Y** | intel | @XenoBino | Maps are too dark (sometimes pitch black). Can be mitigated with `-vulkan` launch option
| LIMBO | **Y** | intel, nvidia | @cheese, user5145 |Perfect 
| LISA | **Y** | intel | @pablox-cl | Has some issues with font rendering. Can be workaround with `--solidFonts=true` in launch options. See [here](https://steamcommunity.com/app/335670/discussions/0/611696927917960741/) for more information and other possible alternatives. 
| Little Racers STREET | **N** | nvidia-381-22 | @TingPing | GL related crash in XNA. [Possible workaround](https://www.reddit.com/r/linux_gaming/comments/6ti5b1/little_racers_street_doesnt_even_start/?st=j6bgg8bm&sh=7afa0db1) |
| LUFTRAUSERS | **Y** | intel | @jurf |
| Mad Max | **Y** | nvidia-390-77, nvidia-410-78 | Pshemas, @har9862 | Vulkan version works too.
| Middle-Earth: Shadow of Mordor | **Y** | nvidia-381-22 | @TingPing |
| Mini Metro | **Y** | nvidia-396-51 | @Amosar | Perfect
| Neverwinter Nights: Enhanced Edition | **N** | intel | MrSAndersson | Crash on start and spits out a debug file |
| Night in the Woods | **Y** | amdgpu | @AsciiWolf | Perfect
| Northgard | **Y** | intel | i84c0re |
| Nuclear Throne | **Y** | intel | @jurf |
| Opus Magnum | **Y** | intel | @pablox-cl | Perfect
| Outland | **Y** | intel | @jjardon |
| Overcooked! 2 | **Y** | intel | @jjardon |
| Papers, Please | **Y** | intel | @lollofra | Perfect
| Path of Exile | **Y** | intel, amdgpu | @henfen, @moviuro | Perfect
| Planetary Annihilation: TITANS | **N** | intel | @pablox-cl | Throws error code basil, even when the integrity is checked as suggested by their FAQ.
| Portal | **Y** | intel | @Exalm | Perfect
| Portal 2 | **Y** | nvidia-387.22 | @Clind99 | Minor display bug in some menu writings and on-screen keys indications 
| Portal 2 | **Y** | intel | @XenoBino | Maps are too dark (sometimes pitch black). Can be mitigated with `-vulkan` launch option
| Railway Empire | **Y** | nvidia-460-73-01 | @david-waterworth |
| Ravenfield | **Y** | intel | @lexruee |
| Red Eclipse | **Y** | amdgpu | @AsciiWolf | Perfect
| Resident Evil 2 | **N** | amd | @m0nt3sh0t | Rendering issues with RADV needs Mesa 18.3.3 or newer to resolve, otherwise the game would work fine. Game launches correctly with mfplat work arounds.
| Revenge of the Titans | **N** | any | @Alexander-Wilms | java.lang.UnsatisfiedLinkError: /home/[...]/steamapps/common/Revenge of the Titans/lib/i386/libawt_xawt.so: libXext.so.6: cannot open shared object file: No such file or directory |
| Rimworld | **Y** | amdgpu | @EspadaV8 |  |
| Rimworld | **Y** | intel | MrSAndersson | Flawless |
| Rise of the Tomb Raider | **Partial**, **Y** (nvidia) | amdgpu, nvidia-390-77 | @Ozymandias117, Pshemas | Requirements list Mesa 17.3.5 or newer. Does not start with default runtime. Adding org.freedesktop.Platform.GL.default runs, but slowly and with lighting glitches
| Rocket League | **Y** | amdgpu | @verbumfeit |
| Rusty Lake: Hotel | **Y** | intel | @XenoBino | Only works with official Proton <5.13 or community builds (without pressure-vessle).
| Rusty Lake: Paradise | **Y** | intel | @XenoBino | Perfect
| Rusty Lake: Paradox | **Y** | intel | @XenoBino | Sometimes doesn't start and remain until switching to any proton without pressure-vessle, running the game, then switching back to any proton version. Random and not reproducible
| Rusty Lake: Roots | **Y** | intel | @XenoBino | Perfect
| Samsara Room | **Y** | intel | @XenoBino | Perfect
| Serious Sam Fusion 2017 | **Y** | amd | @sterdev | The game prompts license check failure error when trying to get to the main menu ([#14](../issues/14))
| Shank | **Y** | amdgpu | sat3ll |
| ShellShock Live | **Y** | amdgpu | @4ndyZ | Perfect
| Skullgirls | **Y** | intel | ernestask |
| Slay the Spire | **Y** | intel | MrSAndersson | Flawless
| Source Engine games (_Half-Life 2, Counter-Strike: Source/GO, etc._) | **Y** (nvidia), **Y** (intel) | nvidia-381-22, amd, intel | @TingPing (nvidia), @ernestask (intel) |
| SpaceChem | **Y** | intel | @pablox-cl | Perfect
| SpeedRunners | **Y** | intel | @jjardon |
| Splitgate | **Y** | amdgpu | @AsciiWolf | Perfect
| StarConflict| **Partial**| intel| @akosiaris| Game crashes after having reached a certain level and trying to play other than the basic missions
| Stellaris | **Y** | intel, amdgpu | @dal00,@moviuro | Looks good in wayland, but had to apply [this workaround](https://steamcommunity.com/app/281990/discussions/0/343786746017226870/) // OK on Xorg, but fullscreen on bspwm is unstable; must set Stellaris' game window to be "windowed"
| Stumble Guys | **Y** | amdgpu | @rmnscnce |
| Stumble Guys | **Y** | intel | @XenoBino | Only works with official Proton <5.13 or community builds (without pressure-vessle).
| Sven Co-op | **Y** | intel | @XenoBino | Perfect
| Sunless Sea | **Y** | amdgpu | sat3ll |
| Super Meat Boy | **Y** | nvidia-381-22 | @mople71 |
| Super Time Force Ultra | **Y** | intel | @jurf 
| Surviving Mars | **Y** | nvidia-410-78 | @har9862 | Perfect
| Team Fortress 2 | **Y** | nvidia-381-22, nvidia-515-57 | @mople71, @overwatcheddude |
| Terraria | **Y** | nvidia-381-22 | @mople71 |
| The Talos Principle | **Y** | amdgpu | sat3ll |
| TIS-100 | **Y** | intel | @pablox-cl | Perfect
| Thomas Was Alone | **Y** | intel | @jurf |
| Tomb Raider | **Y** (nvidia) | nvidia-381-22| @feaneron (nvidia) | 
| Torchlight 2 | **N** | amdgpu, nvidia-410-57 | @pshpsh, user5145 | libfontconfig error (solution [here](../issues/95#issuecomment-397760877))
| Transistor | **Y** | amdgpu | sat3ll |
| Turmoil | **Y** | intel | @jjardon |
| Two Point Hospital | **Y** | nvidia-410-78 | @har9862 | Perfect
| Unturned | **Y** | nvidia-381-22 | @mople71 |
| Valheim | **Y** | amdgpu | @AsciiWolf | Perfect
| Wasteland 2 Directors Cut | **Y** | nvidia-390-87, amdgpu | @good-old-music, @moviuro |
| World of Goo | **Y** | nvidia-381-22, intel | @mople71, @jurf |
| Worms W.M.D | **Y** | intel | i84c0re | [#252](https://github.com/flathub/com.valvesoftware.Steam/issues/252) |
| Xcom 2 | **Y** | nvidia-381-22 | @sousuke88 | Perfect |
| XCOM 2 | **Y** | amdgpu | @espadav8 | ~~Loads and runs and technically could be played but frame rates are so low that it's basically unplayable~~ Turned out to be an issue with a (or few) that I had installed. Running the game with all mods disabled and game plays perfectly |
| XCOM 2 + WotC | **Y** | amdgpu | @vinzv | Perfect, even with some mods enabled |
| Yooka-Laylee | **Y** | intel | @jjardon |
| Zen Bound 2 | **Y** | | @feaneron |
| Postal 2|**Y**|Intel| @LeandoStanger| Perfect|
| [The Long Dark](https://store.steampowered.com/app/305620) | **Y** | Nvidia | @LLNet | perfect |