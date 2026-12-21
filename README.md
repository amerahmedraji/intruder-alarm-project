# Laser Beam Intruder Alarm

A transistor-based laser tripwire alarm built without a microcontroller. A KY-008 laser shines on an LDR; when someone breaks the beam, the alarm sounds a buzzer and lights a red LED, and keeps going for several seconds after the beam is restored.

## Schematic

![Circuit schematic of the laser beam intruder alarm](schematics/schematic.png)

## How it works

1. **Sensor:** the LDR sits at the bottom of a voltage divider (R1 + VR1 on top). With the laser on it, the LDR's resistance is low and the divider voltage stays below the transistors' turn-on point. When the beam is blocked, the LDR's resistance rises and the divider voltage jumps up.
2. **Flicker filter:** C3 across the LDR smooths out disturbances shorter than about 20 ms (lamp flicker, noise), so they don't trigger the alarm.
3. **Charger:** Q1 (2N2222) turns on and charges C4 through R3 (the alarm starts within ≈ 20 ms).
4. **Hold timer:** when the beam returns, Q1 switches off and blocks C4 from draining backwards. C4 slowly discharges through R2 into Q2's base, keeping the alarm on for several seconds before it fades out.
5. **Output:** Q2 (BC547B) switches the buzzer and the red LED (with R5), which are wired in parallel.
6. **Battery-OK light:** four 1N4148 diodes in series (≈ 2.6 V), R6 and a green LED across the supply. The LED is lit while the battery is above ≈ 4.6 V and fades out as it runs low.
7. **Supply filter:** C1 and C2 across the rails steady the supply when the buzzer switches on.

The laser runs from its own battery pack on the other side of the doorway. Its only link to the circuit is the beam.

## Parts list

| Ref | Part | Value / type | Notes |
|---|---|---|---|
| R1 | Resistor | 1 kΩ | Protects Q1 if VR1 is at 0 Ω |
| VR1 | Trimpot | 10 kΩ multi-turn (Bourns 3296) | Calibration; pin 2 is the wiper, pin 3 unused |
| LDR | Photoresistor | 5 mm (GL5528) | Inside a black tube to block room light |
| C3 | Electrolytic | 10 µF | Flicker filter |
| Q1 | NPN transistor | 2N2222 | Charger (collector to +) |
| R3 | Resistor | 2 × 200 Ω in parallel (= 100 Ω) | Limits the surge into C4 |
| C4 | Electrolytic | 1000 µF | Hold-timer capacitor |
| C5 | Electrolytic | Added in parallel with C4 | Longer hold time |
| R2 | Resistor | 4.7 kΩ | Sets hold time, feeds Q2's base |
| Q2 | NPN transistor | BC547B | Switches the buzzer and red LED |
| BZ | Active buzzer | Continuous tone (BTH5) | + side to the + rail, − side through R7 to Q2's collector |
| R7 | Resistors | 880 Ω (330 + 330 + 220 in series) | In series with the buzzer, lowers the volume |
| LED1 | Red LED | 5 mm | Alarm light |
| R5 | Resistor | 330 Ω | Red LED current limiter |
| D1–D4 | Diodes | 4 × 1N4148 in series | Battery-indicator threshold, stripes away from + |
| R6 | Resistor | 150 Ω | Green LED current limiter |
| LED2 | Green LED | 5 mm | Battery-OK light |
| C1 | Electrolytic | 100 µF | Supply smoothing |
| C2 | Ceramic | 47–470 nF | Fast-noise filter (optional) |
| Laser | KY-008 | 650 nm, 5 V | Own supply: 3 × AA |
| Power | Batteries | 4 × AA 1.5 V (≈ 6.6 V fresh) | Two 2 × AA holders in series |

## Products used

