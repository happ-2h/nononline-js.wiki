Themes are located in `client/res/themes/`

- Create a new folder with the name of your theme
- Add your theme name to `list.txt` in `client/res/themes/`
- Themes have three images:
  1. banner.png (320x72)
  1. font.png (208x24)
  1. theme.png (64x64)

# banner.png
- The only rule is the png should be 320x72

# font.png
- Each letter and number is 8x8. Small numbers are 3x4
- The first row (0, 0) consists of capital English characters
- The second row (0, 8) consists of lowercase English characters
- The third row (0, 16) consists of numbers 0 to 9
  - Location (80, 16) starts small numbers 0 to 9 (3x4 each)

# theme.png
- Each graphic is 8x8

| Location (x, y) | Description |
| --- | --- |
| (0, 0) | Blank. Used for texture debugging and errors |
| (8, 0) | Play icon |
| (16, 0) | Create icon |
| (24, 0) | Settings icon |
| (32, 0) | Fullscreen icon |
| (40, 8) | Return/Quit icon |
| (48, 0) | Recent icon |
| (56, 0) | Random icon |
| (0, 8) | Frame |
| (8, 8) | Cell |
| (16, 8) | Cursor |
| (24, 8) | Notification icon |
| (32, 8) | Theme icon |
| (40, 8) | Forward slash search icon |
| (48, 8) | Search icon |
| (56, 8) | Download icon |
| (8, 16) | Cell fill color/icon |
| (16, 16) | Cell cross color/icon |
| (24, 16) | Cell counter color/icon |
| (48, 16) | Previous icon |
| (56, 16) | Next icon |
| (0, 56) | Background color |
| (8, 56) | Statusline color |