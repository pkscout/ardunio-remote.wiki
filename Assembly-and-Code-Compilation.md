# About the Links
The links here are **NOT** affiliate links.  They are provided for convenience so that you don't have to go hunting for the specific hardware you need for this project.  I make nothing if you click on them.

# Hardware List
- [Adafruit RP2040 USB Host](https://www.adafruit.com/product/5723)
- [Adafruit Airlift Featherwing](https://www.adafruit.com/product/4264)
- [Adafruit Feather Doubler](https://www.adafruit.com/product/2890) (not required, but the 3D case assumes you're using it)
- USB power cable (at least one end needs to be USB-C) and power source
- some kind of USB key based remote ([like the one sold with the OSMC Vero 4K+](https://osmc.tv/store/product/osmc-remote-control/))

One note about the power source.  You cannot, from my experience, run this long term off the USB port of another device.  You need a power supply that likely provides at least 5V 1A, and 5V 1.5A might be better.  You're trying to power a USB device from the USBA port on the RP2040 along with the processor and the Airlift.  I tried with a device that outputs 5V 0.9A on a USB3 port, and I would get brownouts on the RP2040 that caused remote presses to be sent again at random.  Once I switched to a dedicated power supply, the ghost press problem went away.

# Assembly
To save space, the feather doubler goes **over the top** of the two feathers.  The best way to manage that is to mount the male headers that came with your feathers so that the long part is facing the top of the feather (so you flip it over to solder it). Here's a couple pictures so you can see what I mean:

![RP2040](https://github.com/pkscout/ardunio-remote/assets/1402018/7f099212-332b-47aa-b3b2-468ad7a5650a)

![Airlift](https://github.com/pkscout/ardunio-remote/assets/1402018/4305b6ca-c104-468a-9e63-0be12c8c498f)

The female headers that came with the Feather Doubler are soldered upside down as well (that is, the pins for the female header stick out the side of the feather double that has the silk screen labeling on it.  Again, picture for clarity (note that you are looking at the "bottom" of the doubler board):

![Feather Doubler](https://github.com/pkscout/ardunio-remote/assets/1402018/c566640a-2d72-4437-9d16-92d4e25d9d5e)

If you're going to use the 3D case included in this repo ([also available for modification on TinkerCAD](https://www.tinkercad.com/things/ic4v2lxurGZ-rp2040-wifi-remote-receiver-case)), make sure the RP2040 is on the left as you look at its USB-C port.  The Airlift will then be on the right with the STEMMA connector facing the same direction as the USB-C port on the RP2040.  Yup, another picture for clarity:

![Fully Assembled](https://github.com/pkscout/ardunio-remote/assets/1402018/ca0de5ce-f13e-46d5-882b-8a0ae41b9c47)

The case is just slightly larger than the assembly (plus the USB key), and if you don't mind it rattling around just a bit in the case you can just stick it in there and be done.  The USB-C power can be plugged and unplugged without any hassle.  If you don't want it jostling around, you can dab a bit of hot glue on the side with the USB-A port.  As in:

![Assembly in the Case Bottom](https://github.com/pkscout/ardunio-remote/assets/1402018/14fa03c8-89b7-4ea8-9a56-019ff61db930)

# Compiling the Code
You'll need the Arduino IDE plus some board definitions and libraries.

- [Adafruit RP2040 Board Definitions](https://learn.adafruit.com/adafruit-feather-rp2040-with-usb-type-a-host/arduino-ide-setup)
- [Adafuit fork of WIFININA library](https://learn.adafruit.com/adafruit-airlift-featherwing-esp32-wifi-co-processor-featherwing/arduino#library-install-3029349)
- [My fork of arduino-home-assistant](https://github.com/dawidchyrzynski/arduino-home-assistant) (at least until I get a PR in to merge my updates with the main library)
- [Adafruit TinyUSB Library](https://github.com/adafruit/Adafruit_TinyUSB_Arduino)
- Pico PIO USB (can be found using the IDE library manager)

Once you have all that, you need to create `arduino_secrets.h` that includes the following:
```
#define SECRET_SSID "<your SSID>"
#define SECRET_PASS "<your SSID password>"

#define BROKER_ADDR IPAddress(127,0,0,1) // should be the actual IP of your MQTT broker
#define DEVICE_NAME "Name of Remote"
#define LONG_PRESS_THRESHOLD 300
```
After that, you should be able to upload the sketch and then reboot the RP2040.
