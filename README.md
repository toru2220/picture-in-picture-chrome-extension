# Picture-in-Picture Chrome Extension

A simple Chrome Extension to demonstrate the [Picture-in-Picture Web API](https://wicg.github.io/picture-in-picture/) in Chrome.

Get it on the Chrome Web Store at https://chrome.google.com/webstore/detail/hkgfoiooedgoejojocmhlaklaeopbecg

<img src="https://raw.githubusercontent.com/beaufortfrancois/picture-in-picture-chrome-extension/master/screenshot.png">

## Configuration

The keyboard shortcut (defaults to `Alt-P`) can be changed on the
Chrome Extension Shortcuts settings page:
chrome://extensions/shortcuts

## Playback speed

The shortcuts below match Video Speed Controller. They adjust the video on
the page, and they keep working inside the Picture-in-Picture window. The
window also has − / + buttons. The current speed sits on the video, on the page and inside Picture-in-Picture, in large dark type on a translucent yellow badge. Right-click the toolbar icon and choose Speed badge to place it at the top or bottom, on the left, center, or right. The badge hides three seconds after the pointer leaves the video, and comes back when the pointer returns. A speed change shows it for half a second even while the pointer is away. Click it to reset. Press `V` on the page to hide that badge.
A speed you set is applied again when the player loads the next video.

- `S` / `D` — slower / faster by 0.1×. Crossing 1× snaps to 1×.
- `R` — reset to 1×. Press again to restore the previous speed.
- `G` — preferred speed, 1.8×. Press again to restore.
- `Z` / `X` — rewind / advance 10 seconds.
- `M` / `J` — set a marker / jump back to it.
- `V` — show or hide the Picture-in-Picture controls.
