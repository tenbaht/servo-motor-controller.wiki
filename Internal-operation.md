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

## Meaning of the parameters

### P0 velocity limit

All speeds for J and G commands are clamped to this value. Set this to the
highest speed allowed for regular use. Keep the braking distance in mind
when choosing this. counts/ms (kHz), u16, mode 3.

Useful range: 1 up to the highest speed your machine can still brake safely
without damaging anything, even for repeated use. Start conservative and
choose wisely.


### P4 torque limit

Specifies the maximum allowed motor current as a fraction of the stall
current. (mode 2, 3)

Useful range is [1:240] (as u16), meaning ]0:15/16] (as u8.8).

(see below why the maximum is 15/16 and not one)


### P5 EG compensation gain

Unit V/V/cnt/ms = 1/kHz = 1000s (strange, isn't it?), u8.8, mode 1,2,3

P5 is the 'generated voltage (expressed as a fraction of the maximum motor
voltage) per encoder count per millisecond'. This is specific for every
motor and depends on the decoder resolution, the supply voltage and the
driver losses. It is easy to [measure with a storage
oszilloscope](measuring-p5) or can be [calculated from the
datasheet](#calculation-of-p5).

Useful range: Hard to tell. Depends on so many things. But easy to measure.

### P6 motion speed

The top speed of ramped velocity profiles for moves with the G0 command.
In contrast the other speed values this is treated as a unsigned 8.8
allowing for very fine grained control. (mode 3)

Useful range is [0:P0*256] (as u16), meaning [0:P0] (as u8.8).



### P7 acceleration

Acceleration for G0 moves in counts/(ms)^2. Again, this is an unsigned 8.8
value for fine control. (mode 3)



#### encoder resolution
The datasheet specifies the resolution of the physical line pattern. "150
lpi" actually means 150 line pairs of black and white strips per inch, "400
lpr" means 400 line pairs per revolution. These are the numbers Elm refers
to in his parameter calculation formulars.

#### encoder counts
The software decodes the two encoder encoder outputs and generates 4 counts
per line pair. A 150 lpi encoder results in 600 position counts per inch.
Signed 24 bit.

#### speed
Is measured and specified as the frequency of the encoder counts in kHz (or
counts/ms if you prefer). The internal loop runs every millisecond and speed
is simply the number of encoder counts since the last run. Unsigned 16 bit.

#### motor voltage/torque/back-EMF-Voltage
Is specified as a proportion of the full scale value. The voltages refer to
the maximum output voltage of the motor driver. This is the supply voltage
minus the driver losses.

These numbers are represented as a signed fixed point 8:8 value. They
are by definition smaller than one. That means the higher byte is only the
sign and the lower byte contains the actual value.

