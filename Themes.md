### Summary

This repository now hosts a database of themes you can apply from within your device! Starting in CL v112 Alpha 6, the theme menu is now located in the Customization menu. Before, themes were located in the Frontend menu and only worked for Retro Game Platforms, now they work with apps too!

### Technical Overview

All themes are stored in this repository in the themes folder. The theme folder includes a themes.json file that lists the available themes and a folder for each theme. The old method of theming still has a folder here called "platform_icons_packs" that will be removed in the next few weeks.

Each theme consists of a theme.json file that lists the theme metadata, a preview image, and folders for icons, banners, and posters. Only images are supported for now, with more planned for the future. generate_indicies.py is a simple python script that generates the main themes.json file and fills in the image filenames for each theme.json. This script should be run after any change is made to a theme.