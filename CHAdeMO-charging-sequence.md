### CCS Charger requirements ###   
  
To convince the car that a CCS charger is connected, several preconditions need
to be fulfilled:  
(see https://en.wikipedia.org/wiki/SAE_J1772 Signalling section for details)

1: PP resistor: Between the ProximityPilot and PE (Ground) we must connect 1.5kOhms    
   
2: CP signalling: The ControlPilot needs to be pulled to +12V through 1k ohms   
    
   If the car pulls the CP down to <9V, the charger will provide a PWM with 1kHz 5% width,    
   plus and minus 12V amplitude via a 1k ohm series resistor    
   The car has a diode in series with 2.47k between CP and Gnd, so 1k to +12v from CP gives 8.28v at CP  
  
## CHAdeMO charging sequence ##   
  
Signal names in the CHAdeMO sequence refer to this drawing in the images folder  

![ CHAdeMO_Fig5.png ](images/CHAdeMO_Fig5.png)  
  
