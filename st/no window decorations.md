This patch sets the \_MOTIF\_WM\_HINTS property on the st window which will allow the window to be
drawn without window decorations if the window manager supports it.

In GNOME and KDE this should allow the window to be drawn without a title bar at the top.

In dwm if the [decoration hints](https://dwm.suckless.org/patches/decoration_hints/) patch is
applied then the st window should start without a window border.

## Download
* [st-no_window_decorations-0.8.5-20220824-72fd327.diff](https://github.com/bakkeby/patches/blob/master/st/st-no_window_decorations-0.8.5-20220824-72fd327.diff)
