## Proof of concept

On the weekend of 22.4./23.4. I created my first prototype for the cube interior and the 3D printed case. 

<div class="images">
  <img src="https://raw.githubusercontent.com/tux-friend/tux-cube/main/case_v01.jpg" alt="Case v01" height="250"/>
  <img src="https://raw.githubusercontent.com/tux-friend/tux-cube/main/tux3_prototype_2.jpg" alt="1. Prototype" height="250"/>
  <img src="https://raw.githubusercontent.com/tux-friend/tux-cube/main/idea_sketch_tux_cube.png" alt="Idea Sketch" height="250"/>
</div>

I used a BME280, MPU6500, SSD1306 Oled, ADPS9900 and VL53L1X for my first prototype. It worked amazingly good and was simple to test with micropython. Soldered all sensors together on their I²C pins. First had trouble installing MicroPython on the ESP32, because I didn't use the ESP32-C3 USB-Version.

The case I designed with FreeCAD. The rounding corners where quite time consuming...

Now I'm waiting for the PCB and all the ordered parts.

## PCB design
The v0.1 of the ESP32-C3 PCB I ordered on 17.4. on pcbway.com. I think their are some flaws, that's why I'm already on v0.2 and hope to also order these revision as soon as possible. The PCB has two layers.

<div class="images">
  <img src="https://raw.githubusercontent.com/tux-friend/tux-cube/main/tux_pcb_v01.png" alt="PCB v01" height="250"/>
  <img src="https://raw.githubusercontent.com/tux-friend/tux-cube/main/tux_pcb_v02.png" alt="PCB v02" height="250"/>
  <img src="https://raw.githubusercontent.com/tux-friend/tux-cube/main/routing_pcb_v02.png" alt="Routing PCB v02" height="250"/>
</div>

The PCB v0.1 I ordered without a stencil and this was impossible to solder as 0402 is really tiny... With the stencil for PCB v0.2 I needed three attempts - I have no professional frame and improvised by using a credit card to move the solder paste. For the heating plate I used a manual switch for regulating the temperature -- not so ideal but it worked.

The PCB from PCBWay is 1.6mm thick. I reordered the v0.2 with 1mm thickness at JLCPCB (want to compare with PCBWay).

  <img src="https://raw.githubusercontent.com/tux-friend/tux-cube/main/pcb/pcbmaking.gif" alt="PCB Making" height="300"/>

## Case and schematics
Case design I did with FreeCAD. See "case" directory for CAD- and stl-files.

## Parts list
The parts I ordered mainly from AliExpress. Total costs for parts ~35$.

|Part                                              |Price [$]  | 
|--------------------------------------------------|-----------|
|ESP32-C3 Board                                    |10.00      |
|Gyro sensor MPU 9250                              |[5.99](https://www.aliexpress.com/item/1005005377858707.html)|
|Voltage/Current sensor INA219                     |[0.94](https://www.aliexpress.com/item/33047166203.html)|
|Temperature/pressure/humidity sensor BME280 (3.3V)|[2.32](https://www.aliexpress.com/item/32862421810.html)|
|Time of Flight sensor VL53L1X                     |[4.65](https://www.aliexpress.com/item/1005003091941068.html)|
|Microphone                                        |[1.38](https://www.aliexpress.com/item/4000045517597.html)|
|Light Sensor VEML7700                             |[2.15](https://www.aliexpress.com/item/1005004926993351.html)|
|30x25mm solar cell (1V/80mA)                      |[0.30](https://www.aliexpress.com/item/1005003534570447.html)|
|LiPo Battery 300mAh/3.7V                          |[0.79](https://www.aliexpress.com/item/1005005174603270.html)|
|OLED 0.96 inch, SSD1306                           |[1.24](https://www.aliexpress.com/item/32957309383.html)|
|RGB LED WS2812 2x2mm                              |[0.08](https://www.aliexpress.com/item/4000770210584.html)|
|12mm self-locking on/off button                   |[1.20](https://www.aliexpress.com/item/1005003575736338.html)|
|Tactile Push button 6x6x5                         |[0.02](https://www.aliexpress.com/item/32960657626.html)|
|JST 3-Pin Connectors                              |[0.24](https://www.aliexpress.com/item/32954418743.html)|
|14-Pin Header                                     |[0.10](https://www.aliexpress.com/item/33004522737.html)|
|2 Female Banana connectors                        |[0.68](https://www.aliexpress.com/item/1005002642114673.html)|
|Double sided tape                                 |[1.99](https://www.aliexpress.com/item/1005003980172009.html)|
|Mounting Nut M2.5                                 |[0.03](https://de.aliexpress.com/item/4000585933306.html)|
|M1.6 Screws 10mm                                  |[0.09](https://www.aliexpress.com/item/32968483467.html)|
|36AWG Wire                                        |0.25       |
|26AWG Wire                                        |0.25       |
|PLA                                               |0.30       |

## Software
For programming I use MicroPython as I'm used to it and I like it 😄. For flashing the firmware [Thonny](https://thonny.org) is super useful and I also recommend it for programming the ESP32.

The driver files for the sensors can be found in the "software" folder.

## Construction

The first full prototype I made on 14.05.23. The soldering of all the parts was tedious as all the sensor needed to cables per connector hole. The case came out pretty good with the green filament. Putting together the cube was not possible as the sensors with cables needed to much space. So I'm planning on creating a 45x45x45mm cube. The smaller case I will adapt for a "Lite" version of the cube with a INA219, BMP280 and BH1750 sensor only.

So now I need to design a bigger case...
