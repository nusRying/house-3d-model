# House 3D Model

An interactive, walkable 3D model of a modern two-storey house. It runs in the browser, built with [three.js](https://threejs.org/).

**Live demo: <https://nusrying.github.io/house-3d-model/>**

- **Ground floor** follows the architectural floor plan (34'-7½" × 65' plot, 1 unit = 1 ft).
- **Facade and finishes** are modelled on the built house: beige limestone cladding, a sloped cantilever roof, a double-height walnut entrance with gold LED strips, a black-framed window wall, a glass-railed balcony over the car porch, and patterned pavers.
- **Roof** follows the tower floor plan: an open terrace with parapet walls and a stair tower (stair hall 14'-2" × 8') with water tanks, plus solar panels. The sloped canopy from the video is kept as a front band.
- **First floor** has a layout designed to sit over the ground floor: master suite, three more bedrooms with baths, family lounge with dining, a sitting nook and the balcony. No first-floor plan was available, so this part is an illustration, not the architect's design.

## Features

- **Views:** exterior, ground floor (roof and first floor removed), and a cutaway plan with room labels and dimensions.
- **Walk inside:** first-person walking with wall and furniture collision, stairs from the ground floor all the way up to the roof terrace, and the current room's name on screen.
- **Realistic rendering:**
  - **Lighting:** sky-based lighting and soft shadows.
  - **Materials:** physically based, with textures generated in code (stone, marble, oak, walnut, pavers, grass, fabric).
  - **Effects:** ambient occlusion, bloom, and a soft vignette with film grain.
- **Moving details:** swaying grass blades and spinning ceiling fans.
- **Time of day:** a slider from sunrise to night. The sun moves across the sky, and lights and LED strips come on as it gets dark.
- **In walk mode:** a Rooms menu to jump to any room on any floor, and a mini-map of the floor you're on (press **M** to hide it).
- **Full screen** button and smooth camera moves between views.
- **Neighbourhood:** a modern beige villa and a classical white villa next door (as in the video), houses behind and across the street, street trees, a distant tree line, street lights, road markings, a parked car and clouds.
- **Welcome card** with the controls on first visit (the **?** button shows it again) and a fly-in when the page opens.
- **Finishes:** change the wall paint per room (or all at once), floors for living areas and bedrooms, upholstery fabric and the facade stone; choices are remembered on your device.
- **Sound:** footsteps that match the floor (marble, wood, grass, stone), birds by day, crickets at night, wind and ceiling-fan hum; outdoor sounds are muffled indoors. Off until you press **Sound**.
- **Guided tour:** an automatic walk-through from the street to the roof, with room captions.
- **Measure:** click two points to get the distance in feet and inches.
- **Screenshot:** saves the current view as a PNG.
- **Polish:** reflections on the polished floors while walking (desktop), leafy indoor plants, textured palm fronds, facade uplights at night, and automatic resolution scaling to keep the frame rate up.
- **Interiors:** every room furnished and lived-in (books, vases, kitchen appliances, a table set for dinner, bathroom bottles and mats), and painted in its own colour with white skirting boards; doors with frames, handles and light switches; LED-cove ceilings, ceiling fans, AC units, chandeliers, a mosaic TV wall, a marble kitchen island, plants, curtains and mirrors.

## Run it

The page loads three.js from a CDN as ES modules, so serve it over HTTP instead of opening the file directly:

```bash
python -m http.server 8765
```

Then open <http://localhost:8765>.

## Controls

| Mode | Controls |
| --- | --- |
| Orbit views | Drag to orbit, right-drag to pan, scroll to zoom |
| Walk inside | Click to look around, **W A S D** or arrows to move, **Shift** to run, **Esc** to free the mouse, then **Esc** or *Exit walk* to leave |
| Phone, orbit views | One finger to orbit, two fingers to zoom and pan; tap **Menu** for the buttons |
| Phone, walk inside | Left joystick to move (push further to go faster), drag anywhere to look, **Run** and **Exit** buttons on the right |

If it runs slowly on integrated graphics, turn off **Effects**. On phones, Effects start off and the grass is lighter so it stays smooth.
