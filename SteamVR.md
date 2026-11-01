SteamVR is currently really unstable on Linux. 
On a fresh install, it can vary between everything working perfectly fine and needing to fix every issue mentioned here. 
If you have too many issues, [starting from scratch](https://github.com/flathub/com.valvesoftware.Steam/wiki#i-got-my-flatpak-application-into-a-bad-shape-and-want-to-start-from-scratch) could decrease the number of workaround needed. 

### Setup

When running in Flatpak, SteamVR needs extra steps. After installing SteamVR, run the following command in your terminal:

```
sudo setcap CAP_SYS_NICE+eip ~/.var/app/com.valvesoftware.Steam/data/Steam/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher
```

This command is supposed to be run by SteamVR, but due to the lack of sudo access within the Flatpak sandbox, it must be run outside of the Flatpak sandbox. After running the command, run SteamVR once then close it.

#### Steam Frame Wireless Adapter and Steam Link Wired on Meta Quest 

If you want to use Steam Remote Play over USB or with the Steam Frame Wireless Adapter, you need to give Steam permissions to NetworkManager. 

```
flatpak override --user --system-talk-name=org.freedesktop.NetworkManager com.valvesoftware.Steam
```

### SteamVR issues

If you have issues with SteamVR, you can run Steam in a terminal to have more logs. 

#### Black desktop in VR

Steam has trouble to get the desktop and other windows than itself when using Wayland. 
To fix this issue, start Steam with the -pipewire flag. 

```
flatpak run com.valvesoftware.Steam -pipewire
```

#### OpenXR games not working

Sometimes, SteamVR is unable to set the current OpenXR runtime. This prevent some games from detecting your headset. 
The solution is to manually copy the file, which is what SteamVR fails to do. 

```
mkdir -p ~/.var/app/com.valvesoftware.Steam/.config/openxr/1/ && cp ~/.var/app/com.valvesoftware.Steam/.steam/steam/steamapps/common/SteamVR/steamxr_linux64.json ~/.var/app/com.valvesoftware.Steam/.config/openxr/1/active_runtime.json
```

#### SteamVR crash at startup

Sometimes SteamVR refuses to start without anything obvious in the logs. 
Adding those launch options often fixes the issue. 

```
~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/SteamVR/bin/vrmonitor.sh %command%
```

#### Unable to write path registry

Sometimes SteamVR has trouble reading the config file. 
The solution is to delete the config folder. Steam will then recreate it with the right permissions. You will keep your Steam settings as this is only for libraries and other stuff. 

```
rm -r ~/.var/app/com.valvesoftware.Steam/.config/
```