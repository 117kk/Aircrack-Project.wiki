# Process
* Obtain required hardware
* Setup personal wireless network with WPA2 encrypted password
* Authenticate personal devices to wireless network to be de-authenticated later
* Start Kali machine and set adapter to monitor mode (promiscuous)
* Use Airodump-ng to find BSSID of personal access point
* Begin capture of all wireless traffic from personal BSSID device
* Use aireplay-ng to de-authorize personal device from access point
* Allow personal device to re-authenticate to access point while still capturing all traffic
* Run aircrack-ng on captured WPA2 handshake against a dictionary
* Discover decrypted WPA2 password