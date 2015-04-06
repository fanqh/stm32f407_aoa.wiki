Base on STM32F4Cube firmware version 1.5, USB host library version V1.3.0, date 09-March-2015.

# stm32f4xx_ll_usb.c

This file has following bugs.

## function: USB_StopHost

After flushing and disabling channel, the code cleared EPDIR bit, this is disastrous, resulting core malfunction which can not be recovered unless resetting the core. The symptom is after the function is called, mostly in case of usb disconnect and reconnect, the enumeration can NOT be completed. URB transaction stops after SETUP packet, simply get an ACK packet or nothing without XFRC or TXERR interrupt.

`value &= ~USB_OTG_HCCHAR_EPDIR;`

This problem is only observed in DMA mode, if DMA is disabled, no such problem. 

FIX: comment out the codes.