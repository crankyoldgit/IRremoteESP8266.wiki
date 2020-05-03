This is a quick guide of most of the steps required to add a new simple protocol to the library.
This guide makes the assumption that the protocol is NOT larger than 64 bits.

***

# Preparation

## See if it is already supported first.

Take a look at the [Supported Protocols](../blob/master/SupportedProtocols.md) document. See if we've already documented support for your Air Conditioner/Heat Pump.
Obtain a IR Demodulator Hardware component, and build [this circuit](../wiki#ir-receiving), and then compile and run the [IRrecvDumpV2](../blob/master/examples/IRrecvDumpV2/IRrecvDumpV2.ino) example code on your ESP device. Monitor the serial output from the ESP module. The output should tell you what it knows about your protocol if it is supported, or list it as `UNKNOWN` if it doesn't know what it is.


## Read the FAQ and  first

See & read [the FAQ](Frequently-Asked-Questions).

Read the [Writing Code Guide](Library-Maintainers-Guide#writing-code).

There are a number of automated checks that will not forgive incorrect or messy code. It may seem harsh, but it's there to help keep the library code readable. Code that doesn't pass won't be merged. Don't worry too much as help is given to first timers. :)

## Is it an air conditioner/heat pump remote?

If it is, or the protocol is larger than 64 bits you will probably want to follow [these steps](Adding-support-for-a-new-AC-protocol) after doing this steps.

## Obtain the make & model number of the controlled device **AND** the IR remote.

We will need that information later. Do some research to see if you can find any/all of the following:
  * The operation manual.
  * The specification for the IR protocol.
  * Links to any other implementations and projects that support your device and/or protocol.
  * Photos of the remote control etc.

For the purposes of this document, I'm going to assume the Device/Protocol is called "**_TestExample_**".

***

# Obtaining the data.

## Capture some "Raw" IR messages from the remote.

Use the circuit and program (IRrecvDumpV2) described above to capture a few simple messages from the remote.
  * Include the entire text of the output of the IRrecvDumpV2 program for the given messages. e.g. Including the timestamp, library version, and most importantly, the `uint16_t rawData[] = {...};` line.

## Use the [auto_analyse_raw_data.py](../blob/master/tools/auto_analyse_raw_data.py) program.

Run the `uint16_t rawData[] = {...};` output through the [auto_analyse_raw_data.py](../blob/master/tools/auto_analyse_raw_data.py) program to examine and provide that output. It's a basic tool to do some rough analysis of the protocol and make some guesses to it's structure & parameters.
If you use the `-g -n TestExample` arguments to the program, it will give you some example code that can reproduce & decode the IR message. Please note that the code it generates may or may not work, or even compile. It's a starting point only. No promises are given!

## Log an issue (or fork your own repo/branch and send a PR) to add experimental support for the protocol.

Report all the information you've collected in a new issue.
If you've got all that information, it can be likely fairly easily added to the library.
That means, you can capture IR messages and they can be converted to a long, single hexidecimal code for your protocol via the [auto_analyse_raw_data.py](../blob/master/tools/auto_analyse_raw_data.py) program, and you should be able to recreate the same signal using that hex code using the newly added `sendTestExample()` routine once the following is finished.

***

# Modifying the library to add the ability to send messages
## Is it a new vendor?

If there is already a file for the device under [src/ir_*.cpp](../tree/master/src), you should add to that. If not, then copy a simple protocol (such as [ir_Inax.cpp](../blob/master/src/ir_Inax.cpp) to `src/ir_YourProtocol.cpp` and use the generated code in place of the existing `void IRsend::sendInax()` routine. Do a search & replace and other obvious edits you may need to make it suit what you are adding.

## Edit [src/IRremoteESP8266.h](../blob/master/src/IRremoteESP8266.h)
### Telling the library how many bits the protocol has.
Add `const uint16_t kTestExampleBits = NN;` where NN is the line the auto analyse tool told you it probably was to [src/IRremoteESP8266.h](../blob/master/src/IRremoteESP8266.h)

### Create a new **decode** number for the protocol.

Search for `kLastDecodeType`. You will need to add your protocol name here to register it.
e.g.
```c++
  DAIKIN152,  // 70
  MITSUBISHI136,
  // Add new entries before this one, and update it to point to the last entry.
  kLastDecodeType = MITSUBISHI136,
};
```
becomes
```c++
  DAIKIN152,  // 70
  MITSUBISHI136,
  TESTEXAMPLE,
  // Add new entries before this one, and update it to point to the last entry.
  kLastDecodeType = TESTEXAMPLE,
};
```
Keep the protocol name here UPPERCASE.

### Enabling the `sendTestExample()` code.
Add the `#define SEND_TESTEXAMPLE true` to [src/IRremoteESP8266.h](../blob/master/src/IRremoteESP8266.h) in the appropriate place.
## Add the string name of your new protocol.
### Edit [locale/defaults.h](../blob/master/src/locale/defaults.h)
Add the text string name of the protocol.
In the appropriate alphabetical place add:
```c++
#ifndef D_STR_TESTEXAMPLE
#define D_STR_TESTEXAMPLE "TESTEXAMPLE"
#endif  // D_STR_TESTEXAMPLE
```
e.g.
https://github.com/crankyoldgit/IRremoteESP8266/blob/f4ed9bc9dff38ce3813f93c2a371e6034bb8e3a9/src/locale/defaults.h#L454-L456

### Edit [IRtext.cpp](../blob/master/src/IRtext.cpp)
Add the your new protocol string to the list of protocol names (`kAllProtocolNamesStr`).
You need to keep this list in the same order as the decode protocol numbers.
i.e. Add to the bottom of the list.
```c++
    D_STR_AIRWELL "\x0"
    D_STR_TESTEXAMPLE "\x0"
    // New protocol strings should be added just above this line.
    "\x0";  // This string requires double null termination.
```
e.g.
https://github.com/crankyoldgit/IRremoteESP8266/blob/f4ed9bc9dff38ce3813f93c2a371e6034bb8e3a9/src/IRtext.cpp#L249-L251

## Edit [IRutils.cpp](../blob/master/src/IRutils.cpp)
### Update the `hasACState()` function.
You need to do this step **if and only if** the protocol you are adding uses the `results->state[]` method of storing the protocol message. e.g. When you message is >= 64 bits. If not, you can safely skip this step.

Basically, if it does, you need to add the following line in the correct alphabetical spot:
`    case TESTEXAMPLE:`
This just lets the library know to use `results->state[]` rather than `results->value` for the protocol.

## Edit [src/IRsend.h](../blob/master/src/IRsend.h)

### Adding a proto for the send function.
Add the following in the appropriate/obvious place;
for `=< 64` bit protocols:
```c++
#if SEND_TESTEXAMPLE
  void sendTestExample(const uint64_t data, const uint16_t nbits = kTestExampleBits,
                       const uint16_t repeat = kNoRepeat);
#endif  // SEND_TESTEXAMPLE
```

for `> 64` bit protocols:
```c++
#if SEND_TESTEXAMPLE
  void sendTestExample(const unsigned char data[],
                       const uint16_t nbytes = kTestExampleStateLength,
                       const uint16_t repeat = kNoRepeat);
#endif  // SEND_TESTEXAMPLE
```

## Edit [src/IRsend.cpp](../blob/master/src/IRsend.cpp)

### Update the `IRsend::defaultBits()` function
 Add the number of bits to the `uint16_t IRsend::defaultBits(const decode_type_t protocol)` function in the obvious place.

### Update the `IRsend::send()` function
Please put it in alphabetical order to keep things nice. :)
#### <= 64 bits
Add to the _uint64_t data_ version of the `IRsend::send()` function.
i.e. `bool IRsend::send(const decode_type_t type, const uint64_t data, const uint16_t nbits, const uint16_t repeat)`

The following:
```c++
#if SEND_TESTEXAMPLE
    case TESTEXAMPLE:
      sendTestExample(data, nbits, min_repeat);
      break;
#endif  // SEND_TESTEXAMPLE
```

#### > 64 bits
Add to the _uint8_t state[]_ version of the `IRsend::send()` function.
i.e. `bool IRsend::send(const decode_type_t type, const unsigned char *state, const uint16_t nbytes)`

The following:
```c++
#if SEND_TESTEXAMPLE
    case TESTEXAMPLE:
      sendTestExample(state, nbytes);
      break;
#endif  // SEND_TESTEXAMPLE
```

### Edit [test/Makefile](../blob/master/test/Makefile)

#### Update `PROTOCOLS`
Append `ir_TestExample.o` to the end of the `PROTOCOLS =` stanza.
e.g.
```make
    ir_Trotec.o ir_MitsubishiHeavy.o ir_Goodweather.o ir_Inax.o
```
becomes
```make
    ir_Trotec.o ir_MitsubishiHeavy.o ir_Goodweather.o ir_Inax.o ir_TestExample.o
```
#### Add an entry for `ir_TestExample.o`
Append to the end of the file:
```make
ir_TestExample.o : $(USER_DIR)/ir_TestExample.cpp $(COMMON_DEPS)
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) $(INCLUDES) -c $(USER_DIR)/ir_TestExample.cpp
```
***
## _**Congratulations!**_ If everything went well you should now be able to compile and send using the `IRsend::sendTestExample()` procedure.
***
## Optional **_advanced_** stuff
### Update [tools/Makefile](../blob/master/tools/Makefile)
The exact same steps again as per [edit test/Makefile](#edit-testmakefile)
### Unit tests
#### Create `test/ir_TestExample_test.cpp`
Copy [test/ir_Inax_test.cpp](../blob/master/test/ir_Inax_test.cpp) to `test/ir_TestExample_test.cpp` and modify as needed to suit your new protocol. Remove any decoding sections if you haven't implemented that yet.

#### Add it to [test/Makefile](../blob/master/test/Makefile)
Append to the end of the file:
```make
ir_TestExample_test.o : ir_TestExample_test.cpp $(COMMON_TEST_DEPS) $(GTEST_HEADERS)
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) $(INCLUDES) -c ir_TestExample_test.cpp

ir_TestExample_test : $(COMMON_OBJ) ir_TestExample_test.o
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) -lpthread $^ -o $@
```
#### Update `TESTS`

Find the line(s)/section starting with `TESTS = ` and append `ir_TestExample_test` to it.
e.g.:
```make
	ir_Inax_test ir_Neoclima_test ir_Amcor_test
```
becomes
```make
	ir_Inax_test ir_Neoclima_test ir_Amcor_test ir_TestExample_test
```
### Run the tests.
See the [guide entry](Library-Maintainers-Guide#unit-tests) for that.

# Modifying the library to add the ability to decode the messages

**All** the steps up to and including [Edit IRutils.cpp](#edit-irutilscpp) **need** to have been completed before you can perform these steps.

## Edit [src/IRremoteESP8266.h](../blob/master/src/IRremoteESP8266.h)
### Enabling the `decodeTestExample()` code.
Add `#define DECODE_TESTEXAMPLE true` to [src/IRremoteESP8266.h](../blob/master/src/IRremoteESP8266.h) in the appropriate place. i.e. Adjacent to `SEND_TESTEXAMPLE`.

## Edit [src/IRrecv.h](../blob/master/src/IRrecv.h)

### Adding a proto for the decode function.
Add the following in the appropriate/obvious place in the `private:` section of `class IRrecv`:
```c++
#if DECODE_TESTEXAMPLE
  bool decodeTestExample(decode_results *results,
                         uint16_t offset = kStartOffset,
                         const uint16_t nbits = kTestExampleBits,
                         const bool strict = true);
uint16_t offset = kStartOffset,
#endif  // DECODE_TESTEXAMPLE
```
e.g. https://github.com/crankyoldgit/IRremoteESP8266/blob/f4ed9bc9dff38ce3813f93c2a371e6034bb8e3a9/src/IRrecv.h#L591-L595

## Edit [src/IRrecv.cpp](../blob/master/src/IRrecv.cpp)

### Updating `IRrecv::decode`.
You need to add your new `decodeTestExample()` function to the main `IRrecv::decode()` function.
Search for this line:
```c++
// Typically new protocols are added above this line.
```
and add in your decoder so it looks like:
```c++
#if DECODE_TESTEXAMPLE
  DPRINTLN("Attempting TestExample decode");
  if (decodeTestExample(results)) return true;
#endif  // DECODE_TESTEXAMPLE
  // Typically new protocols are added above this line.
```

## Edit [test/Makefile](../blob/master/test/Makefile)
If you haven't already do this, the exact same steps again as per [edit test/Makefile](#edit-testmakefile)

## Edit [tools/Makefile](../blob/master/tools/Makefile)
Unlike with sending, this step is **mandatory** when adding receiving as it will break the automated tests.

### Update `PROTOCOLS`
If you didn't add it earlier, append `ir_TestExample.o` to the end of the `PROTOCOLS =` stanza.
e.g.
```make
    ir_Trotec.o ir_Neoclima.o ir_Amcor.o
```
becomes
```make
    ir_Trotec.o ir_Neoclima.o ir_Amcor.o ir_TestExample.o
```
### Add an entry for `ir_TestExample.o`
If you didn't add it earlier, append to the end of the file:
```make
ir_TestExample.o : $(USER_DIR)/ir_TestExample.cpp $(COMMON_DEPS)
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) $(INCLUDES) -c $(USER_DIR)/ir_TestExample.cpp
```

## Edit [IRutils.cpp](../blob/master/src/IRutils.cpp)
### Update the `hasACState()` function.
You need to do this step **if and only if** the protocol you are adding uses the `results->state[]` method of storing the protocol message. e.g. When you message is >= 64 bits. If not, you can safely skip this step.

Basically, if it does, you need to add the following line in the correct alphabetical spot:
`    case TESTEXAMPLE:`
This just lets the library know to use `results->state[]` rather than `results->value` for the protocol.

***
## _**Congratulations!**_ If everything went well you should now be able to compile and decode using the `IRrecv::decode()` function.
***