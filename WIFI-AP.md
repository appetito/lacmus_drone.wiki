**RPI driver for Realtek RTL8188EUS devices: **
https://www.raspberrypi.org/forums/viewtopic.php?uid=81098&f=28&t=62371&start=0#p462982

## AP setup
https://wiki.gentoo.org/wiki/Hostapd#WiFi_Technology
https://wireless.wiki.kernel.org/en/users/documentation/iw

https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md

## TX power
https://null-byte.wonderhowto.com/how-to/set-your-wi-fi-cards-tx-power-higher-than-30-dbm-0149606/
https://phoenyxacademy.com/how-to-increase-the-tx-power-of-alfa-awus036nh-adapter-in-kali-linux/
https://forums.kali.org/archive/index.php/t-31112.html

## LongRange WIFI
https://en.wikipedia.org/wiki/Long-range_Wi-Fi#Large-scale_deployments
http://home.iitk.ac.in/~chebrolu/docs/2006-dgp-meas.pdf

802.11b - prabably best choice for LR wifi

_Notice ACK timeout!!! _

`iw phy <phyname> set distance <auto|distance>`
		`Enable ACK timeout estimation algorithm (dynack) or set appropriate`
		`coverage class for given link distance in meters.`
		`To disable dynack set valid value for coverage class.`
		`Valid values: 0 - 114750`

##Kali disable gui

`systemctl set-default multi-user.target`