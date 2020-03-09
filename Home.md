# extstats
Export Metrics from Asus RT-AX88U Router into influxDB

[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats.jpg)

# ALPHA Version! Dont use in production yet!

## Features

* Installer and Update Script
* Shell "GUI" Database Setup
* Debug and Test Functions
* Dependence Test 

* **Export these Metrics from AsusWRT-Merlin into InfluxDB**
* Basis Stats like CPU, Memory, Processes, Network, uptime, Filesystem, Swap
* Extended WiFi Informations for each Client
* Traffic Analyser per Client
* Export the Asus internal Traffic Analyser Data
* VPN Statistics
* Support for Conmon Stats (Uptime Monitoring) [connmon | Jack Yaz](https://www.snbforums.com/threads/connmon-internet-connection-monitoring.56163/)
* Support for spdMerlin Stats (Speedtest Data) [spdMerlin | Jack Yaz](https://www.snbforums.com/threads/spdmerlin-automated-speedtests-with-graphs.55904/)

## Install
`/usr/sbin/curl --retry 3 "https://raw.githubusercontent.com/corgan2222/extstats/master/extstats.sh" -o "/jffs/scripts/extstats" && chmod 0755 /jffs/scripts/extstats && /jffs/scripts/extstats install`


[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats.jpg)

[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_fs.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_fs.jpg)

[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_network.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_network.jpg)

[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_client_traffic.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_client_traffic.jpg)

[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_trafficbyclient.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_trafficbyclient.jpg)

[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_speedtest.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_speedtest.jpg)

[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_asus_ta.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_asus_ta.jpg)

[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_wifi.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_wifi.jpg)

[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_wifi2.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_wifi2.jpg)

[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_wifi3.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_wifi3.jpg)






## Thanks to Jack Yaz,  thelonelycoder and all the other developers! The install and update functions are based on there work!

