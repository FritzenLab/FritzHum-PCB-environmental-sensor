# FritzHum - PCB environmental (humidity and temperature) sensor

## Project description

An humidity and temperature sensor for environmental sensing and control. Technologies lineup:

- 10k NTC thermistor (temperature sensor) in 0805 packaging.
- HR202L capacitive humidity sensor.
- Microcontroller Attiny402 with:
- One analog input pin for the NTC.
- One digital pin for the one-wire implementation.
- Three pins for the HR202L sensor (two digital, one analog).

The ideas' sketch:

![sketching-the-idea.png](sketching-the-idea.png)

## Necessary materials and software

Microcontroller Attiny402 SOIC-8 (obtainable from Aliexpress).

Gerber files for PCB fabrication are on this repository, under the name “FritzHum-pcb-environmental-sensor-r01.zip“. I would recommend you get those for JLCPCB, it costed me (in 01/2027) US$ 2 (plus shipping).

## Schematic diagram and assembly

HR202L (humidity sensor) datasheet: [https://www.makerhero.com/img/files/download/HR202L-Datasheet.pdf](https://www.makerhero.com/img/files/download/HR202L-Datasheet.pdf "‌")

HR202L hardware connections and example code [https://github.com/bokunimowakaru/hr202l](https://github.com/bokunimowakaru/hr202l "‌")

NTC temperature sensor uses either Steinhart–Hart equation or a pre-calculated look-up-table. Check current code sketch to be sure.

Pinout of Attiny402:

- Pin 6 is PA0 (UPDI programming)
- Pin 7 is PA3 (One wire output)
- Pin 1 is 3V3 and pin 8 is GND
- Pin 2 is PA6 (AIN6 for NTC thermistor)
- Pin 3 is PA7 (analog AIN7 for HR202L sensor)
- Pin 4 is PA1 (HR202L resistor)
- Pin 5 is PA2 (HR202L sensor pin)

I used Kicad 10.0.9 for this build. The panelization (9x9 boards) was done for me by Copilot. There is a panelization plugin called “Kikit”. It (Copilot) prompted me to open the Kicad command line (because the graphical interface was freezing the software) navigate to the project folder and type the following command:

```
kikit panelize ^
  -p "FritzHum_3x3_under50mm.json" ^
  "FritzHum-pcb-environmental-sensor.kicad_pcb" ^
  "FritzHum-pcb-environmental-sensor-panelized.kicad_pcb"
```

Where [FritzHum\_3x3\_under50mm.json](FritzHum_3x3_under50mm.json) is the configuration file, the second file is the origin and the third one is the panelized result destination.

![FritzHum-pcb-environmental-sensor-panelized.png](FritzHum-pcb-environmental-sensor-panelized.png)

![FritzHum-pcb-environmental-sensor-panelized-back.png](FritzHum-pcb-environmental-sensor-panelized-back.png)

## Firmware

I could either use MPLAB X IDE 6.20 (same I already use for my PIC12F675 projects) or the VSCode plugin. Keep an eye on this repo for which one I decided to go with.

## Software

- Kicad 10.0.9 PCB editor
- MPLAB X 6.20 + XC8 compiler or VSCode + MPLAB plugin.

## Building details

Cut the HR202L teminals short (less than 5 mm), since they don’t need to hang/equilibrate too tall at all. Solder the NTC thermistor to its footprint (a cutout). Solder the 2.54 mm 3 pin pinheader to the SMD footprint at bottom of the board.

## Testing details

Programming of the Attiny402 is done via the single pin UPDI protocol. As seen here [http://silmor.de/tronic.updi.php](http://silmor.de/tronic.updi.php "‌") one can use a simple FT232 (or similar) USB to UART and a 1k to 5k resistor between RX and TX.

I have decided not to put such resistor onboard the project, to save a tiny bit of space. This official reference puts the UPDI pin as coming straight from the programmer to the microcontroller pin [https://onlinedocs.microchip.com/oxy/GUID-C6D59CC1-7F96-434F-9CD4-87FD06C4344D-en-US-6/GUID-28CCB0BF-F54E-47AB-BFB0-9C46F8CB9BFA.html](https://onlinedocs.microchip.com/oxy/GUID-C6D59CC1-7F96-434F-9CD4-87FD06C4344D-en-US-6/GUID-28CCB0BF-F54E-47AB-BFB0-9C46F8CB9BFA.html "‌") .

## References

STM32G030 datasheet [https://www.st.com/resource/en/datasheet/stm32g030c6.pdf](https://www.st.com/resource/en/datasheet/stm32g030c6.pdf "‌")

Attiny402 datasheet [https://ww1.microchip.com/downloads/en/DeviceDoc/ATtiny202-402-AVR-MCU-with-Core-Independent-Peripherals_and-picoPower-40001969A.pdf](https://ww1.microchip.com/downloads/en/DeviceDoc/ATtiny202-402-AVR-MCU-with-Core-Independent-Peripherals_and-picoPower-40001969A.pdf "‌")

---

## License

This project is provided for educational and personal use.

If you use or adapt it, a reference is always appreciated.

## Author

**Clóvis Fritzen**
[Linkedin](https://www.linkedin.com/in/clovis-fritzen-5a841220/)
