# Welcome to the TeenyMidi wiki!



## known issues

* disable self calibration by commenting these line in **usbconfig.h** when using bare bone Attiny because on osx self calibration will timeout usb communication

        //#define USB_CFG_HAVE_MEASURE_FRAME_LENGTH   1
        //#include "osccal.h"

* ipad will detect midi if calibration disabled
* on iPad you can't use combination of PB5 for d- and PB3 for d+ because by default PB5 is pulled high even with disable reset fuse enabled