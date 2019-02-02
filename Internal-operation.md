# Internal operation

The software is directly written in assembler. It is highly optimized and
very compact (only 1.8kB), but the documentation is sparse and the code not
too easy to understand. Here I try to add some documenation.


## Measurement units

- positions are reference in encoder counts (which is diffent from encoder
  pules, see below)
- speed is in counts/millisecond, which is means kHz. Normally just a 16
  integer, exept for P6 parameter which is u8.8
- voltage is expressed as a fraction of the maxium motor suppy
  voltage. The range is [-1.0;+1.0], in 8.8 fixed point that is -256 to
  +256. Basically just a 8 bit PWM value plus one bit for the sign.
- torque means the motor current. Expressed as a fraction of the stall
  current, similar to the voltage.
- gains are just numbers as 8.8 fixed point.

