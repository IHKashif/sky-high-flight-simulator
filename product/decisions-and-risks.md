# Decisions and risks

## Decisions

| No. | Decision | Reason | What it means |
|---|---|---|---|
| D1 | Run in the browser | Anyone can try it from a link | The game must adapt to many devices |
| D2 | Real cities from open data, free tools only | No budget, and true streets matter most | Some heights are estimates, and every source is credited |
| D3 | Rome first, without the earlier invented islands | It is a personal tribute, and one strong city says more than two half ones | The islands are kept separately |
| D4 | Walking, cycling and driving become a separate game | They need a different level of detail and would slow this one down | The stories are closed here |
| D5 | Drones before a second plane | They open up the streets that were already built | Street level had to be improved |
| D6 | One set of keys for all aircraft | Play testing showed the controls were too complex | Key habits from the first release changed |
| D7 | Publish the build, not the source | Protects the work and still lets people play | Source walkthroughs on request |
| D8 | Statues from free museum scans | Real sculpted detail without cost | They stand in for Rome's own statues |
| D9 | Cities in the order I lived in them after Rome | I can judge the result myself | Cologne, Brisbane, Chattogram |
| D10 | Rebuild the great monuments before testing on more devices | They are what visitors look for first | The quality stories move back by one step |
| D11 | Where sources disagree on a height, use the measured photograph and write it down | Published figures often differ or leave out what they measure from | Castel Sant'Angelo is 52 m, between the 48 m on the map and the 53 m measured |
| D12 | Vatican City is a country of its own on the start page, for drones only | It is one, and small cities have no runway | The start page now asks for a country first |
| D13 | The inside of St Peter's is left out | It is huge and would slow the game down | The effort went into the outside, the courtyards and the people |
| D14 | Buses drive for themselves instead of following a timetable | The timetable made late buses jump ahead | Buses can now wait in a queue, like real ones |
| D15 | Detailed trees only near the player | Every tree in detail would be too slow | Trees change softly to a simple shape at a distance |

## Risks

| No. | Risk | Likelihood | Impact | Response | Story |
|---|---|---|---|---|---|
| R1 | Too slow on ordinary computers | Medium | High | Measure on a real card, lower detail automatically | [#34](https://github.com/IHKashif/sky-high-flight-simulator/issues/34) |
| R2 | Visitors leave during loading | Medium | High | Target of 10 seconds, visible progress | [#35](https://github.com/IHKashif/sky-high-flight-simulator/issues/35) |
| R3 | Does not work in some browsers or on phones | Medium | Medium | Test, list what works, show a clear message | [#36](https://github.com/IHKashif/sky-high-flight-simulator/issues/36) |
| R4 | Open data for Chattogram has gaps | Medium | High | Check the data before the build starts | [#28](https://github.com/IHKashif/sky-high-flight-simulator/issues/28) |
| R5 | New work breaks what already works | Medium | Medium | Run the full test set before every release | [#8](https://github.com/IHKashif/sky-high-flight-simulator/issues/8), [#9](https://github.com/IHKashif/sky-high-flight-simulator/issues/9) |
| R6 | A place name or position is wrong | High | Low | Say that positions are approximate, then check them | [#4](https://github.com/IHKashif/sky-high-flight-simulator/issues/4) |

## Assumptions to check

- Visitors prefer simple keys over realistic ones.
- Most visitors arrive on a computer, not a phone.
- Famous places matter more to visitors than a bigger map.
