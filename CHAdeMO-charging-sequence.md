## CHAdeMO charging sequence ##   
Based on from drawing ![ CHAdeMO_Fig4.png ](images/CHAdeMO_Fig4.png) in the images folder   
Signal names refer to drawing ![ CHAdeMO_Fig5.png ](images/CHAdeMO_Fig5.png)  

### CCS Charger requirements ###   

~~~~~~~~~~~~~~~~~~~~~~~~

To convince the car that a CCS charger is connected, several preconditions need
to be fulfilled:
1: PP resistor: Between the ProximityPilot and PE (Ground) we must connect 1.5kOhms
2: CP signalling: The ControlPilot needs to be pulled to 12V over 1kOhms. 
   If the car pulls the CP down to 9V, the charger will provide a PWM with 1kHz, 
   5% width, plus and minus 12V amplitude via 1kOhm resistor.
   The car has a diode in series with 2.47k between CP and Gnd, 
   so a 1k to +12v from CP gives 8.28v at CP.

CHAdeMO sequence
~~~~~~~~~~~~~~~~
