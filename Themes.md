### Summary

This repository now hosts a database of themes you can apply from within your device! Starting in CL v112 Alpha 5.6, the theme menu is now located in the Customization menu. Before, themes were located in the Frontend menu and only worked for Retro Game Platforms, now they work with apps too!

<img src="https://github.com/likeich/console-launcher/assets/57882701/b30ca0ad-68ac-4fa8-b8e7-ff517405310d" width="500">

### Technical Overview

All themes are stored in this repository in the themes folder. The theme folder includes a themes.json file that lists the available themes and a folder for each theme. The old method of theming still has a folder here called "platform_icons_packs" that will be removed in the next few weeks.

Each theme consists of a theme.json file that lists the theme metadata, a preview image, and folders for icons, banners, and posters. Only images are supported for now, with more planned for the future. generate_indicies.py is a simple Python script that generates the main themes.json file and fills in the image filenames for each theme.json. This script should be run after any change is made to a theme.

| Theme Root | Individual Theme |
|------------|------------------|
| ![Screenshot 2024-03-29 at 9 47 49 PM](https://github.com/likeich/console-launcher/assets/57882701/682c3eea-0e77-46b2-86ad-bf046991c421) | ![Screenshot 2024-03-29 at 9 49 58 PM](https://github.com/likeich/console-launcher/assets/57882701/d43087b2-36ea-40a5-949a-32d0c84deb27) |
