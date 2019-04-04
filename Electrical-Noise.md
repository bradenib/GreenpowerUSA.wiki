In this case, noise is defined as unwanted signals that mess up the Arduino.

The Arduino sometimes resets and the LCD often goes into a state of glichiness after the throttle button is released.  Capacitors were added to the power bus, then again on the LCD side, but the problem persisted.  See the [oscilloscope traces](https://github.com/bradenib/GreenpowerUSA/blob/master/Motor%20Noise.pdf), measured from the LCD power pins.

Knowing that diodes are often used to reroute inductive current spikes, I looked it up just to make sure and found this good feedback.  [diodes and capacitors for motors](https://electronics.stackexchange.com/questions/95140/purpose-of-the-diode-and-capacitor-in-this-motor-circuit)  It works very well.  The oscilloscope shows no more spikes, although there is likely another effect on a signal wire to the LCD because it does seem to briefly reset.

EDIT:  Still having trouble.  Another great [great resource](http://www.greenpower.beamweb.co.uk/groups/electronics/VoltageTransients/index.html)
* Put a diode and 100pF cap across motor (appropriate for THIS motor?  Depends on the frequency the motor spins?  Changing contacts?).  Resistance?
* Put a diode and 100pF cap across the input to the solenoid?
* Use Schottky diodes.  The power diodes I have may not be able to respond fast enough.  ****The power diodes do not respond fast enough, not regular ones nor high power (one rated to peak of 200 A, but for regular power line rectification).  When a little Schottky was used, it went up in a puff of smoke.  It responded!  High current Schottky diodes cost around $50. 
* Make connections to the battery.

Observations
* With the only noise filtering a 470 uF cap on the arduino power bus, the voltage drops to as little as 1V with a ringing waveform with 
** a period of 50 to 100 ns (~13 MHz) often lasting 80 us, but sometimes much less
** The period seems to be constant, everything else is a little variable

I cut the power to the switch, thinking it might be picking up the noise along the long wire to the front, and directly connected the battery to the arduino power rail.  No improvement.

Looking back at the Greenpower post on managing the spikes, I put a 1 uF cap in series with 10 ohms across the power rails (the only management) and it significantly improved the performance.  The Arduino seldom resets.  Strangely, the oscilloscope doesn't show a significant difference - still tons of noise and low voltages.