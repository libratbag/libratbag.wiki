## Is my device supported?
For a quick check which devices are currently supported, see [our device files](https://github.com/libratbag/libratbag/tree/master/data/devices).

## My device isn't supported yet, will it be?
Most vendors use a custom protocol to change settings on their device. Few vendors make that protocol available to the free software community. Thus, device support depends on the users of those devices to reverse-engineer the drivers and add them to libratbag.

Please don't file a bug asking for a 'random' device to be added. What you are asking for is that someone else spends time and effort to guess a binary protocol for a device that they don't have. This simply won't happen.

If you want a device to be added, it depends on **your** efforts because it may require reverse-engineering the driver. Start at [[Developers]] and go down the rabbit hole from there.

## How does libratbag work
Libratbag is merely a configuration tool for customizing the mouse/keyboard, the actual config is stored on the onboard microcontroller memory. Once the configurations are written, libratbag is no longer needed and can close itself.

Let's look at Logitech g502 mouse, the mouse implement the ability to configure the LED, button, sensitivity etc.
The configurations stored on the onboard memory of the microcontroller.
To set the configurations, we send HID++ 2.0 commands to the microcontroller, the HID++ 2.0 is a protocol designed by Logitech for communicating special features of the USB-HID protocol.
libratbag provides an open source implementation of the HID++ 2.0 protocol, and a simple CLI interface to send commands to the mouse.
Most of the manufacturer share a similar concept of a microcontroller on board the mouse that is configured using some kind of protocol,
most manufacturers implement their own protocol.

## Building and installing libratbag
See [[Building from source|Building-from-source]] for a comprehensive step-by-step guide.

## Piper does (not) ....
[Piper](https://github.com/libratbag/piper) is the GTK-based GUI that connects to **libratbag**. Anything that has to do with the GUI itself should be filed as [piper issue](https://github.com/libratbag/piper/issues/). A device that does not show up or does not configure correctly, is likely a [**libratbag** issue](https://github.com/libratbag/libratbag/issues/).