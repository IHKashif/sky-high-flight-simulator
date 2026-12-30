# Test report: third Rome release

**Date:** 30 December 2026
**Result:** released, with the open points listed below
**Method:** automated tests in a browser without a graphics card, pictures of each place next to photographs, and feedback from the product owner on the earlier versions

## Results

| Area | Check | Result |
|---|---|---|
| Start | Public build starts on Low, Medium and High detail | Passed, no errors |
| Phone | No sideways scrolling | Passed |
| Plane | Take-off from the runway and the river, landing on the river | Passed |
| Drones | Crash into the river and into people, then fly again | Passed |
| Courses | Both ring courses can be flown without hitting anything | Passed, 0 hits |
| Buildings | Sample of 2,498 buildings is solid | Passed, all of them |
| Bridges | Room for the plane beneath 44 bridges | 43 in this check, one is lower on the line flown |
| Monuments | Walls stop the drone, real openings let it through | Passed at the last seven places |
| Monuments | Rest of the city compared before and after the last six places | Ground and buildings unchanged. Other differences are listed below |
| Light | Dawn, midday, golden hour and night compared from 300 m | Passed ([#2](https://github.com/IHKashif/sky-high-flight-simulator/issues/2)) |
| Light | Speed before and after the new light, same test machine | Within 1 percent |
| Bells | Silent at 430 m, heard at 380 m, louder at 200 m and 60 m, silent when sound is off | Passed ([#3](https://github.com/IHKashif/sky-high-flight-simulator/issues/3)) |
| Bells | Bells get quieter while someone speaks | Passed |
| Traffic | Moving cars or scooters overlapping, 7 districts, 284 checks each | Passed, 0 |
| Traffic | Buses or trams overlapping each other, same checks | **Open.** Trastevere 30, Venezia 24, Argentina 5 overlaps ([#37](https://github.com/IHKashif/sky-high-flight-simulator/issues/37)) |
| Traffic | Cars overlapping buses, trams or parked cars, same checks | **Open.** Colosseum 15, Trastevere 10, Argentina 2 overlaps ([#37](https://github.com/IHKashif/sky-high-flight-simulator/issues/37)) |
| Traffic | Cars touching street signs, same checks | **Open.** Tiburtina 18, Trastevere 2 overlaps ([#37](https://github.com/IHKashif/sky-high-flight-simulator/issues/37)) |

## Heights of the rebuilt monuments

| Place | In the game | Note |
|---|---|---|
| Colosseum | 48.5 m | |
| Arch of Constantine | 21 m | |
| Pyramid of Cestius | 36.4 m | |
| Castel Sant'Angelo | 52 m to the angel's wings | Map 48 m, other sources 49 to 50 m or more, measured photograph 53 m |
| Trevi Fountain | 26.3 m from the feet of the columns | About 29 m above the street |
| Baths of Caracalla | Walls about 22 m, great piers 37 m | Measured from a photograph and the plan |
| Vittoriano | Roofs 70 m, chariots 81 m | |
| Campidoglio | Side palaces about 18 m, city hall about 24 m | Measured from photographs, map says 20 to 31 m |

## Differences elsewhere in the city

- A few passers-by stand in other places after each change, up to a few hundred of about 19,800.
- The pyramid added 21 trees between 1 and 2.6 km away. The Trevi Fountain moved 76 small street objects.

## Speed

Measured on High detail in the test environment without a graphics card, compared with the version before the last six places:

- The view over the centre takes about 3 to 4 percent longer to draw.
- The view of Castel Sant'Angelo takes about 6 to 7 percent longer, and the Baths of Caracalla about 11 percent.

## Not tested

- Frame rate on a real graphics card ([#34](https://github.com/IHKashif/sky-high-flight-simulator/issues/34)).
- Edge, Firefox, Safari and real phones ([#36](https://github.com/IHKashif/sky-high-flight-simulator/issues/36)).
- Restaurant positions against the map ([#4](https://github.com/IHKashif/sky-high-flight-simulator/issues/4)).

## Defects from play testing, fixed in this release

| Reported | Cause |
|---|---|
| A building stood in front of St Peter's | Wrong blocks in the map data on open squares |
| Trees in the air or in the river | Trees beside the river walls took the height of the water |
| Gaps in the roof of St Peter's | The old model did not follow the real outline |
