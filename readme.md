# MYOSA Smart Patient-Monitoring and Assisted-Care Mattress

A low-cost, open reference design for a sensing mattress cover and bedside pod, built on the MYOSA Mini kit. Entry for IEEE MYOSA Event 7.0 at APSCON 2027 (BITS Pilani Hyderabad, 15 to 17 March 2027).

> **Status: research prototype, not a medical device.** Tested on healthy volunteers only. It makes no claim to reduce falls or pressure injuries. It aims to give an earlier, explained warning and a measured record of movement.

## What it does

- **Occupancy and posture** from a 16-cell Velostat pressure array.
- **Exit-intent warning** in three steps (sit-up, edge, exit), each with the evidence behind it. A fast unload followed by an impact within 800 ms is reported as a possible fall from bed.
- **Measured repositioning**, including slow turns of about 30 degrees, with a configurable reminder interval.
- **Quality-gated heart and breathing rate** from a PVDF film under the chest. Every reading has a quality score Q. A value is shown at Q of 0.5 or more, greyed from 0.3 to 0.5, and withheld below 0.3 with the reason shown.
- **Person versus object**: pressure, breathing vibration and warmth must agree. Warmth alone never confirms a person.
- **Touchless call** with the APDS9960 on the bed rail.
- **Graceful degradation**: if the vitals chain fails, the safety core keeps running and the failed chain is labelled.

## Hardware

| Part | MYOSA kit? | Role |
| --- | --- | --- |
| ESP32 motherboard | Yes | Only controller: acquisition, fusion, state machine, alerts, Wi-Fi and MQTT |
| SSD1306 OLED | Yes | Bedside state, the reason for each decision, pressure map, health pages |
| BMP180 | Yes | Room-air reference for the warmth cue; room comfort advisory |
| APDS9960 | Yes | Touchless call, page swipes, day and night profile |
| Velostat array, CD74HC4067 mux | No | Pressure sensing, 16 cells, 8 frames/s |
| PVDF film, OPA2376 charge amp, ADS1115 | No | Heart and breathing vibration at 250 Hz |
| MPU6050 on the bed frame | No (added module) | Frame-vibration gate and fall impact timing |
| DS18B20 | No | Mattress warmth cue |

Optional: a second BMP180 on Bus 1 and a sealed air bladder, built only if test T28b passes.

### Buses

- **Bus 0** (GPIO21 and GPIO22): OLED 0x3C, MPU6050 0x68, BMP180 0x77, APDS9960 0x39.
- **Bus 1** (GPIO18 and GPIO19): ADS1115 0x48, data-ready line on GPIO35, interrupt handled on core 1.

> **TODO before ordering the PCB:** check the full pin map against the MYOSA schematic. This is a blocking item.

### Build tiers

| Tier | Adds | Gives | Estimated cost |
| --- | --- | --- | --- |
| A, safety core | Velostat array, mux, interface board, buzzer, enclosure, power bank | Occupancy, posture, edge, exit, reminders, touchless call | about 6,000 INR |
| B, vitals | PVDF strip, ADS1115, charge amp | Heart rate, breathing rate, breathing-pause event | about 2,650 INR more |
| C, assurance | MPU6050, DS18B20 | Vibration gate, fall timing, ghost-patient defence | about 450 INR more |

The total bill of materials is an estimate of about 10,100 INR (range 7,100 to 13,100). Replace it with invoice totals when parts are bought.

## Firmware

- Two cores. Core 1 runs the ADS1115 data-ready interrupt and acquisition at 250 Hz. Core 0 runs slow sensors, display, Wi-Fi and MQTT.
- Static memory allocation, about 156 KB.
- Signal path: 250 Hz to 50 Hz (notch at the measured frame resonance) to 5 Hz, then autocorrelation for heart and breathing rate, then the quality gate.
- Sampling rate is always the measured `fs_true` from interrupt timestamps, never the nominal 250 Hz.
- 25-row occupancy state machine. Every state has an exit that raises an alert.
- Recovery: nine-clock I2C bus recovery, state kept in RTC memory with a CRC, and a retained MQTT snapshot at `myosa/bed1/snapshot` to restore state after a pod swap.
- Output: OLED and buzzer work with no network. MQTT and USB-serial JSON carry derived values and events only. Raw body signals do not leave the pod.

### Toolchain

> **TODO:** state the toolchain once chosen (ESP-IDF or PlatformIO) and the exact version.

```
# Build and flash: fill in once the toolchain is fixed
# <build command>
# <flash command> --port COMx
# <serial monitor command> --port COMx
```

## Repository layout (planned)

```
firmware/     ESP32 firmware (tasks, drivers, DSP, state machine, alerts)
hardware/     Schematic, layout, Gerbers, BOM, placement file
cover/        Velostat array and PVDF mounting drawings
tools/        Replay harness and analysis scripts
docs/         Specification and proposal narrative
tests/        Test protocols T1 to T28 and recorded results
```

## Testing

Twenty-eight numbered tests (T1 to T28) with pass criteria fixed before held-out runs.

- Development: 10 volunteers. Held-out: 5 more.
- Heart rate is compared with a chest-strap ECG. Breathing is compared with paced rates of 6, 12 and 20 breaths per minute.
- Accuracy is always reported next to coverage (how often a value was shown).
- Falls are tested only on padded roll-offs by team members.
- T28 and T28b decide whether breathing can be taken from the pressure array or a sealed bladder.

## Decision gates

| Gate | When | Question |
| --- | --- | --- |
| G0 | 14 Dec | Are the known text and logic faults fixed in the specification? |
| G1 | W4 | Does T28 pass (pressure-derived breathing)? |
| G2 | W6 | Does offline NLMS cancellation help without erasing the heartbeat? |
| G3 | W9 | Are thresholds frozen before held-out data is taken? |
| G4 | W12 | Do 19 of 20 full rehearsals pass, including both PVDF failover branches? |

## Bring-up checklist

1. Visual and continuity check; power rails.
2. I2C scan: 0x3C, 0x68, 0x77, 0x39, 0x48.
3. Mux scan of all 16 cells.
4. Charge-amp checks: offset under 10 percent of full scale at 40 C, signal-to-noise of at least 6 dB at 0.2 Hz after 60 s, and no clipping when the cable is touched.
5. PVDF tap test, then the end-to-end demo path.

## Known limits

- Healthy volunteers only; no clinical validation.
- Pressure-derived breathing is a hypothesis until T28 passes. With the PVDF unplugged, breathing is labelled "pressure-derived" (Q at most 0.6) if T28 passed, and "unavailable" if it failed. Heart rate is never taken from the pressure channel.
- PVDF is the most fragile part of the chain, so a tap test and a failover drill are part of every session.
- The still-sleeper reminder logic (B1) is an open decision.

## References

See the proposal narrative for sources, including Mileski et al., Healthcare 2019, 7(1):51 (doi 10.3390/healthcare7010051), the Cochrane reviews CD008931 and CD009958, and Inan et al., IEEE JBHI 2015 (doi 10.1109/JBHI.2014.2361732).

## Licence

> **TODO:** choose a licence for firmware and a separate one for hardware files.
