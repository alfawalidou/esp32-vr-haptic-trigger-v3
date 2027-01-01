# Xbox 360 rumble motor wiring — ESP32 and IRLZ44N

The single-motor bench test used GPIO17, an IRLZ44N, a 220 Ω gate-to-source resistor and a 1N5819 flyback diode. The two-motor layout below extends that circuit with a second motor in parallel. Only the single-motor setup has been tested. See the [current wiring guide](../../RUMBLE_WIRING.md) for the firmware settings.

## Illustrated diagrams

### Tested single-motor circuit

![Single Xbox 360 rumble motor driven by GPIO17](../../../assets/hardware/Rumble_vue_simple.png)

### Two motors in parallel

![Two motor positives on the motor supply and both negatives on the MOSFET drain](../../../assets/hardware/Rumble_2_moteurs_corrige.png)

### Detailed connections

![IRLZ44N pins, 220 Ω gate-to-source resistor and flyback diode polarity](../../../assets/hardware/rumble-detailed-corrected.svg)

With the IRLZ44N marking facing you and leads pointing down, its pins run left to right as follows.

| Pin | Connection |
| --- | --- |
| 1 · Gate | GPIO17 directly, plus one end of the 220 Ω resistor. |
| 2 · Drain | Both motor negatives and the unbanded end of the 1N5819. The metal tab also connects to drain. |
| 3 · Source | ESP32 GND, motor supply negative and the other end of the 220 Ω resistor. |

Connect both motor positives and the **banded end of the diode** to the positive motor supply. The illustrated bench setup powers the ESP32 over USB and uses the buck for the motors. Set the buck output to the voltage specified for the actual motors.

## Checks before using two motors

With power disconnected, check the MOSFET pinout, diode orientation and common ground. Verify the motor supply voltage before connecting the motors. Check the combined startup current against the buck rating, the flyback current against the diode rating, and the MOSFET temperature under load. At 3.3 V the 220 Ω resistor draws about 15 mA from GPIO17 while high. The IRLZ44N has no guaranteed on-resistance at that gate voltage.

## Firmware and historical context

GPIO17 controls rumble intensity by PWM. Trigger V3 maps the ForceTube RUMBLE channel (0x01) to this output and uses a 500 ms watchdog. The BTS7960 and its 1.5KE24CA TVS belong to the separate solenoid circuit.

The [earlier reconstruction](https://github.com/alfawalidou/esp32-vr-haptic-trigger-v3/blob/bfaf4cee984d74a85d59733e65d62407c1d7528a/docs/reference-original/trigger-v3/XBOX_RUMBLE_WIRING.md) records the original hardware assumptions and illustration audit.
