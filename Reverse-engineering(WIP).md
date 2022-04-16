Setup Reverse engineering development environment with VM+usbmon+wireshark 

1. enable USB monitoring `modprobe usbmon` on the host
2. Install Windows vm, use KVM
3. start the VM
4. redirect the USB device to VM
5. Install the manufacturer drivers/software in the VM
6. use wireshark to intercept the packets

