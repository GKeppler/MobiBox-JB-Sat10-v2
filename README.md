# MobiBox-JB-Sat10-v2

Also known as: Soundklotz, Soundmops, Soundtrotz, Soundrocks

A portable PA speaker build based on the JB-Sat10-v2 design, with a DSP-tuned amplifier and battery power.

General background/discussion: http://www.hifi-forum.de/viewthread-331-139.html#top

## Amplifier

2x TPA3116 board: https://de.aliexpress.com/item/4000099713796.html

- Cheap
- Bluetooth built in

## Battery

5s2p 18650 Li-ion pack with BMS, roughly 7 Ah

- High output power
- Light weight

## DSP: ADAU1701

Datasheet: [ADAU1701](https://www.analog.com/media/en/technical-documentation/data-sheets/ADAU1701.pdf)

For tuning, use the phone app "Advanced Spectrum Analyzer".

### EEPROM read/write commands

```
write: ./eeprog -f -16 -i epr.hex -w 0x00 -t 5 /dev/i2c-1 0x50
read:  ./eeprog -xf /dev/i2c-1 0x50 -16 -r 0x00:0x100
read2: i2cdump -y 1 0x50 i
```

### Output pin mapping

The analog outputs are internally named DAC0, DAC1, etc. On the Sure DSP board, they're labeled DAC0-OutR1, DAC1-OutL1, DAC2-OutR2, DAC3-OutL2.

So:
- OutR2 -> DAC2
- OutR1 -> DAC0

### Programming references

- Sure DSP pinout: https://suredsp.ratz-it.de/images/e/ee/Pinbelegung_SureDSP_neu.png
- EEPROM programming guide (Raspberry Pi): https://www.richud.com/wiki/Rasberry_Pi_I2C_EEPROM_Program
- eeprog source: https://github.com/tat/eeprog/blob/master/eeprog.c
- SigmaStudio standalone/self-boot EEPROM programming: https://www.360customs.de/2015/01/sigmadsp-programmieren-sigma-studio-adau17011401a-eeprom-standalone-self-boot/
- ADAU1701 not programming (forum thread): https://ez.analog.com/dsp/sigmadsp/f/q-a/65081/adau1701-not-programming
- Driver installation: https://suredsp.ratz-it.de/index.php?title=Treiber_installieren

Programming steps using a Raspberry Pi (see [guide](https://www.richud.com/wiki/Rasberry_Pi_I2C_EEPROM_Program)):

1. Check the device address: `sudo i2cdetect -y 1` (typically shows `0x50`)
2. Read: `i2cdump -y 0 0x50 i`
3. Write: `./eeprog -f -8 -i hex.file -w 0x00 -t 5 /dev/i2c-1 0x50`

### Audio input (ADC0 & ADC1): 18 kΩ resistor + 47 µF capacitor

The resistor on ADC_RES sets the full-scale input current of the ADCs. With an 18 kΩ external resistor (20 kΩ total, including the internal 2 kΩ), the full input range is 100 µA rms at the default 48 kHz sampling rate. Use 1% tolerance resistors. Only change ADC_RES if you're using a sampling rate other than 48 kHz.

The 47 µF capacitors AC-couple the input signal so it's biased at 1.5 V.

### Audio output (DAC0 -> ADC3): 560 Ω + 47 µF AC-couple capacitor + 5.6 nF low-pass (-3dB at 50 kHz)

### Audio filters and effects

- [Psychoacoustics and psychoacoustic effects (PDF)](https://curdt.home.hdm-stuttgart.de/PDF/Psychoakustik_und_Psychoakustik_Effekte.pdf)
- Dynamic bass boost basics: https://ez.analog.com/dsp/sigmadsp/f/q-a/65338/dynamic-bass-boost-basics
- Automatic speaker EQ: https://wiki.analog.com/resources/tools-software/sigmastudio/toolbox/adialgorithms/automaticspeakereq
- FIR filter guide: https://eclipseaudio.com/fir-filter-guide/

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

## Box

### Dimensions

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
