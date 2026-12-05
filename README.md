# A compact coastal tide model, built from EOT20

`eot20-coast.bin` (35 MB, under Releases) holds the tidal constituents of the global ocean tide model **EOT20** for the
sea within 150 km of land, packed so that a program can predict high and low water for a point on the coast on the
computer itself, with no request to any service.

**Not for navigation.** A harmonic prediction from a global model is the astronomical tide only: no wind, no air
pressure. The model is weak in shallow, complex water (for example the German Bight), where a tide gauge or an official
forecast is the right source.

## Source, licence and changes

- **Source:** Hart-Davis, M. G., Piccioni, G., Dettmering, D., Schwatke, C., Passaro, M., Seitz, F. (2021). *EOT20 - A
  global Empirical Ocean Tide model from multi-mission satellite altimetry.* SEANOE.
  https://doi.org/10.17882/79489 (DGFI-TUM). Paper: Earth System Science Data 13, 3869-3884.
- **Licence of the data:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/),
  as the source. This file is an adaptation and is offered under the same licence.
- **Changes made:** only EOT20's ocean tides (not the load tides); only sea cells whose centre lies within 150 km of a
  land cell's centre (516,650 cells of the 1/8 degree grid); the seventeen constituents' real and imaginary parts
  stored as 16-bit integers with one scale per constituent (about 0.14 mm per step for M2, up to 1.31 mm for S1).
  Nothing else was changed; no value was corrected or smoothed.
- The authors of EOT20 did not make, check or endorse this file.

## The release

| File | Size | SHA-256 |
|---|---|---|
| `eot20-coast.bin` | 35,232,224 bytes | `2d7c6acc756d3e1e4bfa5436f32a2bd8a8eab1623c818410b9c75e02bcd6a59c` |

## The format

```
The file ("JVTIDES1", version 1; all numbers little-endian):

    0   8 bytes   magic "JVTIDES1"
    8   uint32    length of the header in bytes
    12  header    UTF-8 JSON: format, model, source, licence, citation, grid, constituents (order, scale), counts,
                  the band, and the byte offsets of the three tables below (each 4-byte aligned)
    rows          one entry per latitude row (grid.rows of them, south to north): uint32 first cell, uint32 first run,
                  uint32 run count
    runs          uint16 first column, uint16 column count: the row's stored cells, west to east from 0 degrees east
    cells         per stored cell, row by row and run by run, for each constituent in the header's order: int16 real,
                  int16 imaginary; centimetres = value x the constituent's scale. Real = A cos(g), imaginary =
                  A sin(g), with A the amplitude and g the Greenwich phase lag, as EOT20's own `real` and `imag`.

The cell of row r and column c lies at latitude grid.latitude0 + r x grid.step and longitude grid.longitude0 + c x
grid.step (degrees east, 0 to 360 - step; EOT20's column at 360 repeats the one at 0 and is left out). A cell is sea
when all seventeen constituents have a value there; a stored cell is a sea cell whose centre lies within the band of
a land cell's centre. Each constituent's scale is its largest stored absolute component / 32767, so no value is clipped.
```

The seventeen constituents, in the file's order: M2, S2, N2, K2, K1, O1, P1, Q1, 2N2, J1, M4, MF, MM, S1, SA, SSA, T2.
To predict, take the constants of the cell (or interpolate the complex parts between four sea cells), turn them into
amplitude and phase, and give them to a harmonic tide predictor.
