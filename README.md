
# SensorHub PCB

<h2>Overview</h2>
<p1>This project was created as an recruitment project for Students' Space Association (SKA).
The purpose of the board is to gather signals from connected external sensors (up to 4) and send them to connected device. 
</p1>
<p></p>
<p>The operating unit of the board is Raspberry Pi Pico connected with the board via female headers. Such decision enables fast change of the malfunctioning unit, without the need of changing the whole board.</p>
<p></p>
<p>Raspberry Pi Pico receives signals from sensors using I2C protocol and passes them via SPI protocol to CAN controller MCP2515 and CAN transceiver MCP2542FD. Futher, signal is converted into CAN protocol and delivered to the destination via Molex Micro-Fit 3.0 connector.</p1>
<p></p>
<p>Molex Micro-Fit 3.0 connector is also used to provide power to all components on the board from the external power supply (+5V DC). </p>

<h2>Schematic</h2>
<p>The schematic of the board can be found <a href="SensorHub Schematic.png">here</a>.</p>

<h2>Datasheets</h2>
<p>Below are listed datasheets of key components of the board:</p>
<ul>
<li><a href="https://pip-assets.raspberrypi.com/categories/610-raspberry-pi-pico/documents/RP-008307-DS-3-pico-datasheet.pdf">Raspberry Pi Pico</a>.</li>
<li><a href="https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP2515-Family-Data-Sheet-DS20001801K.pdf">CAN Controller MCP2515</a>.</li>
<li><a href="https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP2542FD-MCP2542WFD-4WFD-Data-Sheet-DS20005514C.pdf">CAN FD Transceiver MCP2542FD</a>.</li>
</ul>

<h2>PCB Layout and Dimensions</h2>
<img src="images/PCB%20Layout%20and%20Dimensions%20-%20SensorHub.png" alt="" width="550"/>

<h2>3D View</h2>
<img src="images/Top View 3d - SensorHub.png" alt="" width="550"/>
<img src="images/Side View 3d (2) - SensorHub.png" alt="" width="1000"/>
<img src="images/Side View 3d - SensorHub.png" alt="" width="1000"/>
<img src="images/Bottom View 3d - SensorHub.png" alt="" width="550"/>

<h2>Pinout of Molex Micro-fit 3.0 Connector</h2>
<img src="images/Molex Micro-Fit 3.0 Connector 3d.png" alt="" width="800"/>
<table>
  <tr>
    <td>CANL</td>
    <td>CANH</td>
  </tr>
  <tr>
    <td>+5V</td>
    <td>GND</td>
  </tr>
</table>

<h2>Pinout of I2C Connector</h2>
<img src="images/Sensor Connector View 3d.png" alt="" width="800"/>
<table>
  <tr>
    <td>GND</td>
    <td>SDA</td>
    <td>3V3 RPI</td>
    <td>SCL</td>
  </tr>
</table>

<h2>How to correctly connect Raspberry Pi Pico with a board</h2>
<p>!!! While inserting RPI into a board make sure its USB port is facing Molex Micro-fit Connector. 
  Otherwise pins will be uncorrectly paired, which may cause unproper behaviour of the whole board or even it's permanent damage. !!!</p>
<h2>RPI Pins</h2>
<p>For proper functioning of the board, it is required to program pins of Raspberry Pi Pico as follows:</p>

<h3>CAN Transceiver MCP2542FD</h3>
<ul>
  <li>STBY -> GP2</li>
</ul>

<h3>I2C lines</h3>
<ul>
  <li>SDA -> GP4</li>
  <li>SCL -> GP5</li>
</ul>

<h3>CAN Controller MCP2515</h3>
<ul>
  <li>INT -> GP9</li>
  <li>SCKL -> GP10</li>
  <li>MOSI -> GP11</li>
  <li>MISO -> GP12</li>
  <li>CS -> GP13</li>
</ul>


