# Saber chassis components

CAD models of the parts that go inside a lightsaber: cells, soundboards, speakers, blade connectors, switches, LEDs and more. Use them to lay out a chassis and check that everything fits before you print it. There are 74 models, each as a STEP file, and all but one as an STL too.

<p align="center">
  <img src="images/proffieboard-v2-2.jpg" width="200" alt="Proffieboard V2.2">
  <img src="images/shadowfoil-pixelconnector-5mmpins.jpg" width="200" alt="Shadowfoil pixel connector, 5 mm pins">
  <img src="images/aiyima-28mm-bass-speaker.jpg" width="200" alt="Aiyima 28 mm bass speaker">
  <img src="images/keeppower18650-protectedbuttontop.jpg" width="200" alt="KeepPower 18650">
  <img src="images/kr-oled-128x32.jpg" width="200" alt="KR OLED, 128 x 32">
  <img src="images/3a-killswitch.jpg" width="200" alt="Kill switch, 3 A">
  <img src="images/ghv4-seedling.jpg" width="200" alt="Golden Harvest v4 Seedling">
  <img src="images/crystalchamber-47rpm-motor.jpg" width="200" alt="Crystal chamber motor, 47 rpm">
</p>

## Which file to use

- **STEP** is the one to import for design work. It holds exact geometry and colours, and it states its own units. Fusion, SolidWorks, Onshape, FreeCAD and most other CAD programs open it.
- **STL** is a plain mesh, for slicers, renders and quick mock-ups. All of them are in millimetres. An STL can't say so itself, so choose millimetres if your program asks.

The two sets have the same folders: [`STEP/`](STEP) and [`STL/`](STL).

## Download

For one part, follow its link in the tables below and press the download button on the file's page. For everything, use **Code > Download ZIP** at the top of this page, or clone it:

```sh
git clone https://github.com/safwyls/saber-chassis-components.git
```

## Before you design around a model

- **Measure the real part.** Makers revise boards, and speakers and cells vary between batches. Treat a model as a starting point, above all before you order metal.
- **Leave clearance.** Models are drawn at the part's own size, with no gap added for fit.
- **Leave room for wires.** Solder joints, heat shrink and wires aren't modelled.

Sizes below are the outer box of each model in millimetres, along X, Y and Z as drawn. They include pins, tabs and leads.

## Models

