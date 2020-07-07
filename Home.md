Welcome to the IRremoteESP8266 wiki!


**Notes:**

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
