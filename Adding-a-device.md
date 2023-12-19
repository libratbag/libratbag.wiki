There are two ways of adding support for a device:
- **if the protocol is already supported** by libratbag, you need to add a `.device` file. These are stored in the [`/data/devices/`](https://github.com/libratbag/libratbag/tree/master/data/devices)  directory in git.
- **if the protocol is not yet supported**, the protocol needs to be implemented first, possibly reverse-engineered. Then you can add a device file.

See the [example device file](https://github.com/libratbag/libratbag/blob/master/data/devices/device.example).

Run `lsusb` to get a list of connected USB devices along with their identifiers. For example, a Logitech G500s looks like this:
```
$  lsusb
...
Bus 002 Device 015: ID 046d:c24e Logitech, Inc. G500s Laser Gaming Mouse
...
```

For the `device` files you'll need the `046d:c24e` part (vendor:product) and the bustype, in this case "usb".

To get more information about a specific device use the `-d` option along with the device identifier and the `--verbose` option. If you want to retrieve all information then you need to run it privileged.

    sudo lsusb -d 195d:2030 --verbose

# Logitech devices

Logitech uses the HID++ protocol for almost all of its devices. This protocol comes in 2 versions, HID++ 1.0 and HID++ 2.0 for anything newer than ~2012. Adding Logitech devices is usually quite simple. Example devices are:
- HID++ 1.0: [Logitech G9](https://github.com/libratbag/libratbag/blob/master/data/devices/logitech-g9.device)
- HID++ 2.0: [Logitech G900](https://github.com/libratbag/libratbag/blob/master/data/devices/logitech-g900.device)

Add a data file like this to your `device` directory (`/usr/share/libratbag/devices/`) and run `ratbagctl list`. If the device shows up, you've won. Run `ratbagctl info` to test for features, chances are most everything works.

Of course, this is hardware so things aren't as simple. HID++ 2.0 keeps getting extended in a backwards-compatible way but newer devices may have features not yet implemented in libratbag. And some devices require special treatment. These devices need to be reverse-engineered.

# Protocol
If the device doesn't use an existing protocol that libratbag already supports, then you need to reverse engineer the protocol and implement support for it.

You can use **Wireshark** to capture raw USB traffic.
https://wiki.wireshark.org/CaptureSetup/USB

Other useful USB capturing software:

**USBPcap**
https://desowin.org/usbpcap/

~~**USBlyzer**~~
~~https://www.usblyzer.com/~~ (Website no longer active/has been redirected to online gambling site)

Note: you should not try to reverse engineer the protocol if there is a EULA explicitly mentioning that you can not reverse engineer the protocol.