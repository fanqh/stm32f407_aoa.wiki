Base on STM32F4Cube firmware version 1.5, USB host library version V1.3.0, date 09-March-2015.

# stm32f4xx_ll_usb.c

This file has following bugs.

## function: USB_StopHost

After flushing and disabling channel, the code cleared EPDIR bit, this is disastrous, resulting core malfunction which can not be recovered unless resetting the core. The symptom is after the function is called, mostly in case of usb disconnect and reconnect, the enumeration can NOT be completed. URB transaction stops after SETUP packet, simply get an ACK packet or nothing without XFRC or TXERR interrupt.

`value &= ~USB_OTG_HCCHAR_EPDIR;`

This problem is only observed in DMA mode, if DMA is disabled, no such problem. 

FIX: comment out the codes.

## function: USB_StopHost

The function re-enable USB interrupt right before function exits. First, this is the wrong place to do so. Second, although this function stops all channels, it does NOT clear all pending interrupts. So after the global interrupt re-enabled, those out-dated interrupts will trigger hcd channel state machine to work. Left the state machine in unexpected states and possibly reenable the channel.

`USB_EnableGlobalInt(USBx);`

FIX: comment out the codes.
