# Frequently Asked (and answered) Questions.

Here is a list of questions that seem to get repeated often enough to make it onto this list. Your question may be already answered here.

### The examples won't compile. It gives an error about the `max()` function.
If you get an error message similar to:
```
ir_JVC.cpp: In member function 'void IRsend::sendJVC(uint64_t, uint16_t, uint16_t)':

C:\Users\REDACTED\AppData\Local\Arduino15\packages\esp8266\hardware\esp8266\2.0.0\cores\esp8266/Arduino.h:253:18: error: expected unqualified-id before '(' token

#define max(a,b) ((a)>(b)?(a):(b))
```
Chances are you are using an old version of the [Arduino core for ESP8266 WiFi chip](https://github.com/esp8266/Arduino). You should upgrade to the [latest version](https://github.com/esp8266/Arduino/releases/latest), which is currently 2.3.0.

Try following [these instructions](https://github.com/esp8266/Arduino#installing-with-boards-manager) to install it correctly.
Once installed correctly, you should go to **Arduino -> Tools -> Board -> Boards Manager... ->** _(Search for 'esp8266')_, _click on the esp8266 entry,_ **click [Update]**