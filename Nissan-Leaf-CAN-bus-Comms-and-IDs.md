This page gathers information about the Nissan Leaf (Later models - 2018 onwards) communications and the IDs relating to the main battery parameters needed by a CHAdeMO to CCS converter.  The CCS end of the conversion is handled well by https://github.com/uhi22/PyPlc, but so far there is less information about the car CAN-bus interface.  

As I have a Nissan Leaf Tekna+ (2020) this is what is considered here.  

As a start, see github repo by DalaTheGreat at https://github.com/dalathegreat/leaf_can_bus_messages  
and the document referenced in it at https://drive.google.com/file/d/1jH9cgm5v23qnqVnmZN3p4TvdaokWKPjM/view  
which describes the __request/reply__ mechanism used by Nissan.

There is also a lot of historical information at the MyNissanLeaf forum topic here:-
https://mynissanleaf.com/viewtopic.php?f=44&t=11676 from which the following notes are copied...

...LEAF active queries and replies use [UDS](https://en.wikipedia.org/wiki/Unified_Diagnostic_Services) over [ISO-TP](https://en.wikipedia.org/wiki/ISO_15765-2). Unfortunately the wikipedia documentation is incomplete, and the addresses and data bytes are not defined by the standard anyway, so are all informed guesswork.
 
See https://mynissanleaf.com/threads/leaf-canbus-decoding-open-discussion.4131/ for following (example) details

    Query: 743#022119FFFFFFFFFF
    Reply: 763#056119005D6AFFFF
    743 is the query address for the instrument cluster
    The first data byte 02 is the ISO-TP header:
    - 0 in the upper 4 bits means that this is a single ISO-TP packet.
    - 2 in the lower 4 bits means there are two UDS data bytes (21 19):
    - - 21 is the UDS service ID "Read data by local ID", which takes one parameter
    - - 19 is the local ID, which the instrument cluster interprets as odometer.
    The remaining FF bytes are padding.

    763 is the reply address (for the instrument cluster)
    The first byte 05 is the ISO-TP header:
    - 0 in the upper 4 bits means that this is a single ISO-TP packet.
    - 5 in the lower 4 bits means there are five UDS data bytes (61 19 00 5D 6A)
    - - 61 19 is the same as in the query, with 0x40 added to the service ID to indicate it is a reply.
    - - 005D6A is the odometer reading.
    The remaining FF bytes are padding.  


The ISO-TP defines four frame types:

    |         Type            |  Code  |                               Description                                             |
    |                         |        |                                                                                       |
    | Single frame (SF)       |   0    |  The single frame transferred contains the complete payload of up to 7 bytes          |
    | First frame (FF)        |   1    |  The first frame of a longer multi-frame message packet                               |
    |                         |        |  The first frame contains the length of the full packet, along with the initial data  |                                                                                   
    | Consecutive frame (CF)  |   2    |  A frame containing subsequent data for a multi-frame packet                          |
    | Flow control frame (FC) |   3    |  the response from the receiver, acknowledging a First-frame segment                  |
    |                         |        |                                                                                       |

    +------------+-------+--------------------------------+
    |  Type      |  Code | Description                    +
    +------------+-------+--------------------------------+


    +------------+------------+-----------+
    | Header 1   | Header 2   | Header 3  |
    +============+============+===========+
    | body row 1 | column 2   | column 3  |
    +------------+------------+-----------+
    | body row 2 | Cells may span columns.|
    +------------+------------+-----------+
    | body row 3 | Cells may  | - Cells   |
    +------------+ span rows. | - contain |
    | body row 4 |            | - blocks. |
    +------------+------------+-----------+




