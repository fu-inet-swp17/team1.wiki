# Hardwareplannung

![Erster Hardware Entwurf](https://raw.githubusercontent.com/fu-inet-swp17/team1/master/res/pictures/hardware-sketch.jpeg)
*Erster Hardware Entwurf*
## Teileliste
|Anzahl|Bezeichnung|Aufgabe|PIN Anzahl|Quelle|
|------|-----------|-------|----------|------|
|15    |WS2811 Dip-8 oder Platine |LED RGB Controller fuer Taster/Schalter|1|https://cdn-shop.adafruit.com/datasheets/WS2811.pdf (Siehe Digikey/Mouser) https://www.leotechnik.de/home/optoelektronik/ws2811-set-1/|
|15    |Wiederstand     |33 Ohm  fuer WS2811| |https://www.conrad.de/de/metallschicht-widerstand-33-axial-bedrahtet-1-w-royalohm-mor01sj0330a10-1-st-1289839.html|
|15    |Wiederstand     |100 Ohm fuer WS2811| |https://www.conrad.de/de/metallschicht-widerstand-100-axial-bedrahtet-1-w-royalohm-mor01sj0101a10-1-st-1289851.html|
|15    |Kondensator     |Code 104 = 100 nF fuer WS2811| |https://www.conrad.de/de/keramik-kondensatoren-o0245110.html?tfo_ATT_NUM_ELECTRIC_CAPACITY=0.1%20%C2%B5F~~~100%20nF&tfo_ATT_LOV_RESISTOR_STYLE=radial%20bedrahtet&tfo_ATT_NUM_BASIC-GRID=2.5%20mm~~~2.54%20mm&sort=Price-asc|
|15    |RGB LED 3mm / RGB LED SMD|LED's fuer Schalter/Taster angesteuert durch WS2811||https://www.leotechnik.de/home/optoelektronik/ws2811-set-1/|
|1     |WS2811 Stripe|LED Band fuer Seitenleiste, insgesamt 2M||http://led-stuebchen.de/index.php?page=product&info=45|
|1     |ATX Netzteil|5V, 12V und Schaltbar||https://www.conrad.de/de/pc-netzteil-lc-power-lc420h-12-v13-420-w-atx-ohne-zertifizierung-1166804.html|
|1     |LCD Anzeige|DOT Matrix ueber SPI|4|https://www.reichelt.de/DOG-LCD-Module/EA-DOGL128B-6/3/index.html?ACTION=3&LA=2&ARTICLE=86714&GROUPID=3007&artnr=EA+DOGL128B-6&SEARCH=%252A|
|1     |S74LS151|8Bit Multiplexer Schatler/Taster|4|https://www.conrad.de/de/logik-ic-multiplexer-texas-instruments-sn74ls151n-multiplexer-einzelversorgung-pdip-16-1016902.html|
|1     |L298H-Modul|Doppel-H-Bruecke|6|https://www.amazon.de/L298N-Bridge-Stepper-Controller-Arduino/dp/B013QTC18K/ref=sr_1_1?ie=UTF8&qid=1495103235&sr=8-1&keywords=l298|
|2     |Lochraster|||
|1     |Litze|15 Meter||
|1     |I2S Audio Treiber|SAMR21 hat kein I2S Interface :disappointed: |||

## Pinbelegung von SAMR21 

Alle Pins koennen auf `EXT1` gelegt werden.

|PIN|Funktion|Geraet|
|---|--------|------|
|PA4|GPIO|Motor 0|
|PA5|GPIO|Motor 0|
|PA6|PWM Channel 0|Motor 0|
|PA13|GPIO|Motor 1|
|PA28|GPIO|Motor 1|
|PA7|PWM Channel 0|Motor 1|
|PB03|SPI CS|LCD|
|PB02|SPI MISO|LCD|
|PB22|SPI MOSI|LCD|
|PB23|SPI CLK|LCD|
|PA18|GPIO|Taster/Schalter|
|PA19|GPIO|Taster/Schalter|
|PA22|GPIO|Taster/Schalter|
|PA23|GPIO|Taster/Schalter|
|PB22|GPIO|LED-Stripe|

## Links zu Anleitungen / Tutorials / Datenblätter

|Thema|Link|
|---|------|
|L298 H-Bridge|https://www.sparkfun.com/datasheets/Robotics/L298_H_Bridge.pdf|
|L298 Tutorial 1|http://www.instructables.com/id/Arduino-Modules-L298N-Dual-H-Bridge-Motor-Controll/|
|L298 Tutorial 2|http://www.strippenstrolch.de/1-2-9-motortreiber-298.html|
|Pinbelegung ATX|http://www.computer-joldelund.de/netzteil.htm|
