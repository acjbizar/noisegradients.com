# [Noise Gradients](https://noisegradients.com/)

Colors, colors, colors. Click or tap for more. Colors. Website + domain name, 2015.

![Screenshot.](https://netplasticism.com/images/screenshot-1024x768-489.jpg)

## Implementation

The artwork is self-contained in `www/index.html`. Each column is one CSS pixel wide and has one RGB color. The original two-unit random walk, rounded initial channel values, and reflected steps at channel boundaries are unchanged. A one-row Canvas 2D bitmap is stretched vertically to reproduce the original full-height columns without allocating a viewport-height bitmap.

The full viewport is a native button: mouse click, tap or keyboard activation generates a new noise gradient through one click handler. The artwork also regenerates on actual viewport dimension changes. Duplicate resize notifications are ignored. The retired analytics and the legacy touch-scroll interception script have been removed. Canvas 2D and JavaScript remain requirements; unsupported environments display an explanatory message.
