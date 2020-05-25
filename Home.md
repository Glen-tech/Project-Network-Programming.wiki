**Hardware control and measurement over the internet.**

The purpose of this project is the possibility for hardware control and measerment over the internet. The microcoltrollers used in the project is the ESP32. The communication happens with the zmq library. Because of the TCP protocol , there is only the possibility to send data. For recieving , the esp32 is to limited.

On the ESP32, there is a temperure sensor and light sensor. This is a stand-alone application that continue send the data from the sensors to the broker in a parshed message. 

The commando's for data filtering happens with the client.cpp terminal 
These are :  


     - Data>ESPbureau>temp> : the reciever will now only show the tempature of the desk on the reciever.cpp terminal
     
     - Data>ESPbureau>licht>: the reciever will now only show the light intensity of the desk on the reciever.cpp terminal
     
     - Data>AllData>ESP>    : No data is filtered , both will show on the reciever.cpp terminal


