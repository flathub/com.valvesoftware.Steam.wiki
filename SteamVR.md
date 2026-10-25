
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

#### Unable to write path registry

This is often caused by using WiVRn or similar applications. The solution is to delete the openvr folder. Steam will then recreate it with the right permissions. 

```
rm -r ~/.var/app/com.valvesoftware.Steam/.config/openvr/
```