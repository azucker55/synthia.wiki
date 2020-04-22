This is a work in progress digitally controlled oscillator. 

An issue I have always had with traditional voltage controlled oscillators has been the temperature sensitivity and potential tuning issues related to the temperature. My solution for solving these tuning issues is to implement a digitally controlled oscillator (DCO).

I'd like to describe this circuit from the ground up since I believe starting with simple building blocks is the best way to describe the details of how a system works. I'm not going to cheap out on the math either, because frankly, why should I?

Before diving into the details, let's start with a graphical road map. I'll describe each of the parts in detail later in an order that builds the DCO from the ground up.

*picture*

## Basic Saw-tooth Oscillator
Let's begin with the basic analog oscillator core, a saw-tooth wave generator (triangle waves are the other common oscillator core architecture but I won't discuss that here). 
One way to make a saw-tooth wave oscillator is to create an RC integrator circuit with a reset switch that is triggered once the integrator's output reaches a certain point.

### RC Integrator
An RC integrator is an op amp circuit that _mathematically integrates_ its input. Basically we are integrating a constant voltage level to get a line with a slope which is determined by the components. 

*rc integrator pic*

Let's assume we start with the output at 0V and we apply a control voltage at VIN of 1V. We know that an op amp needs to try to keep its inputs equal, in this case the reference voltage is the non-inverting input which is held at ground potential.
The voltage at the first terminal of R1 is converted to a current, i, through R1 and then begins to charge C1. As the current through R1 charges C1, the inverting input begins to rise in potential. To counter this, the output of the op amp starts to go negative in an attempt to balance the input potentials. Considering we are applying a constant current, we get a linear rise in voltage on the inverting input of the op amp meaning we get a linear fall in voltage on the output of the op amp. If left unattended, the op amp will eventually saturate to its negative rail, or at least close to it. This won't make that sweet buzzing sawtooth oscillator we are looking for.

### Adding a reset switch to the RC integrator
To make the integrator start again, we have to somehow get the output back to 0V and leave VIN at 1V. This is done by rapidly discharging the integrating capacitor C1. In the circuit, I have implemented a simple N-channel transistor to discharge C1.

*rc with reset*

### Digital control of RC integrator with reset
This is where the digital factors start to come in! 

I decided I wanted a constant amplitude saw-tooth wave across a certain frequency range, and so some equations had to be solved since I implemented a digital reset for tuning stability. In a fully analog oscillator, this is inherently handled by the exponential converter (providing exponential charge current to C1) and a fixed value comparator of some sort in an elegant closed loop fashion. 
For the digital implementation, I have put all of the feedback into a microcontroller in an equation based approach. 

So I just alluded to two things that control the frequency of the oscillator: the charge current, i, and at when in the integrating function the integrator is reset. When both of these parameters are synchronized, a constant amplitude saw-tooth wave is reliably generated!

These equations are controlled by component selection, and the frequency range is limited by the possible charge current. In an Arduino, we are limited to about 4.7V.

*equations here*




