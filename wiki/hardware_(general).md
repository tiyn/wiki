# Hardware (General)

This entry focusses on various hardware components of a general desktop PC or a laptop.
For [Linux](/wiki/linux.md) Systems see
[the corresponding entry](/wiki/linux/hardware_%28linux%29.md).

## Hardware Functionality

The following subsections address functions that rely on dedicated hardware modules or adapters.

### Bluetooth

Configuration and troubleshooting for Bluetooth functionality are described in the
[corresponding Bluetooth entry](/wiki/bluetooth.md).

### Wi-Fi

Configuration and troubleshooting for Wi-Fi functionality are described in the
[corresponding Wi-Fi entry](/wiki/wi-fi.md).

## Technic Bag

The following are components that are useful to be included in cable- and technic bags to.
For power banks and power supplies it is useful to check for the power delivery standard.
When using PD3.1 or higher special cables containing the e-marker chip are needed to reach charging
speeds greater than 100W.
For all components the bandwith should be checked to match the needs.

- USB-C Power Supply
- USB-C Power Bank
- Various USB-C to USB-C cables (male to male) (3m, 2m, 2x 1m, 2x 30cm)
- 1m CAT (8.1) cable 
- 3.5mm Y-Splitter (male to female)
- USB-C to 3.5mm adapter (male to female)
- 3.5mm Y-Splitter Audio/Microphone (male to female)
- 3.5mm Y-Splitter Audio/Microphone (female to male)
- HDMI 50cm cable (male to male)
- HDMI Adapter (female to female)
- USB-C HDMI capture card
- USB-C ethernet adapter (female to male)
- USB-A WLAN adapter 
- Presenter (USB-A dongle, USB-C charging port)
- Wireless HDMI Transmitter & Receiver
- USB-C hub (with outputs like HDMI, (micro-)SD card, 2x USB-C, 2x USB-A)
- USB-C to CAT adapter (male to female)
- HDMI to VGA adapter (female to male)
- 2x USB-A - USB-A extension adapter (female to female)
- 2x USB-C - USB-C extension adapter adapter (female to female)
- 2x USB-C - USB-C (90 degree-)tiltable adapter (female to male)
- 3x USB-C - USB-B adapter (female to male)
- 3x USB-A - USB-C adapter (male to female)
- USB-C multimeter
- Additional adapter (USB-C to proprietary standards like smart watches, laptops, etc)
- (micro-)SD cards & USB-A/USB-C sticks

## Troubleshooting

This section will focus on errors and the fixing of errors related to hardware.

### Laptop Screen Stays Black and Does Not Show the Startup Logo

If the laptop screen does not show the startup logo there can be various underlying problems.

One possible cause is a problem after a RAM change.
In this case the firmware may still be initializing the memory.
A module that is only partially seated can also prevent the system from completing its power-on
self-test (POST).

To test, if the problem is cause by the RAM try the following steps.
First, give the first start after a RAM change several minutes.
If the device shows a memory training indicator, let it finish before switching off.
If the screen stays black, shut down and unplug the device.
Follow the manufacturer's instructions for disconnecting the battery, if applicable, and reseat the
module.
Make sure the retaining clips are fully engaged before reassembling and powering on.
If the problem persists and there are two modules, test one at a time in the slot recommended by the
manufacturer for a single module.
If one module boots, test the other in that same slot.
If both work there, check the other slot and the recommended two-module configuration.
Once the device starts with both modules installed, verify that the firmware or operating system
reports the expected RAM capacity.
