# Meaning of the parameters

[Elm's page](http://elm-chan.org/works/smc/report_e.html) gives a basic overview about the control parameters. Let me add some detail here.



This is his schematic overview of SMC3:
![schematic overview of SMC3 by Elm Chan, CC-BY-3.0](http://elm-chan.org/works/smc/rs/zblock3.png)
Please note that the parameter numbers for the torque limit (should be P4) and Eg, the back-EMF feedback gain (should be P5) are interchanged.


## Measurement units

Values are either 16 bit integer (u16/s16) or 8.8 fixed point values (u8.8/s8.8). To convert a rational number into a 8.8 fixed point value, simply multiply it by 256. The rational value 1.5 is entered and stored as the decimal value 384.

- positions are referenced in encoder counts (which is different from encoder pules, see below)
- speed is in counts/millisecond, which is means kHz. Normally just a 16 integer, except for the P6 parameter which is treated as u8.8
- voltage is expressed as a fraction of the maxium motor suppy voltage. The range is [-1.0;+1.0] which corresponds to [-256:+256]. Think of it as a 8 bit PWM value plus one bit for the sign.
- torque means the motor current. Expressed as a fraction of the stall current, similar to the voltage.
- gains are just numbers as 8.8 fixed point.

