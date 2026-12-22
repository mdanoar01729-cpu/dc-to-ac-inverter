# dc-to-ac-inverter
Push-pull 12V DC to 220V AC inverter using a PWM IC, MOSFETs and transformer
# DC to AC Inverter

Push-pull inverter that converts 12V DC to 220V AC to power a bulb.

![Inverter](inverter.jpg)

## How It Works
1. The SG3525 generates two alternating PWM signals
2. The signals switch two MOSFETs in turn
3. The MOSFETs drive the 12-0-12 V side of the transformer
4. The transformer steps the voltage up to supply the bulb

## Main Components
- SG3525 PWM controller
- 2 power MOSFETs
- 12-0-12 V, 3 A transformer (220 V side used as output)
- Potentiometer
- Bulb holder

## Safety
The output is high voltage and can be lethal. Do not touch the output
terminals while the circuit is powered.
