# Results
## Setup
The setup process included gathering necessary hardware and devices to begin the experiment.

[[images\IMG_1540.jpg]]

A Cisco Linksys E1000 wireless device was used as the access point to be exploited. I used an Alpha AWUS036NEH wireless adapter to monitor and send wireless traffic from my Kali laptop. I Connected two windows 10 laptops to the Cisco access point using the password "Password1!". After they had successfully connected to the access point, I headed over to my Kali machine. The Alpha wifi adapter was started in promiscuous mode using airmon-ng and was then ready to start the process.

## Capturing Traffic
After everything was setup, I started the airodump-ng capture to find the BSSID of my Cisco access point. 



