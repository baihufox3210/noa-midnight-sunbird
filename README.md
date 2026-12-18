# Noa Midnight for Sunbird

A dark blue-violet theme for Discord Phoenix. It pairs Spectral for Latin text with LXGW WenKai TC for Traditional Chinese and uses JetBrains Mono for code when installed.

## Installation

1. [Download the ZIP](https://github.com/baihufox3210/noa-midnight-sunbird/archive/refs/heads/main.zip) and extract it.
2. In Discord, go to **User Settings → Sunbird → Themes** and open the themes folder. If the Themes tab is missing, enable `desktop-themes` under **Plugins**.
3. Copy `noa-midnight.theme.css`, `wallpaper.jpg`, and the `fonts/` folder into the themes folder. Select **Noa Midnight**.
4. To display the wallpaper, enable [shader-background](https://github.com/sunbird-tools/plugins), approve it in Sunbird when prompted, and restart Discord.

## Wallpaper

The theme includes a blue-violet gradient. To use your own JPEG or PNG, place it in the themes folder and update the `@image "wallpaper.jpg"` line at the top of the theme file.

## Fonts

Open `zh-font-preview.html` from the extracted ZIP to compare Traditional Chinese fonts alongside Spectral. The preview loads fonts from Google Fonts.

The bundled font combines [Spectral](https://github.com/productiontype/Spectral) and [LXGW WenKai TC](https://github.com/lxgw/LxgwWenKaiTC). Both SIL Open Font Licenses are in [fonts/](fonts/).

Tested with Sunbird on Linux x86-64. Wallpaper support depends on the background plugin and your platform.
