# Nagios Light/Dark Theme

This is a modification of the Nagios 4x default `exfoliation` theme. 
It does support light as well as dark mode and will switch based on the CSS media selector `prefers-color-scheme` which is browser controlled.

When your local machine switches to dark-mode, so will the Nagios interface with this theme.

## Screenshot

<img width="1344" height="765" alt="grafik" src="https://github.com/user-attachments/assets/71f69a21-ccaa-452b-abf3-ccded67e7847" />

## Modifications

 - Instead of hardcoding color codes all over the place, they are now centrally defined as
   [CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/--*) in common.css
 - No modification of the light theme.
 - Dark theme with new colors.
 - Optional patch to Nagios `index.php` to prevent white page transitions when in dark-mode.

## Installation

Replace the existing `html/stylesheets` directory contents of your Nagios Core 4.x installation
with the contents of the `stylesheets` subfolder from this repo.

Optionally you can add the supplied patch `0001-Include-stylesheet-in-index.php-frameset-to-prevent-.patch` to the Nagios Core tree.  
The patch adds `<link rel="stylesheet" href="stylesheets/common.css">` to the `<head>` section of the frameset definition in `index.php` from Nagios.  
Without this patch, loading a new page in Nagios will page transition via a white background. This means while the browser is loading a new page, the
background will flash white until the framed page has loaded it's CSS and switched to dark mode.  
With this patch, the dark background color is already set as part of the frameset and no transition via white will happen when clicking on a link.

## License status
The `exfoliation` theme is shipped with Nagios Core which is GPLv2 licensed.  
The `exfoliation` theme itself however is labeled with an MIT-ish license.
