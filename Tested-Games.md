This is not an exhaustive list but should give a rough idea of common problems. Anybody can extend this list but try to keep sorted and add notes why a game doesn't work or reference issues opened over it.

Nvidia users can get the driver version from `flatpak --gl-drivers`. Intel/AMD users can just use `intel` and `amd` for now.

| Game | Works | Driver | Tester | Notes |
| ---- | :---: | ------ | ------ | ----- |
| Audiosurf 2 | **Y** | nvidia-381-22 | @TingPing |
| Ballistic Overkill | **Partial** | amd | @sterbfly | Missing textures, probably missing S3TC ([#2](../../issues/2))
| The Binding of Isaac: Rebirth | **Y** | nvidia-381-22 | @TingPing |
| ClusterTruck | **Y** | nvidia-381-22 | @TingPing |
| Goat Simulator | **Partial** | intel | @Exalm | Missing textures, probably missing S3TC ([#2](../../issues/2))
| GoldSource games (Half-Life 1, Counter-Strike 1.6, etc.) | **Y** | amd | @ster |
| Hotline Miami | **Y** | amd | @sterbfly |
| Hotline Miami 2: Wrong Number | **Y** | amd | @sterbfly |
| Little Racers STREET | **N** | nvidia-381-22 | @TingPing | GL related crash in XNA |
| The Long Dark | **Partial** | amd | @sterbfly | Missing textures, probably missing S3TC ([#2](../../issues/2))
| Middle-Earth: Shadow of Mordor | **Partial** | nvidia-381-22 | @TingPing | Missing textures, probably missing S3TC ([#2](../../issues/2))
| Serious Sam Fusion 2017 | **N** | amd | @sterbfly | The game prompts license check failure error when trying to get to the main menu ([#14](../../issues/14)) 
| Source Engine games (_Half-Life 2, Counter-Strike: Source/GO, etc._) | **Y** (nvidia), **N** (amd), **Partial** (intel) | nvidia-381-22, amd, intel | @TingPing (nvidia), @sterbfly (amd), @ernestask (intel) | Not launching on AMD due to S3TC issue ([#2](../../issues/2)) <br> Missing textures on intel ([#2](../../issues/2))
| Streets of Rogue | **Y** | amd | @sterbfly | Lighting and texture issues that don't affect overall playability, probably S3TC-related ([#2](../../issues/2)) 
| Transistor | **N** | amd | @sterbfly | Appears to load properly, but the main menu is impossible to navigate through presumably due to the S3TC issue ([#2](../../issues/2)) 
| Zen Bound 2 | **Y** | | @feaneron |