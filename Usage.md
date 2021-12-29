If you installed `ratbagd` from your [[system repositories|Installation]], you shouldn't need any of the below. `ratbagd` will start as soon as something requests its D-Bus interface. Use [piper](https://github.com/libratbag/piper/) as the GUI to interact with ratbagd or [[ratbagctl|ratbagctl]] as commandline debugging tool.

The below is mostly of interest to developers who built from source.

# Simple Usage
Only one process can own the D-Bus interface, so to start a new ratbagd, you need to `killall ratbagd` first.

```
> sudo killall ratbagd # kill any current running daemons
> sudo /usr/local/bin/ratbagd --verbose
or 
> sudo /usr/sbin/ratbagd --verbose
```
ratbagd is now available via D-Bus, you can use either `ratbagctl` or Piper to interact with it.

# Using `ratbagctl.devel`

`ratbagctl.devel` is the debugging tool for testing. It can be run from the build directory (requiring no installation) and will start a one-shot ratbagd on a custom D-Bus interface. It won't conflict with any running daemons.

```
> sudo ./builddir/ratbagdctl.devel --verbose event9 info

```event9 - Logitech G500s Laser Gaming Mouse
               SVG: logitech-g500.svg
      Capabilities: query-configuration, resolution, switchable-resolution, profile, switchable-profile, disable-profile, button, button-keys, button-macros
 Number of Buttons: 13
    Number of Leds: 0
Number of Profiles: 1
Profile 0: (active)
  Name : ''
  Resolutions:
    0: 800x800dpi @ 500Hz (active)
    1: 1000x1000dpi @ 500Hz (default)
    2: 2000x2000dpi @ 500Hz
    3: 5500x5500dpi @ 500Hz
    4: 8200x8200dpi @ 500Hz
  Button: 0 type left is mapped to 'button 1'
  Button: 1 type middle is mapped to 'button 2'
  Button: 2 type right is mapped to 'button 3'
  Button: 3 type thumb is mapped to UNKNOWN
  Button: 4 type thumb2 is mapped to UNKNOWN
  Button: 5 type thumb3 is mapped to 'button 6'
  Button: 6 type wheel-left is mapped to 'wheel-left'
  Button: 7 type wheel-right is mapped to 'wheel-right'
  Button: 8 type resolution-up is mapped to 'resolution-up'
  Button: 9 type resolution-down is mapped to 'resolution-down'
  Button: 10 type unknown is mapped to 'button 11'
  Button: 11 type unknown is mapped to 'button 12'
  Button: 12 type unknown is mapped to none
```

# D-Bus activation

ratbag is designed to run as DBus-activated service and installs the required files:
- `/etc/dbus-1/system.d/org.freedesktop.ratbag1.conf` for the D-Bus policy
- `/usr/share/dbus-1/system-services/org.freedesktop.ratbag1.service` for the D-Bus service file
- `/usr/lib/systemd/system/ratbagd.service` the systemd service file

A DBus-activated service is software that is dynamically started when a process requests interaction with the D-Bus interface. This means ratbagd is not usually running until you start Piper but once it has started, it stays around.

