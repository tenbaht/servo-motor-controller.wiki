# Using the different modes

## Mode 0: PWM command

The S-value is directly used as the PWM value and output to the motor
driver.

The value is clipped to [-240;+240] to ensure a minimum duty ratio of
16/256 = 1/16 at all times to allow for the use of bootstraped drivers.

The clipped value is divided by two and centered around 120, for the high
and the low driver side:

- PWM_a = (val/2) + 120
- PWM_b = 120 - (val/2)

For Zero the very same pulse pattern is output to both PWM channels
resulting in zero motor voltage but keeping the bootstrap capacitors always
charged (if a bootstraped driver module is used).


## Mode 1: Torque control loop

This loop is not really a control loop but more of a forward compensation
loop. The idea is that the torque of a motor (not the speed) depends only on
the current. So in order to set a torque you want to set a current.

Usually, the current is measured directly and a simple control loop takes
care of it. SMC passes on this input and calculates the current based on
known motor properties and the current speed.

The idea is that every motor always acts as a generator. Always, not only
when you connect a light bulb to it. When the motor turns, it generates a
voltage that is propotional to the rotation speed. It doesn't matter if the
motor is driven by external forces or if it rotates itself because it is
driven by a voltage.

This generated voltage has the opposite polarity of the driving voltage.
This fact is the reason why a motor has a set speed for every input voltage.
It accelerates further and further, up to the point where the self-generated
voltage exacty counter-acts the driving voltage.

External load slows the rotation down which reduces the self-generated
counter-voltage, leaving more voltage for the internal resistance Ri,
resulting in a higher current consumption - that's where the energy for
driving the load comes from.

