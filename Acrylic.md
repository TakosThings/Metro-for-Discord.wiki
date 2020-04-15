From v3.14.0 users may change the background image used in acrylic effects by modifying the CSS file.

## Steps
1. Open the `.css` file in a text editor (such as VSCode, Sublime Text, Notepad++)
2. Change the URL in the user options section, under `Acrylic background`

## Things to know
* The URL **must** start with `https://`.
* The URL **must** be a direct link to the image (and will with an extension such as `.jpg`, `.png`, etc). Right click an image and select _Copy image address_ (or your browser's equivalent).
* GIFs will increase Discord's CPU usage, so don't do it.
* The image does not need to be high quality. You can see the default image has been compressed to reduce the file size!
* The image should be the size of your monitor or close to it. The image will be resized automatically to fit the Discord window.

## Advanced
* Add `background-position: 0% 0%;` after `background-image` in the options section to enable re-positioning of the image
  * The first number moves the image on the X axis
  * The second number moves the image on the Y axis
  * You can use `%` or `px` values
  * You can disable background repeat by adding `background-repeat: no-repeat;`
* Backdrop filters may be modified, or additional ones added. See the [MDN Documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/filter-function) for a list of filters.
  * Note you will need to add on to the filters buried in the CSS file, as this can't be done from the options section.

## Helpful links
* [imgur.com](https://imgur.com) is the probably the easiest and most reliable option for uploading backgrounds for most people.
* [Sample backgrounds](https://imgur.com/a/LBlnYN5) album. These images are all 2560x1440 and have been compressed. They were all taken in _[Mirror's Edge](https://store.steampowered.com/app/17410/Mirrors_Edge/)_.
