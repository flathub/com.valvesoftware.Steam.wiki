## I don't have any bluetooth support for my Steam Controller
For now bluetooth support isn't available by default. See (#88)[https://github.com/flathub/com.valvesoftware.Steam/issues/89].
You can manually enable it through sudo flatpak override --allow=bluetooth com.valvesoftware.Steam. Note that this requires a very new version of Flatpak and running this command in Flatpak 0.10.2 or older will most likely prevent Steam from starting at all.

## I'm having strange library loading issues
First of all, make sure you're running Flatpak 0.9.99 or later. If you're not, you should try upgrading. If the problem persists with 0.9.99 or later, file an issue for analysis whether the issue is related to Flatpak, Steam runtime or the game itself.