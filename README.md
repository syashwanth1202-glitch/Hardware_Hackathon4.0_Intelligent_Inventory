# Hardware_Hackathon4.0_Intelligent_Inventory
PS02 – Intelligent Inventory and Material Traceability System for Factories using ESP32-S3.

## Breadboard Prototype and Development

![Working Breadboard Prototype](./Images/Breadboard_Working_Prototype.jpeg)

*Initial powered breadboard prototype integrating the ESP32-S3 development board, OLED status display, RC522 RFID reader module, dual ultrasonic distance sensors, and IR proximity sensors during functional testing.*

## PCB Layout and Design

![KiCad Two-Layer PCB Layout](./Images/KiCad_PCB_Layout.png)

*Two-layer KiCad PCB routing layout (`F.Cu` in red, `B.Cu` in blue) incorporating ESP32-S3 Glyph headers (`J1`, `J2`), RC522 RFID (`J3`), SD card interface (`J4`), OLED display (`J5`), three IR sensors (`J6`–`J8`), two ultrasonic sensors (`J9`, `J10`), DC power jack (`J11`), pull-up/current-limiting resistors (`R1`–`R10`), `STORE`/`PRODUCTION` pushbuttons (`SW1`, `SW2`), and status LEDs (`D1`, `D2`).*

## Physical PCB Fabrication

![Fabricated PCB Front Side](./Images/Physical_PCB_Front.jpg)

*Front view of the fabricated two-layer bare PCB showing green solder mask, white silkscreen component designators matching the KiCad layout, through-hole pads, and Hardware Hackathon 4.0 event branding.*

![Fabricated PCB Back Side](./Images/Physical_PCB_Back.jpg)

*Back view of the fabricated two-layer bare PCB showing bottom-layer copper routing traces, through-hole pads, and vias.*

## Fusion 360 3D CAD Design

![Fusion 360 Enclosure Base](./Images/Fusion_360_Model_View_1.jpeg)

*Fusion 360 3D CAD view of the custom enclosure base featuring an internal mounting standoff, perforated side ventilation arrays, hexagonal sidewall detailing, four circular front cutouts, and three rectangular sensor slots.*

![Fusion 360 Enclosure Top Lid](./Images/Fusion_360_Model_View_2.jpeg)

*Fusion 360 3D CAD view of the matching enclosure top lid featuring a recessed RFID/NFC wave-pattern reader window, rectangular OLED display cutout, indicator/button apertures, and alignment rim.*

## FirmGen Demonstration

[Watch the FirmGen Demo Video](./Demo/FirmGen_Demo.mp4)
