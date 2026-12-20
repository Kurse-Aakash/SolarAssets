# SolarAssets

Global maps and surface textures of solar-system bodies, for 3D rendering (Blender, game engines, visualisation).

## Source and licence

Almost everything in `textures/` comes unchanged from **[NASA 3D Resources](https://github.com/nasa/NASA-3D-Resources)** (the `Images and Textures` collection), which NASA describes as free and without copyright. Many of the planet and moon maps there come from the JPL/Caltech planetary map database, some mosaicked by USGS. Credit NASA / JPL-Caltech / USGS when you use them, and do not imply NASA endorsement or use the NASA insignia.

The four gaps NASA 3D Resources does not cover — **the Sun, Mercury, Uranus (the planet) and Saturn's rings** — come from **[Solar System Scope](https://www.solarsystemscope.com/textures/)**, taken from the copy bundled with the [Qt 3D](https://github.com/qt/qt3d) planets example. These are **not public domain**: they are licensed **CC BY 4.0**, so any use must credit "Solar System Scope" (see `textures/LICENSE-SolarSystemScope-CC-BY-4.0.txt` and the `SOURCE.md` in each of those folders).

Files in `derived/` are processed versions made for the Jupiter-system concept renders (see below).

## Layout

`textures/<System>/<Body or feature>/` — the planet and its moons share a system folder; Earth's folder includes the Moon. Each folder has the texture as JPEG and/or TIFF, plus NASA's `preview.webp`.

Equirectangular (simple cylindrical) global maps are 2:1 and wrap directly onto a UV sphere. Folders named after a single feature (e.g. *Moon - Bruce Crater*, *Mars - Cambridge Bay*) are regional images or terrain textures, not global maps.

## Contents

| System | Body / feature | File | Size (px) | MB |
|---|---|---|---|---|
| Venus | Venus | [Venus.jpg](textures/Venus/Venus/Venus.jpg) | 1440×720 | 1.2 |
| Venus | Venus | [Venus.tif](textures/Venus/Venus/Venus.tif) | 1440×720 | 3.1 |
| Earth | Earth (A) | [Earth (A).jpg](textures/Earth/Earth%20(A)/Earth%20(A).jpg) | 1440×720 | 1.4 |
| Earth | Earth (A) | [Earth (A).tif](textures/Earth/Earth%20(A)/Earth%20(A).tif) | 1440×720 | 3.1 |
| Earth | Earth (B) | [Earth (B).jpg](textures/Earth/Earth%20(B)/Earth%20(B).jpg) | 4095×4095 | 2.5 |
| Earth | Earth (B) | [Earth (B).tif](textures/Earth/Earth%20(B)/Earth%20(B).tif) | 4095×4095 | 50.3 |
| Earth | Moon | [Moon.jpg](textures/Earth/Moon/Moon.jpg) | 1913×1911 | 3.0 |
| Earth | Moon | [Moon.tif](textures/Earth/Moon/Moon.tif) | 1913×1911 | 11.0 |
| Earth | Moon - Apollo Astronaut Bootprint | [Moon - Apollo Astronaut Bootprint.jpg](textures/Earth/Moon%20-%20Apollo%20Astronaut%20Bootprint/Moon%20-%20Apollo%20Astronaut%20Bootprint.jpg) | 1840×1850 | 4.7 |
| Earth | Moon - Apollo Astronaut Bootprint | [Moon - Apollo Astronaut Bootprint.tif](textures/Earth/Moon%20-%20Apollo%20Astronaut%20Bootprint/Moon%20-%20Apollo%20Astronaut%20Bootprint.tif) | 1840×1850 | 10.3 |
| Earth | Moon - Apollo Crater | [Moon - Apollo Crater.jpg](textures/Earth/Moon%20-%20Apollo%20Crater/Moon%20-%20Apollo%20Crater.jpg) | 3000×3000 | 2.8 |
| Earth | Moon - Apollo Crater | [Moon - Apollo Crater.tif](textures/Earth/Moon%20-%20Apollo%20Crater/Moon%20-%20Apollo%20Crater.tif) | 3000×3000 | 27.0 |
| Earth | Moon - Bright Halo Craters | [Moon - Bright Halo Craters.jpg](textures/Earth/Moon%20-%20Bright%20Halo%20Craters/Moon%20-%20Bright%20Halo%20Craters.jpg) | 3000×3000 | 3.7 |
| Earth | Moon - Bright Halo Craters | [Moon - Bright Halo Craters.tif](textures/Earth/Moon%20-%20Bright%20Halo%20Craters/Moon%20-%20Bright%20Halo%20Craters.tif) | 3000×3000 | 27.0 |
| Earth | Moon - Bruce Crater | [Moon - Bruce Crater.jpg](textures/Earth/Moon%20-%20Bruce%20Crater/Moon%20-%20Bruce%20Crater.jpg) | 4078×4078 | 9.9 |
| Earth | Moon - Bruce Crater | [Moon - Bruce Crater.tif](textures/Earth/Moon%20-%20Bruce%20Crater/Moon%20-%20Bruce%20Crater.tif) | 4078×4078 | 49.9 |
| Earth | Moon - Far Side Crater | [Moon - Far Side Crater.jpg](textures/Earth/Moon%20-%20Far%20Side%20Crater/Moon%20-%20Far%20Side%20Crater.jpg) | 3000×3000 | 3.5 |
| Earth | Moon - Far Side Crater | [Moon - Far Side Crater.tif](textures/Earth/Moon%20-%20Far%20Side%20Crater/Moon%20-%20Far%20Side%20Crater.tif) | 3000×3000 | 27.0 |
| Earth | Moon - Hypatia Rille | [Moon - Hypatia Rille.jpg](textures/Earth/Moon%20-%20Hypatia%20Rille/Moon%20-%20Hypatia%20Rille.jpg) | 4060×4060 | 5.7 |
| Earth | Moon - Hypatia Rille | [Moon - Hypatia Rille.tif](textures/Earth/Moon%20-%20Hypatia%20Rille/Moon%20-%20Hypatia%20Rille.tif) | 4060×4060 | 49.5 |
| Earth | Moon - Lunar Color | [Moon - Lunar Color.jpg](textures/Earth/Moon%20-%20Lunar%20Color/Moon%20-%20Lunar%20Color.jpg) | 3000×3000 | 4.6 |
| Earth | Moon - Lunar Color | [Moon - Lunar Color.tif](textures/Earth/Moon%20-%20Lunar%20Color/Moon%20-%20Lunar%20Color.tif) | 3000×3000 | 27.0 |
| Earth | Moon - Lunar Crater | [Moon - Lunar Crater.jpg](textures/Earth/Moon%20-%20Lunar%20Crater/Moon%20-%20Lunar%20Crater.jpg) | 3000×3000 | 4.2 |
| Earth | Moon - Lunar Crater | [Moon - Lunar Crater.tif](textures/Earth/Moon%20-%20Lunar%20Crater/Moon%20-%20Lunar%20Crater.tif) | 3000×3000 | 27.0 |
| Earth | Moon - Lunar Far Side | [Moon - Lunar Far Side.jpg](textures/Earth/Moon%20-%20Lunar%20Far%20Side/Moon%20-%20Lunar%20Far%20Side.jpg) | 3000×3000 | 4.4 |
| Earth | Moon - Lunar Far Side | [Moon - Lunar Far Side.tif](textures/Earth/Moon%20-%20Lunar%20Far%20Side/Moon%20-%20Lunar%20Far%20Side.tif) | 3000×3000 | 27.0 |
| Earth | Moon - Lunar Terrain | [Moon - Lunar Terrain.jpg](textures/Earth/Moon%20-%20Lunar%20Terrain/Moon%20-%20Lunar%20Terrain.jpg) | 4096×4096 | 5.8 |
| Earth | Moon - Lunar Terrain | [Moon - Lunar Terrain.tif](textures/Earth/Moon%20-%20Lunar%20Terrain/Moon%20-%20Lunar%20Terrain.tif) | 4096×4096 | 50.4 |
| Earth | Moon - Southern Sea | [Moon - Southern Sea.jpg](textures/Earth/Moon%20-%20Southern%20Sea/Moon%20-%20Southern%20Sea.jpg) | 3000×3000 | 4.4 |
| Earth | Moon - Southern Sea | [Moon - Southern Sea.tif](textures/Earth/Moon%20-%20Southern%20Sea/Moon%20-%20Southern%20Sea.tif) | 3000×3000 | 27.0 |
| Mars | Mars | [Mars.jpg](textures/Mars/Mars/Mars.jpg) | 1440×720 | 1.0 |
| Mars | Mars | [Mars.tif](textures/Mars/Mars/Mars.tif) | 1440×720 | 3.1 |
| Mars | Cambridge Bay | [Mars - Cambridge Bay.jpg](textures/Mars/Cambridge%20Bay/Mars%20-%20Cambridge%20Bay.jpg) | 4278×1143 | 4.1 |
| Mars | Deimos | [Mars - Deimos.jpg](textures/Mars/Deimos/Mars%20-%20Deimos.jpg) | 1440×720 | 0.5 |
| Mars | Deimos | [Mars - Deimos.tif](textures/Mars/Deimos/Mars%20-%20Deimos.tif) | 1440×720 | 3.1 |
| Mars | Phobos | [Mars - Phobos.jpg](textures/Mars/Phobos/Mars%20-%20Phobos.jpg) | 1440×720 | 0.6 |
| Mars | Phobos | [Mars - Phobos.tif](textures/Mars/Phobos/Mars%20-%20Phobos.tif) | 1440×720 | 3.1 |
| Jupiter | Jupiter | [Jupiter.jpg](textures/Jupiter/Jupiter/Jupiter.jpg) | 720×360 | 0.2 |
| Jupiter | Jupiter | [Jupiter.tif](textures/Jupiter/Jupiter/Jupiter.tif) | 720×360 | 0.8 |
| Jupiter | Callisto | [Jupiter - Callisto.jpg](textures/Jupiter/Callisto/Jupiter%20-%20Callisto.jpg) | 1440×720 | 0.8 |
| Jupiter | Callisto | [Jupiter - Callisto.tif](textures/Jupiter/Callisto/Jupiter%20-%20Callisto.tif) | 1440×720 | 3.1 |
| Jupiter | Europa | [Jupiter - Europa.jpg](textures/Jupiter/Europa/Jupiter%20-%20Europa.jpg) | 1440×720 | 0.6 |
| Jupiter | Europa | [Jupiter - Europa.tif](textures/Jupiter/Europa/Jupiter%20-%20Europa.tif) | 1440×720 | 3.1 |
| Jupiter | Ganymede | [Jupiter - Ganymede.jpg](textures/Jupiter/Ganymede/Jupiter%20-%20Ganymede.jpg) | 1440×720 | 0.7 |
| Jupiter | Ganymede | [Jupiter - Ganymede.tif](textures/Jupiter/Ganymede/Jupiter%20-%20Ganymede.tif) | 1440×720 | 3.1 |
| Jupiter | Io (A) | [Jupiter - Io (A).jpg](textures/Jupiter/Io%20(A)/Jupiter%20-%20Io%20(A).jpg) | 1440×720 | 0.7 |
| Jupiter | Io (A) | [Jupiter - Io (A).tif](textures/Jupiter/Io%20(A)/Jupiter%20-%20Io%20(A).tif) | 1440×720 | 3.1 |
| Jupiter | Io (B) | [Jupiter - Io (B).jpg](textures/Jupiter/Io%20(B)/Jupiter%20-%20Io%20(B).jpg) | 1440×720 | 0.6 |
| Jupiter | Io (B) | [Jupiter - Io (B).tif](textures/Jupiter/Io%20(B)/Jupiter%20-%20Io%20(B).tif) | 1440×720 | 3.1 |
| Saturn | Saturn | [Saturn.jpg](textures/Saturn/Saturn/Saturn.jpg) | 720×360 | 0.3 |
| Saturn | Saturn | [Saturn.tif](textures/Saturn/Saturn/Saturn.tif) | 720×360 | 0.8 |
| Saturn | Dione | [Saturn - Dione.jpg](textures/Saturn/Dione/Saturn%20-%20Dione.jpg) | 1440×720 | 0.6 |
| Saturn | Dione | [Saturn - Dione.tif](textures/Saturn/Dione/Saturn%20-%20Dione.tif) | 1440×720 | 3.1 |
| Saturn | Enceladus | [Saturn - Enceladus.jpg](textures/Saturn/Enceladus/Saturn%20-%20Enceladus.jpg) | 1440×720 | 0.5 |
| Saturn | Enceladus | [Saturn - Enceladus.tif](textures/Saturn/Enceladus/Saturn%20-%20Enceladus.tif) | 1440×720 | 3.1 |
| Saturn | Iapetus | [Saturn - Iapetus.jpg](textures/Saturn/Iapetus/Saturn%20-%20Iapetus.jpg) | 1440×720 | 0.4 |
| Saturn | Iapetus | [Saturn - Iapetus.tif](textures/Saturn/Iapetus/Saturn%20-%20Iapetus.tif) | 1440×720 | 3.1 |
| Saturn | Mimas | [Saturn - Mimas.jpg](textures/Saturn/Mimas/Saturn%20-%20Mimas.jpg) | 1440×720 | 0.5 |
| Saturn | Mimas | [Saturn - Mimas.tif](textures/Saturn/Mimas/Saturn%20-%20Mimas.tif) | 1440×720 | 3.1 |
| Saturn | Rhea | [Saturn - Rhea.jpg](textures/Saturn/Rhea/Saturn%20-%20Rhea.jpg) | 1440×720 | 0.5 |
| Saturn | Rhea | [Saturn - Rhea.tif](textures/Saturn/Rhea/Saturn%20-%20Rhea.tif) | 1440×720 | 3.1 |
| Saturn | Tethys | [Saturn - Tethys.jpg](textures/Saturn/Tethys/Saturn%20-%20Tethys.jpg) | 1440×720 | 0.6 |
| Saturn | Tethys | [Saturn - Tethys.tif](textures/Saturn/Tethys/Saturn%20-%20Tethys.tif) | 1440×720 | 3.1 |
| Saturn | Titan | [Saturn - Titan.jpg](textures/Saturn/Titan/Saturn%20-%20Titan.jpg) | 720×360 | 0.0 |
| Saturn | Titan | [Saturn - Titan.tif](textures/Saturn/Titan/Saturn%20-%20Titan.tif) | 720×360 | 0.8 |
| Uranus | Ariel | [Uranus - Ariel.jpg](textures/Uranus/Ariel/Uranus%20-%20Ariel.jpg) | 1440×720 | 0.3 |
| Uranus | Ariel | [Uranus - Ariel.tif](textures/Uranus/Ariel/Uranus%20-%20Ariel.tif) | 1440×720 | 3.1 |
| Uranus | Miranda | [Uranus - Miranda.jpg](textures/Uranus/Miranda/Uranus%20-%20Miranda.jpg) | 1440×720 | 0.3 |
| Uranus | Miranda | [Uranus - Miranda.tif](textures/Uranus/Miranda/Uranus%20-%20Miranda.tif) | 1440×720 | 3.1 |
| Uranus | Oberon | [Uranus - Oberon.jpg](textures/Uranus/Oberon/Uranus%20-%20Oberon.jpg) | 1440×720 | 0.1 |
| Uranus | Oberon | [Uranus - Oberon.tif](textures/Uranus/Oberon/Uranus%20-%20Oberon.tif) | 1440×720 | 0.3 |
| Uranus | Titania | [Uranus - Titania.jpg](textures/Uranus/Titania/Uranus%20-%20Titania.jpg) | 1440×720 | 0.3 |
| Uranus | Titania | [Uranus - Titania.tif](textures/Uranus/Titania/Uranus%20-%20Titania.tif) | 1440×720 | 3.1 |
| Uranus | Umbriel | [Uranus - Umbriel.jpg](textures/Uranus/Umbriel/Uranus%20-%20Umbriel.jpg) | 1440×720 | 0.2 |
| Uranus | Umbriel | [Uranus - Umbriel.tif](textures/Uranus/Umbriel/Uranus%20-%20Umbriel.tif) | 1440×720 | 3.1 |
| Neptune | Neptune | [Neptune.jpg](textures/Neptune/Neptune/Neptune.jpg) | 720×360 | 0.2 |
| Neptune | Neptune | [Neptune.tif](textures/Neptune/Neptune/Neptune.tif) | 720×360 | 0.8 |
| Neptune | Triton | [Neptune - Triton.jpg](textures/Neptune/Triton/Neptune%20-%20Triton.jpg) | 1440×720 | 0.2 |
| Neptune | Triton | [Neptune - Triton.tif](textures/Neptune/Triton/Neptune%20-%20Triton.tif) | 1440×720 | 3.1 |
| Pluto | Pluto | [Pluto.jpg](textures/Pluto/Pluto/Pluto.jpg) | 720×360 | 0.4 |
| Pluto | Pluto | [Pluto.tif](textures/Pluto/Pluto/Pluto.tif) | 720×360 | 0.8 |
| Pluto | Charon | [Pluto - Charon.jpg](textures/Pluto/Charon/Pluto%20-%20Charon.jpg) | 720×360 | 0.3 |
| Pluto | Charon | [Pluto - Charon.tif](textures/Pluto/Charon/Pluto%20-%20Charon.tif) | 720×360 | 0.8 |

## Sources for the four gap-fills

| Body | File(s) | Size (px) | Source / licence | Notes |
|---|---|---|---|---|
| Sun | [sunmap.jpg](textures/Sun/Sun/sunmap.jpg) | 1638×819 | Solar System Scope, CC BY 4.0 | Artistic granulation texture, not a measured map |
| Mercury | [mercurymap.jpg](textures/Mercury/Mercury/mercurymap.jpg), [mercurynormal.jpg](textures/Mercury/Mercury/mercurynormal.jpg) | 1638×819 | Solar System Scope, CC BY 4.0 | Based on NASA MESSENGER imagery; includes a normal map for relief |
| Uranus | [uranusmap.jpg](textures/Uranus/Uranus/uranusmap.jpg) | 1638×819 | Solar System Scope, CC BY 4.0 | Almost featureless — true to Uranus in visible light |
| Saturn's rings | [saturnringcolortrans.png](textures/Saturn/Rings/saturnringcolortrans.png) | 1024×512, RGBA | Solar System Scope, CC BY 4.0 (rearranged by Qt) | Two ring discs with transparency; see `derived/saturn_ring_radial.png` for a standard strip |

Public-domain, higher-resolution originals exist for Mercury from USGS Astrogeology (e.g. the MESSENGER MDIS global mosaics), but they are hundreds of MB to several GB. Still not covered by either source: Ceres, Vesta and other asteroids, and comets.

## derived/

| File | What it is |
|---|---|
| `jupiter_map.png` | Voyager Jupiter map with its strong yellow cast reduced (~22% less saturation), local contrast equalised, upscaled to 2880×1440 |
| `callisto_map.png` | Callisto map with the ~18% of the surface never imaged (white in the original) filled with the median terrain tone, tinted warm grey-brown |
| `saturn_ring_radial.png` | Saturn's rings as a 1024×64 RGBA strip, inner edge (left, 48% of outer radius — matching the real D-ring/F-ring ratio) to outer edge (right); averaged around the ring from the Solar System Scope texture, CC BY 4.0 |
| `callisto_gapmask.png` | Mask of those never-imaged areas (white = no data), feathered — use it to blend in procedural detail |

Higher-resolution sources not included here: Cassini's Jupiter map (NASA/JPL [PIA07782](https://photojournal.jpl.nasa.gov/catalog/PIA07782), 3601×1801) and the USGS [Callisto Galileo/Voyager 1 km global mosaic](https://astrogeology.usgs.gov/search/map/callisto_galileo_voyager_global_mosaic_1km) (public domain).
