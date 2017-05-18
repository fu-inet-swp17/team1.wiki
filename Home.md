# Hardwareplannung

![Erster Hardware Entwurf](https://raw.githubusercontent.com/fu-inet-swp17/team1/master/res/hardware-sketch.jpeg)
*Erster Hardware Entwurf*
## Teileliste
|Anzahl|Bezeichnung|Aufgabe|PIN Anzahl|Quelle|
|------|-----------|-------|----------|------|
|15    |WS2811 Dip-8 oder Platine |LED RGB Controller fuer Taster/Schalter|1|https://cdn-shop.adafruit.com/datasheets/WS2811.pdf (Siehe Digikey/Mouser) https://www.leotechnik.de/home/optoelektronik/ws2811-set-1/|
|15    |Wiederstand     |33 Ohm  fuer WS2811| |https://www.conrad.de/de/metallschicht-widerstand-33-axial-bedrahtet-1-w-royalohm-mor01sj0330a10-1-st-1289839.html|
|15    |Wiederstand     |100 Ohm fuer WS2811| |https://www.conrad.de/de/metallschicht-widerstand-100-axial-bedrahtet-1-w-royalohm-mor01sj0101a10-1-st-1289851.html|
|15    |Kondensator     |Code 104 = 100 nF fuer WS2811| |https://www.conrad.de/de/keramik-kondensatoren-o0245110.html?tfo_ATT_NUM_ELECTRIC_CAPACITY=0.1%20%C2%B5F~~~100%20nF&tfo_ATT_LOV_RESISTOR_STYLE=radial%20bedrahtet&tfo_ATT_NUM_BASIC-GRID=2.5%20mm~~~2.54%20mm&sort=Price-asc|
|15    |RGB LED 3mm / RGB LED SMD|LED's fuer Schalter/Taster angesteuert durch WS2811||https://www.leotechnik.de/home/optoelektronik/ws2811-set-1/|
|1     |WS2811 Stripe|LED Band fuer Seitenleiste||https://www.amazon.de/WS2812-Stripe-integrierten-Controller-Anschlusskabel/dp/B00GXEFEEE|
|1     |ATX Netzteil|Alternative fuer das 12v und 5v Netzteil|||
|1     |Netzteil 12v 6A|Spannungsversorgung Motor||https://www.amazon.de/Netzteil-LED-Streifen-Bildschirm-Notebook/dp/B007S218EU|
|1     |Netzteil 5v 5A(?)|Spannungsversorgung fuer LED und Controller||https://www.amazon.de/Schaltnetzteil-Netzteil-25W-MeanWell-RS-25-5/dp/B00MWQDAMU|
|1     |LCD to I2C  |Pin Belegung|2|http://www.exp-tech.de/adafruit-i2c-spi-character-lcd-backpack|
|1     |LCD Anzeige| Punktestand||https://www.conrad.de/de/lc-display-weiss-blau-b-x-h-x-t-75-x-268-x-108-mm-eadip162-dn3lw-181731.html|
|1     |54LS151|8Bit Multiplexer Schatler/Taster|4|http://ecelabs.njit.edu/student_resources/datas/54LS151.pdf|
|1     |L298H-Modul|Doppel-H-Bruecke|6|https://www.amazon.de/L298N-Bridge-Stepper-Controller-Arduino/dp/B013QTC18K/ref=sr_1_1?ie=UTF8&qid=1495103235&sr=8-1&keywords=l298|
|2     |Lochraster|||
|1     |Litze|15 Meter||
|1     |I2C Audio Treiber||2|Bei steve zu Hause|

