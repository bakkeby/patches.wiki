This patch allows for the mouse cursor to automatically hide when the user uses the keyboard.

This gives behaviour similar to that what [xbanish](https://github.com/jcs/xbanish) and
[unclutter](https://wiki.archlinux.org/title/unclutter) offer.

When the mouse cursor is hidden it is placed in the top right corner of the active monitor.

The mouse cursor will be automatically restored when moved.

The functionality depends on additional libraries:

#### Arch
   - `libxfixes`
   - `libxi`

#### Ubuntu
   - `libxfixes-dev`
   - `libxi-dev`

#### Void Linux
   - `libXfixes-devel`
   - `libXi-devel`

The benefit of having this functionality integrated into the window manager is that it allows for
a more seamless integration with operations involving the mouse.

For example `MOD+left click` to move or `MOD+right click` to resize a window will work even if
the cursor is hidden, and it is fairly straightforward to integrate the
[warp](https://dwm.suckless.org/patches/warp/) patch so that the cursor will appear on the focused
client when shown.

## Download
* [dwm-banish-6.6.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-banish-6.6.diff)
* [dwm-banish-6.5.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-banish-6.5.diff)
* [dwm-banish-cursorwarp-6.6.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-banish-cursorwarp-6.6.diff)
* [dwm-banish-cursorwarp-6.5.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-banish-cursorwarp-6.5.diff)
* [dwm-banish-cursorwarp-6.6_full.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-banish-cursorwarp-6.6_full.diff)
* [dwm-banish-cursorwarp-6.5_full.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-banish-cursorwarp-6.5_full.diff)
* [dwm-banish-6.4.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-banish-6.4.diff)
* [dwm-banish-cursorwarp-6.4.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-banish-cursorwarp-6.4.diff)
* [dwm-banish-cursorwarp-6.4_full.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-banish-cursorwarp-6.4_full.diff)
