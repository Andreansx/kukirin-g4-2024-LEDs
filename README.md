# LED strips on kukirin G4 2024 powered from its own 67.2V battery.

On the driver, there is a wide connector for the taillight. 
It outputs a always present ~13V and also a ~4V output. 
Pin 5 seems to be GND, whereas pin 3 seems to be kind of a 5v VCC.   

As you can see below, there really is a ~5v DC output there:   

![pins5and3-0](./IMG_7436.JPG)
![pins5and3-1](./IMG_7437.JPG)    

However do not feel free to use those pins, even though the pin 3 seems to be unused.
If you do plug something into those pins, the motor will stop spinning, unless it sees at some point that no current is being drawn from pin 3, as you can see here:   

![pins5and3-2](./IMG_7425.webp)   
