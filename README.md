ev3dev-connman-config
=====================

This Debian package replaces the default settings of ConnMan (networking) in
ev3dev. It changes these settings in `/etc/connman/main.conf`:

* There are 10 minutes to enter a password, because typing takes longer on a small
  screen with buttons.
* USB networking can connect automatically, like Ethernet, Wi-Fi and cellular.
* Tethering is turned on again after a restart.
* There is no scanning for Wi-Fi networks in the background.
* There are time servers, because ConnMan sets the clock.

The changes are in [debian/transform](debian/transform). They are made to Debian's
file when the package is built, so build the package again for each new Debian
release.

The package also makes `/etc/resolv.conf` a link to the file from ConnMan, even if
there is already another file.
