A MOSFET switch enables a microprocessor output to control a high current load.  

In this project, a Roborio output is being used to turn a motor on and off.
<br>
<br>

To start, let's look at controlling a motor with a switch.

Here is a diagram of a circuit to control a motor using a switch.

![Switch](/bearbotics2358/Endeavor/wiki/images/MOSFET/Switch_schem.png)

If the switch is closed, the circuit is complete, and current can flow from the battery to the motor and back to the battery.



The desire is to control the motor from a the software on the controller.  Thus, what is needed is a controllable switch.  Or in other words, a switch that can be turned on and off by another circuit.

As a first step, lets look at a relay.

![Switch](/bearbotics2358/Endeavor/wiki/images/MOSFET/Relay_schem.png)

