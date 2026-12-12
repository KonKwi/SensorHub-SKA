
# SensorHub PCB
<h2>Overview</h2>
<p1>This project was created as an recruitment project for Students' Space Association (SKA).
The purpose of the board is to gather signals from connected external sensors (up to 4) and send them to connected device. 
</p1>
<p></p>
<p>The operating unit of the board is Raspberry Pi Pico connected with the board via female headers. Such decision enables fast change of the malfunctioning unit, without the need of changing the whole board.</p>
<p></p>
<p>Raspberry Pi Pico receives signal from sensors using I2C protocol and passes it via CAN controller MCP2515 and CAN transceiver MCP2542FD. Futher, signal travels using CAN lines and is delivered to the destination via Molex Micro-Fit 3.0 connector.</p1>
<p></p>
<p>Molex Micro-Fit 3.0 connector is also used to provide power to all components on the board from the external power supply. </p>
<h2>Schematic</h2>
<p>The schematic of the board can be found <a href="SensorHub Schematic.png">here</a>.</p>
<h2>Datasheets</h2>
<p>Below are listed datasheets of key components of the board:</p>
<ul>
<li><a href="https://pip-assets.raspberrypi.com/categories/814-rp2040/documents/RP-008371-DS-2-rp2040-datasheet.pdf">Raspberry Pi Pico</a>.</li>
<li><a href="https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP2515-Family-Data-Sheet-DS20001801K.pdf">CAN Controller MCP2515</a>.</li>
<li><a href="https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP2542FD-MCP2542WFD-4WFD-Data-Sheet-DS20005514C.pdf">CAN FD Transceiver MCP2542FD</a>.</li>
</ul>
<h2>PCB Layout</h2>
<img src="SensorHub PCB Layout.png" alt="" width="550"/>
<h2>PCB Dimentions</h2>
<img src="SensorHub PCB Layout.png" alt="" width="550"/>
