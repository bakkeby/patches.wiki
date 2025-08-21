Some applications need to know what other windows are present / running on the system, one example
being video conferencing tools where individual applications (rather than the whole screen) can be
shared.

Access to such windows are provided via the \_NET\_CLIENT\_LIST atom in dwm.

Some applications, however, rely solely on another atom \_NET\_CLIENT\_LIST\_STACKING for such
purposes. An example of this would be the Zoom video conferencing application.

This patch adds support for the \_NET\_CLIENT\_LIST\_STACKING atom for the applications that need
it.

## Download
* [dwm-netclientliststacking-6.6.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-netclientliststacking-6.6.diff)
* [dwm-netclientliststacking-6.5.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-netclientliststacking-6.5.diff)
* [dwm-netclientliststacking-6.3.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-netclientliststacking-6.3.diff)
* [dwm-netclientliststacking-6.2.diff](https://github.com/bakkeby/patches/blob/master/dwm/dwm-netclientliststacking-6.2.diff)
