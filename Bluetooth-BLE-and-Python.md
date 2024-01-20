## Overview   
  
These pages gather information about using Bluetooth Low Energy (BLE) on the Raspberry Pi4b with Python as the programming language.  
  
The primary need for using BLE is to communicate to an ELM327 ODB-II dongle (in my case, an LELink2 OBD-II from www.outdoor-apps.com) which gives access to the Nissan Leaf CAN-bus through the ODB port, and provides an alternative means of reading information from the Li-Ion Battery Controller (LBC) instead of a direct CAN-bus link through the CHAdeMO port.  
  
The information about BLE (Bluetooth Version 4.0+), which is somewhat different to earlier versions, is fairly complex, and has taken some time to bring together in a straightforward form.  The LeafSpy Android app uses the LELink ELM327 OBD-II dongle (amongst others) to read battery data from the Leaf, and the aim of the information gathered here is to build a similar program (in python3) to run on a RPi4b which could provide the CHAdeMO CAN-bus interface to the Leaf.