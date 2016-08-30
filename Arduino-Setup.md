## Arduino Setup

1. Mount Arduino and <a href="https://github.com/rjb75/hacked-guitar/wiki/Components#breadboard" target="_blank">Breadboard</a> to holder
2. Connect Arduino Power to Breadboard

On an Arduino there are two rows of pins: Analog Pins and Digital Pins. For our purposes we will be using the Digital pins (Each Digital Pin has an associated number). <br>![Digital Pins](http://i.imgur.com/i3KhGyqm.jpg) <br>
Insert one end of a Male/Male Breadboard Jumper into Digital Pin #2 of the Arduino and insert the other end of the Breadboard Jumper into a Positive Pin slot. This initial Jumper will be your Power Jumper that will Power the unit and sensors.
<br>
![Imgur](http://i.imgur.com/05bYfvtm.jpg)

## Connecting Sensors

### Sensor 1
Next insert one end of a 1 M 5% Resistor into another positive pin slot, in the same column as the Power Jumper on the Breadboard, and then insert the other end of the same resistor into the “30” “a” pin slot on the Breadboard. [PUT IMAGE HERE]
Next insert a Male/Male Breadboard Jumper into the Breadboard Pin slot “30” “c” and leave the other end of this jumper unattached and not inserted. [PUT IMAGE HERE]
Complete the sensor connection by inserting one end of a Male/Male Breadboard jumper in the Breadboard Pin slot “30” “d” and then inserting the other end of the jumper into Arduino Digital Pin #4. 

### Sensor 2
Next insert one end of a 1 M 5% Resistor into another positive pin slot, in the same column as the Power Jumper on the Breadboard, and then insert the other end of the same resistor into the “28” “a” pin slot on the Breadboard. [PUT IMAGE HERE]
Next insert a Male/Male Breadboard Jumper into the Breadboard Pin slot “28” “c” and leave the other end of this jumper unattached and not inserted. [PUT IMAGE HERE]
Complete the sensor connection by inserting one end of a Male/Male Breadboard jumper in the Breadboard Pin slot “28” “d” and then inserting the other end of the jumper into Arduino Digital Pin #6

### Sensor 3
Next insert one end of a 1 M 5% Resistor into another positive pin slot, in the same column as the Power Jumper on the Breadboard, and then insert the other end of the same resistor into the “26” “a” pin slot on the Breadboard. [PUT IMAGE HERE]
Next insert a Male/Male Breadboard Jumper into the Breadboard Pin slot “26” “c” and leave the other end of this jumper unattached and not inserted. [PUT IMAGE HERE]
Complete the sensor connection by inserting one end of a Male/Male Breadboard jumper in the Breadboard Pin slot “26” “d” and then inserting the other end of the jumper into Arduino Digital Pin #8

### Sensor 4
Next insert one end of a 1 M 5% Resistor into another positive pin slot, in the same column as the Power Jumper on the Breadboard, and then insert the other end of the same resistor into the “24” “a” pin slot on the Breadboard. [PUT IMAGE HERE]
Next insert a Male/Male Breadboard Jumper into the Breadboard Pin slot “24” “c” and leave the other end of this jumper unattached and not inserted. [PUT IMAGE HERE]
Complete the sensor connection by inserting one end of a Male/Male Breadboard jumper in the Breadboard Pin slot “24” “d” and then inserting the other end of the jumper into Arduino Digital Pin #8

Your Arduino Unit is now complete. For each sensor there will be one Breadboard Jumper with a Male end that has not been inserted into anything, this end will serve as the capacitive touch sensor. You can either directly touch the jumper or attach the jumper to a conductive surface. For our purposes we will attach these jumpers to a copper clamp.
