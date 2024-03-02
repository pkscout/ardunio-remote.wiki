# About the Links
The links here are **NOT** affiliate links.  They are provided for convenience so that you don't have to go hunting for the specific hardware you need for this project.  I make nothing if you click on them.

# Hardware List
- [Adafruit RP2040 USB Host](https://www.adafruit.com/product/5723)
- [Adafruit Airlift Featherwing](https://www.adafruit.com/product/4264)
- [Adafruit Feather Doubler](https://www.adafruit.com/product/2890) (not required, but the 3D case assumes you're using it)
- USB power cable (at least one end needs to be USB-C) and power source
- some kind of USB key based remote ([like the one sold with the OSMC Vero 4K+](https://osmc.tv/store/product/osmc-remote-control/))

# Assembly
To save space, the feather doubler goes **over the top** of the two feathers.  The best way to manage that is to mount the male headers that came with your feathers so that the long part is facing the top of the feather (so you flip it over to solder it). (add pictures here)

The female headers that came with the Feather Doubler are soldered upside down as well (that is, the pins for the female header stick out the side of the feather double that has the silk screen labeling on it.  (add pictures here)

If you're going to use the 3D case included in this repo ([also available for modification on TinkerCAD](https://www.tinkercad.com/things/ic4v2lxurGZ-rp2040-wifi-remote-receiver-case)), make sure the RP2040 is on the left as you look at its USB-C port.  The Airlift will then be on the right with the STEMMA connector facing the same direction as the USB-C port on the RP2040.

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
