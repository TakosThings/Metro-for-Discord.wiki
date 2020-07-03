## BetterDiscord
BetterDiscord users must ensure they have the following options **Disabled**
* Dark Mode - (Causes conflicts with some parts of the theme)
* Normalise Classes - (Not used by this theme. Causes a problem with codeblocks. See [#103](https://github.com/TakosThings/Metro-for-Discord/issues/103))
* Public Servers - (Broken)

## Theme variables
Some variables are provided to allow you to personalise the theme to your liking. These variables are changed by editing the CSS file you download.

As of v3.14.0 colours must be supplied in an RGB format separated by commas.  
Use a tool like [Converting Colors](https://convertingcolors.com/hex-color-0078D7.html?search=Hex(0078D7)) to convert your accent colour.
|||
|-|-|
| `0, 120, 215`      | ✔ Correct |
| `0, 120, 215, 1`   | ❌ Incorrect, the alpha channel is not needed |
| `rgb(0, 120, 215)` | ❌ Incorrect, don't include `rgb()` (or `rgba()`) |
| `#0078D7`          | ❌ Incorrect, this is HEX format and is not compatible |
| `212, 97%, 43%`    | ❌ Incorrect, this is HSL format and is not compatible |

**Accent Colour**  
The Accent colour is used to provide emphasis on some elements in the theme.

Modify the `--accent` variable to a colour of your choosing. A list of the colours from the Windows 10 Personalisation settings is available on the [MicrosoftDocs/windows-uwp](https://github.com/MicrosoftDocs/windows-uwp/blob/53eb5fbcf125c9b189de37a6afb8b50ccc2a49fe/windows-apps-src/design/style/color.md#windows-accent-colors) repo.

The default colour is *Default Blue*

**Link Colour**  
`--link` changes the colour of links in chat. The default colour is *Default blue*. Normally you shouldn't need to change this

**Voice**  
The Voice colour is used to highlight when you are connected to a voice channel. The default colour is *Turf Green*.
