Voltage controlled oscillators (VCOs) contain temperature sensitive components that directly affect the tuning of the oscillator. Digital tuning control mitigates the temperature sensitivity of a traditional VCO. A digital control circuit paired with analog signal generators forms a digitally controlled oscillator (DCO).

# Digitally controlled oscillator (DCO) features:
* Analog signal path 
* Digital oscillator tuning controlled by Arduino Nano
* Saw-tooth wave out (+/- 10 V)
* Variable pulse-width rectangular wave out (+/- 10 V)
* Frequency control between 33-7902 Hz either by an analog control voltage (CV = + / - 5 V) or by MIDI note-on messages.

![picture](https://github.com/zuck555/synthia/blob/master/DCO/dco-1-sch.png)
The schematic can be optimized for part selection, I didn't bother changing op amps to both units (A and B) within the TL072 op amp, I just kept copying them. If you want to use the design, it is recommended to fix this to minimize IC count.
 
# Table of contents:
- [Digitally controlled oscillator (DCO) features:](#digitally-controlled-oscillator--dco--features-)
- [Saw-tooth oscillator](#saw-tooth-oscillator)
  * [Maintaining a constant amplitude](#maintaining-a-constant-amplitude)
    + [Component considerations](#component-considerations)
  * [Digital frequency control](#digital-frequency-control)
    + [MIDI control of DCO](#midi-control-of-dco)
    + [Analog CV control of DCO](#analog-cv-control-of-dco)
  * [Signal output conditioning](#signal-output-conditioning)
- [Variable pulse-width rectangle wave generator](#variable-pulse-width-rectangle-wave-generator)
- [Uploading the firmware](#uploading-the-firmware)

# Saw-tooth oscillator
The heart of this DCO is an RC integrator with a digitally controlled charge voltage input and reset transistor. The charge voltage input replaces the traditional transistor based exponential converter and instead uses a calculated value that is stored in the Arduino controller. The base of the reset transistor is also controlled digitally by the Arduino controller. 

There are two major parameters that I consider essential to a DCO:
* Constant amplitude across the entire operating range
  - Maximum amplitude is governed by component choice and charge current
* Wide and stable tuning range 
  - Frequency range is limited by component choice and charge current

## Maintaining a constant amplitude
The maximum amplitude that the integrator circuit can reach is limited by the available charge current (set by charge voltage through R6). This charge voltage has to be variable, creating a variable charge current that flows into the integrating capacitor, C1. To keep the amplitude the same over the operating range, the charge current has to be increased as the DCO increases in frequency.

I wanted to make the maximum frequency = B7 (7902 Hz), so I used that as a starting point for the calculations.

Since the voltage also has to be variable, I used a PWM pin on the Arduino. I placed a low pass filter with a cutoff of about 10Hz in between the PWM pin and the RC integrator so that the charge voltage appears as a DC voltage rather than a square wave. The low pass filter consists of R5 and C5. I measured the maximum voltage output of the PWM pin through the filter using `analogWrite(D3, 255)`. The maximum value was about 4.736V. 
### Component considerations
The values of R6 and C1 were chosen to simplify the RC integrator equation. The value of R6 limits the maximum charge current in combination with the maximum charge voltage that is limited by the Arduino (the low pass filter's resistor is of a much lower value than R6 so it does not impact the available charge current).

I'm going to skip the derivation of the basic RC integrator circuit and go right to a simplified form of it. Supporting theory [here](https://www.electronics-tutorials.ws/opamp/opamp_6.html).

![equation](http://latex.codecogs.com/png.latex?V_{out}&space;=&space;\frac{-1}{R6&space;*&space;C1}&space;V_{in}t "RC integrator equation simplified")

So far we know:

R6 = 100kOhm

C1 = 100nF

Vin = 4.736 V

and t = 1 / 7902 Hz = 126.55 us

Solving this equation using these values:

![equation](http://latex.codecogs.com/png.latex?V_{out}&space;=&space;-&space;(100)(4.736&space;V)(126.55&space;\mu&space;s)&space;=&space;-60mV "Solved integrator equation at max frequency")

At B7, the DCO will have a maximum amplitude of -60mV. This is due to the inverting nature of the circuit. 

The minimum frequency is solved a similar way. This time we will change Vin to the minimum charge voltage that the PWM pin can output, that will be `analogWrite(D3, 1)` which measures to be about 18mV (4.736/256). 

Solving the same equation, this time for frequency:

![equation](http://latex.codecogs.com/png.latex?-&space;(100)(0.018&space;V)(\frac{1}{f_{min}})&space;=&space;-60mV "min frequency calculation")

Fmin ends up being equivalent to 33 Hz.

## Digital frequency control
As calculated [here](https://github.com/azucker55/synthia/wiki/Digitally-Controlled-Oscillator-%28DCO%29/_edit#maintaining-a-constant-amplitude) the operable frequency range for this DCO is 33-7902 Hz. To keep a constant amplitude across this range, the charge voltage has to be correlated to the frequency. I did this by solving the equation once for each discrete note in the MIDI note list. That way each MIDI note has a corresponding charge voltage and frequency pair. The MIDI note frequency values are stored in the float array `notes[]`. The reciprocal period of these notes are stored in float array `calcPeriod[]`. The charge voltage is converted from a DC voltage to a rounded PWM value between 0-255 inside of the int array `chargePWM[]`. All three arrays are ordered the same and have the same number of entries, and therefore the array index is what provides correlation between the three arrays. The array index is also correlated to standard [MIDI note numbers](http://www.inspiredacoustics.com/en/MIDI_note_numbers_and_center_frequencies) where the first entry , `notes[0]`= 8.18 Hz.

The digital tuning of the oscillator is realized by the `calcPeriod[]` array and the hardware timer `Timer1`. When a new note is triggered, `calcPeriod[]` is set to the corresponding note index, and `Timer1.setPeriod()` is set to the same index value as `calcPeriod[]`. The timer is then reset at every new note to prevent any glitching sounds. 

The note value can be controlled either directly by MIDI, or by an analog control voltage. When controlling by an analog CV, the output frequency is still quantized to discrete notes governed by standard MIDI note numbers. 

### MIDI control of DCO
MIDI messages are sent through a standard MIDI receiver circuit (consisting of J5 and related components) and the messages are transmitted directly to the RX pin of the Arduino. The frequency will only change if a MIDI note on message is received. Other forms of pitch control over MIDI are currently unsupported. 

A MIDI event consists of three bytes, a control byte, a note byte, and a velocity byte. Only note on and note off events are supported at this time. A note on event is triggered when the control byte = 144. A note off event is triggered when the control byte = 128. The value of the note byte is stored in a variable called `note` which is then used as the index for both the `chargePWM` array which controls the charge voltage pin (D3) and `calcPeriod[]` which controls the reset frequency pin (D9). 

Switching between MIDI control and analog CV control sometimes causes communication issues, a reset of the Arduino can help. Using both control methods at the same time is not currently supported. 

### Analog CV control of DCO
This control method is more experimental. I have not tested it as much as I have tested MIDI control. Theoretically, it should still produce reasonable results. Interpolation between notes is not supported, so even with analog control voltage, a quantized frequency will be generated. 

U1A and associated components form an AC coupled signal conditioning circuit that will convert +/-5V to a +/-2.5V with +2.5V center bias so as to not harm the ADC of the Arduino. A larger input signal will risk damaging the ADC since there is no protection on the input at this time. 

In the firmware, a [moving average filter](https://www.analog.com/media/en/technical-documentation/dsp-book/dsp_book_Ch15.pdf) is implemented to prevent voltage instabilities from changing the pitch. I added this because I did not have a very stable CV to test with. To remove you can set `MAFLENGTH` to 1.

When the control source switch is `HIGH`, MIDI note on messages are used for frequency control. When the control source switch is `LOW` the analog CV is used for frequency control.

## Signal output conditioning
The basic saw-tooth core will generate in tune sawtooth waves, but the signal is not suitable for eurorack levels. 
The output of U2A is a [0 mV] - [-60 mV] ramp wave.
C4 AC-couples the ramp wave, creating a 30mVp-p signal centered about 0V, and inverting amplifier U3A and associated components amplify and invert the signal with a gain of 330x to +/-10V. A 1k current limiting resistor is placed before the output jack.

# Variable pulse-width rectangle wave generator
A variable set point comparator is used as a simple rectangle wave generator. It uses the saw-tooth output from U3A as an input. When RV1 is centered, a 50% duty cycle square wave is output at the same frequency as the saw-tooth wave. The set point and therefore the pulse-width of the comparator can be modified by changing the wiper position of RV1. This comparator will output a signal of approximately +/-12V (the value of the power rails) which is a little too high for eurorack signal levels. U6A attenuates and inverts the signal to approximately +/-10V. A current limiting 1k resistor is also placed on the output before the jack. 

# Uploading the firmware
When uploading firmware to the Arduino, it is important to disconnect any wires or traces from the RX pin. Otherwise the code will not upload. If using MIDI as shown, disconnect the wire that is split between global net label `MIDI_TX`.