[Batteries](#batteries) · [Battery contacts](#battery-contacts) · [Chassis PCBs](#chassis-pcbs) · [Connectors](#connectors) · [Pogo pins](#pogo-pins) · [Soundboards](#soundboards) · [Bluetooth](#bluetooth) · [Speakers](#speakers) · [Displays](#displays) · [Switches](#switches) · [Neopixels](#neopixels) · [Through-hole LEDs](#through-hole-leds) · [Tri-Cree](#tri-cree) · [USB and charging boards](#usb-and-charging-boards) · [Recharge ports](#recharge-ports) · [Motor](#motor) · [Crystals](#crystals)

### Batteries

KeepPower protected cells with a button top.

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/keeppower18350-protectedbuttontop.jpg" width="130" alt="KeepPower 18350"> | **KeepPower 18350** | 18.7 x 18.6 x 38.2 | [STEP](STEP/Batteries/KeepPower18350_ProtectedButtonTop.step)<br>[STL](STL/Batteries/KeepPower18350_ProtectedButtonTop.stl) |
| <img src="images/keeppower18650-protectedbuttontop.jpg" width="130" alt="KeepPower 18650"> | **KeepPower 18650**<br>Longer than a bare 65 mm cell. | 18.7 x 18.6 x 68.8 | [STEP](STEP/Batteries/KeepPower18650_ProtectedButtonTop.step)<br>[STL](STL/Batteries/KeepPower18650_ProtectedButtonTop%20v1.stl) |
| <img src="images/keeppower21700-protectedbuttontop.jpg" width="130" alt="KeepPower 21700"> | **KeepPower 21700** | 21.6 x 21.6 x 74.5 | [STEP](STEP/Batteries/KeepPower21700_ProtectedButtonTop.step)<br>[STL](STL/Batteries/KeepPower21700_ProtectedButtonTop.stl) |

### Battery contacts

Keystone 1010-1 / 1016-1 contacts with the bottom tab removed, so they slide into a slot from the side.

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/18650keystonenegcontact-trimmed.jpg" width="130" alt="Keystone negative contact"> | **Keystone negative contact**<br>Drawn as made, not squeezed by a cell. | 5.9 x 6.5 x 13 | [STEP](STEP/Battery%20Tabs/18650KeystoneNegContact_Trimmed.step)<br>[STL](STL/Battery%20Tabs/18650KeystoneNegContact_Trimmed.stl) |
| <img src="images/18650keystoneposcontact-trimmed.jpg" width="130" alt="Keystone positive contact"> | **Keystone positive contact** | 1.05 x 6.45 x 13 | [STEP](STEP/Battery%20Tabs/18650KeystonePosContact_Trimmed.step)<br>[STL](STL/Battery%20Tabs/18650KeystonePosContact_Trimmed.stl) |

### Chassis PCBs

Blade connectors, rotary contacts and speaker contacts. Pin and pad sides are separate models.

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/2pin-speakerpogo.jpg" width="130" alt="2-pin speaker pogo"> | **2-pin speaker pogo** | 2.55 x 5 x 4.75 | [STEP](STEP/Chassis%20PCBs/2pin_SpeakerPogo.step)<br>[STL](STL/Chassis%20PCBs/2pin_SpeakerPogo.stl) |
| <img src="images/bladeside-pcb.jpg" width="130" alt="Blade-side PCB"> | **Blade-side PCB** | 17.5 x 17.5 x 1.6 | [STEP](STEP/Chassis%20PCBs/BladeSide_PCB.step)<br>[STL](STL/Chassis%20PCBs/BladeSide_PCB.stl) |
| <img src="images/rotarychassispcb.jpg" width="130" alt="Rotary chassis PCB, pad side"> | **Rotary chassis PCB, pad side** | 20.5 x 20.5 x 1.6 | [STEP](STEP/Chassis%20PCBs/RotaryChassisPCB.step)<br>[STL](STL/Chassis%20PCBs/ShtokCustomWorx_RotaryChassisPCB.stl) |
| <img src="images/shadowfoil-pixelconnector-5mmpins.jpg" width="130" alt="Shadowfoil pixel connector, 5 mm pins"> | **Shadowfoil pixel connector, 5 mm pins**<br>Board 17.5 across and 1.6 thick. | 17.5 x 17.5 x 5.12 | [STEP](STEP/Chassis%20PCBs/Shadowfoil_PixelConnector_5mmPins.step)<br>[STL](STL/Chassis%20PCBs/Shadowfoil_PixelConnector_5mmPins.stl) |
| <img src="images/shadowfoil-speakerpogo-pcb.jpg" width="130" alt="Shadowfoil speaker pogo PCB"> | **Shadowfoil speaker pogo PCB** | 9.9 x 0.81 x 9.9 | [STEP](STEP/Chassis%20PCBs/Shadowfoil_SpeakerPogo_PCB.step)<br>[STL](STL/Chassis%20PCBs/Shadowfoil_SpeakerPogo_PCB.stl) |
| <img src="images/shtokcustomworx-10-pole-pcb-pad-side.jpg" width="130" alt="Shtok Custom Worx 10-pole PCB, pad side"> | **Shtok Custom Worx 10-pole PCB, pad side** | 20 x 20 x 1.6 | [STEP](STEP/Chassis%20PCBs/ShtokCustomWorx%2010%20Pole%20PCB%20Pad%20Side.step)<br>[STL](STL/Chassis%20PCBs/ShtokCustomWorx%2010%20Pole%20PCB%20Pad%20Side.stl) |
| <img src="images/shtokcustomworx-10-pole-pcb-pin-side.jpg" width="130" alt="Shtok Custom Worx 10-pole PCB, pin side"> | **Shtok Custom Worx 10-pole PCB, pin side** | 20 x 20 x 5.12 | [STEP](STEP/Chassis%20PCBs/ShtokCustomWorx%2010%20Pole%20PCB%20Pin%20Side.step)<br>[STL](STL/Chassis%20PCBs/ShtokCustomWorx%2010%20Pole%20PCB%20Pin%20Side.stl) |
| <img src="images/shtokcustomworx-npxl-v3-longpin.jpg" width="130" alt="Shtok Custom Worx NPXL v3, long pins"> | **Shtok Custom Worx NPXL v3, long pins** | 17.5 x 17.5 x 7.49 | [STEP](STEP/Chassis%20PCBs/ShtokCustomWorx_NPXL_v3_LongPin.step)<br>[STL](STL/Chassis%20PCBs/ShtokCustomWorx_NPXL_v3_LongPin.stl) |
| <img src="images/shtokcustomworx-npxl-v3-shortpin.jpg" width="130" alt="Shtok Custom Worx NPXL v3, short pins"> | **Shtok Custom Worx NPXL v3, short pins** | 17.5 x 17.5 x 5.12 | [STEP](STEP/Chassis%20PCBs/ShtokCustomWorx_NPXL_v3_ShortPin.step)<br>[STL](STL/Chassis%20PCBs/ShtokCustomWorx_NPXL_v3_ShortPin.stl) |
| <img src="images/shtokcustomworx-rotarychassispcb-pinside.jpg" width="130" alt="Shtok Custom Worx rotary chassis PCB, pin side"> | **Shtok Custom Worx rotary chassis PCB, pin side** | 20.5 x 20.5 x 5.12 | [STEP](STEP/Chassis%20PCBs/ShtokCustomWorx_RotaryChassisPCB_PinSide.step)<br>[STL](STL/Chassis%20PCBs/SCW_RotaryChassisPCB_PinSide.stl) |
| <img src="images/shtokcustomworx-speakerpogo-pcb.jpg" width="130" alt="Shtok Custom Worx speaker pogo PCB"> | **Shtok Custom Worx speaker pogo PCB** | 9.9 x 0.81 x 9.9 | [STEP](STEP/Chassis%20PCBs/ShtokCustomWorx_SpeakerPogo_PCB.step) |

### Connectors

Three-pin and single-pin connectors for chassis that come apart.

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/bourns3pin-70abj003f0.jpg" width="130" alt="Bourns 70ABJ, 3-pin, F0"> | **Bourns 70ABJ, 3-pin, F0** | 4.37 x 0.94 x 5.08 | [STEP](STEP/Connectors/Bourns3pin_70ABJ003F0.step)<br>[STL](STL/Connectors/Bourns3pin_70ABJ003F0.stl) |
| <img src="images/bourns3pin-70abj003m0.jpg" width="130" alt="Bourns 70ABJ, 3-pin, M0"> | **Bourns 70ABJ, 3-pin, M0** | 4.39 x 3.31 x 5 | [STEP](STEP/Connectors/Bourns3pin_70ABJ003M0.step)<br>[STL](STL/Connectors/Bourns3pin_70ABJ003M0.stl) |
| <img src="images/bulgin-sa3623-pin.jpg" width="130" alt="Bulgin SA3623 pin"> | **Bulgin SA3623 pin** | 3.25 x 18.48 x 3.25 | [STEP](STEP/Connectors/Bulgin_SA3623_Pin.step)<br>[STL](STL/Connectors/Bulgin_SA3623_Pin.stl) |
| <img src="images/bulgin-sa3623-socket.jpg" width="130" alt="Bulgin SA3623 socket"> | **Bulgin SA3623 socket** | 3.25 x 16.15 x 3.25 | [STEP](STEP/Connectors/Bulgin_SA3623_Socket.step)<br>[STL](STL/Connectors/Bulgin_SA3623_Socket.stl) |
| <img src="images/kyoceraavx3pin-female.jpg" width="130" alt="Kyocera AVX 3-pin, female"> | **Kyocera AVX 3-pin, female** | 13.15 x 2.05 x 11.25 | [STEP](STEP/Connectors/KyoceraAVX3pin_Female.step)<br>[STL](STL/Connectors/KyoceraAVX3pin_Female.stl) |
| <img src="images/kyoceraavx3pin-male.jpg" width="130" alt="Kyocera AVX 3-pin, male"> | **Kyocera AVX 3-pin, male** | 11.75 x 6 x 11.18 | [STEP](STEP/Connectors/KyoceraAVX3pin_Male.step)<br>[STL](STL/Connectors/KyoceraAVX3pin_Male.stl) |
| <img src="images/sip3pin-female.jpg" width="130" alt="SIP 3-pin, female"> | **SIP 3-pin, female** | 2.5 x 5.88 x 7.75 | [STEP](STEP/Connectors/SIP3pin_Female.step)<br>[STL](STL/Connectors/SIP3pin_Female.stl) |
| <img src="images/sip3pin-male.jpg" width="130" alt="SIP 3-pin, male"> | **SIP 3-pin, male** | 2.5 x 10 x 7.75 | [STEP](STEP/Connectors/SIP3pin_Male.step)<br>[STL](STL/Connectors/SIP3pin_Male.stl) |

### Pogo pins

The single pins used on the boards above, for your own layouts.

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/npxl-longpins-mill-max-0928-0-15-20-77-14-11-0.jpg" width="130" alt="NPXL long pin, Mill-Max 0928"> | **NPXL long pin, Mill-Max 0928** | 1.83 x 1.83 x 7.49 | [STEP](STEP/PogoPins/NPXL_LongPins_mill-max-0928-0-15-20-77-14-11-0.step)<br>[STL](STL/PogoPins/NPXL_LongPins_mill-max-0928-0-15-20-77-14-11-0.stl) |
| <img src="images/npxl-shortpins-preci-dip-90024-as.jpg" width="130" alt="NPXL short pin, Preci-Dip 90024-AS"> | **NPXL short pin, Preci-Dip 90024-AS** | 1.83 x 1.83 x 5.12 | [STEP](STEP/PogoPins/NPXL_ShortPins_Preci-Dip%2090024-AS.step)<br>[STL](STL/PogoPins/NPXL_ShortPins_Preci-Dip%2090024-AS.stl) |
| <img src="images/veeone-controlboxlowerpin-mill-max-0945-omniball.jpg" width="130" alt="VeeOne control box lower pin, Mill-Max 0945 OmniBall"> | **VeeOne control box lower pin, Mill-Max 0945 OmniBall** | 6.76 x 3 x 3 | [STEP](STEP/PogoPins/VeeOne_ControlBoxLowerPin_mill-max-0945_OmniBall.step)<br>[STL](STL/PogoPins/VeeOne_ControlBoxLowerPin_mill-max-0945_OmniBall.stl) |
| <img src="images/veeone-controlboxswitchpcbpin-millmax-0965-0-15-20-80-14-11-0.jpg" width="130" alt="VeeOne control box switch PCB pin, Mill-Max 0965"> | **VeeOne control box switch PCB pin, Mill-Max 0965** | 1.83 x 1.83 x 2.54 | [STEP](STEP/PogoPins/VeeOne_ControlBoxSwitchPCBPin_millmax_0965-0-15-20-80-14-11-0.step)<br>[STL](STL/PogoPins/VeeOne_ControlBoxSwitchPCBPin_millmax_0965-0-15-20-80-14-11-0.stl) |

### Soundboards

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/cfx.jpg" width="130" alt="CFX"> | **CFX** | 35.42 x 20.8 x 6.13 | [STEP](STEP/Soundboards/CFX.step)<br>[STL](STL/Soundboards/CFX.stl) |
| <img src="images/ghv3-seedling.jpg" width="130" alt="Golden Harvest v3 Seedling"> | **Golden Harvest v3 Seedling** | 19.6 x 11 x 4.49 | [STEP](STEP/Soundboards/GHv3_Seedling.step)<br>[STL](STL/Soundboards/GHv3_Seedling.stl) |
| <img src="images/ghv4-seedling.jpg" width="130" alt="Golden Harvest v4 Seedling"> | **Golden Harvest v4 Seedling** | 17.66 x 11 x 3.2 | [STEP](STEP/Soundboards/GHv4_Seedling.step)<br>[STL](STL/Soundboards/GHv4_Seedling.stl) |
| <img src="images/ghv4-wmicrosd.jpg" width="130" alt="Golden Harvest v4 with micro SD"> | **Golden Harvest v4 with micro SD** | 39.95 x 17.95 x 4.62 | [STEP](STEP/Soundboards/GHv4_wMicroSD.step)<br>[STL](STL/Soundboards/GHv4_wMicroSD.stl) |
| <img src="images/goldenharvest-v3.jpg" width="130" alt="Golden Harvest v3"> | **Golden Harvest v3** | 28.6 x 18.6 x 3.59 | [STEP](STEP/Soundboards/GoldenHarvest_v3.step)<br>[STL](STL/Soundboards/GoldenHarvest_v3.stl) |
| <img src="images/proffieboard-v2-2.jpg" width="130" alt="Proffieboard V2.2"> | **Proffieboard V2.2**<br>Not a V3.9. Measure that board's outline, thickness and USB socket before using this in its place. | 17.78 x 5.9 x 36.82 | [STEP](STEP/Soundboards/Proffieboard_v2.2.step)<br>[STL](STL/Soundboards/Proffieboard_v2.2.stl) |

### Bluetooth

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/shtokcustomworx-fscbt909.jpg" width="130" alt="Shtok Custom Worx FSC-BT909"> | **Shtok Custom Worx FSC-BT909** | 17.15 x 35.11 x 3.55 | [STEP](STEP/Bluetooth/ShtokCustomWorx_FSCBT909.step)<br>[STL](STL/Bluetooth/ShtokCustomWorx_FSCBT909.stl) |

### Speakers

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/28mmpremiumspeaker-flat.jpg" width="130" alt="28 mm premium speaker, flat"> | **28 mm premium speaker, flat** | 28 x 28 x 4 | [STEP](STEP/Speakers/28mmPremiumSpeaker_Flat.step)<br>[STL](STL/Speakers/28mmPremiumSpeaker_Flat.stl) |
| <img src="images/aiyima-28mm-bass-speaker.jpg" width="130" alt="Aiyima 28 mm bass speaker"> | **Aiyima 28 mm bass speaker**<br>The two solder tabs are live. Keep metal away from them. | 27.86 x 27.86 x 11.76 | [STEP](STEP/Speakers/Aiyima-28mm-Bass-Speaker.step)<br>[STL](STL/Speakers/Aiyima-28mm-Bass-Speaker.stl) |
| <img src="images/ccsabers-24mm-speaker.jpg" width="130" alt="CCSabers 24 mm bass speaker"> | **CCSabers 24 mm bass speaker** | 23.95 x 24 x 11.6 | [STEP](STEP/Speakers/CCSabers%2024mm%20Speaker.step)<br>[STL](STL/Speakers/CCSabers_24mmBass.stl) |
| <img src="images/kr-22mmveco.jpg" width="130" alt="KR 22 mm Veco"> | **KR 22 mm Veco** | 22 x 22 x 9.05 | [STEP](STEP/Speakers/KR_22mmVeco.step)<br>[STL](STL/Speakers/KR_22mmVeco.stl) |
| <img src="images/kr-25mmveco.jpg" width="130" alt="KR 25 mm Veco"> | **KR 25 mm Veco** | 25 x 25 x 9 | [STEP](STEP/Speakers/KR_25mmVeco.step)<br>[STL](STL/Speakers/KR_25mmVeco.stl) |

### Displays

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/kr-oled-128x32.jpg" width="130" alt="KR OLED, 128 x 32"> | **KR OLED, 128 x 32**<br>The lit area isn't centred on the board, so line a window up with the glass. | 31.11 x 11.6 x 3.02 | [STEP](STEP/OLED/KR-OLED-128x32.step)<br>[STL](STL/OLED/KR-OLED-128x32.stl) |
| <img src="images/ssd1306-oled-128x32.jpg" width="130" alt="SSD1306 OLED, 128 x 32"> | **SSD1306 OLED, 128 x 32** | 12 x 38.5 x 4.5 | [STEP](STEP/OLED/SSD1306_OLED_128x32.step)<br>[STL](STL/OLED/SSD1306_OLED_128x32.stl) |

### Switches

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/1-5mmbrasstactileswitch.jpg" width="130" alt="Tactile switch, 1.5 mm, brass"> | **Tactile switch, 1.5 mm, brass** | 5 x 6.5 x 1.55 | [STEP](STEP/Switches/1.5mmBrassTactileSwitch.step)<br>[STL](STL/Switches/1.5mmBrassTactileSwitch.stl) |
| <img src="images/2-5mmredtactileswitch.jpg" width="130" alt="Tactile switch, 2.5 mm, red"> | **Tactile switch, 2.5 mm, red** | 8 x 2.6 x 6.3 | [STEP](STEP/Switches/2.5mmRedTactileSwitch.step)<br>[STL](STL/Switches/2.5mmRedTactileSwitch.stl) |
| <img src="images/3a-killswitch.jpg" width="130" alt="Kill switch, 3 A"> | **Kill switch, 3 A** | 10.16 x 5.08 x 16.41 | [STEP](STEP/Switches/3A_KillSwitch.step)<br>[STL](STL/Switches/3A_KillSwitch.stl) |
| <img src="images/b3u-3000p.jpg" width="130" alt="Omron B3U-3000P"> | **Omron B3U-3000P** | 4 x 1.2 x 3.2 | [STEP](STEP/Switches/B3U-3000P.step)<br>[STL](STL/Switches/B3U-3000P.stl) |
| <img src="images/scw-switchpcb.jpg" width="130" alt="SCW switch PCB"> | **SCW switch PCB** | 6 x 11 x 3 | [STEP](STEP/Switches/SCW_SwitchPCB.step)<br>[STL](STL/Switches/SCW_SwitchPCB.stl) |
| <img src="images/shadowfoil-micropixelswitch.jpg" width="130" alt="Shadowfoil micro pixel switch"> | **Shadowfoil micro pixel switch** | 9.1 x 6 x 2.55 | [STEP](STEP/Switches/Shadowfoil_MicroPixelSwitch.step)<br>[STL](STL/Switches/Shadowfoil_MicroPixelSwitch.stl) |
| <img src="images/shadowfoil-microswitch.jpg" width="130" alt="Shadowfoil micro switch"> | **Shadowfoil micro switch** | 8.8 x 6 x 2.55 | [STEP](STEP/Switches/Shadowfoil_MicroSwitch.step)<br>[STL](STL/Switches/Shadowfoil_MicroSwitch.stl) |
| <img src="images/shadowfoil-pixelswitch.jpg" width="130" alt="Shadowfoil pixel switch"> | **Shadowfoil pixel switch** | 16.25 x 6 x 2.55 | [STEP](STEP/Switches/Shadowfoil_PixelSwitch.step)<br>[STL](STL/Switches/Shadowfoil_PixelSwitch.stl) |
| <img src="images/spectre5-redtoggleswitch-eoz-09-03290-01.jpg" width="130" alt="Spectre5 toggle switch, EOZ 09.03290.01"> | **Spectre5 toggle switch, EOZ 09.03290.01** | 2.5 x 12.9 x 10 | [STEP](STEP/Switches/Spectre5_RedToggleSwitch_EOZ%2009.03290.01.step)<br>[STL](STL/Switches/Spectre5_RedToggleSwitch_EOZ%2009.03290.01.stl) |

### Neopixels

Bare LEDs, small round boards and single cuts of LED strip.

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/10mm-single-neopixel.jpg" width="130" alt="10 mm single pixel"> | **10 mm single pixel** | 10 x 10 x 3.05 | [STEP](STEP/Neopixels/10mm_Single_Neopixel.step)<br>[STL](STL/Neopixels/10mm_SinglePixel.stl) |
| <img src="images/1515-neopixel-unsoldered.jpg" width="130" alt="1515 LED"> | **1515 LED** | 1.5 x 1.5 x 0.65 | [STEP](STEP/Neopixels/1515_Neopixel_Unsoldered.step)<br>[STL](STL/Neopixels/1515_Neopixel_Unsoldered.stl) |
| <img src="images/2020-neopixel-unsoldered.jpg" width="130" alt="2020 LED"> | **2020 LED** | 2 x 2 x 1.13 | [STEP](STEP/Neopixels/2020_Neopixel_Unsoldered.step)<br>[STL](STL/Neopixels/2020_Neopixel_Unsoldered.stl) |
| <img src="images/4020-neopixel-unsoldered.jpg" width="130" alt="4020 LED"> | **4020 LED** | 2 x 4 x 1.5 | [STEP](STEP/Neopixels/4020_Neopixel_Unsoldered.step)<br>[STL](STL/Neopixels/4020_Neopixel_Unsoldered.stl) |
| <img src="images/5050-neopixel-unsoldered.jpg" width="130" alt="5050 LED"> | **5050 LED** | 6.5 x 5 x 1.65 | [STEP](STEP/Neopixels/5050_Neopixel_Unsoldered.step)<br>[STL](STL/Neopixels/5050_Neopixel_Unsoldered.stl) |
| <img src="images/sk6812-stripsinglepixel.jpg" width="130" alt="SK6812 strip, one pixel"> | **SK6812 strip, one pixel** | 7.25 x 6.94 x 1.51 | [STEP](STEP/Neopixels/SK6812_StripSinglePixel.step)<br>[STL](STL/Neopixels/SK6812_StripSinglePixel.stl) |
| <img src="images/shadowfoil-5-4mmmicropixel.jpg" width="130" alt="Shadowfoil 5.4 mm micropixel"> | **Shadowfoil 5.4 mm micropixel** | 5.4 x 5.4 x 1.45 | [STEP](STEP/Neopixels/Shadowfoil_5.4mmMicropixel.step)<br>[STL](STL/Neopixels/Shadowfoil_5.4mmMicropixel.stl) |
| <img src="images/shadowfoil-8mm-singlepixel.jpg" width="130" alt="Shadowfoil 8 mm single pixel"> | **Shadowfoil 8 mm single pixel** | 8 x 8 x 1.45 | [STEP](STEP/Neopixels/Shadowfoil_8mm_SinglePixel.step)<br>[STL](STL/Neopixels/Shadowfoil_8mm_SinglePixel.stl) |
| <img src="images/ws2812b-stripsinglepixel.jpg" width="130" alt="WS2812B strip, one pixel"> | **WS2812B strip, one pixel** | 12 x 7 x 2 | [STEP](STEP/Neopixels/WS2812B_StripSinglePixel.step)<br>[STL](STL/Neopixels/WS2812B_StripSinglePixel.stl) |

### Through-hole LEDs

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/3mm-greenled.jpg" width="130" alt="3 mm LED, green"> | **3 mm LED, green** | 3.74 x 3.74 x 8.49 | [STEP](STEP/LED/3mm_GreenLED.step)<br>[STL](STL/LED/3mm_GreenLED.stl) |
| <img src="images/5mm-pl9823.jpg" width="130" alt="5 mm PL9823"> | **5 mm PL9823** | 5.8 x 5.8 x 23.7 | [STEP](STEP/LED/5mm_PL9823.step)<br>[STL](STL/LED/5mm_PL9823.stl) |

### Tri-Cree

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/tri-cree-sinkpad-ii.jpg" width="130" alt="Tri-Cree SinkPad-ii"> | **Tri-Cree SinkPad-ii** | 20.5 x 21.31 x 7.93 | [STEP](STEP/Tri-Cree/Tri-Cree%20SinkPad-ii.step)<br>[STL](STL/Tri-Cree/Tri-Cree%20SinkPad-ii.stl) |

### USB and charging boards

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/li-ion-single-cell-charger-4-2v.jpg" width="130" alt="Li-ion single-cell charger, 4.2 V"> | **Li-ion single-cell charger, 4.2 V** | 16.2 x 12.8 x 4.34 | [STEP](STEP/USB/Li-Ion%20Single%20Cell%20Charger%204.2V.step)<br>[STL](STL/USB/Li-Ion%20Single%20Cell%20Charger%204.2V.stl) |
| <img src="images/micro-usb-adapter.jpg" width="130" alt="Micro USB Adapter"> | **Micro USB Adapter** | 13.8 x 7.15 x 3.15 | [STEP](STEP/USB/Micro%20USB%20Adapter.step)<br>[STL](STL/USB/Micro%20USB%20Adapter.stl) |
| <img src="images/usb-c-adapter.jpg" width="130" alt="USB-C Adapter"> | **USB-C Adapter** | 14.5 x 9.2 x 3.2 | [STEP](STEP/USB/USB-C%20Adapter.step)<br>[STL](STL/USB/USB-C%20Adapter.stl) |

### Recharge ports

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/2-1mm-switch-craft-barrel-jack.jpg" width="130" alt="Switchcraft 2.1 mm barrel jack"> | **Switchcraft 2.1 mm barrel jack** | 10.92 x 10.92 x 20.83 | [STEP](STEP/RCP/2.1mm%20Switch%20Craft%20Barrel%20Jack.step)<br>[STL](STL/RCP/2.1mm%20Switch%20Craft%20Barrel%20Jack.stl) |
| <img src="images/6a-1-3mmrechargeport.jpg" width="130" alt="1.3 mm recharge port, 6 A"> | **1.3 mm recharge port, 6 A** | 8.6 x 5.2 x 10.3 | [STEP](STEP/RCP/6A_1.3mmRechargePort.step)<br>[STL](STL/RCP/6A_1.3mmRechargePort.stl) |
| <img src="images/simple-recharge-plug.jpg" width="130" alt="Recharge plug"> | **Recharge plug** | 10 x 10 x 12 | [STEP](STEP/RCP/Simple%20Recharge%20Plug.step)<br>[STL](STL/RCP/Simple%20Recharge%20Plug.stl) |

### Motor

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/crystalchamber-47rpm-motor.jpg" width="130" alt="Crystal chamber motor, 47 rpm"> | **Crystal chamber motor, 47 rpm** | 6 x 6 x 26.53 | [STEP](STEP/Motor/CrystalChamber_47RPM-Motor.step)<br>[STL](STL/Motor/CrystalChamber_47RPM-Motor.stl) |

### Crystals

| | Part | Size (mm) | Files |
|---|---|---|---|
| <img src="images/doubleterminatedcyrstal-52mm.jpg" width="130" alt="Double-terminated crystal, 52 mm"> | **Double-terminated crystal, 52 mm** | 10.32 x 52 x 11.92 | [STEP](STEP/Crystals/DoubleTerminatedCyrstal_52mm.step)<br>[STL](STL/Crystals/DoubleTerminatedCyrstal_52mm.stl) |
| <img src="images/ezra-crystal.jpg" width="130" alt="Ezra crystal"> | **Ezra crystal** | 8.68 x 8.46 x 21.32 | [STEP](STEP/Crystals/Ezra_Crystal.step)<br>[STL](STL/Crystals/Ezra_Crystal.stl) |
| <img src="images/flatbackcrystal.jpg" width="130" alt="Flat-back crystal"> | **Flat-back crystal** | 15.45 x 4.4 x 2.54 | [STEP](STEP/Crystals/FlatBackCrystal.step)<br>[STL](STL/Crystals/FlatBackCrystal.stl) |
| <img src="images/vos-full-crystal.jpg" width="130" alt="VOS crystal, full"> | **VOS crystal, full** | 6.32 x 6.1 x 21.64 | [STEP](STEP/Crystals/VOS%20FULL_Crystal.step)<br>[STL](STL/Crystals/VOS%20FULL_Crystal.stl) |

## Related

[saber-chassis-design](https://github.com/safwyls/saber-chassis-design) is a Claude skill for designing, checking and documenting chassis that hold parts like these.

## License

Models drawn for this library are [CC BY 4.0](LICENSE): use, change and share them, in work you sell too, as long as you give credit. The two GHv4 models are the exception: they're here with the board designer's permission. See [SOURCES.md](SOURCES.md).

Product and company names belong to their owners, and are used here only to say which part a model represents.
