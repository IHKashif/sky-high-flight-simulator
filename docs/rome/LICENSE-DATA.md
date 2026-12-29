# Rome map data

These files are separate from the game and carry their own licence.

- `city.json` is a database derived from OpenStreetMap and Overture Maps data. It is available under the Open Database License (ODbL) 1.0: https://opendatacommons.org/licenses/odbl/1-0/
  - © OpenStreetMap contributors, https://www.openstreetmap.org/copyright
  - Overture Maps Foundation; Microsoft building footprints
  - Some building heights: GHS-BUILT-H, European Commission, Joint Research Centre, CC BY 4.0
- `life.json` (river quays, tram and train routes, platforms, named places to eat, pedestrian crossings, drinking fountains, newsstands) is derived from OpenStreetMap under the same licence.
- `places.json` (outlines of churches, ruins, walls, aqueducts, obelisks) is derived from OpenStreetMap under the same licence.
- `ground.json` is derived from public elevation data (NASA SRTM and others) through Terrain Tiles on AWS.

Changes made: footprints simplified, courtyards added from OpenStreetMap, and estimated heights scaled to agree with nearby buildings whose storeys are recorded. Most heights are therefore estimates.

The bus routes in the game follow real streets between real places, but they are approximate and are not the official routes or timetables.

## Surface pictures
The files in `tex/` are scanned surfaces, resized and combined for the game. All are in the public domain (CC0 1.0).
- Poly Haven, https://polyhaven.com: Plastered Wall 03, Damaged Plaster, Clay Roof Tiles 02, Medieval Red Brick, Cobblestone Square
- ambientCG, https://ambientcg.com: Travertine003, Asphalt025C, Ground037

## Statues
`statues.json` holds simplified versions of scans of museum sculptures from the Three D Scans project, http://threedscans.com, in the lighter form prepared by Keijiro Takahashi, https://github.com/keijiro/ThreeDScans. The project states that the models are not copyrighted. Heads and wings were combined or added for the game, so they stand in for Rome's own statues and are not scans of them. The horses, their riders and the chariots are our own models.

## Voices
The files in `voices/` are computer-made speech. No real person is speaking.
- Italian, English and Arabic: made with Supertonic 3 by Supertone Inc. (model licence: OpenRAIL-M, whose use restrictions also apply to this audio).
- Bengali: made with the Coqui TTS model `bn/custom/vits-female` (Apache 2.0).
