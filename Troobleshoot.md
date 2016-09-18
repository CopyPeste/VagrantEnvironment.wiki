## Host-related issues
* If you're having this type of errors : “This host supports Intel VT-x, but Intel VT-x is disabled,” or “The processor on this computer is not compatible with Hyper-V.” it means that you haven't enabled hardware virtualization on your computer. Reboot, go to BIOS settings and enable VT-x hardware emulation. 

## Guest-related issues
* When you try to download a package or the Ports Collection, you get a network error :+1: 
* * Make sure you can still contact and outside IP (try pinging 8.8.8.8 for instance). If your requests are received, your issue may be linked to DNS resolution. Try pinging www.google.com; if it fails then check your /etc/resolv.conf and make sure you have at least one public nameserver inside the file

## Undefined