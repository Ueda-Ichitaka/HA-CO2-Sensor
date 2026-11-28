# ESP32 CO2 Sensor for Homeassistant

![CO2 sensor mounted on the wall, integrated with ESPHome and Home Assistant](docs/cover%20makerworld.png)

This is a simple ESP32-based CO2 sensor for Homeassistant that I initially started developing as a x-mas present for my dad. I wanted to have accurate CO2 readings, since BME sensors approximate CO2 via VOC and other commercial weather stations in my experience gave inaccurate readings. So I used an SCD41 Sensor module. This esphome project contains 3d printed parts, a custom PCB, some electronic components and some code. The RGB LED on the ESP module indicates by color, how good the air quality is and how soon you should vent the room. The transitions are Green → Yellow → Red → Purple → Blue → White. The small holes in the lid are to access the boot and reset buttons.

The project also has 2 different packages: Wired and (partially) standalone capable. Wired should be self-explaining, it needs to be powered by a USB C cable. The standalone package is designed to be powered by a 3.7V LiPo battery, however there are still bugs which I was not able to fix yet (more on that later). This version has a bigger case, the battery is placed in the lower part, the cable fed into the upper housing and connected to the PCB.

The wiring is abstracted by the included PCB, which enables the whole thing to be clean, without any wire mess.

Basically, the ESP32-C6-Supermini is connected to the SCD-41 Sensor module. In an effort to debug some measurement problems, I added a small boost converter, to ensure the supply voltage for the sensor to stay stable when used in battery mode. This was necessary, as the supply voltage from the 5V pin of the ESP dropped to ~3.5V as soon as the cable was unplugged. The 2x2 pin header jumper pad however enables to configure this in 4 different configurations: 5V fed from the 5V pin stabilised by the boost converter (5VB), 5V only by the 5V pin, 3.3V from the 3.3V ESP pin, 3.3V from the ESP pin fed into the boost converter and thus boosted up to 5V (3.3VB). The pin headers also enable amps measurements for debugging.\
The battery is connected to the battery pads on the back of the ESP32 board. To measure the battery state, a voltage divider is added and fed into the ADC0 pin.

![Schematic](docs/schematic.PNG)

![PCB layout](docs/pcb%20schematic.PNG)

The only tricky part with the assembly is the connection of the battery pads. I used some jumper threads, bent and cut them to length. I was also successful by using blobs of solder for the Bat- pads and some small threads. Be careful not to damage your boards! It is recommended to always solder these connections, as it will be quite hard to add them later.

To support the SCD Sensor, I added a pin header to the PCB and trimmed the top pins. Solder the MicroJST connector on the correct side of the PCB, depending on how your battery connectors are wired. In my case, the Connector had to go on the lower PCB side.

Solder all the components as indicated by the schematic, print the case and snap the PCB into the mounting holes within the print. Do not forget to add the jumper to power up the sensor. Then go to ESPhome, copy the [code](esphome/esphome.yaml.txt) and adjust it with your passwords, secrets and detail settings. Then flash it onto your ESP using esphome. The Battery LED on the ESP module sadly cannot be disabled. I recommend painting the small pin in the printed case and the LED itself with a black sharpie. The LED will still be visible, but both parts will dim it to a usable level.

If you want to have Battery State readings, change the internal: true lines to false. Also adjust the led brightness of the status LED. I went for 50% on the sensor in my bedroom.

List of Components:

