From v3.14.0 users may change the background image used in acrylic effects by modifying the CSS file.  
Additional options were added in v3.14.5 to assist with performance. Please make sure you have updated before continuing.

## Basic Usage
### Changing the Background image
1. Open the `.css` file in a text editor (such as VSCode, Sublime Text, Notepad++)
2. Change the URL in the user options section, under `Acrylic Background`
#### Things to know
* Right click an image and select _Copy image address_ (or your browser's equivalent)
* The URL **must** start with `https://`
* The URL **must** be a direct link to the image (the URL will end with a file extension such as `.jpg`, `.png`, etc)
* Animated GIFs will dramatically increase Discord's CPU usage
* It shouldn't matter if the image is low quality
* The image should be the size of your monitor or close to it. The image will be resized automatically to fit the Discord window

## Advanced
### Filters
* Backdrop filters may be modified, or additional ones added. See the [MDN Documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/filter-function) for a list of filters
### Blur Effect
* You may enable blur effects if needed to suit your background
  * Uncomment `backdrop-filter: blur(45px) saturate(125%);` to turn ON the blur effect.
    * `blur(45px)` to set the blur amount. Higher number = more blur
    * `saturate(120%)` helps boost colours through the blur filter

### Scale Transition
* You may disable the scale transition that plays when opening User, Server, and Channel Settings if you experience degraded performance
  * Uncomment `transform: none !important;` to turn OFF the transition

## Helpful links
* [Imgur](https://imgur.com) is the probably the easiest and most reliable option for uploading backgrounds
* [Wallhaven](https://wallhaven.cc) is an excellent repository of wallpapers, and is quite well organised
  * Use [this search](https://wallhaven.cc/search?q=gradient) to find wallpapers similar to the default one
  * Be aware that some results may be NSFW even when 'SFW' is the only filter enabled
