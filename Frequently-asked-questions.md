## lib.so.6 cannot be found
This is caused by Steam app having been installed by something that doesn't correctly follow dependencies and install runtime extensions. If you installed through command-line, update Flatpak and run flatpak update to fix the issue. If you were using some GUI, report a bug against that GUI.

## I got my Flatpak application into a bad shape and want to start from scratch
To reset steam for a clean install and settings try:

    flatpak run com.valvesoftware.Steam --reset

## My controller isn't recognized at all
Most controllers require udev rules installed on the host to be usable. The Flatpak application doesn't have permissions to install udev rules in appropriate locations and udev rules shipped by Steam may also be insufficient without distribution customizations. See discussion in https://github.com/flathub/com.valvesoftware.Steam/issues/8 on locating good udev rules for your system

## I don't have any bluetooth support for my Steam Controller
For now bluetooth support isn't available by default. See [#88](https://github.com/flathub/com.valvesoftware.Steam/issues/89)

You can manually enable it through 

    flatpak --user override --allow=bluetooth com.valvesoftware.Steam.

Note that this requires a very new version of Flatpak and running this command in Flatpak 0.10.2 or older will most likely prevent Steam from starting at all.

## I'm having strange library loading issues
First of all, make sure you're running Flatpak 0.9.99 or later. If you're not, you should try upgrading. If the problem persists with 0.9.99 or later, file an issue for analysis whether the issue is related to Flatpak, Steam runtime or the game itself.

## I can't see any notifications
Notifications are disabled by default but support is built in. You can enable them locally through

    flatpak --user override --talk-name=org.freedesktop.Notifications com.valvesoftware.Steam

## I can't run my games anymore/my games are slow
Some new versions enabled shader cache to run the games faster, see some related issues in [#130](https://github.com/flathub/com.valvesoftware.Steam/issues/130)

It can be manually disabled through:

    flatpak run --env=MESA_GLSL_CACHE_DISABLE=true com.valvesoftware.Steam


## brap: Can't make symlink at $HOME/...
Symlinks in home directory are not supported. See https://github.com/flatpak/flatpak/issues/1658 for Flatpak issue

## Numbers don't look properly localized in Steam
There's a hardcoded LC_NUMERIC=C. See https://github.com/flathub/com.valvesoftware.Steam/issues/62
If you find out the crashes no longer happen with described locales, comment on the case and we workaround might get removed given sufficient testing

## I messed up Steam app with overrides and now it won't start
User overrides are stored in ~/.local/share/flatpak/overrides/