# MobiBox-JB-Sat10-v2

Welcome to the README of MobiBox-JB-Sat10-v2, also known as Soundklotz, Soundmops, Soundtrotz, Soundrocks. It is a affortable DIY battery powered bluetooth speaker.
This document will guide you through the various components and features of this project.
General Ideas: http://www.hifi-forum.de/viewthread-331-139.html#top

## Quick overview
- Cheap and efficient DIY PA-Loudspeaker
- Amplifier & DSP: Wondom TDA4100 DSP BT Endstufe JAB5
- Powertool battery: ACTIV Energy Li-Ion Akku 20/40V 5,0Ah / 2,5Ah 90Wh

## Amplifier & DSP

The amplifier section consists of a **Wondom TDA4100 DSP BT Endstufe JAB5**, which can be purchased from this link. This module is not only affordable but also has integrated Bluetooth and DSP functionality.

### Programming of the [ADAU1701 DSP](https://www.analog.com/media/en/technical-documentation/data-sheets/ADAU1701.pdf)

The software-project in the **DSP** folder can be used to programm the board without changes.
The DSP is programmed using the SigmaStudio software. The software can be downloaded from the [Analog Devices website](https://www.analog.com/en/design-center/processors-and-dsp/evaluation-and-development-software/ss_sigst_02.html#dsp-overview).  The program can be loaded onto the DSP using the USBi interface. The USBi interface is connected to the DSP board via the 4-pin connector. More info on this [website](https://suredsp.ratz-it.de/index.php?title=Treiber_installieren).


programm using raspberry pi and [this](https://www.richud.com/wiki/Rasberry_Pi_I2C_EEPROM_Program) guide
1.check: sudo i2cdetect -y 1   
2.read: i2cdump -y 0 0x50 i 
3.write: ./eeprog -f -8 -i hex.file -w 0x00 -t 5 /dev/i2c-1 0x50


### Audio-filters/effects
Some interesting links for audio-filters/effects:

- [Psychoakustik & Psychoakustik-Effekte](https://curdt.home.hdm-stuttgart.de/PDF/Psychoakustik_und_Psychoakustik_Effekte.pdf)
- [dynamic-bass-boost-basics]https://ez.analog.com/dsp/sigmadsp/f/q-a/65338/dynamic-bass-boost-basics)

## Battery

ACTIV Energy Li-Ion Akku 20/40V 5,0Ah / 2,5Ah 90Wh are used. Those are normaly used to power garden tools. They are cheap and have a high capacity. The files in the **Design** Folder can be used to 3D print a case for the battery. 
![Battery](images/activ_energy_battery.jpg)


## PA box: JB-Sat10-v2

Reference design: https://www.lautsprecherforum.eu/viewtopic.php?t=4907

<img src="https://www.lautsprecherforum.eu/images/files/x_id_high_3_1967.jpg" alt="drawing" width="200"/>

**Stock specs:**

- Drivers: Faital 10FE200 / Sica Z009442 + Q07032B
- Sensitivity: 96 dB (1W/1m)
- Max SPL: 118 dB (121 dB max / 124 dB peak)
- Power: 165 W rms
- Frequency range: 80 Hz - 20.3 kHz
- Dispersion: 75x50 degrees

**Changes made in this build:**

- Switched to the 4 Ohm Faital 10FE200 to get more power out of the TPA3116
- Bass-reflex enclosure for higher bass efficiency

### Faital 10FE200

- Cheap PA driver
- High SPL and efficiency
- Light: 2.2 kg for a ferrite-magnet driver, 10"
- 4 Ohm

Things to consider:
- Q_ts of 0.54 isn't ideal for bass-reflex, but EBP is 105
- Needs bass boost via DSP for fullrange use

Alternative bass drivers: [loudspeakerdatabase search](http://www.loudspeakerdatabase.com/search/type=Subwoofer,Woofer,Mid_Bass,Mid-range,Full-range/8.0_size_in_12.0/1_z_4/100_pw_500/94.0_spl_118.0/9_fs_70/0.13_qts_0.70/sort=-spl)

### Sica Z009442 + Q07032B

- 1" PA tweeter horn
- 8 Ohm

## Case

### Dimensions
- 32*30*42cm outside messure  
- sandwich poplar plywood structure-> 6mm plywood, ~0.2mm PU, 6mm plywood  
	- idea: https://youtu.be/EEh01PX-q9I?t=2532 but flexibel 2k-PU is used -> cheaper than Decidamp
	- stiff
	- sounddamping
	- light (ca. 3kg wood for the hole boy)

- 32 x 30 x 42 cm (outside measurements)
- Sandwich structure: 6mm poplar plywood, ~0.2mm flexible 2K PU, 6mm plywood
  - Idea based on [this video](https://youtu.be/EEh01PX-q9I?t=2532), but using flexible 2K PU instead of Decidamp (cheaper)
  - Stiff
  - Sound-damping
  - Light: about 3 kg of wood for the whole enclosure

### Bass-reflex design

Near the tuning frequency, the cabinet relieves stress on the driver. Below that frequency, the enclosure no longer offers resistance and cone movement increases significantly. This gives a variable bass boost: strong bass at low volume, weaker bass at higher volume.

## Boxsim simulation

![SPL](Simulation/SPL.jpg)
![Richtcharakteristik](Simulation/Richtcharakteristik.jpg)
