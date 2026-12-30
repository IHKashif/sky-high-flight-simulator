# Product brief

## Vision

Let people see the cities I have lived in from the air and from street level, at true size, in any browser.

## The problem

Good flight simulators need a large download, a strong computer and time to learn. Map viewers show a real city, but nothing moves and there is nothing to fly. Sky-High sits between the two: open a link, and fly over a living city a minute later.

## Who it is for

These profiles are assumptions. They have not been checked with user research yet.

| Player | Wants | Needs from the game |
|---|---|---|
| **The visitor**, who follows a link | A quick, beautiful look around | No installation, a short load, simple keys |
| **The one who knows Rome** | To find places they remember | Real streets, real names, familiar sights |
| **The hobby pilot** | A flight that feels right | Realistic controls, take-off and landing that need skill |
| **The professional contact** | To see how I define and deliver a product | A working product and clear documentation |

## Goals and how they are measured

| Goal | Measure | Target | Today |
|---|---|---|---|
| Easy to start | Loading time in the test environment, High detail | 10 seconds or less | About 16 seconds ([#35](https://github.com/IHKashif/sky-high-flight-simulator/issues/35)) |
| Smooth to fly | Frames a second on the test laptop, Medium detail | 60 or more | Not measured for this release ([#34](https://github.com/IHKashif/sky-high-flight-simulator/issues/34)) |
| Easy to learn | One set of keys for all aircraft | Yes | Reached ([#29](https://github.com/IHKashif/sky-high-flight-simulator/issues/29)) |
| True to the city | Streets and building outlines from open map data | All | Reached for Rome |
| Believable streets | Cars or scooters overlapping in the seven test districts | 0 | 0 ([#31](https://github.com/IHKashif/sky-high-flight-simulator/issues/31)) |
| Believable buses | Buses appearing or jumping in view, nine test districts | 0 | 0 ([#45](https://github.com/IHKashif/sky-high-flight-simulator/issues/45)) |
| Works for most visitors | Common browsers and phones tested | 5 | 1 ([#36](https://github.com/IHKashif/sky-high-flight-simulator/issues/36)) |

## Scope

**In scope:** flying over real cities at true size, several aircraft, seasons, time of day, street life, voices, famous places, and touch and gamepad controls.

**Out of scope:** walking, cycling and driving (planned as a separate game), playing with others, accounts, payments, and exact copies of protected artworks or logos.

## Constraints

- **Budget:** free tools and open data only.
- **Data:** open map data must be credited and keeps its own licence. Many building heights are estimates.
- **Code:** the repository holds the playable build. The source is not published.
- **Devices:** the game runs in the browser, so it has to adapt to the visitor's computer.
