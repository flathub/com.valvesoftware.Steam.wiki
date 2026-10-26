
### Setup

When running in Flatpak, SteamVR needs extra steps. After installing SteamVR, run the following command in your terminal:

```sh
sudo setcap CAP_SYS_NICE+eip ~/.var/app/com.valvesoftware.Steam/data/Steam/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher
```

This command is supposed to be run by SteamVR, but due to the lack of sudo access within the Flatpak sandbox, it must be run outside of the Flatpak sandbox. After running the command, run SteamVR once then close it.

### SteamVR custom launch arguments

At the time of writing SteamVR needs some custom launch arguments to work on linux. 

```
~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/SteamVR/bin/vrmonitor.sh %command%
```

### SteamVR issues

If you have issues with SteamVR, you can run Steam in a terminal to have more logs. 

#### OpenXR games not working

There's currently an issue with SteamVR preventing it from setting the current OpenXR runtime. This prevent some games from detecting your headset. The solution is to manually copy the file, which is what SteamVR is supposed to do itself. 

```
mkdir -p ~/.var/app/com.valvesoftware.Steam/.config/openxr/1/ && cp ~/.var/app/com.valvesoftware.Steam/.steam/steam/steamapps/common/SteamVR/steamxr_linux64.json ~/.var/app/com.valvesoftware.Steam/.config/openxr/1/active_runtime.json
```

#### Black desktop in VR

Steam had trouble to get the desktop and other windows than itself when using Wayland. To fix this issue, start Steam with the -pipewire flag. 
```
flatpak run com.valvesoftware.Steam -pipewire
```

#### Unable to write path registry

This is often caused by using WiVRn or similar applications. The solution is to delete the openvr folder. Steam will then recreate it with the right permissions. 

```
rm -r ~/.var/app/com.valvesoftware.Steam/.config/openvr/
```