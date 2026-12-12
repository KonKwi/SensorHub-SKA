
# SensorHub-SKA
<h2>Overview</h2>
<p1>This project was created as an recruitment project for Students' Space Association (SKA).
The purpose of the board is to gather signals from connected external sensors (up to 4) and send them to connected device. 
</p1>
<p></p>
<p>Raspberry Pi Pico receives signal from sensors using I2C protocol and passes it via CAN controller MCP2515 and CAN transceiver MCP2542FD. Futher, signal travels using CAN protocol and is delivered to the destination via Molex Micro-Fit 3.0 connector.</p1>
<p></p>
<p>Molex Micro-Fit 3.0 connector is also used to provide power to all components on the board from the external power supply. </p>
<h2>Schematic</h2>
<p>The schematic of the board can be found <a href="SensorHub Schematic.png">here</a>.</p>
