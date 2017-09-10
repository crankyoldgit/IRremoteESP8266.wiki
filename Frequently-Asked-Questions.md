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

It is _highly_ unlikely there is a simple compilation error in the unaltered library & examples. Every change to the library & examples gets tested & checked on [Travis](https://travis-ci.org/markszabo/IRremoteESP8266). If you have a compilation error, it is *much* more likely something is wrong with your personal Arduino build environment.

## I'm getting `error: 'IRsend' does not name a type` messages.
Your code or the project you are using hasn't updated properly from V1.X to V2.X of the library.
Please follow the [upgrade instructions](https://github.com/markszabo/IRremoteESP8266/wiki/Upgrading-to-v2.0). 

## Can I use this library with an _ESP-01_ module?
Technically, yes you can, but we don't provide support for it. We don't recommend doing it if you're new to ESP8266 modules, or as your first IRremoteESP8266 project.
There is a dire shortage of GPIO pins on the ESP-01 module. The ones that are exposed are commonly used for Serial Commons (RxD/TxD) or are used to control firmware updating, or boot mode. If you *have to* use one of these modules, we recommend not performing *ANY* serial I/O and use either of the RxD/TxD GPIOs. _Note: You will have to remove the module from the IR LED/Receiver circuit to program it._

You will save yourself a lot of hassles by paying the extra couple of dollars and get a _NodeMCU_ or _Wemos D1 mini_ dev board instead.

### Sending an Sony IR Code doesn't work, my device doesn't respond.
Sony devices need to see an IR code sent at least 3 times in order to act on it. More than 3 times simulates the button on the remote being held for longer.
To simulate a button press the minimum required is:
<pre>
  sendSony(code, bitLength, 2);  // Code + 2 repeats.
</pre>
As of v2.0 of the library, <code>sendSony()</code> defaults to 2 repeats (sending a code 3 times).
