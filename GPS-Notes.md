#Notes regarding GPS and the GPS receiver used

##Documentation for the LS20031 GPS Receiver

Sparkfun product page: https://www.sparkfun.com/products/8975

datasheet: https://cdn.sparkfun.com/datasheets/GPS/LS20030~3_datasheet_v1.3.pdf

protocol documentation (revision 0.3): http://www.sparkfun.com/datasheets/GPS/Modules/PMTK_Protocol.pdf

protocol documentation (revision 0.71): https://gpsd.googlecode.com/files/MTK_NMEA_Packet_0.71_Sanav.pdf

## Kernel Configuration
* `sudo sh -c 'echo cape-universaln > /sys/devices/bone_capemgr.9/slots'`
* `sudo config-pin P9.24 uart`
* `sudo config-pin P9.26 uart`

## Using GPSD to talk to the Receiver
* `gpsd -N -D3 -F /var/run/gpsd.sock /dev/ttyO1`
* `gpsmon /dev/ttyO1`