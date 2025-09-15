### CCS2 Charger requirements ###   
  
To convince the car that a CCS2 charger is connected, several preconditions need
to be fulfilled:  
see https://en.wikipedia.org/wiki/SAE_J1772 Signalling section for details   
but see https://openinverter.org/forum/viewtopic.php?p=59932#p59932 for CCS1/CCS2 differences  

1: PP resistor: Between the ProximityPilot and PE (Ground) we must connect 1.5kOhms   
For a CHAdeMO __car__, this shouldn't be necessary?)   
   
2: CP signalling: At the __charger__, the ControlPilot will be pulled to +12V through 1k ohms   
    
   If the __car__ then pulls the CP down to <9V, the charger will provide a PWM with 1kHz 5% width,    
   plus and minus 12V amplitude via a 1k ohm series resistor    
   The car has a diode in series with 2.47k between CP and Gnd, so 1k to +12v from CP gives 8.28v at CP  
  
## CHAdeMO charging sequence ##   
  
Signal names in the CHAdeMO sequence refer to this drawing in the images folder  

![ CHAdeMO_Fig5.png ](images/CHAdeMO_Fig5.png)  
  
