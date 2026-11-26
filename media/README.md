# GeoSim media

Generated imagery for the app. Every file here is optional: a slot whose file
is missing renders nothing, so images can be added one at a time.
Paths and slots are defined in `src/lib/media.js`.

## Slots

| File | Where it appears |
|---|---|
| `conflicts/<theatre-id>.jpg` | Top of the conflict panel students open from the globe; thumbnail beside a professor's rooms. `<theatre-id>` is the id in `src/lib/geo.js` (`gaza`, `ukraine`, `red-sea`, `nile` …). |
| `roundtable.jpg` | Behind the roundtable, darkened to about a third of its brightness (a fifth, and blurred, once the 3D table is drawn in front of it). |
| `walnut.jpg` | The surface of the 3D negotiating table, `components/Table3D.jsx`. A seamless texture: it tiles. |

Stills, 16:9, 1920×1080, JPEG under ~600 KB.

## The brief

The app's look is black, blue, red and grey, clean and documentary. Imagery
must not look AI-generated, so the brief asks for photography, not "cinematic"
renders.

**Shared style** (append to every prompt):

> Documentary photograph, 35mm, natural overcast light, muted desaturated
> colour with cool blue-grey shadows, fine film grain, wide establishing shot,
> calm and serious mood. No text, no flags, no logos, no identifiable faces,
> no weapons being fired, no casualties.

**Rules.** No real, identifiable people (no likeness of any politician or
public figure). No graphic violence. Places and their atmosphere, not the
fighting: these images sit beside real wars that students are studying.

## First batch

| File | Subject |
|---|---|
| `conflicts/gaza.jpg` | A coastal city at dusk seen from the sea: low concrete buildings, some damaged, small fishing boats moored in the foreground. |
| `conflicts/ukraine.jpg` | Flat winter farmland under low cloud, a line of concrete anti-tank obstacles running across the snow to the horizon, bare trees. |
| `conflicts/red-sea.jpg` | A container ship crossing a narrow strait at first light, rugged desert coastline on both sides, haze over the water. |
| `conflicts/gulf-shipping.jpg` | Oil tankers at anchor on still open water at dusk, a rocky island on the horizon. |
| `conflicts/iran.jpg` | Arid mountains at dawn above a desert plain, a single road leading toward a distant industrial complex, haze. |
| `conflicts/sudan.jpg` | A wide Sahel plain at dusk, scattered acacia trees, a line of white aid trucks raising dust on a dirt road, seen from far away. |
| `conflicts/horn.jpg` | Highland plateau with terraced fields and a dirt road winding toward distant mountains, dust in the air. |
| `conflicts/drc.jpg` | A volcano above Lake Kivu at dawn, mist over green hills, small wooden fishing boats on the lake. |
| `conflicts/nile.jpg` | Aerial view of a large concrete dam across a river gorge in green highlands, the reservoir stretching into the distance. |
| `roundtable.jpg` | An empty diplomatic conference chamber at night, a large round table with microphones and empty chairs, low desk lamps, dark walls, seen from slightly above. |

## Why the 3D table is built, not generated

A model generated from a picture of a round table with its chairs (SAM 3D,
1 credit) came back as a smooth blob, and no generated model could have put a
microphone on the exact bearing of each seat. So the table is built in
three.js, and Higgsfield supplies its surface. Building it is what lets each
microphone light red while that delegation holds the floor.

## The Earth texture

`public/textures/earth-blue-marble-4k.jpg` is NASA's Blue Marble
(`earth-blue-marble.jpg`, 2048×1024) upscaled in Higgsfield to 4320×2160
(bytedance upscale, 2 credits). Upscaled rather than generated, so every
coastline and border stays where NASA put it. The professor-side globe
(`components/ClassGlobe.jsx`) uses it; the login page keeps the 2K file so it
opens fast. The students' world view streams NASA GIBS tiles and does not use
either file.
