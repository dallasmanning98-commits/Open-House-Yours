# Open House Yours

*Basement thermosiphon 3D: build your house, watch the heat move.*

An interactive 3D model of how a fan-less heater (such as a vent-free gas log in the basement) heats a house by gravity alone. Warm air rises through floor registers and stairwells, cool air sinks back down cold-air returns, and heat leaks out through walls, windows, the ground and the attic.

**▶ Run it:** https://dallasmanning98-commits.github.io/Open-House-Yours/

![Example house](docs/iso.png)

## Build your own house

Click **🏠 Edit house** to open the builder:

- **Quick start:** enter heated sq ft, levels, rooms per level, ceiling height, basement yes/no, window % and returns. It generates a complete layout (rooms, registers, returns, stairwells, doors, windows).
- **Rooms:** name, level, plan position (x, z) and size (width × depth, ft), plus window area. Exterior walls are computed from the layout: any edge that doesn't touch another room on the same level.
- **Floor openings:** supply registers, cold-air returns (with duct drop), plain grilles, stairwells and attic hatches, each with size, position and rotation.
- **Doors:** between rooms on the same level, with width, height, position, undercut, and open, closed or always open.
- **Heater:** room, wall, BTU/h, pilot and low-fire.
- **Envelope:** wall/basement R-values, window U, slab, ground temperature, wall and rim leakage.
- **Attic & ceiling leakage:** ceiling insulation R, bypass leakage (ft² per 1,000 ft² of ceiling), attic vent ratio (1/150, 1/300, unvented), ridge height, roof deck U, wind, sun on the roof.
- A live **plan preview** and **validator** flag overlapping rooms, openings outside their rooms, and doors between rooms that don't touch.
- **Export / Import JSON** to save house files and share them.

![Builder](docs/builder.png)

## How the physics works

- **Pressure-network airflow.** Every room and the attic has a pressure. Each opening (register, return duct, stair, hatch, door, crack, soffit/ridge vent) is an orifice whose flow depends on the pressure difference at its height, including the weight of the air column inside it. The network is solved each step with Newton–Raphson and a line search, so mass balances everywhere. Air that rises up the registers has to come back down the returns, stairs or leaks.
- **Two-way exchange** through big openings: Epstein's horizontal-opening correlation (stairs, registers) and the neutral-plane formula for doorways.
- **Attic zone:** heated by ceiling conduction, warm-air bypass leaks and sun on the roof; cooled by the roof deck, soffit/ridge stack flow and wind. Stack pressure pulls cold air in low and pushes warm air out through the ceiling.
- **Two-node rooms** (air + structure), heater-room stratification, ground-coupled basement walls and slab, and a modulating burner with a ±2 °F band.
- **Live mode:** runs on the real clock with outdoor temperature, wind and solar radiation from [Open-Meteo](https://open-meteo.com) for an address you type in. On start it replays the last 48 h of weather. The address is geocoded with OpenStreetMap Nominatim from your browser and saved only in that browser's local storage.

![Exploded 2-story](docs/explode.png)

## Run locally

Open `index.html` in a modern browser. It needs internet to load three.js and, in Live mode, weather.

## Limits

This is an educational model, not a sizing, code-compliance or safety tool. Inputs such as leakage areas, insulation and window values are estimates you should calibrate. Follow the manufacturer's manual for vent-free heater sizing and ventilation, and keep CO alarms on every level.
