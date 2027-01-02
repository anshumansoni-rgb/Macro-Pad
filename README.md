# Macro Pad
## What the Project is & What it Does:
This is a custom Macro Pad which is specifically designed for productivity, fun and for pure experimental purpose to test out how physical PCBs that are custom built work. This project involves the usage of the Raspberry Pi Pico W which is a compact, low-cost microcontroller board built around the RP2040 chip that adds 2.4 GHz Wi-Fi and Bluetooth 5.2 to the standard Pico lineup. Since the microcontroller has Wi-Fi and Bluetooth, it will be easier for modifications later on as time moves on and if I need to alter how the Macro Pad works, it also is much easier to flash and write a code for than the Rasberry Pi Pico (not the 'W' version), hence, it was the perfect microcontroller for this project. 

## About the Project:
The Project will be having a 4x2 layout of the main switches which would be used for macros and would be placed horizontally to support the design idea which has been implemented. It also has 2 extra switches for the sole purpose of resetting and troubleshooting which is placed seperately from the main switches. The project features a special volume control which can also pause media by pressing the rotary enoder,, what it does is that it's a spinning knob which can be rotated like a normal volume controller for the changing the volume of the media playing. The most special component of this project is a 2inch TFT display which would display anything I want on it and be placed on the bottom using a pin header which would be used to connect to the microcontroller.

A speical case for the Macro Pad was also designed which has a support at the bottom which is a curved plastic inside which, in a depression, the main Macro Pad along with its covering would be placed in and would be held inside solely due to friction and gravity because of very little tolerance levels.

## Why I Made this Macro Pad:
This project was made for the purpose of understanding slightly comples PCBs and also to solder larger PCBs myself to gain experience for future projects which would be much more complex than what is being done here. I anyways wanted a device which would open certain applications which I want instantly as soon as I press a button but the pre-built ones were extremely expensive as they are mostly used for streaming purposes. To try out this stuff and gain knowldge and experience for the same made it an excellent deal for me and hence, I went ahead with making a Macro Pad and I am very happy to step up my experience in terms of electronics since this would help me a ton in future projets.

## Tools Used:
The PCB schematics and the layout was made using EasyEDA Pro since it was the easiest one for me and the CAD was done using Onshape. The steps of designing and learning about the tools was initiated by multiple sources, one of which being a few guides which I found online and ofcourse the library of Forge by Hack Club, which allowed me to understand others' designs.

QMK was used for making the firmware, which was also suggested by many fellow hackclubbers for this project since it is the easiest in terms of writing a firmware for a keyboard/macro pad and does not involve much knowledge of coding, though I still understood the process through multiple guides online which were published by Forge itself, and other programs of Hack Club. YouTube guides were also a major help in this process and without these sources, it would have been impossible to create an all inclusive Macro Pad.

## Guide to Repository:
- 3D Models/ - 3D-printable case files and PCB/case models.
- Firmware/ - Macro Pad codes which was done though QMK
- Production/ - Production-ready files, everything you need without needing to look through any of the source material, including the Gerbers, top and bottom 3D printable casefiles
- Pictures/ - Photos and images showing the PCB and CAD during development.
- src/ - Contains all the source files for the PCB and CAD
- BOM.csv/ - Bill of materials with the components and estimated prices.

## Replication Steps:
- Download the gerber files from the repo inside the production folder and upload them in your preferred PCB manufacturer to get the option to choose your board type and know the estimate cost of buying the PCB
   
- Download the stl files in the production folder for the 3D models and either 3D print it yourself if you have a 3D printer or you could upload these files of both the bottom and top case to a business that 3D prints. The folder contains the stl files of the Macro Pad Case, the bottom part and the keyboard plate.

- Solder the components onto the PCB either using a soldering iron or a hot air station for easier soldering, whichever you are comfortable with.

- Connect the 3D printed parts together and place the PCB into the plate after which the entire PCB would go in the Macro Pad Case and then fit it into the Bottom Support panel that was made so the proper setup of the case is finished.

- Take the code for the firmware from the folder and plug in your macro pad into your computer, a new drive will come up for the Raspeberry pi... drag and drp the firmware file into that folder.

- Add the firmware code for the volume control and RGB confirguration later on as your macro pad starts working to create a basic start for the Macro Pad.

There! Your Macro Pad starts working from here on and you may add extra details and configurations later on.

## Schematic Diagram: 
The Raspberry Pi Pico W has been connected to all the 10 switches using NET lables to keep it simple and also to the rotary encoder for the volume. The display has been wired through a pin header which would is connected to the micrcontroller. All of this has been done while keeping keeping the complexity of the project easy to replicate

<img width="1426" height="628" alt="image" src="https://github.com/user-attachments/assets/876f1ec6-556c-4959-8455-bd169c4562ff" />

***Page 1***


<img width="1394" height="570" alt="image" src="https://github.com/user-attachments/assets/d8447e53-06f4-485f-8d14-da1c1862fa13" />

***Page 2***