| Qty | Product | Used for |
|---|---|---|
| 1 | 2N2222 NPN transistor (TO-92) | Q1, C4 charger |
| 1 | BC547B NPN transistor (TO-92) | Q2, alarm switch |
| 4 | 1N4148 signal diode | Battery-light threshold |
| 1 | GL5528 photoresistor (LDR), 5 mm | Beam sensor |
| 1 | Bourns 3296W 10 kΩ multi-turn trimpot | VR1 calibration |
| 1 each | Resistors, 1/4 W carbon film: 1 kΩ, 4.7 kΩ, 330 Ω, 150 Ω | R1, R2, R5, R6 |
| 2 | 200 Ω resistor, 1/4 W | R3 (in parallel) |
| 2 + 1 | 330 Ω and 220 Ω resistors, 1/4 W | 880 Ω in series with the buzzer (volume) |
| 1 each | Electrolytic capacitors: 10 µF, 100 µF, 1000 µF (16 V) | C3, C1, C4 |
| 1 | Ceramic capacitor, 47–470 nF | C2 |
| 1 | Red LED, 5 mm | Alarm light |
| 1 | Green LED, 5 mm | Battery-OK light |
| 1 | Active buzzer, continuous tone (BTH5) | Alarm sound |
| 1 | KY-008 laser module, 650 nm, 5 mW | Beam |
| 7 | Philips AA 1.5 V zinc-chloride batteries | 4 for the circuit, 3 for the laser |
| 3 + 1 | 2 × AA battery holders + 1 × AA holder | Circuit pack (2 in series) and laser pack |
| 1 | Breadboard | Assembly |
| 1 set | Male-to-male and male-to-female jumper wires | Wiring, laser connection |
| 1 | Black straw / tube | Shields the LDR from room light |
| 1 | Digital multimeter | Testing and debugging |

## Key calculations

**Voltage divider** (R_top = R1 + VR1 ≈ 10 kΩ):

- Beam on (LDR ≈ 1 kΩ): 5 × 1 ÷ (10 + 1) ≈ **0.45 V**, so the alarm stays off
- Beam blocked (LDR ≈ 50 kΩ, in its tube): 5 × 50 ÷ (10 + 50) ≈ **4.2 V**, so the alarm triggers
- Without the tube, in a bright room (LDR ≈ 2 kΩ): ≈ 0.83 V, too close to the threshold. That's why the tube is needed.

**Protection resistor R1:** with VR1 at 0 Ω, the base current is (5 − 0.7) ÷ 1 kΩ = 4.3 mA, which is safe.

**Flicker filter:** τ = (10 kΩ ∥ 50 kΩ) × 10 µF ≈ 83 ms, so it takes ≈ 20 ms to reach the ≈ 1.3 V trigger point. Shorter blips are ignored.

**Charge surge:** 3.4 V ÷ 100 Ω ≈ 34 mA, within the 2N2222's rating. Charging τ = 100 Ω × 1000 µF = 0.1 s.

**Hold timer:** τ = R2 × C4 = 4.7 kΩ × 1000 µF = 4.7 s. Worst case (gain 100), full volume lasts ≈ 3.4 s; in simulation, with the real BC547B gain, about 7 s.

**Battery-OK threshold:** 4 × 0.65 V + 2.0 V (green LED) ≈ **4.6 V**.

## Simulation results

**LTspice** (6.6 V supply, transient run with a 10 ms flicker at 0.5 s and a 0.5 s beam block at 1 s):

To run it yourself, open [`simulation/laser_alarm_system.asc`](simulation/laser_alarm_system.asc) in LTspice and click Run.

![LTspice schematic](simulation/ltspice_schematic.png)

The LDR's value is hidden on the schematic to keep it readable. It is set to a time-based formula that simulates the beam:

```
R=if((time>0.5&time<0.51)|(time>1&time<1.5),50k,1k)
```

That is 1 kΩ with the beam on, and 50 kΩ (beam blocked) for a 10 ms flicker at 0.5 s and a 0.5 s block at 1 s.

![LTspice graph](simulation/ltspice_graph.png)

Traces: V(n006) = divider / Q1 base, V(n012) = C4, I(buzzer), I(D6) = red LED, I(D5) = green battery LED.

| Event | Divider voltage | Buzzer / red LED current | Result |
|---|---|---|---|
| Beam on | ≈ 0.6 V | 0 mA | Silent |
| 10 ms flicker | spikes to ≈ 1.1 V | 0 mA | Ignored (trigger ≈ 1.3 V) |
| Beam blocked | rises to ≈ 5.3 V | ≈ 38 mA / ≈ 14 mA | Alarm on, C4 charges to ≈ 4.3 V |
| Beam restored | back to 0.6 V | full until ≈ 6.8 s | Hold timer works |
| C4 runs low | 0.6 V | fades | Resets |

The green battery LED stays at ≈ 13 mA throughout.

In LTspice the buzzer is modelled as a 170 Ω resistor, so its current fades gradually. A real active buzzer contains an internal oscillator that needs a minimum voltage (about 3 V): it sounds at full volume until its voltage drops below that level (≈ 17.6 mA in the model), then stops instantly. The red LED has no such threshold, so it fades gradually in both simulation and reality.

**Tinkercad:** divider point reads **0.24 V** in bright light and **4.7 V** in the dark, with a hold of about 10 s before the buzzer and LED fade.

## Datasheet check

Each part was checked against its datasheet at the worst case: fresh batteries (6.62 V measured) and a warm room (40 °C).

