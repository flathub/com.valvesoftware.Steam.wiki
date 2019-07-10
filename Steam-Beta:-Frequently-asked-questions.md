## How install Steam Beta
1. Install Flathub Beta

**Command:**
```
flatpak remote-add --user flathub-beta https://flathub.org/beta-repo/flathub-beta.flatpakrepo
flatpak update --appstream
```
2. Install Steam Beta

**Command:**
```
flatpak install --user flathub-beta com.valvesoftware.Steam//beta
```

## How run Steam Beta

**Command:**
```
flatpak run com.valvesoftware.Steam//beta
```

## I got my Flatpak application into a bad shape and want to start from scratch
To reset Steam Beta for a clean install and settings try:

**Command:**
```
flatpak run com.valvesoftware.Steam//beta --reset
```

## I want to test the new shader compiler for Mesa by Valve

Note that this is under development and your mileage may vary
```
flatpak remote-add --user freedesktop-sdk https://cache.sdk.freedesktop.org/freedesktop-sdk.flatpakrepo
flatpak install freedesktop-sdk org.freedesktop.Platform.GL.mesa-aco//19.08beta
flatpak install freedesktop-sdk org.freedesktop.Platform.GL32.mesa-aco//19.08beta
```

Uninstallation can be done through
```
flatpak uninstall org.freedesktop.Platform.GL.mesa-aco//19.08beta
flatpak uninstall org.freedesktop.Platform.GL32.mesa-aco//19.08beta
```