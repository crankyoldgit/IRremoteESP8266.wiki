_([Provided by @DiggiD](https://github.com/markszabo/IRremoteESP8266/issues/452#issuecomment-388619954))_

The circuit is quite simple, similar to many IR blasters online.

## Receiver
Output PIN of TSOP IR receiver is connected to GPIO-0 or 2 (without pullup resistor as TSOP pin pulls up anyways).

## Sender
To avoid problems with GPIO-0/2 stability I’m using GPIO-3 (RX port) for IR output directly connected to the base of a 2n2222 transistor. IR LED anode is connected to VCC with 10-100 Ohm current limiting resistor and cathode is connected to the collector of 2n2222 and Emitter to GND.

## Circuit Diagram

VCC=3.3v

![IR Sender & Receiver circuit for the ESP-01](https://user-images.githubusercontent.com/7046474/39966765-dd8b3458-56ce-11e8-8080-3da2e47bab41.png)