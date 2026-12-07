# Migrating the desktop configuration

`current/` follows the source user's home directory layout. `current/packages-reference.txt` lists packages as a reference. `old/` belongs to the previous bspwm setup and is kept as an archive.

## Prepare the target machine

1. Check the distribution, Plasma version, display geometry and scale, GPU, and available sensors.
2. Back up the settings you plan to replace. Preserve existing app data and apply individual files from `current/.config/` and `current/.local/share/`.
3. Adapt source home-directory paths to the destination user. Check references to `/usr/share`, wallpaper files, and system themes.
4. Check `kdeglobals`, `plasmarc`, GTK and Kvantum theme settings. Alacritty expects JetBrainsMono Nerd Font Mono. Plasma settings reference Inter and SFNS Display. Use installed equivalents where needed.

## Recreate the panel and shell settings

- Match `lastScreen`, screen assignments, and Plasma containment IDs to the target display layout. The source machine used multiple displays. Prefer the Plasma scripting API when recreating the panel.
- Discover available sensors with `ksystemstats`. The source uses `cpu/all/usage`, `cpu/all/averageTemperature`, `gpu/gpu0/usage`, `gpu/gpu0/temperature`, `network/all/download`, and `network/all/upload`. GPU numbering and sensor names can differ across machines.
- Fish sources `/usr/share/cachyos-fish-config/cachyos-config.fish` for some prompt and color settings. Install the corresponding package or source it conditionally on other distributions. The LM Studio path is optional.
- Check the Panel Colorizer version against Plasma. The snapshot does not contain its compiled C++ plugin. Widget credits and licenses remain in their respective directories.

After applying settings, check all five desktops, the launcher, tray, clock, labels, sensor readings, and the five-second polling interval. Save work before restarting Plasma or signing out. The original snapshot was reviewed statically and was not tested on the destination laptop.

Account data, credentials, profiles, and shell history should stay on their original machine. Weather widget keys were removed from the export. Configure your own provider key locally if you use the widget.
