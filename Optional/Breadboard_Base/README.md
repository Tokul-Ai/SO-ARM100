# Breadboard Base for the SO-101

<p align="left">
  <img src="../../media/breadboard_base.png" height="300" />
  <img src="../../media/breadboard_base_assembly.png" height="300" />
</p>

A replacement for `Base_SO101` that bolts straight to an aluminum breadboard with M6 tapped holes, so the arm does not need table clamps. It works for the leader and the follower, which share the same base.

> [!WARNING]
> This part has only been checked in CAD. It has not been printed or load tested yet.

- [Download STEP](./step/Breadboard_Base_SO101.step)
- [View the full arm on a breadboard in Onshape](https://cad.onshape.com/documents/5affa42449a59f6b5f6fbe86/w/3605bccf106083767376b2d4/e/e89f1914779ca5502111dad6)

There is no STL yet. Most slicers can open the STEP file directly.

## Hardware

- 4 × M6×20 mm socket head cap screws
- A breadboard with M6 tapped holes on a 25 mm grid

The holes are 75 mm apart across the base and 50 mm apart front to back. **Measure your board first:** the base will not line up with a 1 inch (25.4 mm) grid of 1/4"-20 holes.

There is 8 mm of plastic under each screw head, so an M6×20 screw reaches 12 mm into the board. The base was designed around a 12.7 mm thick board. Use shorter screws if yours is thinner.

## Printing

Use the settings in [Printing the Parts](../../README.md#printing-the-parts). Print it standing on its flat rear face, the same way the standard base sits in the print plates. In that position it is about 95 × 72 mm on the bed and 79 mm tall.

The combined print plates in `STL/SO101/` still contain the standard base. To avoid printing both, print the other parts from `STL/SO101/Individual/`.

## Differences from the standard base

- The perforated wings are replaced by solid ones with three slots each and four counterbored M6 holes.
- "TOKUL" is engraved on the side of one wing.
- Everything more than 19 mm above the underside is unchanged, including the motor pocket, motor screw holes and motor holder seat. Assembly steps stay the same.
- The STEP file is Z-up, while `STEP/SO101/Base_SO101.step` is Y-up.
- The simulation models still use the standard base.
- Add-ons that bolt through the standard base's wings, such as the 4040 profile mount, are not expected to fit.
