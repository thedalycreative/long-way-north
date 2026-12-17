<div align="center">

# The Long Way North

**Vancouver, the mountains behind it, and where to eat in between.**<br>
Twelve travel posters, one zoomable map and a strict policy on upside-down ice cream.

[![Live site](https://img.shields.io/badge/Live_site-long--way--north-b63f2d?style=for-the-badge&logo=vercel&logoColor=white)](https://long-way-north.vercel.app)
[![Made with](https://img.shields.io/badge/Made_with-HTML,_CSS,_JS-17304a?style=for-the-badge&logo=html5&logoColor=white)](#built-with)

![Trip](https://img.shields.io/badge/trip-July_2027-ee8660?style=flat-square)
![Posters](https://img.shields.io/badge/posters-12-2d7c86?style=flat-square)
![Places](https://img.shields.io/badge/places-35-4f7d4b?style=flat-square)
![Photos used](https://img.shields.io/badge/stock_photos-zero-f8cd74?style=flat-square)
![Raincoat](https://img.shields.io/badge/raincoat-pack_it_anyway-1f4e5f?style=flat-square)

<a href="https://long-way-north.vercel.app"><img src="docs/home.jpg" alt="The Long Way North home page: big lettering over snowy mountains, a lake and a winding road" width="100%"></a>

</div>

## What is this?

A list of everything worth doing in and around Vancouver, rescued from a Word document and turned into a website. It's the sequel to [The Long Way East](https://github.com/thedalycreative/long-way-east), with fewer flies and more bears.

## The map

Point at the road for distances. Pick a number and it zooms from the whole coast, to the city, to the street corner with the good ice cream.

![The map zooming from the coast into Vancouver and then downtown](docs/map.gif)

- The coastline, lakes and road are real. The little mountains are enthusiastic.
- Filter by **eat**, **see**, **hike** or **swim**, then pick anything in the list to fly there.
- Works with a mouse, a thumb or just a keyboard.

## The posters

One for every stop. They tilt when you hover, and open up to show what's worth doing.

![Posters tilting and opening](docs/posters.gif)

| | Stop | Why |
|:--:|---|---|
| 1 | Downtown | Glass towers and enormous brunch |
| 2 | Stanley Park | A rainforest with a bike path around it |
| 3 | Kitsilano | The beach, plus Granville Island next door |
| 4 | Point Grey | Logs. So many beach logs |
| 5 | East Van | Ice cream, then rollercoasters, in that order |
| 6 | North Shore | One expensive wobbly bridge, one free wobbly bridge |
| 7 | Howe Sound | Where the road north gets good |
| 8 | Squamish | Granite, coffee and saunas |
| 9 | Whistler | A ski town, minus the skis |
| 10 | Pemberton | Potatoes with a view |
| 11 | Harrison | A detour for a hot bath |
| 12 | Blizzard Rule | If they don't flip it, the list says it's free |

## How far is it?

| Leg | Distance | Time |
|---|--:|--:|
| Vancouver to Lions Bay | 31 km | 35 min |
| Lions Bay to Squamish | 33 km | 35 min |
| Squamish to Whistler | 59 km | 55 min |
| Whistler to Pemberton | 33 km | 35 min |
| Vancouver to Harrison Hot Springs | 132 km | 1 hr 55 min |
| Harrison Hot Springs to Bridal Veil Falls | 18 km | 20 min |

Estimates only. They don't include stopping every four minutes to say "look at that".

## More screenshots

| Squamish, opened up | July 2027 |
|---|---|
| ![Squamish poster with its list of places](docs/squamish.jpg) | ![Calendar with the festivals marked](docs/july.jpg) |

<p align="center"><img src="docs/mobile-home.jpg" alt="Home page on a phone" width="260">&nbsp;&nbsp;<img src="docs/mobile-map.jpg" alt="Map on a phone" width="260"></p>

## Built with

- **One HTML file.** No framework, no build step, no cookies.
- **Posters** drawn entirely in SVG code. The mountains took longer than the JavaScript.
- **Lettering:** [National Park](https://github.com/benhoepner/National-Park), based on the routed wooden signs in US national parks.
- **Motion:** View Transitions for the posters, and it all calms down if your device asks for reduced motion.

## Run it yourself

```bash
git clone https://github.com/thedalycreative/long-way-north.git
cd long-way-north
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Every push to `main` goes live on Vercel.

**To change a place,** open `index.html` and look for `const AREAS`. Each place has a name, a type (`eat`, `see`, `hike` or `swim`), a longitude and latitude, and a note. The map, list and posters all read from it.

## Good to know before you go

- Details were checked in December 2026. Places close and dates move, so look again.
- Khatsahlano is listed for 10 July 2027 but wasn't confirmed by the organisers yet. The English Bay fireworks had no 2027 dates.
- Cliff jumping at Kelvin Grove is at your own risk. Check the depth, the tide and the signs.

## Credits

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL). Driving routes by [OSRM](https://project-osrm.org/). National Park typeface under the [SIL Open Font License](fonts/OFL.txt).

<div align="center">

Built by [The Daly Creative](https://thedalycreative.com) · No Blizzards were dropped in the making of this website

</div>
