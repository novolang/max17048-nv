# Changelog

## 0.1.3 — 2026-12-02

### Changed

- `read_word` takes the 16-bit register with `bytes.read_u16_be` in place of shifting and or-ing the two octets.  No signature and no answer changed.  The package needs novo 0.26.7 or later, whose reader over a `Vec[u8; N]` links no larger than the shifts on a device.
- Image size of `examples/battery_monitor.nv`, flash total, before and after: 13,500 and 13,468 bytes on nrf52840-dk, 14,740 and 14,708 bytes on nrf54lm20-dk; unchanged at 9,184 bytes on nrf52-qemu.

## 0.1.2 — 2026-11-29

The package asks for devices-nv ^0.4.1 and novo 0.26.3 or later, for the interrupt-level read that devices-nv holds and the clamp that the standard library holds.

### Changed

- The private `clamp_byte` is `int.clamp(v, 0, 255)` at its five call sites, and `irq_level_of` reads the line with `dev_bus.wiring_irq_level`.  No signature and no answer changed.
- Image size of `examples/battery_monitor.nv`, flash total, before and after: 13,820 bytes on nrf52840-dk, 15,132 on nrf54lm20-dk and 9,504 on nrf52-qemu, equal in each.  A probe that calls `hibrt_word`, `valrt_word`, `rcomp_for`, `compensate` and `irq_level_of` is 12,608 bytes on nrf52840-dk and 7,324 on nrf52-qemu before and after.

## 0.1.1 — 2026-11-23

The package asks for embedded-hal-nv ^0.4.0 (was ^0.3.2) and devices-nv ^0.4.0 (was ^0.3.2), the minor of both trait packages that the other drivers and the board packages ask for, so one version of each serves a program that takes this package beside any of them.  Under the older ranges, a program that named this package and a driver on 0.4 stopped with "no version of 'embedded-hal-nv' satisfies every requirement".

No signature of the package changed; the suite passes without an edit.

The device program builds for the boards its README names, flash nrf52840-dk 14,040 B before and 14,044 B after; nrf54lm20-dk 15,360 B before and 15,364 B after; nrf52-qemu 9,716 B before and 9,720 B after.

## 0.1.0

The first release: a driver for Analog Devices' MAX17048 and MAX17049
battery fuel gauges on an I2C bus.

- `Max17048` and `Max17049`, the types a board's device table builds
  from the gauge's wiring, implementing the battery side of devices-nv's
  `PowerManager` and `Identifiable`. The rails of the trait are answered
  as a part with none: no rail, `RailOff`, `None` and `false`.
- The conversions of the data sheet: 78.125 µV per step of VCELL, 1/256
  percent per step of SOC, 0.208 %/hr per step of CRATE, and the steps of
  HIBRT, VALRT and VRESET; the MAX17049 reads twice the voltage per step.
- The alerts: the STATUS flags and their clearing, the ALRT pin, the
  low-SOC threshold, the SOC-change alert, the voltage window and the
  reset alert.
- Quick start, hibernate thresholds, sleep and wake, and the reset, whose
  command the part does not acknowledge.
- The RCOMP update against temperature, by the data sheet's formula.
- The device program `examples/battery_monitor.nv`, a battery monitor. Built
  for the nRF52840-DK it is 18,144 B of flash and for the nRF54LM20-DK
  19,504 B. When the package was written the two Nordic boards answered
  for I2C as absent hardware and the images were 14,084 B and 15,412 B,
  without the reading path; the TWIM drivers landed on 2026-11-10.
- Not verified on hardware: no board on the bench carries the chip. A reply
  from a MAX17048 over the Nordic boards' TWIM buses is NOT VERIFIED until
  the driver rig.
- Not implemented: loading the ModelGauge battery model into the TABLE
  registers, and the async form of `PowerManager`.
- `novo pkg build --bin <name> --target=<board>` hands the board's slug to
  clang as a target triple (`bugs/pkg/build-bin-board-target.md` in the
  novo-lang repository), and a `[[bin]]` entry makes the registry list a
  library as a program. The device program is therefore built by
  `tests/device_build.sh`, as the main of a scratch package, and the
  manifest has no `[[bin]]` entry.
