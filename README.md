# ReACDeauthenticator 

![An image of the ReACDeauthenticator when the WiFi-Host and Deauthenticator are enabled](https://raw.githubusercontent.com/noelmann/ReACDeauthenticator/refs/heads/master/Pictures/20261127_141442.jpg)
# What is it?
It is a combined system consisting of a WiFi-Host as well as a WiFi Deauthenticator based on an ESP8266(Wemos D1 Mini) and its ability to send user-defined 802.11 packets with the "wifi_send_pkt_freedom" function.
An old firmware has to be used because it is not available in current versions.
The second switch(next to the yellow LED) activates the WiFi-AP and the third switch(next to the red LED) launches the Deauthentication-Attack.


# Additional information
It can only be used to perpetrate deauthentication attacks on networks that operate on 2.4 GHz as its WiFi module can't use the 5 GHz band.
The ESP8266 acting as an access point also hosts a small HTTP and DNS server to handle the network probe requests that Windows utilizes to determine if it has an internet connection.
Furthermore it shows the concept of how captive portals such as used by hotels can be implemented.