| Part | Datasheet limit | In this circuit | Used |
|---|---|---|---|
| Q1 2N2222A | I<sub>C</sub> 600 mA, P<sub>D</sub> 625 mW, V<sub>EBO</sub> 6 V | 59 mA peak, 110 mW for ≈ 0.1 s, ≈ 3.6 V reverse | 10 %, 20 %, 60 % |
| Q2 BC547B | I<sub>C</sub> 100 mA, h<sub>FE</sub> ≥ 200 | 34 mA, needs 0.17 mA base (gets ≈ 0.7 mA) | 34 % |
| 1N4148 | I<sub>F</sub> 300 mA, V<sub>F</sub> ≤ 1 V at 10 mA | ≈ 12–15 mA, 0.65 V each | 5 % |
| Red / green LED | I<sub>F</sub> 30 / 25 mA, V<sub>R</sub> 5 V | 14 / 12–15 mA | 49 % / 62 % |
| GL5528 LDR | 100 mW, 150 V | ≤ 11 mW, ≤ 6.6 V | 11 % |
| 1/4 W resistors | 0.25 W | ≤ 72 mW (R3: 175 mW pulse only) | < 30 % |
| Electrolytic caps | rated voltage (16 V) | ≤ 6.62 V | 41 % |
| Active buzzer | Must run on the supply | Tested working at ≈ 6.4 V | ✔ |
| KY-008 laser | 3–5 V, < 40 mA | own 3 × AA pack (≤ 4.95 V) | ✔ |

Junction temperatures (T<sub>j</sub> = T<sub>a</sub> + P × R<sub>θJA</sub>, 200 °C/W) stay below about 62 °C, far from the 150 °C limit. Every part runs inside its datasheet limits.

## Building and calibration

Note: the buzzer must be an **active** type (it has its own oscillator and sounds on plain DC). A passive buzzer only clicks once when DC is connected, and needs a changing signal to make a tone. An SFM-27 intermittent buzzer was used at first and also works (DC 3–24 V); the final build uses a smaller continuous-tone active buzzer.

1. Connect the two 2 × AA holders in series (red of one to black of the other). The free red goes to the + rail and the free black to the − rail. Expect ≈ 6.6 V on fresh cells.
2. Build in stages and test as you go: supply capacitors, battery-OK light, divider, then the transistor stages.
3. Aim the laser down the black tube onto the LDR. Turn VR1 until the alarm goes quiet, then a few extra turns for margin.
4. Block the beam: the alarm sounds, then keeps going for several seconds after the beam returns.

### Changes made during the build

- **Buzzer volume:** a single 1 kΩ resistor in series with the buzzer made it quieter, but it was not reliable: the buzzer sometimes stayed silent when the beam was blocked, because it was left right at its minimum operating voltage (about 3 V). It was replaced with three resistors in series, 330 Ω + 330 Ω + 220 Ω = 880 Ω. This keeps the buzzer quieter and it now sounds every time.
- **Longer hold time:** a second capacitor was added in parallel with C4. Capacitors in parallel add up, so the R2 × C4 time constant increases and the alarm (especially the red LED) stays on longer after the beam returns to the LDR.

## Safety

- Never look into the laser or point it at anyone's eyes.
- Electrolytic capacitors must have their stripe (−) towards ground; reversed ones can overheat.
- Q2's collector must **not** connect to +.
- Check that nothing bridges the + and − rails before connecting the batteries.

## What I learned

- **Designing from requirements:** turning "sound an alarm when a beam is broken" into a voltage divider, a trigger threshold and a switching stage, and choosing every value by calculation.
- **Transistors in two roles:** Q1 as an emitter follower that charges a capacitor, and Q2 as a saturated switch, and why each needs a different base drive.
- **RC timing in practice:** using τ = R × C for both a flicker filter (≈ 20 ms) and a hold timer (several seconds).
- **Diodes as voltage references:** four forward-biased 1N4148s set a ≈ 2.6 V threshold, an alternative to the Zener diode we studied.
- **Reading datasheets:** the difference between absolute maximum ratings and typical values, checking current, voltage and power margins, and estimating junction temperature with T<sub>j</sub> = T<sub>a</sub> + P × R<sub>θJA</sub>.
- **Simulation vs. reality:** LTspice and Tinkercad matched the real circuit closely, but a model is only as good as its parts. The buzzer, modelled as a resistor, fades in simulation but cuts off instantly in real life.

- **Documenting a project:** writing it up clearly with schematics, calculations and results, and publishing it on GitHub.

## Files

- `schematics/`: circuit diagram
- `simulation/`: LTspice `.asc` file, schematic and graph screenshots
