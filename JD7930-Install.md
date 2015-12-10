Documenting the hardware installation in a John Deere 7930

[Wiring Diagram](http://www.schematics.com/project/pixhawk-tractor-wiring-24753/)
![](https://github.com/mattdreimer/AutonomousGrainCart/blob/master/Images/Schematic.png)

[Shuttle Shift software](https://github.com/mattdreimer/AutonomousGrainCart/blob/master/TractorControls/Brand/John%20Deere/7930/ShuttleShift/ShuttleShift.ino) This should be run on an [Arduino Pro Mini](https://www.arduino.cc/en/Main/ArduinoBoardProMini) mostly to save space but also becuase it is easy to solder the wires on for a more robust connection.

Much disassembly must be done. Steering wheel removed and then steering column taken apart so access can be gained to the wires connected to the shuttle shift. Then cut the wires labeled in the arduino code by color blue white green and brown. colorIn comes from switch to arduino colorOut goes from arduino to wires leading down steering column.
![](https://github.com/mattdreimer/AutonomousGrainCart/blob/master/Images/DSC_0046Web.JPG)

The finished product could easily be tucked away in the steering column.  I left mine out so I can more easily make changes as I have not settled on a final design.  I also left the programming header in place in case I need to change the software. Note that in this image the yellow wire is the brown wire.  (Didn't have any brown wire available.)
![](https://github.com/mattdreimer/AutonomousGrainCart/blob/master/Images/DSC_0148Web.JPG)