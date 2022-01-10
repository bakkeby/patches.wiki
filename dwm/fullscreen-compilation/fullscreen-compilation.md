Compilation of fullscreen patches for dwm.

This aims to provide a comprehensive fullscreen solution with the following features:
   - toggle fullscreen for any window using a single keybinding rather than having
     to rely on per-application keybindings
   - the ability to have windows go fullscreen within the size and position the
     window is currently in (a.k.a. fake fullscreen)
   - allow a fullscreen window to be moved to an adjacent monitor while remaining
     fullscreen
   - make fullscreen windows lose fullscreen if another (e.g. new) window on the
     same monitor receives focus, while still allowing dialog boxes to show while
     in fullscreen
   - allow seamless transition between the two fullscreen modes

The default keybindings are:
   - `MOD+f` to make a window fullscreen
   - `MOD+Shift+f` to make a window fake fullscreen

This incorporates, and expands on, the following patches:
   - [fakefullscreenclient](https://github.com/bakkeby/patches/wiki/fakefullscreenclient)
   - [togglefullscreen](https://github.com/bakkeby/patches/wiki/togglefullscreen) (a.k.a. actualfullscreen)
   - [tagmonfixfs](https://github.com/bakkeby/patches/wiki/tagmonfixfs)
   - [losefullscreen](https://github.com/bakkeby/patches/wiki/losefullscreen)

## Download
* [dwm-fullscreen-compilation-6.3.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-fullscreen-compilation-6.3.diff)

### Complementary patches
* [dwm-fullscreen-compilation-tagallmon-6.3.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-fullscreen-compilation-tagallmon-6.3.diff)
* [dwm-fullscreen-compilation-tagswapmon-6.3.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-fullscreen-compilation-tagswapmon-6.3.diff)
* [dwm-fullscreen-compilation-noborder-6.3.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-fullscreen-compilation-noborder-6.3.diff)
* [dwm-fullscreen-compilation-rule-6.3.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-fullscreen-compilation-rule-6.3.diff)