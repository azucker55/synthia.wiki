This is a work in progress digitally controlled oscillator. 

An issue I have always had with traditional voltage controlled oscillators has been the temperature sensitivity and potential tuning issues related to the temperature. My solution for solving these tuning issues is to implement a digitally controlled oscillator (DCO). I'm pretty sure this type of oscillator was popular in the 80's.

Before diving into the details, let's start with a graphical road map. I'll describe each of the parts in detail later in an order that builds the DCO from the ground up.

*picture*

# Basic saw-tooth oscillator core
Let's begin with the basic analog oscillator core, a saw-tooth wave generator (triangle waves are the other common oscillator core architecture but I won't discuss that here). 
One way to make a saw-tooth wave oscillator is to create an RC integrator circuit with a reset switch that is triggered once the integrator's output reaches a certain point.

## RC Integrator
An RC integrator is an op amp circuit that _mathematically integrates_ its input. Basically we are integrating a constant voltage level to get a line with a slope which is determined by the components. 

![equation](https://latex.codecogs.com/png.latex?V_{out}&space;=&space;\frac{-1}{R1&space;*&space;C1}&space;\int_{0}^{t}V_{in}dt)

Let's assume we start with the output at 0V and we apply a control voltage at VIN of 1V. We know that an op amp needs to try to keep its inputs equal, in this case the reference voltage is the non-inverting input which is held at ground potential.
The voltage at the first terminal of R1 is converted to a current, i, through R1 and then begins to charge C1. As the current through R1 charges C1, the inverting input begins to rise in potential. To counter this, the output of the op amp starts to go negative in an attempt to balance the input potentials. Considering we are applying a constant current, we get a linear rise in voltage on the inverting input of the op amp meaning we get a linear fall in voltage on the output of the op amp. If left unattended, the op amp will eventually saturate to its negative rail, or at least close to it. This won't make that sweet buzzing sawtooth oscillator we are looking for.

## Adding a reset switch to the RC integrator
To make the integrator start again, we have to somehow get the output back to 0V and leave VIN at 1V. This is done by rapidly discharging the integrating capacitor C1. In the circuit, I have implemented a simple N-channel transistor to discharge C1.

*rc with reset*

# Digital control of saw-tooth oscillator core

I decided I wanted a constant amplitude saw-tooth wave across a certain frequency range, and so some equations had to be developed and solved. In a fully analog oscillator, this is inherently handled by the exponential converter (providing exponential charge current to C1) and a fixed value comparator of some sort in an elegant closed loop fashion. 
For the digital implementation, I have put all of the feedback into a microcontroller in an equation based approach. 

I just alluded to the two things that control the frequency of this type of oscillator: the charge current, i, and the timing of when the integrator is reset. When both of these parameters are synchronized, a constant amplitude saw-tooth wave is reliably generated. 

In this design, these equations are controlled by component selection, and the frequency range is limited by the possible charge current. In an Arduino, we are limited to about 4.7V output and the charge current is limited by R1 and the Arduino's allowable output current.

*equations here*

I chose to generate the charge voltage by using a PWM output on the Arduino, and filtering it through a passive low-pass filter so that the RC integrator circuit would see a DC charge voltage at VIN. 

The reset frequency is set by a timer inside of the Arduino, eliminating an external comparator to reset the integrator and instead relying on the Arduino's clock. The timer's period is set by the desired frequency, which is set by the control voltage going into the Arduino. In the current version, this control voltage is actually a MIDI note on signal, and is limited to discrete MIDI notes. It was just convenient to do it that way. With proper signal conditioning, an actual control voltage can be used to control the frequency in the same way. Theoretically, 10-bit pitch control could be realized if the in-built ADC is used for control voltage. I'd like to add that functionality eventually.

*code samples*

# Saw-tooth waveform conditioning for eurorack levels
First, to recap, we have now made an RC integrator with a reset transistor where capacitor charge current, i, and the reset transistor are both controlled digitally based on a MIDI input. This signal ranges from 0 - -1V, which is not particularly suitable for eurorack levels. The signal needs to be amplified up to +/-10V and also be centered about 0V for it to fit in with other eurorack signals.

#Saw-tooth wave shaping 
## Square wave with variable pulse-width
To make a variable-width rectangle wave with a saw-tooth wave as an input is not too complex. Essentially the circuit can be boiled down to a window comparator with a variable set point. That looks something like this:

*window comparator with variable set point*

## Triangle wave
The triangle wave shaper is a little more complex, and requires a bit of logic.