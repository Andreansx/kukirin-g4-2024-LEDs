# LED strips on kukirin G4 2024 powered from its own 67.2V battery.

A case study and how I found out where to power custom LEDs on Kukirin from.   

## TL;DR 

My first two ideas, on where to get the 5V from, were the [taillight connector](#taillight-connector) and [Main-Ctrl connector](#Main-Ctrl-connector), both of which are placed in the driver. The third idea, was to power the LEDs by the +5V pin on the Display connector on the main board. Fourth idea was the +5V line on the Brake Sensors. Final, working idea is +15V from Main-Ctrl wire, then a step-down converter to +5V and finally to LED strips.

> [!CAUTION]
> Before doing anything, check if your LEDs are powered by a 5V cable. You can do that by taking a multimeter and measuring the voltage on the output of the power supply for your LEDs. If your LEDs are powered by a 9V power supply, there should be a way of bypassing the power supply and powering the LEDs themselves, because most LED strips are 5V anyway.   
> Also, I am not responsible for any fried LEDs.
> Also, you need to have basic electronics knowledge, a small precision knife, soldering iron, and some cables.

> [!IMPORTANT]
> If you just want a how-to, scroll below to [Confirmed way](#confirmed-way).   

My LED strips are powered via a cable that looks like this:   
![power cable](./media/IMG_7438.webp)   
Which means that the LEDs are powered by a normal 5V USB port.
So all I need to do, is to find a 5V output somewhere on the kukirin and then connect the LEDs to that output rather than a USB port.   

I cut the cable and stripped the two lines from insulation:   
![powercable](./media/IMG_7440.webp)   


## taillight connector

On the driver, there is a wide connector for the taillight. 
It outputs a always present ~13V and also a ~4V output. 
Pin 5 seems to be GND, whereas pin 3 seems to be kind of a 5v VCC.   

As you can see below, there really is a ~5v DC output there:   

![pins5and3-0](./media/IMG_7436.JPG)
![pins5and3-1](./media/IMG_7437.JPG)    

However do not feel free to use those pins, even though the pin 3 seems to be unused.
If you do plug something into those pins, the motor will stop spinning, unless it sees at some point that no current is being drawn from pin 3, as you can see here:   

![pins5and3-2](./media/IMG_7425.webp)   

## Main-Ctrl connector

When the kukirin is powered off (the key in the ignition is in the OFF position), the Main-Ctrl connector does not provide any power line other than the 60v straight from the battery. 

> [!CAUTION]
> Do NOT try to plug LEDs into any pins on the Main-Ctrl connector, as you might have a chance of frying the hell out of your LEDs.  

![Main-Ctrl](./media/IMG_7439.webp)   

So sadly, there is no way to connect LEDs to the driver. I mean, I could take a step-down converter and plug it into the 60v line, but I don't have one, and I wanted to try a couple of different things.   

## Main board 

Another possibility is on the main board, which is located on the handlebar.   

### Display connector

The display connector has the following pins, left to right: GND, DIN1, CLK1, TOUCH, +5V. 
So it seems that I could plug into those two pins, take a long 20AWG cable and power the LEDs, located in the deck.   

This does work, as I tried it:   

![leds working](./media/IMG_7433.webp)

However, there might be a problem here with the current. There are 32 LEDs, so they will draw even 2 Amps. 
This much current being drawn in parallel to the display, might make the display not work.
So I won't use the power from the Display connector.   

### Headlight connector

![pins on main board](./media/IMG_7450.webp)   

Headlight connector on the other hand seems to be more promising. 
BUT be careful not to plug LEDs to the BAT pin, because on the BAT pin there is the full voltage of the battery present:   
![60v](./media/IMG_7442.webp)   

However, there is a +5V pin between LedR and LedL pins.
Measuring the voltage between LAMP ping and +5V pin shows that there is a 5V output present:   
![5v](./media/IMG_7447.webp)    

I wanted to use the +5V ping from the Headlight connector, but thank God that I measured the output with the lights turned off. 

Normally (lights on), the voltage between LAMP and +5V is 5.3V:   
![5.3v](./media/IMG_7454.webp)   

But with the lights off, the voltage reaches even 54v:   
![54v](./media/IMG_7457.webp)   

So the moment you turn the lights off, your LEDs get fried. 

# ~~1st confirmed way~~

> [!IMPORTANT]
> This sadly does not work fully. The LEDs will work, but when they are turned on, the hall sensor in the throttle will have issues, the main one being not being able to go full speed on the kukirin.   

Turn the main board over, you will be able to locate the Brake sensor connector. I use the right one (left side when board turned over):   
![board](./media/IMG_7453.webp)   

Look at the red rectangle. We will be working on two pins in that rectangle, the middle one and the leftmost one.   

You need to take a precision knife and gently scrape the protective surface on the copper traces as below:   

![copper traces](./media/IMG_7464.webp)   

Next, add some solder onto these two revealed copper surfaces. Remember to use flux   
![](./media/IMG_7467.webp)   

Then solder wires to those two points: 
![](./media/IMG_7468.webp)   

The finished soldering should look like this:   
![](./media/IMG_7472.webp)   

And as you can see, ~~everything works~~ everything works until you want to go full speed on RACE mode:  

![](./media/IMG_7471.webp)   

# confirmed way
> [!NOTE]
> step-down converter necessary   


On the main board, I saw that the Main-Ctrl connector has a 15V pin (green cable). 
This 15V output is available only when the ignition is in the ON position as it goes from the main board, through the Main-Ctrl cable to the driver, and to the taillight:   
![Main-Ctrl](./media/IMG_7485.webp)   

First I was thinking on soldering into the 15v pin on the main board:   
![main board 15v](./media/IMG_7481.webp)   

But I thought that the 15v must be available in the deck of the kukirin, since the Main-Ctrl cable goes there. 
And surely the stable 15V is available there:   
![15v in deck](./media/IMG_7482.webp)   

I cut into the green (+15V) and black (GND) cables and made a little something so I could use the power from those two cables without disrupting the taillight power:   
![something](./media/IMG_7488.webp)   

I got a LM2596 DC-DC step-down converter:  
![LM2596](./media/IMG_7522.webp)   

I connected it to the uncovered 15V line and by using the potentiometer, I set the output voltage to ~5V:   
![step-down converter](./media/IMG_7515.webp)   
![5v](./media/IMG_7519.webp)   

I soldered the step-down converter onto the board on which I have the 15V supply, and also I added a 470 microfarads 25V capacitor on the output, where I connected the cable to the LED strips. The finished module looks like this:   
![finished module](./media/IMG_7527.webp)   
![finished module](./media/IMG_7528.webp)   

![finished module](./media/IMG_7530.webp)   
