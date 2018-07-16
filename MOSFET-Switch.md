A MOSFET switch enables a microprocessor output to control a high current load.  

In this project, a Roborio output is being used to turn a motor on and off.
<br>
<br>
###  Switch
To start, let's look at controlling a motor with a switch.

Here is a diagram of a circuit to control a motor using a switch.

![Switch](/bearbotics2358/Endeavor/wiki/images/MOSFET/Switch_schem.png)

If the switch is closed, the circuit is complete, and current can flow from the battery to the motor and back to the battery.



The desire is to control the motor from the software on the controller.  Thus, what is needed is a controllable switch.  Or in other words, a switch that can be turned on and off by another circuit.

As a first step, lets look at a relay.
### Relay

![Switch](/bearbotics2358/Endeavor/wiki/images/MOSFET/Relay_schem.png)

The new component in the diagram is a Relay.  A relay is a controllable switch - it consists of a magnetic coil and a set of contacts.  By running current thru the coil, a magnetic field is created which causes the output switch to close.

In this case, by closing the switch, current flows from BAT2 thru the relay coil, energizing it and causing the relay's output contacts to close.  This completes the circuit of the Motor and BAT1.

<br>
But even a relay draws too much current to use directly with the Roborio.  And besides, we want an electronic switch.

One such device is a MOSFET.

### MOSFET Switch
A MOSFET Switch acts very much like a relay.  Here is a simplified diagram of the circuit:

![Switch](/bearbotics2358/Endeavor/wiki/images/MOSFET/MOSFET_simple_2_schem.png)

A MOSFET acts much like a relay.  If the voltage from the Gate to the Source is low, the Drain and Source act like an open switch.

![MOSFET Switch Open](/bearbotics2358/Endeavor/wiki/images/MOSFET/tran57.gif)


If the voltage from the Gate to the Source is high, the Drain and Source act like a closed switch.

![MOSFET Switch Closed](/bearbotics2358/Endeavor/wiki/images/MOSFET/tran58.gif)

Again, in our case this closes the circuit from BAT1 to the Motor.

![Switch](/bearbotics2358/Endeavor/wiki/images/MOSFET/MOSFET_simple_2_schem.png)

<br>
What are the other parts for?

R2 ensures that the MOSFET turns off.

R1 limits the input current to the Gate, protecting the MOSFET.
<br>

### MOSFET Complete Circuit
Here is the complete circuit that is being used:
![Switch](/bearbotics2358/Endeavor/wiki/images/MOSFET/MOSFET_2_schem.png)

So what are all of the other parts for?

The Blue LED gives an indication of the input, lighting when the Roborio is turning on the switch.

Diode D1 protects the Gate from any negative voltage.

The Red LED indicates that the switch is operating and power is being delivered to the Motor.

Diode D2 protects the MOSFET voltage rise at the output when the switch is opened.  In simple terms, the motor is an inductive load, and an inductor doesn't like an abrupt change in the current flowing thru it.  In this case, the voltage on the lead of the motor connected to the Drain of the MOSFET will rise.  Diode D2 allows this current to flow thru the motor, preventing the voltage at the Drain from rising much above the voltage of BAT1.

More detailed information on MOSFET switches can be seen here: https://www.electronics-tutorials.ws/transistor/tran_7.html