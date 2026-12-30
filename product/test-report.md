# Test report: fourth Rome release

**Date:** 30 December 2026
**Result:** released, with the open points listed below
**Method:** automated tests in a browser without a graphics card, pictures of each place next to photographs, and feedback from the product owner on the earlier versions

## Results

| Area | Check | Result |
|---|---|---|
| Start | Public build starts on Low, Medium and High detail | Passed, no errors |
| Start | Every starting place in Rome and the Vatican | Passed, nothing in the way ([#42](https://github.com/IHKashif/sky-high-flight-simulator/issues/42)) |
| Phone | No sideways scrolling | Passed |
| Plane | Take-off from the runway and the river, landing on both | Passed |
| Courses | Both ring courses can be flown without hitting anything | Passed, 0 hits |
| Buildings | Sample of 2,498 buildings is solid | Passed, all of them |
| Bridges | Room for the plane beneath 44 bridges | 43 in this check, one is lower on the line flown |
| Vatican | Rest of the city compared before and after | Unchanged ([#43](https://github.com/IHKashif/sky-high-flight-simulator/issues/43)) |
| Trees | Summer, autumn, winter, spring and night, on different detail levels | Passed, no errors ([#44](https://github.com/IHKashif/sky-high-flight-simulator/issues/44)) |

## Buses and trams

The last release only checked whether vehicles overlap. This time the test also looks for what a player notices: buses beside the road, appearing or jumping in view, driving side by side, and long waits. It watched each district for up to four minutes on High detail.

| Check | Before | Now |
|---|---|---|
| Bus routes that leave the road | About 20 percent of the way, up to 57 percent on line 714 | 0.1 percent, about 1 m at the worst place |
| Buses appearing, vanishing or jumping in view | Not measured, reported in play testing | 0 |
| Buses or trams overlapping each other | Trastevere 30, Venezia 24, Argentina 5 | 0 in all seven districts |
| Two buses side by side in one direction | Not measured, reported in play testing | One short case near Termini |
| Longest wait at a junction | Not measured | About 20 to 50 seconds in most busy places, **69 seconds** at Largo Argentina |

See [#45](https://github.com/IHKashif/sky-high-flight-simulator/issues/45).

## Cars

Seven districts, 284 checks each. The open points are followed in [#37](https://github.com/IHKashif/sky-high-flight-simulator/issues/37).

| Check | Result |
|---|---|
| Moving cars or scooters overlapping each other | Passed, 0 |
| Cars touching street signs or trees | Passed, 0 |
| Cars touching buses or trams | **Open.** Venezia 39, others 0. Longer runs also found cases near Termini, the Colosseum and the Pyramid |
| Cars touching parked scooters | **Open.** Marconi 4, Ostiense 3 |

## Speed

Measured in the test environment without a graphics card, compared with earlier versions:

- **Parks, High detail:** Villa Borghese takes about 17 percent longer to draw and a low flight over the Vatican Gardens about 28 percent, because of the new trees.
- **Vatican City:** the new buildings and people add about 3 to 11 percent.
- **Low detail:** the new trees add 1 to 9 percent.
- **Loading, High detail:** about 16 seconds, compared with 15 for the last release on the same machine. The target is 10 ([#35](https://github.com/IHKashif/sky-high-flight-simulator/issues/35)).

## Not tested

- Frame rate on a real graphics card ([#34](https://github.com/IHKashif/sky-high-flight-simulator/issues/34)).
- Edge, Firefox, Safari and real phones ([#36](https://github.com/IHKashif/sky-high-flight-simulator/issues/36)).
- Restaurant positions against the map ([#4](https://github.com/IHKashif/sky-high-flight-simulator/issues/4)).

## Defects from play testing, fixed in this release

| Reported | Cause |
|---|---|
| Buses on the footpath in Via Ostiense | One route was used for both directions, moved sideways by a guess |
| Buses out of nowhere | Late buses were moved ahead to catch up with a timetable |
| A green bus beside a red one | Lines with different guesses shared one street |
| A very high bridge near Marconi | A false hill in the height data |
| Floating windows and roof edges near St Peter's | Windows and walls used different rules for the building height |

## Earlier results

The heights of the monuments rebuilt in the third release have not changed. They are in the [earlier version of this report](https://github.com/IHKashif/sky-high-flight-simulator/blob/b33e701/product/test-report.md).
