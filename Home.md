Welcome to the IRremoteESP8266 wiki!


# :warning: Warning :warning:
You use these circuits at your own risk. They are not perfect or even pretend to be. They are a quick and dirty examples. They are an absolute barebones way to get something up and running as quickly and cheaply as possible. They are **not** reference circuits or designs. You should do your own circuit design research including the manufacturors reference designs. e.g. There are no smoothing or filtering capacitors, and no resistors used in these circuits because they depend on the components used and the implementation.
If you fry your ESP, IR-LED, or IR Demodulator that's completely your problem. While hundreds of people have used these circuits in testing environments successfully, they may not work for you. You would be foolish to design something long term or a significant hardware solution or project based soley on these.

If someone with an **Electrical Engineering** background wants to design better circuits, please submit them. They are welcome.


## IR Receiving
If you are using the (Serial) RX pin to connect to the IR receiver module, make sure to add the following line in the `setup()` function.
`Serial.begin(115200,SERIAL_8N1,SERIAL_TX_ONLY);`
That `should` limit in-bound serial communications from interfering on the ESP8266.

[Fritzing/Diagram] NodeMCU v1.0 with ESP-12E and IR Reciever
![NodeMCU v1.0](https://user-images.githubusercontent.com/12723980/86740657-28b95880-c07a-11ea-9e87-f8f76ac4400f.jpg)

ESP-01 module receiver circuit is [here](https://github.com/crankyoldgit/IRremoteESP8266/wiki/ESP01-Send-&-Receive-Circuit#receiver).


## IR Sending
[Fritzing/Diagram] NodeMCU with a 940nm IR LED and NPN transistor (e.g a 2N3904).<br>
![IR Sending Circuit](https://user-images.githubusercontent.com/12723980/86740282-df690900-c079-11ea-8cdc-e22d9f271095.png)

Similarly as with [Receiving](https://github.com/crankyoldgit/IRremoteESP8266/wiki#ir-receiving), if you are using the RX pin to drive the IR LED/transmitter, make sure to add the following line in the `setup()` function.
`Serial.begin(115200,SERIAL_8N1,SERIAL_TX_ONLY);`
That `should` limit in-bound serial communications from interfering on the ESP8266.

ESP-01 module sender circuit is [here](https://github.com/crankyoldgit/IRremoteESP8266/wiki/ESP01-Send-&-Receive-Circuit#sender).
