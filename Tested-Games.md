This is not an exhaustive list but should give a rough idea of common problems. Anybody can extend this list but try to keep sorted and add notes why a game doesn't work or reference issues opened over it.

Nvidia users can get the driver version from `flatpak --gl-drivers`. Intel/AMD users can just use `intel` and `amd` for now.

**NOTE**: All issues related to S3TC *should* be solved with the latest updates now.

| Game | Works | Driver | Tester | Notes |
| ---- | :---: | ------ | ------ | ----- |
|Alien Isolation | **N**, **Y** (nvidia) | amdgpu, nvidia-396-24 | gerry, Pshemas | Doesn't Open `error while loading shared libraries: libjpeg.so.8: cannot open shared object file: No such file or directory`
|Amnesia: A Machine for Pigs | **Y** | amdgpu | gerry | Perfect
|Amnesia: The Dark Descent | **Y** | amdgpu | gerry | Perfect
|Arma 3 | **Y** | amdgpu | gerry | Perfect
| Audiosurf 2 | **Y** | nvidia-381-22 | @TingPing |
| Audiosurf 2 | **N** | amdgpu | gerry | Doesn't Open `Error in ./Audiosurf2.x86_64': munmap_chunk(): invalid pointer: 0x00007f5dfdd8ef40`
| Awesomenauts | **N** | amdgpu | gerry | Doesn't Open `error while loading shared libraries: libGLU.so.1: cannot open shared object file: No such file or directory`
| Badland | **Y** | amdgpu | gerry | Perfect
| Ballistic Overkill | **Partial**,**Y**(nvidia) | amd, nvidia-396-51 | @sterdev,@Amosar | Missing textures, probably missing S3TC ([#2](../issues/2)), (nvidia) no issue
| Bastion | **Y**, **Y** (nvidia) | amdgpu, intel, nvidia | gerry, @jurf, Pshemas | 
| Battle Chasers: Nightwar | **Y** | nvidia-390-77 | Pshemas |
| Battleblock Theater | **N** | amdgpu | gerry | Doesn't Open `error while loading shared libraries: libsteam_api.so: cannot open shared object file: No such file or directory`
| The Binding of Isaac: Rebirth | **Y** | nvidia-381-22 | @TingPing |
| The Binding of Isaac: Rebirth | **Y** | amdgpu | gerry | Perfect
| Black Mesa | **Y** | amdgpu | gerry | Perfect
| Blaze Rush | **Y** | amdgpu | gerry | Perfect
| Bioshock Infinite | **Partial**, **Y** | amdgpu, nvidia-390-77 | gerry, Pshemas | Game loads but fps is unplayable. Works ok on nvidia
| Borderlands 2 | **Partial** | nvidia-381-22 | @taea00 | Crashing during download at the start screen, but if it is offline the game seems to run fine
| Borderlands 2 | **Partial** | amdgpu | gerry | Crashes at checking for game updates part of game load up. Offline Perfect
| Borderlands 2 | **Y** | nvidia-387.22 | @Clind99 | Perfect
| Borderlands: The Pre-Sequel | **Partial** | nvidia-381-22 | @taea00 | Crashing during download at the start screen, but if it is offline the game seems to run fine
| Broforce | **Y**, **Y** (nvidia) | intel, nvidia-390-77 | @lexruee, Pshemas |
| Broforce | **N** | amdgpu | gerry | Doesn't Open ``Error in `./Broforce.x86_64': free(): invalid size: 0x00007fac8fd5e520``
| The Cave | **Y** | amdgpu | gerry | Perfect
| Chaos Reborn | **N** | amdgpu | gerry | Doesn't Open `Unable to preload the following plugins: ScreenSelector.so`
| Cities: Skylines | **N**,  **Y** (nvidia) | amdgpu, nvidia-396-24 | gerry, Pshemas | Doesn't Open ``*** Error in `./Cities.x64': munmap_chunk(): invalid pointer: 0x00007f32f38e8170 ***``. Perfect on Nvidia 396.24 (OpenSUSE Leap15)
| Civilization V | **Partial** | intel | @jurf, @cheese | No text in GUI. (No text at fisrt run. Text appears since second run. @cheese)
| ClusterTruck | **Y** | nvidia-381-22 | @TingPing |
| ClusterTruck | **N** | amdgpu | gerry | Doesn't Open ``*** Error in `./Clustertruck.x86_64': free(): invalid size: 0x00007ff82401a140 ***``
| Company of Heroes 2 | **Y** | amdgpu | gerry | Perfect
| CS:GO | **Y** | amdgpu, intel | gerry (amdgpu), ernestask (intel) | Perfect
| Crusader Kings II | **Y** | amdgpu | gerry | Perfect
| Descent: Underground | **N** | amdgpu | gerry | Doesn't Open
| Deus Ex: Mankind Divided | **Y**, **Y** | amdgpu, nvidia-390-77 | gerry, Pshemas | Perfect
| DiRT Rally | **Y** | amdgpu | gerry | Perfect
| Divinity: Original Sin | **Partial** | amdgpu | gerry | It works but requires hacks regardless of flatpak or not. Might be wise to ignore testing this.
| Don't Starve | **Y** | amdgpu | gerry | Perfect
| Door Kickers | **Y** | amdgpu | gerry | Perfect
| Dota 2 | **Y** | amdgpu | gerry | Perfect
| Dying Light | **N**, **Y** (nvidia) | amdgpu, nvidia-396-24 | gerry, Pshemas | Seems broken on amdgpu regardless.
| Dustforce | **Y** | nvidia-381-22 | @mople71 |
| Empire: Total War | **Partial** | amdgpu | gerry | Everything is fine but fonts aren't legible
| Europa Universalis IV | **Y** | amdgpu | gerry | Perfect
| Faeria | **N** | amdgpu | gerry | Doesn't Open `Unable to preload the following plugins: ScreenSelector.so`
| FTL: Faster Than Light | **Y** | amdgpu | gerry | Perfect
| GRID Autosport | **Y** | amdgpu | gerry | Perfect
| Goat Simulator | **Partial** | intel | @Exalm | Missing textures, probably missing S3TC ([#2](../issues/2))
| GoldSource games (Half-Life 1, Counter-Strike 1.6, etc.) | **Y** | amd, intel | @ster (amd), @lexruee (intel) |
| Grim Fandango remastered | **Y** | amd | @nanonyme | 
| Grow Home | **N** | amdgpu | gerry | Doesn't Open `error while loading shared libraries: libGLU.so.1: cannot open shared object file: No such file or directory`
| Half-Life | **Y** | intel | @jurf |
| Half-Life 2 | **Y** | amdgpu | gerry | Perfect
| Insurgency | **Partial** | amdgpu | gerry | Seems to work ok but fps seems lower. 
| Invisible Inc. | **Y** | nvidia-390-77 | Pshemas | 
| Hotline Miami | **Y** | amd | @sterdev |
| Hotline Miami 2: Wrong Number | **Y** | amd | @sterdev |
| Keep talking and ... | **Y** | nvidia-387.22 | @Clind99 | Perfect 
| LIMBO | **Y** | intel | @cheese |Perfect 
| Little Racers STREET | **N** | nvidia-381-22 | @TingPing | GL related crash in XNA. [Possible workaround](https://www.reddit.com/r/linux_gaming/comments/6ti5b1/little_racers_street_doesnt_even_start/?st=j6bgg8bm&sh=7afa0db1) |
| LUFTRAUSERS | **Y** | intel | @jurf |
| The Long Dark | **Partial** | amd | @sterdev | Missing textures, probably missing S3TC ([#2](../issues/2))
| MadMax | **Y** | nvidia-390-77 | Pshemas | Vulkan version works too.
| Middle-Earth: Shadow of Mordor | **Y** | nvidia-381-22 | @TingPing |
| Mini Metro | **Y** | nvidia-396-51 | @Amosar | Perfect
| Nuclear Throne | **Y** | intel | @jurf |
| Outland | **Y** | intel | @jjardon |
| Overcooked! 2 | **Y** | intel | @jjardon |
| Paper, Please | **Y** | intel | @lollofra | Perfect
| Portal | **Y** | intel | @Exalm | Perfect
| Portal 2 | **N** | intel | @Exalm | Crash when starting any level ([#62](../../issues/62)), severe sound stuttering in menu([#64](../../issues/64)), empty resolution list ([#63](../../issues/63))
| Portal 2 | **Y** | nvidia-387.22 | @Clind99 | Minor display bug in some menu writings and on-screen keys indications 
| Ravenfield | **Y** | intel | @lexruee |
| Revenge of the Titans | **N** | any | @Alexander-Wilms | java.lang.UnsatisfiedLinkError: /home/[...]/steamapps/common/Revenge of the Titans/lib/i386/libawt_xawt.so: libXext.so.6: cannot open shared object file: No such file or directory |
| Rimworld | **Y** | amdgpu | @EspadaV8 |  |
| Rise of the Tomb Raider | **Partial**, **Y** (nvidia) | amdgpu, nvidia-390-77 | @Ozymandias117, Pshemas | Requirements list Mesa 17.3.5 or newer. Does not start with default runtime. Adding org.freedesktop.Platform.GL.default runs, but slowly and with lighting glitches
| Rocket League | **Y** | amdgpu | @verbumfeit |
| Serious Sam Fusion 2017 | **N** | amd | @sterdev | The game prompts license check failure error when trying to get to the main menu ([#14](../issues/14)) 
| Skullgirls | **Y** | intel | ernestask |
| Source Engine games (_Half-Life 2, Counter-Strike: Source/GO, etc._) | **Y** (nvidia), **N** (amd), **Y** (intel) | nvidia-381-22, amd, intel | @TingPing (nvidia), @sterdev (amd), @ernestask (intel) | Not launching on AMD due to S3TC issue ([#2](../issues/2))
| SpeedRunners | **Y** | intel | @jjardon |
| Stellaris | **Y** | intel | @dal00 | Looks good in wayland, but had to apply [this workaround](https://steamcommunity.com/app/281990/discussions/0/343786746017226870/)
| Streets of Rogue | **Y** | amd | @sterdev | Possible issues with lighting and textures on 32-bit that don't affect overall playability due to S3TC issue ([#2](../../issues/2)) 
| Super Meat Boy | **Y** | nvidia-381-22 | @mople71 |
| Super Time Force Ultra | **Y** | intel | @jurf |
| Team Fortress 2 | **Y** | nvidia-381-22 | @mople71 |
| Terraria | **Y** | nvidia-381-22 | @mople71 |
| Thomas Was Alone | **Y** | intel | @jurf |
| Tomb Raider | **Y** (nvidia), **Partial** (intel) | nvidia-381-22, intel | @feaneron (nvidia, intel) | Missing textures on intel sometimes (possibly [#2](../issues/2))
| Torchlight 2 | **N** | amdgpu | @pshpsh | libfontconfig error (solution [here](../issues/95#issuecomment-397760877))
| Transistor | **Y** | amd | @sterdev | May not work properly on a 32-bit systems due to S3TC issue ([#2](../issues/2)) 
| Turmoil | **Y** | intel | @jjardon |
| Unturned | **Y** | nvidia-381-22 | @mople71 |
| World of Goo | **Y** | nvidia-381-22, intel | @mople71, @jurf |
| Xcom 2 | **Y** | nvidia-381-22 | @sousuke88 | Perfect
| Yooka-Laylee | **Y** | intel | @jjardon |
| Zen Bound 2 | **Y** | | @feaneron |