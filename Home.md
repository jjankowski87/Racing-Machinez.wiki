# Racing-Machinez
## What is it
Racing-Machinez is a project that allows you to connect car cluster to computer. 
It allows to display speed, revs and current gear. Cluster in action:

[![Cluster in action](https://img.youtube.com/vi/7CsQD7J8HVk/0.jpg)](https://www.youtube.com/watch?v=7CsQD7J8HVk)
## How it works
.NET application reads state of game and sends it through COM port to ATMega micro controller, which parses message and displays proper information on cluster. 
### System architecture
![System Architecture](https://cloud.githubusercontent.com/assets/24436849/20979130/d727eeee-bcab-11e6-973f-4e2bcc0c575d.png)
### Device
Device reads data from serial port. Data is sent with plain text in pattern _m=1;s=100;r=3000;g=4;_

* mode (m)
    * Initialization (1), this mode is set after device is connected to the power. LCD displays "hello" text and pointers goes to max value and then returns to zero.
    * Calibration (2), in calibration mode values passed to revs and speed are degrees by which value proper pointer will be moved.
    * Working (3), in working mode values passed to revs and speed are current speed and revs in proper units.
* speed (s), string with current speed in km/h
* revs (r), string with current revs in rpm
* gear (g), single character 1-9/N/R

Micro controller drives two stepper motors (for speed and revs) and displays gear on LCD. No electronics from real cluster is used.

Parts used:
* Audi A4 B6 cluster
* universal board
* ATMega 328P (with Arduino bootloader)
* converter USB-RS232 TTL (FTDI FT232RL)
* 2 x L293D (driving stepper motors)
* LCD 2.8" (ILI9341)
* quartz, capacitors, resistors, led, switch, regulators

Board scheme:
![Board Scheme](https://cloud.githubusercontent.com/assets/24436849/20979688/19cb0d38-bcae-11e6-8a65-b274a65848cb.jpg)

Part placement on universal board:
![Part placement on universal board](https://cloud.githubusercontent.com/assets/24436849/20979687/19ca3c32-bcae-11e6-855f-b4cab77be1f1.jpg)