## PCB Layout:
It is basically the same as the schematic diagram just that now I had to route the components in a simple manner so it is easier to resolve any issues or errors that would have occured in the making of this project. I used Copper regions for the VCC and GND connections since every component had these two connections, so for the purpose of making it simple, it was the easiest way to route. For this, I made sure that the distances between each component is constant (750mil) since that is the industry constant and looks the best when actually trying to use the Macro Pad, since all of the dimensions were checked and final touches were done.

<img width="803" height="907" alt="image" src="https://github.com/user-attachments/assets/5ab2c738-0fef-414c-b4d4-526fdfe8748c" />

***Top Layer***

<img width="812" height="911" alt="image" src="https://github.com/user-attachments/assets/b720154d-63da-42f6-bd1b-b8d067cbe3f4" />

***Bottom Layer***

<img width="1118" height="1035" alt="image" src="https://github.com/user-attachments/assets/3d596f53-eef0-41f8-8fe0-de7ddabc5d7c" />

***3D view of Top Layer with Silkscreen Design***

<img width="1112" height="1037" alt="image" src="https://github.com/user-attachments/assets/f6d9de28-6c60-43d6-b7e3-af1f84bf15aa" />

***3D view of the Bottom Layer with Silkscreen Design***


## 3D Model:
As I stated earlier, I used Onshape to design Top and Bottom Case & also the keyboard/macro pad plate... it was a relatively complex one since the design I had thought of earlier was not fitting in properly and I had to redesign it into something that was more practical. Overall, 3D modelling was a major reason why this project would shine and make it stand out from other  projects.

<img width="1555" height="961" alt="image" src="https://github.com/user-attachments/assets/1960d9f6-a61f-4a45-8cad-794f0b62b927" />

***Macro Pad Case***

<img width="1227" height="952" alt="image" src="https://github.com/user-attachments/assets/3057ae94-a7c6-4675-849e-8822cdda7ed6" />

***Bottom Support with the Pad Case Assembly***

<img width="1315" height="755" alt="image" src="https://github.com/user-attachments/assets/8db35ddb-1e4c-46d5-b54a-05fb681a55f9" />

***Keyboard/Macro Pad Plate***


# Bill of Materials

| # | Component | Order Qty | Pieces | Unit | Unit Price (USD) | Subtotal (USD) | Supplier | Link |
|---:|---|---:|---:|---|---:|---:|---|---|
| 1 | Gateron G Pro 3.0 Switch - Brown (Tactile) | 1 | 10 | Pack of 10 | 2.13 | 2.13 | Friend | [Link](https://meckeys.com/shop/accessories/keyboard-accessories/key-switches/gateron-g-pro-3-0-switch/?attribute_pa_switch-variation=gateron-brown) |
| 2 | SK6812 MINI-E RGB LED (OPSCO; SKU E9974) | 12 | 12 | Each | 0.09 | 1.10 | ETStore | [Link](https://www.etstore.in/products/e9974) |
| 3 | Hongyan EC11A5EA Rotary Encoder, Plastic Handle 16.5mm | 1 | 1 | Each | 0.59 | 0.59 | Robu.in | [Link](https://robu.in/product/hongyan-ec11a5ea-plastic-handle-16-5mm/) |
| 4 | SMD Tactile Switch 6x6mm (TSD003A06018A02) | 2 | 2 | Each | 0.01| 0.02| Friend | [Link](https://robu.in/product/tsd003a06018a02-bzcn-6mm-6mm-50ma-round-button-standing-paste-6mm-180gf-12v-smd-tactile-switches-rohs/) |
| 5 | Raspberry Pi Pico W | 1 | 1 | Each | 7.47 | 7.47 | Robu.in | [Link](https://robu.in/product/raspberry-pi-pico-w/) |
| 6 | Resistor 100 ohm 1% 0805 (CRCW0805100RFKEAHP) | 8 | 8 | Each | 0.0375 | 0.30 | Robu.in | [Link](https://robu.in/product/crcw0805100rfkeahp-vishay-smd-chip-resistor-100-ohm-%c2%b1-1-500-mw-0805-2012-metric-thick-film-pulse-proof-high-power/) |
| 7 | Capacitor 100nF 100V X7R 0805 (CC0805KKX7R0BB104) | 8 | 8 | Each | 0.01 | 0.08 | Friend | [Link](https://robu.in/product/cc0805kkx7r0bb104-yageo-100v-100nf-x7r-%c2%b110-0805-multilayer-ceramic-capacitors-mlcc-smd-smt-rohs/) |
| 8 | Switching Diode 1N4148W SOD-123 | 8 | 8 | Each | 0.01 | 0.08 | Friend | [Link](https://robu.in/product/1n4148w-slkor-75v-1v-4ns-150ma-sod-123-switching-diodes-rohs/) |
| 9 | 3D Printed Case | 1 | 1 | Each | 9.00 | 9.00 | #printing-legion |  |
| 10 | PCB Manufacturing | 1 |  | Order | 37.93 | 37.93 | CuCircuits | [Link](https://cucircuits.com/pcb-manufacturing) |
| 11 | SmartElex 2 inch IPS TFT LCD Module | 1 | 1 | Each | 9.71 | 9.71 | Robu.in | [Link](https://robu.in/product/smartelex-2-inch-ips-tft-lcd-module/) |
| | *Total* | | | | | *68.05* | | |
