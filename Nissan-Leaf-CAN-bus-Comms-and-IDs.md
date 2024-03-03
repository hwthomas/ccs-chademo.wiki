



This page gathers information about the Nissan Leaf (Later models - 2018 onwards) communications and the IDs relating to the main battery parameters needed by a CHAdeMO to CCS converter.  The CCS end of the conversion is handled well by https://github.com/uhi22/PyPlc, but so far there is less information about the car CAN-bus interface.  

As I have a Nissan Leaf Tekna+ (2020) this is what is considered here.  

As a start, see github repo by DalaTheGreat at https://github.com/dalathegreat/leaf_can_bus_messages  
and the document referenced in it as [Leaf2018-CAN.pdf](https://drive.google.com/file/d/1jH9cgm5v23qnqVnmZN3p4TvdaokWKPjM/view) which describes the __request/reply__ mechanism (CAN-bus Id's 0x79b and 0x7bb) used by Nissan.

There is also a lot of historical information at the MyNissanLeaf forums [LEAF CANbus decoding](https://mynissanleaf.com/threads/leaf-canbus-decoding-open-discussion.4131/) and [Active EV-CAN sampling](https://mynissanleaf.com/viewtopic.php?f=44&t=11676) from which much of the following information is gleaned. Much of this information is from the early days of investigating the Nissan CAN-bus messages, and, although quite fascinating, is spread over a great many forum pages. Consequently, it can be very time-consuming to read(!)

LEAF active queries and replies use [UDS](https://en.wikipedia.org/wiki/Unified_Diagnostic_Services) over [ISO-TP](https://en.wikipedia.org/wiki/ISO_15765-2)

The ISO-TP defines four frame types:

|         Type            | Code |                               Description                                 |
|-------------------------|:----:|:-------------------------------------------------------------------------:|
| Single frame (SF)       |  0   |   The single frame contains the complete payload of up to 7 bytes         |
| First frame (FF)        |  1   |   The First Frame of a longer multi-frame message packet. This contains
|  |  |  the length of the _full packet_, and the initial data packet|                      
| Consecutive frame (CF)  |  2   |  A frame containing subsequent data for a multi-frame packet              |
| Flow control frame (FC) |  3   |  The response from the receiver, acknowledging a First-frame segment      |


For a specific example, see [here](https://mynissanleaf.com/threads/leaf-canbus-decoding-open-discussion.4131/page-26#post-558804) for details

    Query: 743# 02 21 19 FF FF FF FF FF
    Reply: 763# 05 61 19 00 5D 6A FF FF  
 
    0x743 is the query address for the instrument cluster
    The first data byte 02 is the ISO-TP header:
    - 0 in the upper 4 bits means that this is a single ISO-TP packet
    - 2 in the lower 4 bits means there are two UDS data bytes (21 19):
    - - 21 is the UDS service ID "Read data by local ID", which takes one parameter
    - - 19 is the local ID, which the instrument cluster interprets as odometer.
    The remaining FF bytes are padding to 8 data bytes

    0x763 is the reply address (for the instrument cluster)
    The first byte 05 is the ISO-TP header:
    - 0 in the upper 4 bits means that this is a single ISO-TP packet
    - 5 in the lower 4 bits means there are five UDS data bytes (61 19 00 5D 6A)
    - - 61 19 is the same as in the query, with 0x40 added to the service ID to indicate it is a reply.

    - - 005D6A is the odometer reading (which converts to 23,914 decimal).
    The remaining FF bytes are padding to 8 data bytes