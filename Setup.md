# Setup

1. login via ssh into your router
2. make shure you have [AsusWRT-Merlin 384.15 installed](https://www.asuswrt-merlin.net/)
3. install [install entware](https://github.com/RMerl/asuswrt-merlin.ng/wiki/Entware) and make shure [jffs](https://github.com/RMerl/asuswrt-merlin.ng/wiki/JFFS) is active

4. then paste this command, it downloads the script

## Install
`/usr/sbin/curl --retry 3 "https://raw.githubusercontent.com/corgan2222/extstats/master/extstats.sh" -o "/jffs/scripts/extstats" && chmod 0755 /jffs/scripts/extstats && /jffs/scripts/extstats install`

5. the script should open automaticly. If not type in 
`/jffs/scripts/extstats`
6. type t1 to start the database setup
7. Enter your database settings. If your user have the rights to create a database, then you can do that in the installer.
8. You can give the database any name, but the grafana Template works best with the name **router_extstats** 
if your user dont have the rights to create a database via curl, then you have create on on your own.
9. now you can test the Database conection
10. activate the Mods you like
11. on some Mods you can import historical data (speedtest, uptime, traffic analyser). This could take some time.
12. import the grafana template

# Install
[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_setup.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_setup.jpg)

# 1 Enter Database information
[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_setup2.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_setup2.jpg)

[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_setup3.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_setup3.jpg)

# activate the mods you like
[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_setup4.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_setup4.jpg)
[![extstats](https://raw.githubusercontent.com/corgan2222/extstats/master/images_thumbs/extstats_setup5.jpg)](https://raw.githubusercontent.com/corgan2222/extstats/master/images/extstats_setup5.jpg)



