# Welcome to the TeenyMidi wiki!



## known issues

* Disable self calibration by commenting these line in **usbconfig.h** when using bare bone Attiny because on **OSX** self calibration will timeout usb communication

        //#define USB_CFG_HAVE_MEASURE_FRAME_LENGTH   1
        //#include "osccal.h"

* Ipad will detect midi if calibration disabled so in order to bypass calibration find the OSCCAL value and set it during setup

        OSCCAL = 0x54

* On iPad you can't use combination of PB5 for d- and PB3 for d+ because by default PB5 is pulled high even with disable reset fuse enabled