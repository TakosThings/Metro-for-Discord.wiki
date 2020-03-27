# Acrylic

From v3.14.0 users may change the background image used in acrylic effects by modifying the CSS file.

## Steps
1. Open the `.css` file in a text editor (such as VSCode, Sublime Text, Notepad++)
2. Change the URL in the user options section, under `Acrylic background`

## Things to know
* The URL **must** start with `https://`
* Most people will probably want to use their desktop wallpaper. [imgur.com](https://imgur.com) is the easiest and most reliable option.
* The image does not need to be high quality. You can see the default image has been compressed to reduce the file size!
* The image should be the size of your monitor or close to it. The image will be resized automatically to fit the Discord window.
* Add `background-position: 0% 0%;` after `background-image` in the options section to allow re-positioning of the image
  * The first number moves the image on the X axis
  * The second number moves the image on the Y axis
  * You can use `%` or `px` values
  * You can disable background repeat by adding `background-repeat: no-repeat;`

## Helpful links
* [Sample backgrounds](https://imgur.com/a/LBlnYN5) album. These images are all 2560x1440 and have been compressed. These were all taken in [Mirror's Edge](https://store.steampowered.com/app/17410/Mirrors_Edge/)
