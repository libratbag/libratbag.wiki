# ratbagctl

The main debugging tool to interact with `ratbagd` is `ratbagctl`. This tool is [installed](Installation) by default.
`ratbagctl --help` can be quite intimidating, so here's a primer for the most common usages.

## ratbagctl list
First, we need to figure out which devices are known to `ratbagd`:
```
$ ratbagctl list
sobbing-zokor:  Logitech G500s Laser Gaming Mouse
booming mara:   Logitech MX Anywhere 2S 
```
Note that the list provided here is in the form `device id: device name`. In the list above, the device ID is a randomly assigned rodent. You can use that ID or rely on `ratbagctl` name matching. In most cases, supplying the full device name is the best option, just remember to enclose it in quotes. `ratbagctl` also does substring matching on the name so e.g. `ratbagctl G500s <other options>` will work.

## ratbagctl <device> info
Ok, now we know which devices we have, let's look at them:

```
$ ratbagctl "Logitech MX Anywhere 2S" info
hidraw4 - Logitech MX Anywhere 2S
               SVG: logitech-mx-anywhere2.svg
 Number of Buttons: 8
    Number of Leds: 0
Number of Profiles: 1
Profile 0: (active)
  Name : 'Profile 1'
  Resolutions:
    0: 1000dpi @ 0Hz (active)
  Button: 0 type left is mapped to 'button 1'
  Button: 1 type right is mapped to 'button 2'
  Button: 2 type middle is mapped to 'button 3'
  Button: 3 type side is mapped to 'button 4'
  Button: 4 type extra is mapped to 'button 5'
  Button: 5 type wheel-left is mapped to 'wheel-left'
  Button: 6 type wheel-right is mapped to 'wheel-right'
  Button: 7 type unknown is mapped to none
```
The `info` command shows us all profiles with their respective settings. In this case, we have 8 buttons but no LEDs and only one profile. Only one resolution is set in that profile, 1000 dpi. Your output will likely differ.

## ratbagctl and changing settings
`ratbagctl` commands follow some yoda-like english, so to query or change our dpi we need to run this command:

```
$ ratbagctl "Logitech MX Anywhere 2S" profile 0 resolution 0 dpi get
1000
$ ratbagctl "Logitech MX Anywhere 2S" profile 0 resolution 0 dpi set 800
$ ratbagctl "Logitech MX Anywhere 2S" profile 0 resolution 0 dpi get
800
```
This is a bit cumbersome to type, so `ratbagctl` fills in the active profile and active resolution where missing. So this command will work too:
```
$ ratbagctl "Logitech MX Anywhere 2S" dpi get
800
$ ratbagctl "Logitech MX Anywhere 2S" dpi set 1000
$ ratbagctl "Logitech MX Anywhere 2S" dpi get
1000
```
The "active" profile and resolution are marked in the `ratbagctl info` output, it is simply the one currently selected.

With this simple primer, you should be able to navigate the `ratbagctl` man page and/or the `ratbagctl --help` output and figure out the rest.
