# Vape Synth Midi Version

[WIP Link to google doc](https://docs.google.com/document/d/17-kxTrqKM7xfQOrtnS4WVopVXTvpzhY0GELVE2lFOTg/edit?usp=sharing)

## Overview
NOTE: It is highly recommended that you get spare parts and breadboard this circuit first! Test code and components before building. Work with a template, work with friends.  

Project uses: 
- [Seeed Studio Xiao esp32-s3](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/)
- [Seeed Xiao product link](https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html?srsltid=AfmBOopTQBbJ_6q1cNvJymj4QpclGUapOVXju2vBNpZNIakrPOfaZMY1)
- [HX710B Air pressure sensor](https://www.aliexpress.us/item/3256809895488681.html?gatewayAdapt=glo2usa4itemAdapt)
- [28 AWG gauge stranded flexible wire](https://www.amazon.com.au/DEKIEVALE-Stranded-Spool-16-5ft-Colors/dp/B0D2P1SJKJ?th=1)
- Discarded or reused Nexbar vape.

Current Version of Code has Dependency Issues and requires **downgrading** for now.
Use Arduino IDE (all defs and libraries available from Arduino Board Manager and Library Manager):
esp32 3.3.0 board definition
NimBLE-Arduino library  version 1.4.3
ESP32-BLE-MIDI library version 0.3.2

Documentation and 3d Print files can be found on the project [Github Repo](https://github.com/drios42/Vape-Synth-Midi)

Seeed Studio Getting Started with Xiao esp32
https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/

ESP32 Board json file
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

## 3D Print Jig
Documentation and 3d Print files can be found on the project Github Repo.
https://github.com/drios42/Vape-Synth-Midi/tree/main/3DmodelsForHolding

## Vape Prep / Disassembly
Use gloves for hand protection, have trash and cleaning supplies handy. Vape should NOT be plugged into usb.

By hand or with the aid of a vise or plier, carefully wiggle the mouthpiece free from the body of the vape. Take your time, try not to puncture any parts. Once mouth piece is loose, carefully remove nicotine cartridge, battery, battery / circuit housing.  You may need to push from the bottom opening of the vape to get the circuit housing out.

Carefully separate and throw away nicotine cartridge. Remove heating element, cut one wire at a time if needed. 

Carefully separate battery from base if it is taped or glued down.  Cut battery wires one at a time from the charge board. Cut so that the wires are still connected to the battery and as long as possible.  Use tape to keep wires separate and shielded from accidentally shorting or conducting to anything else.

Separate silicone gasket. Clean and wash the gasket, vape mouth piece, and vape body. Dish soap rinse, or a few dishwasher cycles should be ok. Use pipe cleaner for gasket interior.

<img width="403" height="302" alt="PXL_20260903_192203592" src="https://github.com/user-attachments/assets/6e64717a-a1c3-45d5-b1f3-ab6605b2626a" />
<img width="302" height="403" alt="PXL_20260903_205413734" src="https://github.com/user-attachments/assets/170b80e0-fd97-47a3-bd8b-750a93671607" />

Insert 3d print to make sure it fits.  Use hole punch to make 2 holes in the vape body. Make sure holes are not covered up by 3D print (centered holes should be ok)

## Microcontroller Wiring
All wires will be soldered to the Xiao esp32-s3
Use 28 AWG gauge stranded flexible wire . Make sure wires are long enough to reach outside of the vape comfortably.

Solder red and black wire to the battery charge pads on the bottom of the Xiao.

Next solder wires to the I/O Pins. Pay attention to whether wires should stick out of the TOP or BOTTOM, this will affect the fit of your components inside the 3D printed jig. Try to label or color code the wires so that you know whether to attach to buttons or the sensor.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-15fe57af-7fff-ee47-12b9-035f09d74be7"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">This chart use </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">GPIO Labelling</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> (brown labels in the diagram, not the D pins)</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">
PINOUT LABEL | VAPE Function | Wire Color | Wire location on Xiao
-- | -- | -- | --
Battery - | Lipo Battery negative | Black | Bottom
Battery + | Lipo Battery positive | Red | Bottom
GND | GPIO and HX710B Sensor Grounds | Black | Bottom
3.3v Out | HX710B Sensor Vcc | Orange | Bottom
GPIO1    (D0) | Note button | Orange | Top
GPIO2    (D1) | Note button | Blue | Top
GPIO3    (D2) | Note button | White | Bottom
GPIO4    (D3) | Reset / sleep | Green | Bottom
GPIO5    (D4) | Note button | Brown | Bottom
GPIO 7   (D8) | HX710B Sensor SCK | Yellow | Top
GPIO 44  (D7) | HX710B Sensor OUT | Green | Bottom

</div></b>

Label or color code each of the wires so that you know their functions and components

<img width="386" height="512" alt="IMG_20260904_105137 (1)" src="https://github.com/user-attachments/assets/2bb06c00-0710-4c9c-aaa3-913128f25931" />
<img width="386" height="512" alt="IMG_20260904_105137" src="https://github.com/user-attachments/assets/c0b181ba-43c6-4b67-9026-47394af49ac8" />

Attach antenna to Xiao.

Solder Xiao GND wire to all other ground (except battery).  The Xiao GND wire is soldered to a strip of copper tape. Four loose wires are also soldered to the same copper tape strip as shown in the image below.  You can tape over the solder joints with more copper tape. Once done, be sure to insulate the copper tape with kapton tape or electrical tape. 

3 of the loose wires will go to the instrument buttons
1 of the loose wires will go to the HX710B Sensor GND

<img width="1152" height="864" alt="Written Instructions _ Notes - 2026" src="https://github.com/user-attachments/assets/d395f4f7-f353-46fb-ade5-673b66251bc5" />

Solder Sensor Wires according to the chart

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-15fe57af-7fff-ee47-12b9-035f09d74be7"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">This chart use </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">GPIO Labelling</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> (brown labels in the diagram, not the D pins)</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">
PINOUT LABEL | VAPE Function | Wire Color | Wire location on Xiao
-- | -- | -- | --
GND | GPIO and HX710B Sensor Grounds | Black | Bottom
3.3v Out | HX710B Sensor Vcc | Orange | Bottom
GPIO 7   (D8) | HX710B Sensor SCK | Yellow | Top
GPIO 44  (D7) | HX710B Sensor OUT | Green | Bottom

After soldering, fit the sensor nozzle into the silicone gasket nozzle and fit it into the mouth piece.
<img width="605" height="620" alt="PXL_20261014_205954070" src="https://github.com/user-attachments/assets/2753b48c-904b-4ba6-9dd6-147cc0c8183e" />
<img width="605" height="620" alt="PXL_20261014_210022490" src="https://github.com/user-attachments/assets/ac55c5b3-27e3-488b-bf79-9e20861b5866" />

<img width="604" height="806" alt="PXL_20260903_221100253" src="https://github.com/user-attachments/assets/8ba11c06-689e-43d7-88b2-fbeb275d111a" />
<img width="604" height="806" alt="PXL_20260903_221158905" src="https://github.com/user-attachments/assets/c1b5c4fb-d4f1-4f92-9ad1-19b38a854d88" />

Prepare buttons.  Glue buttons to the outside of the vape. 4 big buttons for the notes.  1 small button (center) for the reset and calibration.

Connect a pair of note button's GND to each other and to one GND wire

Test mouthpiece fit.

## Code and Dependency Downgrading
Upload code before fully assembling as you may need to restart or reboot the Xiao.

