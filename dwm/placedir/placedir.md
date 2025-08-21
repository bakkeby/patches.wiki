Similar to the [focusdir](focusdir) patch this patch allow users to move a window in any direction
(up, down, left, right).

For grid layouts or the fibonacci spiral / dwindle layouts, as an example, it may be desireable to
move a client in a given direction rather than just up and down the client stack.

This patch adds directional focus by calculating the best suitable candidate based on the position
and size of all visible clients.

![placedir.gif](dwm/placedir/placedir.gif)

## Features
* move a client in any direction (up, down, left, right)
* wraps around within the same monitor (as opposed to moving a window to an adjacent monitor)
* restricted to tiled windows only

## Download
* [dwm-placedir-6.6.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-placedir-6.6.diff)
* [dwm-placedir-6.5.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-placedir-6.5.diff)
* [dwm-placedir-6.3.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-placedir-6.3.diff)
* [dwm-placedir-6.2.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-placedir-6.2.diff)
