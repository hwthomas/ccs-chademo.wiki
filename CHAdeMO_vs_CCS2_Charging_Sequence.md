CHAdeMO Charging Sequence (from AI search)

The Contactor Activation Sequence

The start-up sequence operates through specific interlocking checkpoints:

[1] (https://uk.farnell.com/technical-resources/articles/charging-protocols-and-safety-standards-for-ev-charging-infrastructure)
    
1.  Charger Readiness (d1): After physical connection and initial checks, the charger 
    closes relay d1, outputting a 12V signal to the vehicle via Pin 2.
         
  [1] (https://www.researchgate.net/publication/294708104_Safety_design_of_CHAdeMO_quick_charging_system), 
  [2] (https://www.renhotecev.com/blog/ev-charging-connector-types-worldwide.html)
    
2.  CAN Handshake: CAN communication initializes. The vehicle and charger exchange performance limits and parameters.
    
  [1] (https://www.youtube.com/watch?v=e95yKbtYNAw&t=429), 
  [2] (https://standards.iteh.ai/catalog/standards/iec/f9384248-fa01-4ab6-8bb6-67f2f00f1137/iec-61851-24-2023?srsltid=AfmBOoozjmTlYtIblIV5Drp3QrONDHZfaqmzrkbHYrEglgGcIBY8i42p)
    
3.  Vehicle Permission (k): Once the vehicle validates the charger's parameters and 
    confirms the isolation status, it closes its internal hardware switch k (Pin 4), enabling 
    the 12V circuit to power its onboard main contactor coils.
        
  [1] (https://www.renhotecev.com/blog/ev-charging-connector-types-worldwide.html), 
  [2] (https://www.researchgate.net/publication/294708104_Safety_design_of_CHAdeMO_quick_charging_system)
    
4.  Charger Power-on (d2): The charger closes relay d2 (Pin 10) to supply the 
    necessary current to sustain the vehicle's contactors. Only after the vehicle confirms 
    its contactors are firmly closed is the digital flag vehicle charging enabled 
    transmitted, allowing the charger to ramp up DC voltage. 
        
  [1] (https://cdn.vector.com/cms/content/events/2021/vTES21/2_Testing_Day_E-Mobility/12_Slides_Dominik_HUSSFELDT_VAZQUEZ_Vector_Testing_Day_02_EN.pdf), 
  [2] (https://www.researchgate.net/publication/294708104_Safety_design_of_CHAdeMO_quick_charging_system)
    
Normal Shutdown Sequence  
  
Requested charging current to 0 A. The charger ramps its output current down to zero, 
verifies the actual line current is near zero, and drops its internal relays. The vehicle then
opens its main contactors under zero-current conditions (no-load) to preserve 
contactor life.

CCS2 Charging Sequence (from AI search)

In the IEC 61851-23 standard, the timing and control sequences for the DC fast charging interface
—specifically regarding contactor closing and opening—are split based on the designated architecture
 types: System A (CHAdeMO), System B (GB/T), and System C (CCS - Combined Charging System). 
 [1] (https://webstore.iec.ch/en/publication/32973)The critical contactor timing requirements and 
 milestones defined across these systems include:
 1. Pre-Charge Contactor Sequencing (Before Closing)
    To protect hardware and prevent massive current inrushes or arcing, the main DC charging 
    contactors on the vehicle side are strictly forbidden from closing until a precise voltage 
    matching (pre-charge) condition is met.
     
    [1] (https://www.typhoon-hil.com/documentation/typhoon-hil-software-manual/References/iso15118_protocol.html)
    Timing Condition: The EV electric supply equipment (EVSE) must adjust its output voltage 
    to match the vehicle's actual battery voltage.The Threshold: The EV side main contactor can 
    only be closed once the offset between the EVSE output voltage and the target battery voltage
     is within a tight tolerance (typically ≤ ± 10 V or within a specified localized accuracy 
    parameter per the standard). 
     [1] (https://www.typhoon-hil.com/documentation/typhoon-hil-software-manual/References/iso15118_protocol.html)
     2. Normal Shutdown / Normal Disconnection SequenceDuring a standard termination of charging, 
     the contactors must drop out in a coordinated fashion to ensure zero-current switching 
     (switching under no-load):
     Step 1: The charging current is commanded to ramp down toward zero.
     Step 2: The EVSE output current must fall below a minimum threshold (typically < 1 A) 
     before contactors are physically allowed to open.
     Step 3: Once zero/low current is verified, the vehicle opens its DC contactors.
     Step 4: The EVSE then opens its isolation contactors and discharges the remaining voltage 
     on the cable down to a safe level (< 60 V DC) within a strict time limit 
     (usually < 1 second or up to 2 seconds depending on the specific 
     System subsystem specification to prevent user exposure to high voltage upon unplugging).
     3. Emergency Disconnection TimingWhen a fault occurs (such as an insulation monitoring trip, 
     interlock loop break, or a user pressing an Emergency Stop button): 
     [1] (https://nvdungx.github.io/charging-standard/)
     Emergency Stop Response: The system triggers an immediate shutdown. 
     The EVSE is required to cut off power generation immediately and discharge the link voltage.
     Contactor Safety: While contactors are opened rapidly in an emergency, 
     the protocols actively attempt to drop power electronically first to prevent breaking full 
     load current physically, which would weld or damage the contactor contacts.
     4. Detailed Sequence Information by System AnnexesThe concrete technical timing charts, 
     flowcharts, and exact millisecond thresholds for these sequences are detailed in the 
     standard's specific annexes: 
     [1] (https://en.eeworld.com.cn/news/qrs/eic683730.html), 
     [2] (https://www.aichie.com/blog/what-is-the-standard-dc-charging-standard-for-electric-vehicles_b84)
     Annex AA: Specifications and timing for System A.
     Annex BB: Specifications and timing for System B.
     Annex CC: Detailed sequence diagrams, timing tolerances, and state transition requirements for System C. 
     [1] (https://webstore.iec.ch/en/publication/32973), 
     [2] (https://nvdungx.github.io/charging-standard/), 
     [3] (https://en.eeworld.com.cn/news/qrs/eic683730.html), 
     [4] (https://www.aichie.com/blog/what-is-the-standard-dc-charging-standard-for-electric-vehicles_b84)

