### CCS2 Charger interface ###   
  
A __CCS2 to CHAdeMO adapter__ needs to face both the __CCS2 charger__ __and__ the __CHAdeMO car__, and provide the CHAdeMO analogue sequence signals to convince the car that charging can go ahead. See https://openinverter.org/forum/viewtopic.php?p=59932#p59932 for CCS1/CCS2 differences, but here only the CCS2 interface is considered.  
  
__CP signalling:__ within the __CCS2 charger__, the ControlPilot (CP) is pulled to +12V through 1k ohms ready for the car to be connected via the adapter,and this commons the GND (0v) of the __CCS2 Charger__  (PE, pin 5) and the __CHAdeMO car__ (FG, pin 1).

A __CCS2 car__ has a diode in series with 2.74k between CP and Gnd, so a 1k resistor to +12v from CP gives +8.98v  at CP (ie +9v, State B), which signals to the charger that communication should start with the car using the HomePlug protocol.  The charger then provides a PWM with 1kHz 5% width, +/- 12V amplitude via a 1k ohm series resistor, and this 5% PWM signals to a __CCS2 car__ that it should start responding to the charger on HomePlug.

In a __CCS2 to CHAdeMO adapter__, pulling CP to <9v must be done with  a diode and 2.74k resistor to 0v, then a HomePlug modem in conjunction with the pyPLC CCS2 sequence must respond to the HomePlug comms from the charger.  At a suitable point in this sequence the __CHAdeMO car__ must query the charging parameters via CAN-bus in order to start the charging loop correctly.
  
## CHAdeMO charging sequence ##   
  
Signal names in the CHAdeMO sequence refer to this drawing from the Siemens FB_CHAdeMO function block (Ref 2)  
![ FB_CHAdeMO_schematic ](images/FB_CHAdeMO_schematic.png)  

__CHAdeMO pin connections__  
  
Pin 1 - GND / 0v   
Pin 2 -   
Pin 3 -   
Pin 4 -   
Pin 5 -   
Pin 7 -   
Pin 8 -    
Pin 9 -   
Pin 10 -   
  
__CHAdeMO sequence__  (see Ref 1 / Ref 2)
   
``` 
CHARGER	(EVSE)                                           VEHICLE (EV)
~~~~~~~~~~~~~~                                           ~~~~~~~~~~~~
Insert charger plug into EV socket
connecting EVSE& EV Gnds (0v) via pin 1
 
Charger pulls pin 7 to 0v                         =>       EV recognises connection (h ON) and
                                                           disables power train while connected
Charge sequence-signal-1 (d1 ON, +12v to pin 2)   =>       Recognize Charge sequence-signal-1 (f ON)

Compatibility check                               <=       EV transmits battery parameters: 
                                                           eg Max voltage to stop charging,
                                                           LBC voltage (now), total battery
                                                           capacity, etc via QC-CAN bus

Transmit charger parameters. Maximum              =>       Compatibility check: Check battery state,
output voltage, max current, etc.                          calculate max charging time, etc. 
                                                           If charger compatible ...
                                                           Send Vehicle-charge-permission to EVSE
Recognize Vehicle charge-permission (j ON)        <=       (k pulls pin 4 to 0v, turning j ON)
Confirm EV contactors open (Voltage < 5v)
Lock connector and perform insulation test.
Confirm insulation test complete (Voltage <20v)

Charge-sequence-signal-2 (d2 ON, 0v to pin 10)    =>       Recognize Charge-sequence-signal-2 (g ON)
                                                           Close EV contactors ...
Confirm EV contactors closed (Voltage > 50v)
Balance EV voltage and close charger contactor ...

-------------------------------- Enter Charging Current Control Loop     ----------------------------

                                                           Check battery and error signals
Read requested charge current                     <=       Request charge current value every
                                                           100mS via CAN bus
Set requested charge current                      =>       Check input current and error signals 
---------------------------------------------------------------------------------------------------
                                                                      Until...
                                                           Battery voltage reaches EV max value,
                                                           which will terminate charging by...

                                                  <=       Send zero current request signal
Read zero current request from CAN bus                     and stop charging signal via CAN bus
Set zero output current                           =>       Confirm input current <5A
                                                           EV contactor welding detection
                                                           Open EV contactors
Recognize charging stop (j OFF)                   <=       Send charging-stop signal (k OFF)
Terminate charging process (d1, d2 OFF)           =>       Recognise end of charging (f & g off)

Charging sequence complete.
~~~~~~~~~~~~~~~~~~~~~~~~~~~

```  
![ FB_CHAdeMO_sequence ](images/Siemens_FB_CHAdeMO_sequence.png)  
  

__Notes__  
  
The 12v power to operate the car's 400v contactors is normally supplied by the CHAdeMO charger via the +12v 'Start-of-charge' signal through pin 2.  Typically this is of the order of 1-2 amps, and is not available from a CCS2 charger, which can only supply a low power +/- 12v PWM signal to the car to indicate the start of HomePlug protocol communications.  Consequently, a suitable 12v power supply is required for a CCS2-CHAdeMO adapter to operate the car's contactors.  The 0v return current flows via the 'Charging-ready' signal through pin 10 when the charger has completed its ground and insulation tests.  
  
The CHAdeMO interface has 2 interlock signals, Charge-enable (pin 4) and Connection-check (pin 7). Connection-check is pulled down to 0v by the __CHAdeMO Charger__ and detected by the __CHAdeMO car__, and disables the car power-train while the circuit is made.  Charge-enable is controlled by the car, and can indicate to the charger that there is a problem with the charging, which should be stopped.  For a __CCS2 Charger__, stopping the charging can only be done safely by sending a zero current request to the charger, which must respond before the car can safely open its contactors.  The car status and any faults can be monitored by the car CAN-BUS signals, which must immediately send the charger a zero current request via HomePlug.

  
**References**    
  
1.  (https://www.scribd.com/document/839117905/Design-and-implementation-of-a-CHAdeMO-Interface-on-board-vehicle-for-vehicle-to-grid)  
  
2.  (https://support.industry.siemens.com/cs/attachments/109779961/FB_CHAdeMO_en-US_20210118AB.pdf)  
  
3.  (https://openinverter.org/wiki/BMW_I3_Fast_Charging_LIM_Module#Signaling_circuit)  
  
4.  (https://openinverter.org/forum/download/file.php?id=1712&sid=59cf27578e4021c1e6dc01c73f46d8ee)  
    Describes the details of CCS charge sequence in a very comprehensive presentation 
  
5.  (https://www.smec.ac.in/assets/images/committee/research/20-21/Design%20and%20implementation%20of%20a%20CHAdeMO%20Interface%20on-board%20vehicle%20for%20vehicle-to-grid.pdf)  
    Another source forRef 1
   

  
