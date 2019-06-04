## How install Steam Beta
1. Install Flathub Beta
   1. Open the application called 'Terminal'
   2. In this application run the command:
```
flatpak remote-add --user flathub-beta https://flathub.org/beta-repo/flathub-beta.flatpakrepo && flatpak update --appstream
```
2. Install Steam Beta
   1. Open the application called 'Terminal'
   2. In this application run the command:
```
flatpak install --user flathub-beta com.valvesoftware.Steam//beta
```

## How run Steam Beta
   1. Open the application called 'Terminal'
   2. In this application run the command:
```
flatpak run com.valvesoftware.Steam//beta
```

## I got my Flatpak application into a bad shape and want to start from scratch
To reset Steam Beta for a clean install and settings try:

    flatpak run com.valvesoftware.Steam//beta --reset