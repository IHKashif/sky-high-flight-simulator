# Test report: second Rome release

**Date:** 29 December 2026
**Result:** released, with the open points listed below
**Method:** automated tests in a browser without a graphics card, a review of pictures from each area, and play testing by the product owner between versions

## Results

| Area | Check | Result |
|---|---|---|
| Start | Public build starts on Low, Medium and High detail | Passed, no errors |
| Plane | Take-off from the runway and the river, landing on both | Passed |
| Plane | Up, Down, Shift, X and Space do what the key list says | Passed |
| Drones | Arrow keys on both drones, with the "swap nose up and down" setting on | Passed |
| Drones | Crash into a wall, river, person, car, bus, lamp, awning and café table | Passed |
| Courses | Both ring courses can be flown without hitting anything | Passed, 0 hits |
| Buildings | Sample of 2,499 buildings is solid | Passed, all of them |
| Buildings | Buildings buried by more than 2 m (3,313 before) | Passed, 0 |
| Traffic | Cars or scooters overlapping, 7 districts, 284 checks each | Passed, 0 |
| Traffic | Cars overlapping buses or trams, same checks | Rare cases, see [#37](https://github.com/IHKashif/sky-high-flight-simulator/issues/37) |
| Traffic | Buses overlapping buses, same checks | Rare cases, see [#37](https://github.com/IHKashif/sky-high-flight-simulator/issues/37) |
| People | People standing inside vehicles, 9 districts, 12 looks each | Passed, 0 |
| Bridges | All 44 bridges can be flown under | Passed |
| Phone | No sideways scrolling | Passed |

## Not tested

- Frame rate on a real graphics card ([#34](https://github.com/IHKashif/sky-high-flight-simulator/issues/34)). High detail draws about 7 percent more than the version before.
- Edge, Firefox, Safari and real phones ([#36](https://github.com/IHKashif/sky-high-flight-simulator/issues/36)).
- Restaurant positions against the map ([#4](https://github.com/IHKashif/sky-high-flight-simulator/issues/4)).

## Defects from play testing, fixed in this release

| Reported | Cause | Fixed in |
|---|---|---|
| Up and Down reversed on the drone | A plane setting also changed the racing drone | [#29](https://github.com/IHKashif/sky-high-flight-simulator/issues/29) |
| Cars and scooters drive through things | Vehicles only watched others on the same street | [#31](https://github.com/IHKashif/sky-high-flight-simulator/issues/31) |
| Buildings partly under the ground | Their base used the average height of the slope | [#30](https://github.com/IHKashif/sky-high-flight-simulator/issues/30) |
| Trees floating or in the wrong place | Tree heights were read from the wrong point | [#30](https://github.com/IHKashif/sky-high-flight-simulator/issues/30) |
| Train on the road in Ostiense | Railways followed the ground at every crossing | [#30](https://github.com/IHKashif/sky-high-flight-simulator/issues/30) |
| Bridge ends blank or blocked | Road and wall ended at the outline of the bridge | [#30](https://github.com/IHKashif/sky-high-flight-simulator/issues/30) |
