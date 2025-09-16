### CCS2 Charger interface ###   
  
A CCS2 to CHAdeMO adapter needs to face both the CCS2 charger __and__ the CHAdeMO car, and provide the CHAdeMO analogue sequence signals to convince the car that charging can go ahead.  See https://openinverter.org/forum/viewtopic.php?p=59932#p59932 for CCS1/CCS2 differences, but here only the CCS2 interface is considered.  
  
__CP signalling:__ within the CCS2 charger, the ControlPilot (CP) will be pulled to +12V through 1k ohms ready for the car to be connected,and this connection first commons the GND (0v) of car and charger.

A __CCS2 car__ has a diode in series with 2.47k between CP and Gnd, so a 1k resistor to +12v from CP gives 8.28v  at CP (ie <9v, State B), which signals to the charger that communication should start with the car using the HomePlug protocol.  The charger then provides a PWM with 1kHz 5% width, plus and minus 12V amplitude via a 1k ohm series resistor, and this 5% PWM signals to a __CCS2 car__ that it should start responding to the charger on HomePlug.

However, in the CCS2 to CHAdeMO adapter, this response (ie pulling CP to <9v, and then replying to the HomePlug comms from the charger) must be handled by the pyPLC PEV sequence, until such time that the charger requires information from the __CHAdeMO car__.
  
## CHAdeMO charging sequence ##   
  
Signal names in the CHAdeMO sequence refer to this drawing in the images folder  

![ CHAdeMO_Fig5.png ](images/CHAdeMO_Fig5.png)  
  
