### Overview  

This page gathers information about the Nissan Leaf (Later models - 2018 onwards) communications and the IDs relating to the main battery parameters needed by a CHAdeMO to CCS converter.  The CCS end of the conversion is handled well by https://github.com/uhi22/PyPlc, but so far I have found less detail about the car CAN-bus interface.  

As I have a Nissan Leaf Tekna+ (ZE1+ 2020) that is what is considered here.  

As a start, see github repo by DalaTheGreat at https://github.com/dalathegreat/leaf_can_bus_messages  
and the document referenced in it as [Leaf2018-CAN.pdf](https://drive.google.com/file/d/1jH9cgm5v23qnqVnmZN3p4TvdaokWKPjM/view) which describes the __request/reply__ mechanism used by Nissan (specifically CAN-bus Id's 0x79B/0x7BB for the Li-Ion Battery Controller) .

There is also a lot of historical information at the MyNissanLeaf forums [LEAF CANbus decoding](https://mynissanleaf.com/threads/leaf-canbus-decoding-open-discussion.4131/) and [Active EV-CAN sampling](https://mynissanleaf.com/viewtopic.php?f=44&t=11676) from which much of the following information is gleaned. Much of this information is from the early days of investigating the Nissan CAN-bus messages, and (although fascinating) is spread over a great many forum pages, which can be very time-consuming to read. (Note: specific AI queries can now (Dec 2026) help with this!)

### CAN-bus Frame Layout and byte order
  
![CAN-bus frame layout](images/CAN-bus-frame.png)
 
### Length and timing of typical CAN messages  
A typical message (as shown above) has an administrative overhead of ~48 bits, plus 64 bits for the 8 data bytes (though bit-stuffing will change this a little).  At the standard bit-rate of 500,000 bits/sec (2uS per bit), as used by Nissan, each message will take approximately 112 * 2uS = 224uS.  Actual measurements indicate 200uS - 220uS, in comparison to the QC-CAN message repeat rate of 100mS.  The data bytes are sent MS byte first (big-endian), numbered as DATA7 to DATA0 in the diagram above.  
 
### Active Multi-message queries  

The LEAF uses standard 11-bit CAN frames exclusively (no 29-bit extended frames). As well as repeated individual messages which are ongoing on the CAN-buses (and can be passively monitored), active queries can be sent which trigger a multi-message response from the controller being addressed.

LEAF active queries and replies use [UDS](https://en.wikipedia.org/wiki/Unified_Diagnostic_Services) over [ISO-TP](https://en.wikipedia.org/wiki/ISO_15765-2) - the latter reference being particularly detailed and useful.

Each CAN message occupies 8 bytes, of which the first is the Protocol Control Information (PCI) byte, followed by up to 7 data bytes. The upper nibble of the PCI byte is used for the ISO-TP frame type, coded as follows:-

|         Type            | Code |                               Description                                 |
|-------------------------|:----:|:-------------------------------------------------------------------------:|
| Single frame (SF)       |  0   |   The single frame contains the complete payload of up to 7 bytes         |
| First frame (FF)        |  1   |   The First Frame of a longer multi-frame message packet. This contains
|  |  |  the length of the _full packet_, and the initial data packet|                      
| Consecutive frame (CF)  |  2   |  A frame containing subsequent data for a multi-frame packet              |
| Flow control frame (FC) |  3   |  The response from the receiver, acknowledging a First-frame segment      |

The lower nibble is used for differing information, depending on the frame type  
    
The example below is for the Leaf Tekna+ (2020) for the odometer reading in miles (or perhaps in the units to which the car is set. It does __not__ appear to be always in kilometers, as stated in various places)  See [Leaf2018-CAN.pdf](https://drive.google.com/file/d/1jH9cgm5v23qnqVnmZN3p4TvdaokWKPjM/view) for the query definition.

    Query ID: 0x743 03 22 0E 01 FF FF FF FF
    Reply ID: 0x763 06 63 0E 01 00 64 6C FF  
 
    0x743 is the query ID for the instrument cluster
    The first data byte 03 is the ISO-TP header:
    - 0 in the upper 4 bits means that this is a single ISO-TP packet
    - 3 in the lower 4 bits means there are 3 UDS data bytes (22 0E 01):
    - - 22 is the UDS service ID "Read data by local ID", which takes one 2-byte parameter (0E 01)
    - - 0E 01 is the local ID, which the instrument cluster interprets as odometer in miles, (or as per car setting).
    The remaining FF bytes are padding to 8 data bytes

    0x763 is the reply ID from the instrument cluster
    The first byte 06 is the ISO-TP header:
    - 0 in the upper 4 bits means that this is a single ISO-TP packet
    - 6 in the lower 4 bits means there are 6 UDS data bytes (63 0E 01 00 64 6C)
    - - 0E 01 is the same as in the query, with 0x41 added to the service ID to indicate it is a reply.
    - - 00 64 6C is the odometer reading in hex, which converts to 25,708 (decimal) miles
    The remaining FF byte is padding to 8 data bytes  
  
Another multi-message query which can be readily checked is the car's VIN# from the VCM controller :-

    0x797 02 21 81 00 00 00 00 00 request (with flow control set accordingly)  
    with 3 8-byte replies on 79A:- 
    0x79A 10 15 61 81 53 4A 4E 46
    0x79A 21 41 41 5A 45 31 55 30
    0x79A 22 31 31 FF FF FF FF FF

    stripping off the sequence bytes (10, 21, 22, etc) the 13-byte VIN# in hex is  
    53 4A 4E 46 41 41 5A 45 31 55 30 31 31 -- -- etc, which is 'SJNFAAZE1U011 ...' in UTF-8

**Error replies**  

If the query is not recognised by the particular controller, an error rely will be sent back  
For example, sending the following request to the instrument controller:-

    Query: 0x743 02 21 19 FF FF FF FF FF (incorrectly thought to be the odometer query) gave :-
    Reply: 0x763 03 7F 21 11 FF FF FF FF  

    The first byte 03 is the ISO-TP header:
    - 0 in the upper 4 bits means that this is a single ISO-TP packet
    - 3 in the lower 4 bits means there are 3 UDS data bytes (7F 21 11)
    - 7F is the error indicator
    - 21 is the request that caused the error
    - 11 is the error type code (meaning is not known in more detail)  
  
There is also a note about 'wake-up' messages in [LEAF CANbus decoding](https://mynissanleaf.com/threads/leaf-canbus-decoding-open-discussion.4131/), as follows:-  
  
"It is possible that newer batteries need one of the wake-up messages (0x603, 0x605, 0x607, 0x679, 0x68C) to start actualizing their data. All of those wake-up messages are just that CAN ID, DLC=1, data=0."  
  
I don't know whether this is just for the Active polling messages, but will update here if I find out.  

### Leaf CAN-buses   
* EV CAN: Covers high-voltage battery/BMS data, state of charge (SOC), etc  
* CAR CAN: General vehicle telemetry such as gear state, odometer, doors, lights, etc  
* AV CAN: Audio/visual and infotainment unit communication  
* QC CAN: Quick Charge (CHAdeMO) charging bus    
* OBD-II Interface: Routed via CAN gateway that isolates the port and powers down when switched off. Access via ELM327 (LeafSpy) dongle  
 
### Setup commands for ELM327

    # End-of-line: 0x0D
    # OK0x0D0D> will be returned after each command unless otherwise noted
    # Turn on echo
    ATE1
    # Reset
    ATZ
    >0xFC
    >0x0D0D
    >ELM327 v1.5
    >
    # Turn off echo
    ATE0
    # Turn off linefeeds
    ATL0
    # Information
    ATI
    >ELM327 v1.5
    # Sets the protocol to ISO 15765-4 CAN (11 bit ID, 500 kbaud)
    ATSP6
    # Turns on headers in the responses
    ATH1
    # Turns off spaces in the output
    ATS0
    # Turns off automatic formatting of CAN messages, allowing for raw CAN data to be seen
    ATCAF0
    # Read 12V battery voltage
    # Sets the header for subsequent messages to 797 (Vehicle Control Module/VCM)
    ATSH797
    # Sets the Flow Control header to VCM, preparing the device for sending flow control frames to VCM.
    ATFCSH797
    # Sets the Flow Control data to "30 00 00". "30" is the Flow Control frame type indicating "Continue to Send", and "00 00" specifies no 
    separation time between frames.
    ATFCSD300000
    # Sets the Flow Control mode to 1, which means the ELM327 will send a flow control frame before starting the transmission of data 
    frames.
    ATFCSM1
    # ???Appears to be a request for data. The "02" is the length, but the rest is not covered in the data documentation
    0210C0
    # The below response is from the VCM (VCM response ID is 79A)
    # No idea what it is though
    >79A0250C00000000000
    # Power switch status
    03221304
    # data[4]%128 == 0? The car was actually turned on here, soooo???
    >79A0562130408FE0000
    # Gear position
    03221156
    # data[4]==1 => park
    >79A0462115601000000
  
   

