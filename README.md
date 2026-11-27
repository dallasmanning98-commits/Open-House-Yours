# Open House Yours

*Basement thermosiphon 3D: build your house, watch the heat move.*

An interactive 3D model of how a fan-less heater (such as a vent-free gas log in the basement) heats a house by gravity alone. Warm air rises through floor registers and stairwells, cool air sinks back down cold-air returns, and heat leaks out through walls, windows, the ground and the attic.

**▶ Run it:** https://dallasmanning98-commits.github.io/Open-House-Yours/

**▶ Pick Your House Auto-Builder:** https://dallasmanning98-commits.github.io/Open-House-Yours/pick-your-house.html shows a clickable map of nearby building outlines, so you can pick your house when the address pin lands in the street. It also has a story-and-a-half layout with knee-wall attics and a center hall for floors with several bedrooms.

![Example house](docs/iso.png)

## Build your house from its address

Type your address and press **🏗 Build my house from this address** (or use **Build from an address** at the top of the builder). The model builds itself:

1. **Finds the house.** The address is geocoded with OpenStreetMap Nominatim.
2. **Reads the real building outline** from OpenStreetMap (Overpass API): footprint area, length × width from the minimum bounding rectangle, which way the long side runs, plus floors and year built when they're tagged.
3. **Reads the listing, if you paste it.** Open the home's Zillow, Realtor.com or Redfin page, press Ctrl+A, Ctrl+C, and paste it into the box. The parser picks out living area, beds, baths (full and half), stories (1.5-story counts as 2 levels), basement and year built. The text never leaves your browser. Zillow and Realtor.com can't be read automatically: they block automated access and their terms forbid scraping.
4. **Generates the base model:** levels and basement; rooms sized by type (living, kitchen, dining, bedrooms, baths, laundry) in two balanced rows per floor; supply registers, cold-air returns, stairwells and doors; window area, wall, window, ceiling and basement insulation, and air leakage set from the construction era; ground temperature from latitude.
5. **Shows what's real and what's estimated** (✓ real data, ≈ estimate), so you know what to check.

Then customize the envelope, registers, doors and windows in the builder tables before pressing **Apply & simulate**. The address also feeds Live mode's weather.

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