- ESP32-C6-Supermini [[link](https://de.aliexpress.com/item/1005006960134338.html?spm=a2g0o.order_list.order_list_main.65.45fc5c5fxZC39Y)]
- LiPo Battery [[link](https://www.amazon.de/dp/B08V11Z88Q)]
- SCD41 Sensor Module [[link](https://de.aliexpress.com/item/1005008697094102.html)]
- Tiny 3pin Boost Converter [[link](https://www.amazon.de/dp/B07ZDJPMPJ)]
- Jumper Pins [[link](https://de.aliexpress.com/item/4000583368141.html)]
- 2x2 Pin Header
- 1x4 Pin Header, trimmed
- 2x 200k Ohm Resistors
- 2P Micro JST Connector [[link](https://de.aliexpress.com/item/1005005278731006.html?spm=a2g0o.order_list.order_list_main.114.45fc5c5fxZC39Y&gatewayAdapt=glo2deu)]
- PCB (files included in [PCBs/CO2 Sensor PCB](PCBs/CO2%20Sensor%20PCB/)), e.g. manufactured by Aisler
- Soldering Iron and solder
- USB C cable

**Open ToDos and Known Bugs:**

- In battery mode, the sensor will freeze upon being unplugged and stay frozen, until power via USB is supplied and the device restarted. The reason and a potential fix is still unknown.
- Daytime schedule to adjust the LED brightness based on hours. I tried to do so within the ESP Code itself, but all my efforts did not trigger, so I resorted back to manually adjusting the LED brightness in the code. If you find a working solution, please reach out to me!
- Zigbee support. As the ESP32-C6 is capable of communicating via Zigbee, this would be a perfect way to optimise battery life. However, the Zigbee support [[check out their GitHub Repo!](https://github.com/luar123/zigbee_esphome)] did not really work in my setup and I was not able to pair the device. Also, if you find a working solution, please reach out to me and share your code.

## Gallery

<table>
  <tr>
    <td align="center" width="33%"><a href="docs/photo_2026-02-03_23-48-39%20(3).jpg"><img src="docs/photo_2026-02-03_23-48-39%20(3).jpg" width="260" alt="Wired sensor on the wall, status LED red"></a></td>
    <td align="center" width="33%"><a href="docs/photo_2026-02-03_23-48-39.jpg"><img src="docs/photo_2026-02-03_23-48-39.jpg" width="260" alt="Sensor in a translucent case showing the PCB, status LED green"></a></td>
    <td align="center" width="33%"><a href="docs/photo_2026-02-03_23-48-39%20(2).jpg"><img src="docs/photo_2026-02-03_23-48-39%20(2).jpg" width="260" alt="Wired sensor on the wall, status LED white"></a></td>
  </tr>
  <tr>
    <td align="center" width="33%"><a href="docs/cad.PNG"><img src="docs/cad.PNG" width="260" alt="CAD model of the case with the assembled PCB"></a></td>
    <td align="center" width="33%"><a href="docs/pcb%203d%201.PNG"><img src="docs/pcb%203d%201.PNG" width="260" alt="3D render of the PCB, top side"></a></td>
    <td align="center" width="33%"><a href="docs/photo_2026-02-03_23-48-39%20(4).jpg"><img src="docs/photo_2026-02-03_23-48-39%20(4).jpg" width="260" alt="Soldering the ESP32-C6-Supermini onto the PCB"></a></td>
  </tr>
  <tr>
    <td align="center" width="33%"><a href="docs/photo_2026-02-03_23-48-40%20(2).jpg"><img src="docs/photo_2026-02-03_23-48-40%20(2).jpg" width="260" alt="Open case with the assembled PCB and SCD41 sensor"></a></td>
    <td align="center" width="33%"><a href="docs/photo_2026-02-03_23-48-40%20(3).jpg"><img src="docs/photo_2026-02-03_23-48-40%20(3).jpg" width="260" alt="Assembled sensor on the desk, status LED red"></a></td>
    <td align="center" width="33%"><a href="docs/photo_2026-02-03_23-48-40.jpg"><img src="docs/photo_2026-02-03_23-48-40.jpg" width="260" alt="Bare PCB with pin headers in a PCB holder"></a></td>
  </tr>
  <tr>
    <td align="center" width="33%"><a href="docs/photo_2026-02-03_23-57-40%20(2).jpg"><img src="docs/photo_2026-02-03_23-57-40%20(2).jpg" width="260" alt="Assembled sensor on the desk, powered via USB C"></a></td>
    <td align="center" width="33%"><a href="docs/schematic.PNG"><img src="docs/schematic.PNG" width="260" alt="Schematic"></a></td>
    <td align="center" width="33%"><a href="docs/pcb%203d%202.PNG"><img src="docs/pcb%203d%202.PNG" width="260" alt="3D render of the PCB, bottom side"></a></td>
  </tr>
</table>
