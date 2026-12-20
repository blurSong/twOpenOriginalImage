# Twitter View Original Images (twOpenOriginalImage)

## Fork Modifications

This fork adds the following features:

- **Auto-Routing Wallpaper Button**: Unified "W" button on timeline tweets that automatically saves landscape/square images (`width >= height`) to the desktop wallpaper folder and portrait images (`height > width`) to the phone wallpaper folder
- **Download Button**: New "Download" button to download all images directly (without ZIP)
- **Keyboard Shortcuts**: Press <kbd>s</kbd> in overlay view to auto-save as desktop/phone wallpaper, and <kbd>f</kbd> to toggle image display size
- **Resolution Display**: Shows image dimensions in the overlay status bar
- **Custom Save Paths**: Configure wallpaper and phone wallpaper save paths in settings
- **Add Setting to Hide <kbd>z</kbd> in Overlay**: Since downloading all images as a zip is not always needed
- **Add Setting to Hide View Count and Share of X**: Same as above

When pressing the `W` button or <kbd>s</kbd> shortcut, the image is also saved to the browser's default download folder.

<br>
<img src="image.png" width="400">

## Install

1. Install [ScriptCat](https://docs.scriptcat.org/en/) **or** [Tampermonkey](https://www.tampermonkey.net/) **or** [Violentmonkey (mv2)](https://violentmonkey.github.io/) (or any other userscript manager)

2. Install userscript: [twOpenOriginalImage.user.js](https://raw.githubusercontent.com/blurSong/twOpenOriginalImage/main/twOpenOriginalImage.user.js)

If Tampermonkey previously updated your copy from `Coxxs/twOpenOriginalImage`,
open the install link above and confirm the update to the existing script.
If the link opens as plain text, use the **URL** section under **Dashboard → Utilities**.
If the script settings still show a custom **Update URL** pointing to `Coxxs`,
replace it with the install URL above.

## Version History

### 0.1.29
- Merge desktop (`W`) and phone (`P`) wallpaper buttons into a single auto-routing `W` button that inspects each image's real dimensions (`width >= height` → desktop wallpaper folder, `height > width` → phone wallpaper folder) with zero extra network requests.
- Update overlay keyboard shortcuts: press <kbd>s</kbd> to auto-save wallpaper and <kbd>f</kbd> to toggle image display size.

### 0.1.28
- Support X's redesigned 2026 web client (`xweb`, without `#react-root`, `data-testid`, or `<time>`) while maintaining full compatibility with the classic React client (`rweb`).
- Fix photo click interception, Download / Save W / Save P buttons, author-handle filenames, quote posts, carousels, 20-photo posts, `[v]` shortcut, and keyboard shortcut help dialog on the new X UI.
- Support hiding view counts and share buttons on the new X UI without hiding the bookmark button.
- Support multi-photo resolution on profile media pages and search media pages.

### 0.1.27
- Apply the configured image-click action to photo thumbnails on profile media pages.

### 0.1.26
- Name saved images `<account>-<media ID>-orig.<extension>` when the author's handle is available. This applies to downloads, wallpaper saves, and images inside ZIP archives.

### 0.1.25
- Fix original-image links such as `/media/example.jpg?name=orig`.
- Save one copy in the default download folder when saving to a wallpaper folder is unavailable or fails.
- Reject failed and non-image responses before saving an image.

### 0.1.24
- Fetch updates and script downloads from this fork.

### 0.1.21
- Update dependencies

- Disable removed API

### 0.1.20
- Allow customizing Actions on Click / <kbd>Alt</kbd>-Click / <kbd>Shift</kbd>-Click:
    - Display all in one page (Default: Click)
    - Display one image per page (Default: <kbd>Alt</kbd> + Click)
    - Download selected image (Default: <kbd>Shift</kbd> + Click)
    - Download all images
    - Download as ZIP

- Remove dependency on external language files

### 0.1.19
- Fix settings menu ([#5](https://github.com/Coxxs/twOpenOriginalImage/issues/5))

- Fix script is not activated when first media is a video ([#4](https://github.com/Coxxs/twOpenOriginalImage/issues/4))

### 0.1.18
- Fix image not centered due to Twitter (X) update. ([#3](https://github.com/Coxxs/twOpenOriginalImage/issues/3))

### 0.1.17
- Support `x.com` domain.

### 0.1.16
- Final version by furyu.


## License
[MIT](https://github.com/blurSong/twOpenOriginalImage/blob/main/twOpenOriginalImage.user.js)
