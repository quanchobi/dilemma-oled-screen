# Dilemma OLED Bezel

A two-part printed mount for a 1.5" 128×128 I²C OLED module on the left half of the
[Bastard Keyboards Dilemma](https://github.com/Bastardkb/dilemma) v3 (3x5_3 Procyon PCB, hotswap case).
It takes the place of the stock cover over the display area.

![Exploded view: bezel (purple), OLED module (blue), insert (orange) over the left half](Dilemma_OLED_exploded.png)

## Parts

| Part                | What it does                                                                                                                                                                                                                                                                                       |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Bezel** (purple)  | Cap over the OLED. Sits on the case rim and switch plate, with a chamfered window over the viewing area. Two M2 socket-head screws sit fully recessed in counterbores. Clears the TRRS jack.                                                                                                       |
| **Insert** (orange) | Spacer between the keyboard PCB and the OLED PCB that fills the case opening. It is an open frame that supports only the edge band of the OLED PCB, so the components on the back of the module sit in the open center. Its thickness matches the plastic spacer of the OLED's 2.54 mm pin header. |

## Hardware

- 1× 1.5" 128×128 I²C OLED module: 34 × 47 mm PCB, M2 holes 2.5 mm from the edges, 4-pin header at the bottom edge. Check the pinout, some don't match the PCB pinout. The bottom right of the OLED PCB will have to be trimmed a few mm to clear the TRRS jack.
- 2× M2 socket-head screws, 6 mm thread length. They pass through the bezel and the OLED's top-right and bottom-left holes and thread into pilot holes in the insert.
- 1× M3 × 6 countersunk screw (DIN 7991). It holds the insert to the case through the stock cover screw hole and the keyboard PCB, into the case's trapped M3 nut.

## Assembly

1. Drop the insert into the case opening and fasten it with the M3 countersunk screw. The head sits flush below the plate top.
2. Seat the OLED on the insert, with its header in the keyboard's OLED socket, then solder in place.
3. Place the bezel over the module and drive the two M2 screws through the bezel and the OLED into the insert.

## Files

| File                                | Contents                                                                                                                                                                              |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Dilemma_OLED_Bezel.FCStd`          | FreeCAD source for both parts, with reference bodies from the upstream case and PCB. Every dimension lives in the `Params` spreadsheet, and the features read it through expressions. |
| `Dilemma_OLED_Bezel.stl` / `.step`  | Bezel                                                                                                                                                                                 |
| `Dilemma_OLED_Insert.stl` / `.step` | Insert                                                                                                                                                                                |
| `Dilemma_OLED_exploded.png`         | Exploded render                                                                                                                                                                       |
| `Dilemma_OLED_installed.jpg`        | Photo of the printed parts installed on the keyboard                                                                                                                                  |
| `LICENCE.md`                        | CERN-OHL-S v2 licence text                                                                                                                                                            |

## Tuning

The fit values are in the `Params` spreadsheet of the FCStd and are tuned for one printer:

- `Clear`: cavity clearance around the OLED module (0.4 mm per side)
- `InsertClr`: insert clearance inside the case opening (0.15 mm per side)
- `PilotD`: M2 pilot hole in the insert (1.7 mm)
- `CbD`: M2 head counterbore (3.8 mm)
- `BoltLen`: M2 thread length. Changing it raises or lowers the bezel top by the same amount.

Module dimensions (`ModW`, `ModL`, `ModT`, `GlassH`, viewing area) were measured with calipers or taken from the
vendor drawing. Check them against your own module before printing.

## Credits

Case and PCB geometry come from the [Dilemma](https://github.com/Bastardkb/dilemma) repository by Bastard Keyboards.

## Licence

This design is licensed under the [CERN Open Hardware Licence Version 2 - Strongly Reciprocal](LICENCE.md)
(CERN-OHL-S v2), the same licence as the upstream Dilemma hardware.

## Picture

![The bezel installed on the left half, showing the OLED](Dilemma_OLED_installed.jpg)
