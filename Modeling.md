[Motor Datasheet](http://www.greenpower.beamweb.co.uk/files/TechnicalInfo/GreenpowerF24PerformanceGraph.pdf)

Motor Sprocket radius Rm = 1.8 cm (rough measurements)
Axel Sprocket radius Ra = 10.5 cm
Wheel radius Rw = 25 cm
mass of cart and driver m = (120+50+110)/2.2 kg = 130 kg

# Starting from Rest
### No Friction
Maximum Motor Torque = 13.5 Nm
max Torque at the wheel = max axel torque = max motor torque * axel sprocket radius / motor sprocket radius
max acceleration = max Fnet/m = max net Torque / (wheel radius * mass)
max acceleration = 2.4 m/s^2

### Including Friction
Rolling friction is modeled as the normal force times a coefficient (that depends on tire pressure), where 0.05 was used by [Chipping Sodbury](http://www.greenpower.beamweb.co.uk/files/TechnicalInfo/GreenpowerScience/) = Ff = 0.05(130)10 = 65 N
max acceleration = (max net Torque/ wheel radius - rolling friction)/mass = (280N - 65N)/130kg= 1.65 m/s^2.  This compares very well with data collected while racing.

# Maximum Speed 
### Ignoring Air Drag
Torque at wheels/Rw = rolling friction, since there's no net force
Tm*Ra/(Rm*Rw) = 65 N
Tm = 2.8 Nm
From the motor datasheet, this torque corresponds to a rotation speed of about 1700 rpm.  For every revolution of the motor, the wheel rotates 1.8/10.5 = 0.17 times, so the wheel rotation speed would be 291 rpm, or 30.5 rad/s.  This corresponds to a cart speed of 30.5 rad/s * 0.25 m = 7.6 m/s, a little lower than the 8.5 m/s that has been measured from a race.
Even better, a function between torque and rotation speed of the motor can be determined from the datasheet.  Tm = (215-Wm)/15.5, where Wm is the rotation speed of the motor, and using basic metric units.
The relationship between motor speed and cart speed is v = Wm*Rm*Rw/Ra.

Doing all the substituting and defining b = Rm*Rw/Ra = 0.0428 m, v = b*(215-b*15.5*Ff) = 7.4 m/s

How about a model of velocity with time?  [Check it out](https://www.desmos.com/calculator/b2fnzosuz1) in Desmos, based on gear ratios, the torque/speed model of the motor, the wheel radius, etc.  Work shown in this [photo](https://github.com/bradenib/GreenpowerUSA/blob/master/Modeling%20and%20Theory/velocity_model.jpg?raw=true).  v = A/B(1+e^(-Bt)), where A and B are constants that depend on the configuration of the car.  Details in Desmos or the image.

<img src="https://github.com/bradenib/GreenpowerUSA/blob/master/Modeling%20and%20Theory/velocity_model_graph.png" width="300" height="300">

Checking the alignment data, the deceleration due to rolling friction was 0.0772 m/s^2, so the coefficient of rolling friction was around 0.00772, much lower than the researched value used above, 0.05.  Updating the model results in a maximum speed of around 9.0 m/s, just over our observed maximum speeds.

### Air Resistance

With air resistance, check out [Desmos](https://www.desmos.com/calculator/ooxhxegoer).  The solution to the differential equation is ugly, and a solution in terms of velocity wasn't working out, but we can still see that with reasonable assumptions (cross setional area of 0.4 m^2, drag coefficient of 0.7) drag only drops the top speed by about 0.3 m/s.

### Absolute Maximum
The absolute maximum speed with current gearing will be hard to improve, playing with Desmos.  The most significant chages to maximum speed will come from playing with the gear ratio.