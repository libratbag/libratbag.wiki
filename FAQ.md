## Is my device supported?
For a quick check which devices are currently supported, see [our device files](https://github.com/libratbag/libratbag/tree/master/data/devices).

## My device isn't supported yet, will it be?
Most vendors use a custom protocol to change settings on their device. Few vendors make that protocol available to the free software community. Thus, device support depends on the users of those devices to reverse-engineer the drivers and add them to libratbag.

Please don't file a bug asking for a 'random' device to be added. What you are asking for is that someone else spends time and effort to guess a binary protocol for a device that they don't have. This simply won't happen.

If you want a device to be added, it depends on **your** efforts because it may require reverse-engineering the driver. Start at [[Developers]] and go down the rabbit hole from there.

## Building and installing libratbag
See [[Building from source|Building-from-source]] for a comprehensive step-by-step guide.

## Piper does (not) ....
[Piper](https://github.com/libratbag/piper) is the GTK-based GUI that connects to **libratbag**. Anything that has to do with the GUI itself should be filed as [piper issue](https://github.com/libratbag/piper/issues/). A device that does not show up or does not configure correctly, is likely a [**libratbag** issue](https://github.com/libratbag/libratbag/issues/).