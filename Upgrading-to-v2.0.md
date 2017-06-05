# Overview
v2.0 is a significant change in the IRremoteESP8266 library. Almost all the code in the library has been re-written. Due to that there are now some substantial differences to prior versions.

## Important Changes
### Header files
To update your code to use the new version of the library, you will need to make a few changes.
First, you will need to add or change the main library _#include_ file.
e.g.
```
#include <IRremoteESP8266.h>
#include <IRsend.h>  // Needed if you want to send IR commands.
#include <IRrecv.h>  // Needed if you want to receive IR commands.
```

### Function argument types
Almost all arguments of the procedures and functions in the library have been changed to [c99 types](http://en.cppreference.com/w/c/types/integer) and to _**unsigned**_ integers.
e.g.
#### Before v2.0
```
#include <IRremoteESP8266.h>

long data = 0x12345678;
int bits = 32;
irsend.sendNEC(data, bits);
```
#### After v2.0
```
#include <IRsend.h>

// Simple upgrade
unsigned long data = 0x12345678;
unsigned int bits = 32;
irsend.sendNEC(data, bits);
```
or
```
#include <IRsend.h>

// Better upgrade
uint64_t data = 0x12345678ULL;  // unsigned long long
uint16_t bits = 32U;  // unsigned int
irsend.sendNEC(data, bits);
```

### Directories and files
The main code of the library has moved to the _src/_ subdirectory.

The _test/_ directory stores the unit tests for this library. It is used for testing the library. It is _not_ for use on the ESP chips. The tests are designed to run on Travis or unix machines.

The _lib/_ directory stores external libraries used by this library. Namely, the Google Unit Test framework.

## Highlights of the changes in v2.0
* All suitable protocols now handle 64-bit data messages (e.g. _unsigned long long_ or _uint64_t_) and are repeatable via an optional argument.
* Most protocols now add an appropriate post-message gap.
* Protocols that require a message is repeated sent to be correctly received by an external device now do so by default. _e.g. Sony._
* Unit tests for all protocols.
* Far better and stricter decoding for most protocols.
* Address & command decoding for protocols where that information is available.
* Numerous bug fixes.
* Much more precise timing for generation of signals sent, plus the ability to self-calibrate if required.
* Support for and use of lower duty-cycles for some protocols. Default is still 50%.
* Several new protocols added, and some new sending and decoding routines for existing ones.
* Ability to optionally choose which protocols are included, enabling faster decoding and smaller code footprints if desired.
* Support for far larger capture buffers. (e.g. RAWLEN > 256)
* Support for the PlatformIO build environment & IDE.
* The code-base is now [cpplint free](https://google.github.io/styleguide/cppguide.html#cpplint) and tries to comply with the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html).