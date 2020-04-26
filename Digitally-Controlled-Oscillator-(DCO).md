This is a work in progress digitally controlled oscillator. The beginning is a summary of the entire system, and the following parts will contain supporting information.

Voltage controlled oscillators contain temperature sensitive components that directly affect the tuning of the oscillator. This oscillator should remain in tune with a high precision. This solution contains analog audio outputs with digitally controlled oscillator tuning.

![picture](https://github.com/zuck555/synthia/blob/master/DCO/DIGITALCONTROLPORTION.PNG)

The entire Digitally Controlled Oscillator (DCO) features a completely analog signal path in combination with digital tuning of the audio source.  The signal path contains an analog integrator with digital reset, a variable set-point comparator, and two amplifying buffers. Pitch can be controlled either by an analog control voltage (CV) or by MIDI note-on messages.


Table of contents:
- [Basic saw-tooth oscillator core](#basic-saw-tooth-oscillator-core)
  * [RC Integrator Theory](#rc-integrator-theory)
  * [Adding a reset switch to the RC integrator](#adding-a-reset-switch-to-the-rc-integrator)
- [Digital control of saw-tooth oscillator core](#digital-control-of-saw-tooth-oscillator-core)
  * [Equations for constant amplitude output over a wide frequency range](#equations-for-constant-amplitude-output-over-a-wide-frequency-range)
    + [Amplitude control](#amplitude-control)
    + [Frequency control](#frequency-control)
- [Saw-tooth waveform conditioning for eurorack systems](#saw-tooth-waveform-conditioning-for-eurorack-systems)
- [Saw-tooth wave shaping](#saw-tooth-wave-shaping)
  * [Square wave with variable pulse-width](#square-wave-with-variable-pulse-width)
  * [Triangle wave](#triangle-wave)
  * [Sinusoid wave](#sinusoid-wave)


# Basic saw-tooth oscillator core
Let's begin with the basic analog oscillator core, a saw-tooth wave generator (triangle waves are the other common oscillator core architecture but I won't discuss that here). 
One way to make a saw-tooth wave oscillator is to create an RC integrator circuit with a reset switch that is triggered once the integrator's output reaches a certain point.

## RC Integrator Theory
An RC integrator is an op amp circuit that _mathematically integrates_ its input. Basically we are integrating a constant voltage level to get a line with a slope which is determined by the components. 

![picture](https://github.com/zuck555/synthia/blob/master/DCO/rc_integrator.PNG)

The actual equation of the RC integrator is as follows:

![equation](http://latex.codecogs.com/png.latex?V_{out}&space;=&space;-\frac{1}{R1&space;*&space;C1}&space;\int_{0}^{t}V_{in}dt "RC integrator equation")

Which simplifies to:

![equation](http://latex.codecogs.com/png.latex?V_{out}&space;=&space;\frac{-1}{R1&space;*&space;C1}&space;V_{in}t "RC integrator equation simplified")

Let's assume we start with the output at 0V and we apply a control voltage at VIN. We know that an op amp needs to try to keep its inputs equal, in this case the reference voltage is the non-inverting input which is held at ground potential.
The voltage at the first terminal of R1 is converted to a current, _i_, through R1 and then begins to charge C1. As the current through R1 charges C1, the inverting input begins to rise in potential. To counter this, the output of the op amp starts to go negative in an attempt to balance the input potentials. Considering we are applying a constant current, we get a linear rise in voltage on the inverting input of the op amp meaning we get a linear fall in voltage on the output of the op amp. If left unattended, the op amp will eventually saturate to its negative rail, or at least close to it. This will only happen once and won't make that sweet buzzy saw-tooth oscillator we are looking for. To make what is perceived as a tone, the integrator needs to be continuously reset.

## Adding a reset switch to the RC integrator
To make the integrator reset and start again, we have to somehow get the output back to 0V and allow the integrator to start again. Assume the charge voltage at VIN is constant. The reset is done by rapidly discharging (shorting) the integrating capacitor C1. In the circuit, I have implemented a simple N-channel transistor to discharge C1.

![picture](https://github.com/zuck555/synthia/blob/master/DCO/RC_INTEGRATOR_WITH_RESET.PNG)

# Digital control of saw-tooth oscillator core

I decided I wanted a constant amplitude saw-tooth wave across a certain frequency range, and so some equations had to be developed and solved. In a fully analog oscillator, this is inherently handled by the exponential converter (providing exponential charge current to C1) and a fixed value comparator of some sort in an elegant closed loop fashion. 
For the digital implementation, I have put all of the feedback into a microcontroller in an equation based approach. 

The two things that control the frequency of this type of oscillator are: the charge current, _i_, and the timing of when the integrator is reset. When both of these parameters are synchronized, a constant amplitude saw-tooth wave is reliably generated. 

In this design, these equations are controlled by component selection, and the frequency range is limited by the possible charge current. In an Arduino, we are limited to about 4.7V output and the charge current is limited by R1 and the Arduino's allowable output current.

## Equations for constant amplitude output over a wide frequency range
It would be nice if the oscillator stays the same amplitude over the whole frequency range. A few equations will help here.
The values in the integrator do not actually matter a whole lot. I chose easy ratios to keep the maths simple. On my Arduino, I measured a maximum output voltage of 4.736V. That will be used moving forward. 

I simply chose values for R1 and C1. 

R1: 100kOhm

C1: 100nF

These choices turn the time constant fraction in the front of the RC integrator equation into a nice easy 100.

### Amplitude control
The oscillator should have a constant amplitude across the entire operating range. That's requirement number one. This oscillator topology will be limited in amplitude at its highest frequency, so that's going to be our initial operating amplitude before any additional amplification.

I wanted to be able to hit B7 (~7902 Hz) with this DCO, so that's requirement number two. The maximum frequency is limited by the charge current that is set through R1 and by the Arduino's maximum output voltage because that is what dictates the "slope" of the saw-tooth. For controlling the charge voltage I am using one of the Arduino's default PWM pins, filtered through a passive RC low-pass filter with a cutoff at about 10Hz (formed by R2 and C2). As long as the cutoff is well below the PWM frequency, the output will approximate a DC value.

Let's return to that simplified integrator equation and plug in this maximum frequency value to find what the amplitude will be at the high end of the frequency limit based on the chosen component values. (Changing the resistor value will allow faster charging and higher amplitude.)

![equation](http://latex.codecogs.com/png.latex?t&space;=&space;\frac{1}{7902}&space;=&space;126.55&space;\mu&space;s "Time calculation")

Plug in:

![equation](http://latex.codecogs.com/png.latex?V_{out}&space;=&space;-&space;(100)(4.736&space;V)(126.55&space;\mu&space;s)&space;=&space;-60mV "Solved integrator equation at max frequency")

We have solved the maximum possible amplitude based on component selection and the Arduino's output voltage limits. Now we can back-solve this equation to find the minimum frequency possible while keeping the constant amplitude requirement.

The minimum charge current is dependent on the lowest non-zero voltage that the Arduino can output. Using the `analogOut()` function, a value of `1` (in a range of `0-255`) is approximately 18mV (4.736 / 256) with the maximum of `255` being equivalent to 4.736V.

Therefore, the minimum frequency that this DCO can hit while maintaining a constant amplitude across the entire frequency range is calculated by rearranging the above equation and solving for fmin.

![equation](http://latex.codecogs.com/png.latex?-&space;(100)(0.018&space;V)(\frac{1}{f_{min}})&space;=&space;-60mV "min frequency calculation")

Solving for fmin finally yields a total frequency range of 33-7902 Hz of digitally controlled saw-tooth waves all at a constant amplitude.

By solving this equation for VIN over this entire frequency range, we are halfway to having an in-tune, constant amplitude DCO core. Hint, solve VIN at all of the MIDI note frequencies (or for each discrete step within your desired frequency range).

### Frequency control
After solving over the frequency range, we have an idea of _where_ to reset the integrator and can control that by using the `chargeVoltagePin`. Now we need to understand _when_ to reset the integrator and how to control that using the `DcoResetPin`.

The reset frequency is set by a timer inside of the Arduino, specifically `Timer1`. The timer's period is set by the desired output frequency, which is set by the control voltage going into the Arduino. In the current version, this control voltage is actually a MIDI note-on signal, and is limited to discrete MIDI notes. It was just convenient to do it that way. With proper signal conditioning and well optimized live calculations, an actual control voltage can be used to control the frequency in the same way. (Actually the current version of the code can handle this. The output is just discrete like a keyboard, not smooth like a traditional VCO.)

In less words, the frequency is set when a MIDI note is read in and `Timer1` is set to that corresponding period. The charge voltage VIN is also adjusted based on this MIDI note and the constant amplitude calculations.

With these two parameters synchronized to change with the MIDI note, we have a well behaved saw-tooth generator. Although it may be well behaved, it needs additional signal conditioning so that it looks more like a proper saw-tooth oscillator that you would see in a eurorack system.

# Saw-tooth waveform conditioning for eurorack systems
The previous sections built up an RC integrator with a reset transistor where capacitor charge current, i, and the reset transistor are both controlled digitally based on a MIDI input. The signal's output amplitude is between 0 and -60 mV, which is not particularly suitable for eurorack levels. This output needs to be amplified up to +/-10V and also be centered about 0V for it to fit in with other eurorack signals.

The easiest way to do this is by sending the output into an inverting amplifier with a dc blocking capacitor in between the two. A gain of about 330x is needed to reach eurorack levels (+/-10V). This is easily implemented with an op-amp and dc blocking capacitor on the output of the DCO core.

# Saw-tooth wave shaping 
## Square wave with variable pulse-width
To make a variable-width rectangle wave with a saw-tooth wave as an input is not too complex. It is just a comparator with a variable set-point. If the set point is in the middle, you get a square wave with an amplitude equal to (or slightly less than) the op-amp supply rails. If it is set to either extreme, the pulse-width changes.

*window comparator with variable set point*

## Triangle wave

## Sinusoid wave