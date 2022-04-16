Setup Reverse engineering development environment with VM+usbmon+wireshark 

1. enable USB monitoring `modprobe usbmon` on the host
2. Install Windows vm, use KVM
  1. start the VM
  2. redirect the USB device to VM
3. Install the manufacturer drivers/software in the VM
4. use wireshark to intercept the packets

