This is not an exhaustive list but should give a rough idea of common problems with native games (for non-native games please use the [Steam Play list](https://github.com/flathub/com.valvesoftware.Steam/wiki/Tested-games-from-Steam-Play)). Anybody can extend this list but try to keep sorted and add notes why a game doesn't work or reference issues opened over it.

Nvidia users can get the driver version from flatpak --gl-drivers. Intel/AMD users can just use intel and amd for now.

| Game | Works | Driver | Tester | Notes |
| ---- | :---: | ------ | ------ | ----- |
| [Alien Isolation](https://store.steampowered.com/app/214490/Alien_Isolation/) | **N**, **Y** (nvidia) | amdgpu, nvidia-396-24, nvidia-410-78 | gerry, Pshemas, @har9862 | Doesn't Open `error while loading shared libraries: libjpeg.so.8: cannot open shared object file: No such file or directory` |
| [Amnesia: A Machine for Pigs](https://store.steampowered.com/app/239200/Amnesia_A_Machine_for_Pigs/) | **Y** | amdgpu | gerry | Perfect |
| [Amnesia: The Dark Descent](https://store.steampowered.com/app/57300/Amnesia_The_Dark_Descent/) | **Y** | amdgpu | gerry | Perfect |
| [Among Us](https://store.steampowered.com/app/945360/Among_Us/) | **Y** | amdgpu | @4ndyZ | Perfect |
| [Antichamber](https://store.steampowered.com/app/219890/Antichamber/) | **Y** | intel | @joaquimrocha | Took a bit to load (GNOME warned about the irresponsiveness), but then it loaded and was fine. |
| [Arma 3](https://store.steampowered.com/app/107410/Arma_3/) | **Y** | amdgpu, nvidia-410-78 | gerry, @har9862 | Perfect |
| [Audiosurf 2](https://store.steampowered.com/app/235800/Audiosurf_2/) | **Y** | nvidia-381-22 | @TingPing | |
| [Audiosurf 2](https://store.steampowered.com/app/235800/Audiosurf_2/) | **N** | amdgpu | gerry | Doesn't Open `Error in ./Audiosurf2.x86_64': munmap_chunk(): invalid pointer: 0x00007f5dfdd8ef40` |
| [Avicii Invector](https://store.steampowered.com/app/986800/AVICII_Invector/) | **N** | nvidia-495-44 | CTristan | Initial intro level plays fine, but when at the main menu selecting either Singleplayer or Multiplayer just shows a constantly-looping background and controls lock up. [Issue #847](https://github.com/flathub/com.valvesoftware.Steam/issues/847) |
| [Awesomenauts - the 2D moba](https://store.steampowered.com/app/204300/Awesomenauts__the_2D_moba/) | **N** | amdgpu | gerry | Doesn't Open `error while loading shared libraries: libGLU.so.1: cannot open shared object file: No such file or directory` |
| [Baba Is You](https://store.steampowered.com/app/736260/Baba_Is_You/) | **Y** | amdgpu | @moviuro | Perfect |
| [BADLAND: Game of the Year Edition](https://store.steampowered.com/app/269670/BADLAND_Game_of_the_Year_Edition/) | **Y** | amdgpu | gerry | Perfect |
| Ballistic Overkill | **Y**(nvidia) | nvidia-396-51 | @Amosar | (nvidia) no issue |
| [Bastion](https://store.steampowered.com/app/107100/Bastion/) | **Y**, **Y** (nvidia) | amdgpu, intel, nvidia | gerry, @jurf, Pshemas | |
| [Battle Chasers: Nightwar](https://store.steampowered.com/app/451020/Battle_Chasers_Nightwar/) | **Y** | nvidia-390-77 | Pshemas | |
| [BattleBlock Theater](https://store.steampowered.com/app/238460/BattleBlock_Theater/) | **N**, **Y** (nvidia) | amdgpu, nvidia | gerry, user5145 | (nvidia) Perfect. (amdgpu) Doesn't Open `error while loading shared libraries: libsteam_api.so: cannot open shared object file: No such file or directory` |
| [The Binding of Isaac: Rebirth](https://store.steampowered.com/app/250900/The_Binding_of_Isaac_Rebirth/) | **Y** | nvidia-381-22, amdgpu | @TingPing, gerry | Perfect |
| [Black Mesa](https://store.steampowered.com/app/362890/Black_Mesa/) | **Y** | amdgpu | gerry | Perfect |
| [Black Mesa](https://store.steampowered.com/app/362890/Black_Mesa/) | **Y** | intel | @XenoBino | UI is flickery and dynamic tone mapping is not adjusting properly (always on lowest). Can be fixed by running a few commands see [this thread](https://steamcommunity.com/app/362890/discussions/0/1621724915780751351/#c1744483505470636239). |
| [Blaze Rush](https://store.steampowered.com/app/302710/BlazeRush/) | **Y** | amdgpu | gerry | Perfect |
| [Bioshock Infinite](https://store.steampowered.com/app/8870/BioShock_Infinite/) | **Partial**, **Y** | amdgpu, nvidia-390-77 | gerry, Pshemas | Game loads but fps is unplayable. Works ok on nvidia |
| [Borderlands 2](https://store.steampowered.com/app/49520/Borderlands_2/) | **Partial** | nvidia-381-22 | @taea00 | Crashing during download at the start screen, but if it is offline the game seems to run fine |
| [Borderlands 2](https://store.steampowered.com/app/49520/Borderlands_2/) | **Partial** | amdgpu | gerry | Crashes at checking for game updates part of game load up. Offline Perfect |
| [Borderlands 2](https://store.steampowered.com/app/49520/Borderlands_2/) | **Y** | nvidia-387.22, amdgpu | @Clind99, @moviuro | Perfect. @moviuro didn't try multiplayer game |
| [Borderlands: The Pre-Sequel](https://store.steampowered.com/app/261640/Borderlands_The_PreSequel/) | **Partial** | nvidia-381-22 | @taea00 | Crashing during download at the start screen, but if it is offline the game seems to run fine |
| [Borderlands: The Pre-Sequel](https://store.steampowered.com/app/261640/Borderlands_The_PreSequel/) | **Y** | amdgpu | @moviuro | Perfect, not tested multiplayer game |
| [Braid](https://store.steampowered.com/app/26800/Braid/) | **Y** | amdgpu | @asreich | Perfect |
| [Broforce](https://store.steampowered.com/app/274190/Broforce/) | **Y**, **Y** (nvidia) | intel, nvidia-390-77 | @lexruee, Pshemas | |
| [Broforce](https://store.steampowered.com/app/274190/Broforce/) | **N** | amdgpu | gerry | Doesn't Open ``Error in `./Broforce.x86_64': free(): invalid size: 0x00007fac8fd5e520`` |
| [Broken Sword 5 - the Serpent's Curse](https://store.steampowered.com/app/262940/Broken_Sword_5__the_Serpents_Curse/) | **Y** | amdgpu | @AsciiWolf | Perfect |
| [Buckshot Roulette](https://store.steampowered.com/app/2835570/Buckshot_Roulette/) | **Y** | nvidia-595.84 | todd | Perfect |
| [The Cave](https://store.steampowered.com/app/221810/The_Cave/) | **Y** | amdgpu | gerry | Perfect |
| [Chaos Reborn](https://store.steampowered.com/app/319050/Chaos_Reborn/) | **N** | amdgpu | gerry | Doesn't Open `Unable to preload the following plugins: ScreenSelector.so` |
| [Cities: Skylines](https://store.steampowered.com/app/255710/Cities_Skylines/) | **N**,  **Y** (nvidia) | amdgpu, nvidia-396-24 | gerry, Pshemas | Doesn't Open ``*** Error in `./Cities.x64': munmap_chunk(): invalid pointer: 0x00007f32f38e8170 ***``. Perfect on Nvidia 396.24 (OpenSUSE Leap15) |
| [Sid Meier's Civilization® V](https://store.steampowered.com/app/8930/Sid_Meiers_Civilization_V/) | **Partial**, **Partial** | intel, nvidia | @jurf, @cheese, user5145 | (nvidia) Crackling sound at first run. (intel) No text in GUI. (No text at fisrt run. Text appears since second run. @cheese) |
| [Sid Meier's Civilization® VI](https://store.steampowered.com/app/289070/Sid_Meiers_Civilization_VI/) | **Y** | nvidia-460-73-01 | @david-waterworth | Perfect |
| [Sid Meier's Civilization®: Beyond Earth](https://store.steampowered.com/app/65980/Sid_Meiers_Civilization_Beyond_Earth/) | **Y** | nvidia | djviking775 | Perfect |
| [ClusterTruck](https://store.steampowered.com/app/397950/Clustertruck/) | **Y** | nvidia-381-22 | @TingPing | |
| [ClusterTruck](https://store.steampowered.com/app/397950/Clustertruck/) | **N** | amdgpu | gerry | Doesn't Open ``*** Error in `./Clustertruck.x86_64': free(): invalid size: 0x00007ff82401a140 ***`` |
| [Company of Heroes 2](https://store.steampowered.com/app/231430/Company_of_Heroes_2/) | **Y** | amdgpu | gerry | Perfect |
| CS:GO | **Y** | amdgpu, intel | gerry (amdgpu), ernestask (intel) | Perfect |
| [CS2D](https://store.steampowered.com/app/666220/CS2D/) | **Y** | intel | @akosiaris | Perfect |
| [Crash Drive 3](https://store.steampowered.com/app/346820/Crash_Drive_3/) | **Y** | amdgpu | @AsciiWolf | Perfect |
| [Crusader Kings II](https://store.steampowered.com/app/203770/Crusader_Kings_II/) | **Y** | amdgpu | gerry | Perfect |
| [Darkest Dungeon](https://store.steampowered.com/app/262060/Darkest_Dungeon/) | **Y** | amdgpu | @asreich | Perfect |
| [Dead Cells](https://store.steampowered.com/app/588650/Dead_Cells/) | **Y** | intel | @johnchristopher | Perfect |
| Descent: Underground | **N** | amdgpu | gerry | Doesn't Open |
| [Deus Ex: Mankind Divided](https://store.steampowered.com/app/337000/Deus_Ex_Mankind_Divided/) | **Y**, **Y** | amdgpu, nvidia-390-77 | gerry, Pshemas | Perfect |
| DiRT 4 | **Y** | amdgpu | @AsciiWolf | Perfect |
| [DiRT Rally 2.0](https://store.steampowered.com/app/690790/DiRT_Rally_20/) | **Y** | amdgpu | gerry | Perfect |
| [Distance](https://store.steampowered.com/app/233610/Distance/) | **Y** | amdgpu | etam | Perfect |
| [Divinity: Original Sin - Enhanced Edition](https://store.steampowered.com/app/373420/Divinity_Original_Sin__Enhanced_Edition/) | **Partial** | amdgpu | gerry | It works but requires hacks regardless of flatpak or not. Might be wise to ignore testing this. |
| [Don't Starve](https://store.steampowered.com/app/219740/Dont_Starve/) | **Y** | amdgpu | gerry | Perfect |
| [Door Kickers](https://store.steampowered.com/app/248610/Door_Kickers/) | **Y** | amdgpu | gerry | Perfect |
| [Dota 2](https://store.steampowered.com/app/570/Dota_2/) | **Y** | amdgpu, nvidia-530-41-03 | gerry, @eyenpi, @asreich | Perfect |
| [Dota Underlords](https://store.steampowered.com/app/1046930/Dota_Underlords/) | **Y** | amdgpu | @kdeleteme | Might not work with the radeon module on some older cards. |
| [Dreamfall Chapters](https://store.steampowered.com/app/237850/Dreamfall_Chapters/) | **Y** | nvidia-410-78 | @har9862 | Perfect |
| [Dying Light](https://store.steampowered.com/app/239140/Dying_Light/) | **N**, **Y** (nvidia) | amdgpu, nvidia-396-24 | gerry, Pshemas | Seems broken on amdgpu regardless. |
| [Dustforce DX](https://store.steampowered.com/app/65300/Dustforce_DX/) | **Y** | nvidia-381-22 | @mople71 | |
| [Total War: EMPIRE - Definitive Edition](https://store.steampowered.com/app/10500/Total_War_EMPIRE__Definitive_Edition/) | **Partial** | amdgpu | gerry | Everything is fine but fonts aren't legible |
| [Europa Universalis IV](https://store.steampowered.com/app/236850/Europa_Universalis_IV/) | **Y** | amdgpu | gerry | Perfect |
| [Endless Sky](https://store.steampowered.com/app/404410/Endless_Sky/) | **Y** | intel | @akosiaris | Perfect |
| [Faeria](https://store.steampowered.com/app/397060/Faeria/) | **N** | amdgpu | gerry | Doesn't Open `Unable to preload the following plugins: ScreenSelector.so` |
| [Farlight 84](https://store.steampowered.com/app/1928420/Farlight_84/) | **Y** | nvidia-545.29.06 | joshii-h | as of the moment only tested in a tiling Window manager, there the launch option '-windowed' is required to interact with the game. will update |
| [FTL: Faster Than Light](https://store.steampowered.com/app/212680/FTL_Faster_Than_Light/) | **Y** | amdgpu, nvidia | gerry, user5145 | Perfect |
| [Game Dev Tycoon](https://store.steampowered.com/app/239820/Game_Dev_Tycoon/) | **N** | nvidia | user5145 | libgtk-x11-2.0.so.0: cannot open shared object file: No such file or directory, [fix](../issues/206#issuecomment-423432219) |
| GRID Autosport | **Y** | amdgpu, nvidia-435-17 | gerry, @qcloutier | |
| GoldSource games (Half-Life 1, Counter-Strike 1.6, etc.) | **Y** | amd, intel | @ster (amd), @lexruee (intel) | |
| [Grim Fandango Remastered](https://store.steampowered.com/app/316790/Grim_Fandango_Remastered/) | **Y** | amd | @nanonyme | |
| [Grow Home](https://store.steampowered.com/app/323320/Grow_Home/) | **N** | amdgpu | gerry | Doesn't Open `error while loading shared libraries: libGLU.so.1: cannot open shared object file: No such file or directory` |
| [Half-Life](https://store.steampowered.com/app/70/HalfLife/) | **Y** | intel | @jurf | |
| [Half-Life 2](https://store.steampowered.com/app/220/HalfLife_2/) | **Y** | amdgpu, nvidia | gerry, user5145 | Perfect |
| [Hearts of Iron IV](https://store.steampowered.com/app/394360/Hearts_of_Iron_IV/) | **Y** | amdgpu | sat3ll | |
| [HIVESWAP: ACT 1](https://store.steampowered.com/app/623940/HIVESWAP_ACT_1/) | **Y** | intel | @pablox-cl | Perfect |
| [Hollow Knight](https://store.steampowered.com/app/367520/Hollow_Knight/) | **Y** | amdgpu | @asreich | Perfect |
| [Hotline Miami](https://store.steampowered.com/app/219150/Hotline_Miami/) | **Y** | amd | @sterdev | |
| [Hotline Miami 2: Wrong Number](https://store.steampowered.com/app/274170/Hotline_Miami_2_Wrong_Number/) | **Y** | amd | @sterdev | |
| [Insurgency](https://store.steampowered.com/app/222880/Insurgency/) | **Partial** | amdgpu | gerry | Seems to work ok but fps seems lower. |
| [Ironclad Tactics](https://store.steampowered.com/app/226960/Ironclad_Tactics/) | **Y** | intel | @pablox-cl | Perfect |
| Invisible Inc. | **Y** | nvidia-390-77 | Pshemas | |
| [Keep Talking and Nobody Explodes](https://store.steampowered.com/app/341800/Keep_Talking_and_Nobody_Explodes/) | **Y** | nvidia-387.22 | @Clind99 | Perfect |
| [Ken Follett's The Pillars of Earth](https://store.steampowered.com/app/234270/Ken_Folletts_The_Pillars_of_the_Earth/) | **Y** | intel | @pablox-cl | Perfect |
| [Kerbal Space Program](https://store.steampowered.com/app/220200/Kerbal_Space_Program/) | **Y** | intel | @akosiaris | Perfect |
| [Left 4 Dead 2](https://store.steampowered.com/app/550/Left_4_Dead_2/) | **Y** | amdgpu | @AsciiWolf | Perfect |
| [Left 4 Dead 2](https://store.steampowered.com/app/550/Left_4_Dead_2/) | **Y** | intel | @XenoBino | Maps are too dark (sometimes pitch black). Can be mitigated with `-vulkan` launch option |
| [LIMBO](https://store.steampowered.com/app/48000/LIMBO/) | **Y** | intel, nvidia | @cheese, user5145 | Perfect |
| [LISA: The Painful](https://store.steampowered.com/app/335670/LISA_The_Painful/) | **Y** | intel | @pablox-cl | Has some issues with font rendering. Can be workaround with `--solidFonts=true` in launch options. See [here](https://steamcommunity.com/app/335670/discussions/0/611696927917960741/) for more information and other possible alternatives. |
| [Little Racers STREET](https://store.steampowered.com/app/262690/Little_Racers_STREET/) | **N** | nvidia-381-22 | @TingPing | GL related crash in XNA. [Possible workaround](https://www.reddit.com/r/linux_gaming/comments/6ti5b1/little_racers_street_doesnt_even_start/?st=j6bgg8bm&sh=7afa0db1) |
| [LUFTRAUSERS](https://store.steampowered.com/app/233150/LUFTRAUSERS/) | **Y** | intel | @jurf | |
| [Mad Max](https://store.steampowered.com/app/234140/Mad_Max/) | **Y** | nvidia-390-77, nvidia-410-78 | Pshemas, @har9862 | Vulkan version works too. |
| [Middle-earth™: Shadow of Mordor™](https://store.steampowered.com/app/241930/Middleearth_Shadow_of_Mordor/) | **Y** | nvidia-381-22 | @TingPing | |
| [Mini Metro](https://store.steampowered.com/app/287980/Mini_Metro/) | **Y** | nvidia-396-51 | @Amosar | Perfect |
| [Neverwinter Nights: Enhanced Edition](https://store.steampowered.com/app/704450/Neverwinter_Nights_Enhanced_Edition/) | **N** | intel | MrSAndersson | Crash on start and spits out a debug file |
| [Night in the Woods](https://store.steampowered.com/app/481510/Night_in_the_Woods/) | **Y** | amdgpu | @AsciiWolf | Perfect |
| [Northgard](https://store.steampowered.com/app/466560/Northgard/) | **Y** | intel | i84c0re | |
| [Nuclear Throne](https://store.steampowered.com/app/242680/Nuclear_Throne/) | **Y** | intel | @jurf | |
| [Opus Magnum](https://store.steampowered.com/app/558990/Opus_Magnum/) | **Y** | intel | @pablox-cl | Perfect |
| [Outland](https://store.steampowered.com/app/305050/Outland/) | **Y** | intel | @jjardon | |
| [Overcooked! 2](https://store.steampowered.com/app/728880/Overcooked_2/) | **Y** | intel | @jjardon | |
| [Oxygen Not Included](https://store.steampowered.com/app/457140/Oxygen_Not_Included/) | **N** (amdgpu), **Y** (nvidia) | amdgpu, nvidia-550-163-01 | @sandorex, @edysli | Freezes the system on world creation/load while spamming journal about errors `[drm:amdgpu_job_timedout [amdgpu]] *ERROR* ring gfx timeout, but soft recovered` |
| [Papers, Please](https://store.steampowered.com/app/239030/Papers_Please/) | **Y** | intel | @lollofra | Perfect |
| [Path of Exile](https://store.steampowered.com/app/238960/Path_of_Exile/) | **Y** | intel, amdgpu | @henfen, @moviuro | Perfect |
| [Planetary Annihilation: TITANS](https://store.steampowered.com/app/386070/Planetary_Annihilation_TITANS/) | **N** | intel | @pablox-cl | Throws error code basil, even when the integrity is checked as suggested by their FAQ. |
| [Portal](https://store.steampowered.com/app/400/Portal/) | **Y** | intel | @Exalm | Perfect |
| [Portal 2](https://store.steampowered.com/app/620/Portal_2/) | **Y** | nvidia-387.22 | @Clind99 | Minor display bug in some menu writings and on-screen keys indications |
| [Portal 2 ](https://store.steampowered.com/app/620/Portal_2/) | **Y** | intel | @XenoBino | Maps are too dark (sometimes pitch black). Can be mitigated with `-vulkan` launch option |
| [Railway Empire](https://store.steampowered.com/app/503940/Railway_Empire/) | **Y** | nvidia-460-73-01 | @david-waterworth | |
| [Ravenfield](https://store.steampowered.com/app/636480/Ravenfield/) | **Y** | intel | @lexruee | |
| [Red Eclipse](https://store.steampowered.com/app/967460/Red_Eclipse/) | **Y** | amdgpu | @AsciiWolf | Perfect |
| [Resident Evil 2](https://store.steampowered.com/app/883710/Resident_Evil_2/) | **N** | amd | @m0nt3sh0t | Rendering issues with RADV needs Mesa 18.3.3 or newer to resolve, otherwise the game would work fine. Game launches correctly with mfplat work arounds. |
| [Revenge of the Titans](https://store.steampowered.com/app/93200/Revenge_of_the_Titans/) | **N** | any | @Alexander-Wilms | java.lang.UnsatisfiedLinkError: /home/[...]/steamapps/common/Revenge of the Titans/lib/i386/libawt_xawt.so: libXext.so.6: cannot open shared object file: No such file or directory |
| [Rimworld](https://store.steampowered.com/app/294100/RimWorld/) | **Y** | amdgpu, intel | @EspadaV8, MrSAndersson | Flawless |
| [Rise of the Tomb Raider™](https://store.steampowered.com/app/391220/Rise_of_the_Tomb_Raider/) | **Partial**, **Y** (nvidia) | amdgpu, nvidia-390-77 | @Ozymandias117, Pshemas | Requirements list Mesa 17.3.5 or newer. Does not start with default runtime. Adding org.freedesktop.Platform.GL.default runs, but slowly and with lighting glitches |
| Rocket League | **Y** | amdgpu | @verbumfeit | |
| [Serious Sam Fusion 2017 (beta)](https://store.steampowered.com/app/564310/Serious_Sam_Fusion_2017_beta/) | **Y** | amd | @sterdev | The game prompts license check failure error when trying to get to the main menu ([#14](../issues/14)) |
| [Shank](https://store.steampowered.com/app/6120/Shank/) | **Y** | amdgpu | sat3ll | |
| [ShellShock Live](https://store.steampowered.com/app/326460/ShellShock_Live/) | **Y** | amdgpu | @4ndyZ | Perfect |
| [Skullgirls 2nd Encore](https://store.steampowered.com/app/245170/Skullgirls_2nd_Encore/) | **Y** | intel | ernestask | |
| [Slay the Spire](https://store.steampowered.com/app/646570/Slay_the_Spire/) | **Y** | intel | MrSAndersson | Flawless |
| Source Engine games (_Half-Life 2, Counter-Strike: Source/GO, etc._) | **Y** (nvidia), **Y** (intel) | nvidia-381-22, amd, intel | @TingPing (nvidia), @ernestask (intel) | |
| [SpaceChem](https://store.steampowered.com/app/92800/SpaceChem/) | **Y** | intel | @pablox-cl | Perfect |
| [SpeedRunners](https://store.steampowered.com/app/207140/SpeedRunners/) | **Y** | intel | @jjardon | |
| [Splitgate](https://store.steampowered.com/app/677620/Splitgate/) | **Y** | amdgpu | @AsciiWolf | Perfect |
| [StarConflict](https://store.steampowered.com/app/212070/Star_Conflict/)| **Partial**| intel| @akosiaris| Game crashes after having reached a certain level and trying to play other than the basic missions |
| [Stellaris](https://store.steampowered.com/app/281990/Stellaris/) | **Y** | intel, amdgpu | @dal00, @moviuro, @asreich | Looks good in wayland, but had to apply [this workaround](https://steamcommunity.com/app/281990/discussions/0/343786746017226870/) // OK on Xorg, but fullscreen on bspwm is unstable; must set Stellaris' game window to be "windowed" // No problems on Wayland Fullscreen |
| [Sven Co-op](https://store.steampowered.com/app/225840/Sven_Coop/) | **Y** | intel | @XenoBino | Perfect |
| [SUNLESS SEA](https://store.steampowered.com/app/304650/SUNLESS_SEA/) | **Y** | amdgpu | sat3ll | |
| [Super Meat Boy](https://store.steampowered.com/app/40800/Super_Meat_Boy/) | **Y** | nvidia-381-22 | @mople71 | |
| [Super Time Force Ultra](https://store.steampowered.com/app/250700/Super_Time_Force_Ultra/) | **Y** | intel | @jurf | |
| [Surviving Mars](https://store.steampowered.com/app/464920/Surviving_Mars/) | **Y** | nvidia-410-78 | @har9862 | Perfect |
| [Team Fortress 2](https://store.steampowered.com/app/440/Team_Fortress_2/) | **Y** | nvidia-381-22, nvidia-515-57 nvidia-570-144 | @mople71, @overwatcheddude @ShaunRoselt | Perfect |
| [Terraria](https://store.steampowered.com/app/105600/Terraria/) | **Y** | nvidia-381-22 | @mople71 | |
| [The Talos Principle](https://store.steampowered.com/app/257510/The_Talos_Principle/) | **Y** | amdgpu | sat3ll, @asreich | Perfect |
| [This War of Mine](https://store.steampowered.com/app/282070/This_War_of_Mine/) | **Y** | amdgpu | @asreich | Perfect |
| [TIS-100](https://store.steampowered.com/app/370360/TIS100/) | **Y** | intel | @pablox-cl | Perfect |
| [Thomas Was Alone](https://store.steampowered.com/app/220780/Thomas_Was_Alone/) | **Y** | intel | @jurf | |
| [Tomb Raider](https://store.steampowered.com/app/203160/Tomb_Raider/) | **Y** (nvidia) | nvidia-381-22| @feaneron (nvidia) | |
| [Torchlight II](https://store.steampowered.com/app/200710/Torchlight_II/) | **N** | amdgpu, nvidia-410-57 | @pshpsh, user5145 | libfontconfig error (solution [here](../issues/95#issuecomment-397760877)) |
| [Transistor](https://store.steampowered.com/app/237930/Transistor/) | **Y** | amdgpu | sat3ll | |
| [Turmoil](https://store.steampowered.com/app/361280/Turmoil/) | **Y** | intel | @jjardon | |
| [Two Point Hospital](https://store.steampowered.com/app/535930/Two_Point_Hospital/) | **Y** | nvidia-410-78 | @har9862 | Perfect |
| [Unturned](https://store.steampowered.com/app/304930/Unturned/) | **Y** | nvidia-381-22 | @mople71 | |
| [Valheim](https://store.steampowered.com/app/892970/Valheim/) | **Y** | amdgpu | @AsciiWolf | Perfect |
| [War Thunder](https://store.steampowered.com/app/236390/War_Thunder/) | **Y** | amdgpu | @julianbarg | Flawless |
| [Wasteland 2: Directors Cut](https://store.steampowered.com/app/240760/Wasteland_2_Directors_Cut/) | **Y** | nvidia-390-87, amdgpu | @good-old-music, @moviuro | |
| [World of Goo](https://store.steampowered.com/app/22000/World_of_Goo/) | **Y** | nvidia-381-22, intel | @mople71, @jurf | |
| [Worms W.M.D](https://store.steampowered.com/app/327030/Worms_WMD/) | **Y** | intel | i84c0re | [#252](https://github.com/flathub/com.valvesoftware.Steam/issues/252) |
| [XCOM 2](https://store.steampowered.com/app/268500/XCOM_2/) | **Y** | nvidia-381-22, amdgpu | @sousuke88, @espadav8, @vinzv | Perfect |
| [Yooka-Laylee](https://store.steampowered.com/app/360830/YookaLaylee/) | **Y** | intel | @jjardon | |
| [Zen Bound 2](https://store.steampowered.com/app/61600/Zen_Bound_2/) | **Y** | | @feaneron | |
| [POSTAL 2](https://store.steampowered.com/app/223470/POSTAL_2/) |**Y**|Intel| @LeandoStanger| Perfect |
| [The Long Dark](https://store.steampowered.com/app/305620/The_Long_Dark/) | **Y** | Nvidia | @LLNet | Perfect |
| [Satisfactory](https://store.steampowered.com/app/526870/Satisfactory/) | **Y** | amdgpu | @hannescam | Perfect |
| [Subnautica Below Zero](https://store.steampowered.com/app/848450/Subnautica_Below_Zero/) | **Y** | amdgpu | @hannescam | Perfect |
| [Factorio](https://store.steampowered.com/app/427520/Factorio/) | **Y** | amdgpu | @hannescam | Perfect |
| [Dyson Sphere Program](https://store.steampowered.com/app/1366540/Dyson_Sphere_Program/) | **Y** | amdgpu | @hannescam | Perfect |
| [Planet Crafter](https://store.steampowered.com/app/1284190/The_Planet_Crafter/) | **Y** | amdgpu | @hannescam | Perfect |