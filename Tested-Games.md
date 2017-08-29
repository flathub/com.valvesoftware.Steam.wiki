This is not an exhaustive list but should give a rough idea of common problems. Anybody can extend this list but try to keep sorted and add notes why a game doesn't work or reference issues opened over it.

Nvidia users can get the driver version from `flatpak --gl-drivers`. Intel/AMD users can just use `intel` and `amd` for now.

**NOTE**: All issues related to S3TC *should* be solved with the latest updates now.

| Game | Works | Driver | Tester | Notes |
| ---- | :---: | ------ | ------ | ----- |
| Audiosurf 2 | **Y** | nvidia-381-22 | @TingPing |
| Ballistic Overkill | **Partial** | amd | @sterdev | Missing textures, probably missing S3TC ([#2](../issues/2))
| The Binding of Isaac: Rebirth | **Y** | nvidia-381-22 | @TingPing |
| Borderlands 2 | **Partial** | nvidia-381-22 | @taea00 | Crashing during download at the start screen, but if it is offline the game seems to run fine
| Borderlands: The Pre-Sequel | **Partial** | nvidia-381-22 | @taea00 | Crashing during download at the start screen, but if it is offline the game seems to run fine
| Broforce | **Y** | intel | @lexruee |
| ClusterTruck | **Y** | nvidia-381-22 | @TingPing |
| Dustforce | **Y** | nvidia-381-22 | @mople71 |
| Goat Simulator | **Partial** | intel | @Exalm | Missing textures, probably missing S3TC ([#2](../issues/2))
| GoldSource games (Half-Life 1, Counter-Strike 1.6, etc.) | **Y** | amd, intel | @ster (amd), @lexruee (intel) |
| Grim Fandango remastered | **Y** | amd | @nanonyme | 
| Hotline Miami | **Y** | amd | @sterdev |
| Hotline Miami 2: Wrong Number | **Y** | amd | @sterdev |
| Little Racers STREET | **N** | nvidia-381-22 | @TingPing | GL related crash in XNA. [Possible workaround](https://www.reddit.com/r/linux_gaming/comments/6ti5b1/little_racers_street_doesnt_even_start/?st=j6bgg8bm&sh=7afa0db1) |
| The Long Dark | **Partial** | amd | @sterdev | Missing textures, probably missing S3TC ([#2](../issues/2))
| Middle-Earth: Shadow of Mordor | **Y** | nvidia-381-22 | @TingPing |
| Ravenfield | **Y** | intel | @lexruee |
| Serious Sam Fusion 2017 | **N** | amd | @sterdev | The game prompts license check failure error when trying to get to the main menu ([#14](../issues/14)) 
| Source Engine games (_Half-Life 2, Counter-Strike: Source/GO, etc._) | **Y** (nvidia), **N** (amd), **Partial** (intel) | nvidia-381-22, amd, intel | @TingPing (nvidia), @sterdev (amd), @ernestask (intel) | Not launching on AMD due to S3TC issue ([#2](../issues/2)) <br> Missing textures on intel ([#2](../issues/2))
| SpeedRunners | **Y** | intel | @jjardon |
| Streets of Rogue | **Y** | amd | @sterdev | Possible issues with lighting and textures on 32-bit that don't affect overall playability due to S3TC issue ([#2](../../issues/2)) 
| Super Meat Boy | **Y** | nvidia-381-22 | @mople71 |
| Team Fortress 2 | **Y** | nvidia-381-22 | @mople71 |
| Terraria | **Y** | nvidia-381-22 | @mople71 |
| Tomb Raider | **Y** (nvidia), **Partial** (intel) | nvidia-381-22, intel | @feaneron (nvidia, intel) | Missing textures on intel sometimes (possibly [#2](../issues/2))
| Transistor | **Y** | amd | @sterdev | May not work properly on a 32-bit systems due to S3TC issue ([#2](../issues/2)) 
| Unturned | **Y** | nvidia-381-22 | @mople71 |
| World of Goo | **Y** | nvidia-381-22 | @mople71 |
| Zen Bound 2 | **Y** | | @feaneron |