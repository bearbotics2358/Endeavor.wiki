A MOSFET switch enables a microprocessor output to control a high current load.  

In this project, a Roborio output is being used to turn a motor on and off.
<br>
<br>
###  Switch
To start, let's look at controlling a motor with a switch.

Here is a diagram of a circuit to control a motor using a switch.

![Switch](/bearbotics2358/Endeavor/wiki/images/MOSFET/Switch_schem.png)

If the switch is closed, the circuit is complete, and current can flow from the battery to the motor and back to the battery.



The desire is to control the motor from a the software on the controller.  Thus, what is needed is a controllable switch.  Or in other words, a switch that can be turned on and off by another circuit.

As a first step, lets look at a relay.
### Relay

![Switch](/bearbotics2358/Endeavor/wiki/images/MOSFET/Relay_schem.png)

The new component in the diagram is a Relay.  A relay is a controllable switch - it consists of a magnetic coil and a set of contacts.  By running current thru the coil, a magnetic field is created which causes the output switch to close.

In this case, by closing the switch, current flows from BAT2 thru the relay coil, energizing it and causing the relay's output contacts to close.  This completes the circuit of the Motor and BAT1.

<br>
But even a relay draws too much current to use directly with the Roborio.  And besides, we want an electronic switch.

One such device is a MOSFET.

### MOSFET Switch
A MOSFET Switch acts very much like a relay.  Here is a simplified diagram:

![Switch](/bearbotics2358/Endeavor/wiki/images/MOSFET/MOSFET_simple_2_schem.png)

A MOSFET acts much like a relay.  If the voltage from the Gate to the Source is low, the Drain and Source act like an open switch.

![MOSFET Switch Open](/bearbotics2358/Endeavor/wiki/images/MOSFET/tran57.gif)


If the voltage from the Gate to the Source is high, the Drain and Source act like a closed switch.

![MOSFET Switch Closed](/bearbotics2358/Endeavor/wiki/images/MOSFET/tran58.gif)

