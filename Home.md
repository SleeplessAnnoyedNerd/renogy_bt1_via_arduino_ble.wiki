Welcome to the renogy_bt1_via_arduino_ble wiki!

* As said, this code is a mess. (Well, it has been cleaned up a bit.)
* But the point is that I found no implementation for Arduino which communicates with BT-1. All implementations I found used the serial interface directly. (No offence here. I just was too lazy to build the necessary hardware parts. So I tried to fetch data via BLE.)
* I took the liberty to borrow some helpful pieces from https://github.com/cyrils/renogy-bt1. 
* And it's just to play around with Arduino programmming. :)
* There some odd restriction for Arduino Nano 33 IoT: You can't use WIFI and BLE at the same time! Unfortunately I realized that very late in the game.
  * "The module on the Arduino Nano 33 IoT does not allow the usage of WiFi and BLE at the same time. But you can switch back and forth between them." (Source: https://forum.arduino.cc/t/coexistence-of-wifi-and-ble-in-arduino-nano-33-iot/676169/2)
* If you can use pieces of my code. Feel free to do so.
* If you want to have a ready made solution: https://www.tindie.com/products/enwi/renogy-rs232-to-wifi-mqtt-pvoutput-bridge/ (I'm not related in any way.)
* As of 2023-04-10: It does what it does. At least for me. :)