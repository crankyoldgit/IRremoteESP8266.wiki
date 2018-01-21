# Frequently Asked (and answered) Questions.

Here is a list of questions that seem to get repeated often enough to make it onto this list. Your question may be already answered here.

## _I want to change the example code to make it do something different, but I don't know how. Please help me._
Please don't ask us how to program in Arduino/C/C++/HTML/etc. We don't have time for that. There are many (free) resources out there. If you want to program and can't - there are always plenty of tutorials, books, and forums for you to learn from available by just a quick Google search. 

## _The examples won't compile. It gives an error about the `max()` function._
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

## _I'm getting `error: 'IRsend' does not name a type` messages._
Your code or the project you are using hasn't updated properly from V1.X to V2.X of the library.
Please follow the [upgrade instructions](https://github.com/markszabo/IRremoteESP8266/wiki/Upgrading-to-v2.0). 

## _Can I use this library with an _ESP-01_ module?_
Technically, yes you can, but we don't provide support for it. We don't recommend doing it if you're new to ESP8266 modules, or as your first IRremoteESP8266 project.
There is a dire shortage of GPIO pins on the ESP-01 module. The ones that are exposed are commonly used for Serial Commons (RxD/TxD) or are used to control firmware updating, or boot mode. If you *have to* use one of these modules, we recommend not performing *ANY* serial I/O and use either of the RxD/TxD GPIOs. _Note: You will have to remove the module from the IR LED/Receiver circuit to program it._

You will save yourself a lot of hassles by paying the extra couple of dollars and get a _NodeMCU_ or _Wemos D1 mini_ dev board instead.

## _Sending an Sony IR Code doesn't work, my device doesn't respond._
Sony devices need to see an IR code sent at least 3 times in order to act on it. More than 3 times simulates the button on the remote being held for longer.
To simulate a button press the minimum required is:
```cpp
sendSony(code, bitLength, 2);  // Initial code + 2 repeats.
```
As of v2.0 of the library, <code>sendSony()</code> defaults to 2 repeats (sending a code 3 times).

## _The library/example code doesn't understand my Air Conditioner remote ..._
Air Conditioner IR signals are typically very complex and vary a lot even from the same manufacturer. The example code, and the library itself evolved from handling simple IR protocols. e.g. TV remotes.
Compare support for _sending & decoding_ [Nikai TV](https://github.com/markszabo/IRremoteESP8266/blob/master/src/ir_Nikai.cpp) codes (approx 120 lines of code) with the _send-only_ [Kelvinator](https://github.com/markszabo/IRremoteESP8266/blob/master/src/ir_Kelvinator.cpp) [A/C](https://github.com/markszabo/IRremoteESP8266/blob/master/src/ir_Kelvinator.h) support (approx 480 lines of code). Adding Nikai TV support only took a few hours with no access to the device, and only a couple of message captures. Where as adding Kelvinator support took weeks of effort, access to the devices, and almost 100 different message captures. Simple IR device protocols use a 12-48 bit value mapping a single button press. A/C remotes however tend to send the _entire_ state of the remote to the device with _each_ button press. e.g. Desired Temp., Operating Mode, Fan Speed, Fan Direction(s), Economy Mode(s), Sleep Modes, Time & Timer Modes, etc, _plus_ a checksum. In short, imagine it sending _every_ button on the remote for _each_ button press. This can produce a message of around 128 bits of data, which is often broken in half and sent as two messages back-to-back.
If you want to use this library to control your air-conditioner unit, you have several options (in order of increasing difficulty):
1. Use [IRrecvDumpV2](https://github.com/markszabo/IRremoteESP8266/blob/master/examples/IRrecvDumpV2/IRrecvDumpV2.ino) example code to capture a raw dump of the data and try sending it back with the `sendRaw()` method. You may need to tweak the [TIMEOUT](https://github.com/markszabo/IRremoteESP8266/blob/master/examples/IRrecvDumpV2/IRrecvDumpV2.ino#L29) value accordingly depending on your device, as a lot of A/C remote messages are split over multiple closely sent messages. Change the TIMEOUT value to a larger value may allow the program to capture those multiple messages as a single _raw_ message which you can replay. If you are really lucky, this can take you as little as a few minutes of effort. Expect a couple of hours though.
1. Find another Arduino-based project that has already solved/decoded your particular device, and let us know. Most of the hard work is in understanding and decoding the signal, so it can be re-constructed. If there is a need, and available code, it doesn't take too much to convince us to add support for your device. e.g. [Mitsubishi A/C support](https://github.com/markszabo/IRremoteESP8266/issues/70). If you are lucky, this may take only a several hours, to a couple of days or so to add support.
1. You capture about 30-50 codes (that you can successfully replay like in the first step) varying only one bit of information on the remote at a time; trying to isolate each function; store them in a spreadsheet, and spend some quality time trying to map what each bit of the message means. Once you get to that point, you can probably either copy & modify an existing A/C module to code it yourself, or present us with that information, and we can probably do the rest of it for you. Decoding the messages you should expect to take several hours to days depending on the complexity, it is the bulk of the work and often the hardest part. Wrapping that up in code can take a couple to several days of effort too.

## _My remote's signal is being reported as an "Unknown" code. What does that mean? How do I send an Unknown code?_

The `decode()` method will try to make up a synthetic unique data value for what ever message it received even though it doesn't understand it. The code value is a result of a [non-invertible](https://en.wikipedia.org/wiki/Hash_function#Non-invertible) [hash function](https://en.wikipedia.org/wiki/Hash_function). It is a last-resort attempt to allow you to _potentially_ match the same message when it is sent later. As the value is a [non-invertible](https://en.wikipedia.org/wiki/Hash_function#Non-invertible) hash, it is useless for reproducing the message. The bit count is also a synthetic value; it is just a count of how many high-to-low transitions it detected. Don't rely on these values at all.<br><p>
In order to reproduce the message, you are going to have to use the _rawData_, for example as captured by the [IRrecvDumpV2](https://github.com/markszabo/IRremoteESP8266/blob/master/examples/IRrecvDumpV2/IRrecvDumpV2.ino) sketch. You send the raw data using the `sendRaw()` method as per [example code](https://github.com/markszabo/IRremoteESP8266/commit/625a50bafa7db5908c0eb230879d06d1b011e7eb). Please note that the library can't tell what frequency the captured message was transmitted at. You'll have to make an educated guess when using `sendRaw()`. The most common frequency used is 38kHz. That would be where you should probably start, or use the receiving frequency of the IR receiving module you are using. You can look through the various `src/ir_*.cpp` files for lines like `enableIROut(38);` to give yourself an idea of commonly used frequencies, if that doesn't work.

## _Occasionally I'm getting seemingly random & unwanted UNKNOWN values, is there a way to get rid of them?_

Yes.
1. If you are _**only**_ interested in detecting signals from protocols supported by the library, you can disable it from reporting signals it doesn't understand. i.e. UNKNOWNs.
To disable them completely, set `DECODE_HASH` to `false` in [IRremoteESP8266.h](https://github.com/markszabo/IRremoteESP8266/blob/master/src/IRremoteESP8266.h#L57).

1. If you still want to detect _some_ unknown/unexpected signals but just want to reduce the occurrence of false-detection, you can also set a higher threshold for how long a _message_ has to be before it will consider reporting it as UNKNOWN. You can do this by using the [setUnknownThreshold(length)](https://github.com/markszabo/IRremoteESP8266/blob/master/src/IRrecv.h#L122) call. Where `length` is the minimum total number of on/off pulses required in a message before it is reported as unknown. 

1. Otherwise you can try reducing the default [TIMEOUT_MS](https://github.com/markszabo/IRremoteESP8266/blob/master/src/IRrecv.h#L43) value _**or**_ use a lower `timeout` parameter when you initialise the [IRrecv](https://github.com/markszabo/IRremoteESP8266/blob/master/src/IRrecv.h#L113) class. That will reduce how long the library will listen before it gives up looking for a message. Less time listening means less chance of picking up random IR signal noise which is what is probably causing the unwanted/unexpected UNKNOWNs in the first place. <br> _**Note:** Setting this value to low **will** break detection of protocols._