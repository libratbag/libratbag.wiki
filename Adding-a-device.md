You need to create a device file for the device. The device files are stored in the `/data/devices/` directory.

See the [example device file](https://github.com/libratbag/libratbag/blob/master/data/devices/device.example).

Run `lsusb` to get a list of connected USB devices along with their identifiers.

To get more information about a specific device use the `-d` option along with the device identifier and the `--verbose` option. If you want to retrieve all information then you need to run it privileged.

    sudo lsusb -d 195d:2030 --verbose

# Protocol
If the device doesn't use an existing protocol that libratbag already supports, then you need to reverse engineer the protocol and implement support for it.

You can use **Wireshark** to capture raw USB traffic.
https://wiki.wireshark.org/CaptureSetup/USB