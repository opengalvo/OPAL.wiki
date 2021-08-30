Welcome to the Compact wiki!

We are working on giving the Maker community a solution for driving galvos in hobby projects.

OPAL - Is the firmware to use for driving digital galvos using XY2-100 protocol.
XY2-100 protocol specification can be found at using a google search which might lead you to this page: http://www.newson.be/doc.php?id=XY2-100.

 The OPAL FW is intended to:
* -Support Motion GCodes G0/G1/G28
* -Support G90/G91 Absolute/Relative coordinates
* -Support M3/(M4)/M5 to control the laser
* -Be slightly configurable to select
1. --some options for the laser signal
1. --configure some pins for SSR relays
1. --configure laser auto on/off with G1/G0
* -Support forwarding of GCodes to a slave controller (which can handle stepper motors and syncronize using M400)

Both goals and current implementation are moving... :)