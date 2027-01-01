# Rumble motor and IRLZ44N wiring

## Tested single-motor connection

![Single Xbox 360 motor driven by GPIO17 through an IRLZ44N](../assets/hardware/Rumble_vue_simple.png)

With the IRLZ44N marking facing you and its leads pointing down, the pins from left to right are gate, drain and source.

| Connection | Wire to |
| --- | --- |
| Gate (1) | ESP32 GPIO17. Connect the 220 Ω resistor between gate and source. |
| Drain (2) | Motor negative and the unbanded end of the 1N5819 diode. |
| Source (3) | ESP32 ground and motor supply negative. |
| Motor positive | Motor supply positive and the banded end of the 1N5819 (cathode). |

Use a supply rated for the motor. The 220 Ω pull-down draws about 15 mA while GPIO17 is high. The IRLZ44N has no guaranteed on-resistance at 3.3 V gate drive. This diagram records the single-motor bench test.

## Two motors in parallel

![Corrected wiring for two Xbox 360 motors in parallel](../assets/hardware/Rumble_2_moteurs_corrige.png)

<a id="detailed-original-reconstruction"></a>

## Detailed wiring

![Detailed corrected connections for the IRLZ44N, both motors and the flyback diode](../assets/hardware/rumble-detailed-corrected.svg)

The 220 Ω resistor connects gate to source. Both motor negatives meet at the drain. The diode band (K) connects to motor supply positive. Only the single-motor version has been bench-tested.

## Firmware interface

```text
GPIO17 -> PWM 175 Hz / 8-bit -> IRLZ44N driver stage -> rumble motors
```

GPIO17 is a control signal only. The motors are powered from the appropriate power rail through the external driver stage.

Validated firmware behavior:

- intensity 0..255
- watchdog 500 ms
- hardware apply interval 10 ms
- continuous AUTO rumble refreshed every 100 ms
- SNIPER rumble pulse 120 ms
- LASER 20-step charge ramp

The complete original engineering reconstruction is preserved at:

[`reference-original/trigger-v3/XBOX_RUMBLE_WIRING.md`](reference-original/trigger-v3/XBOX_RUMBLE_WIRING.md)
