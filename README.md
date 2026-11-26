# Basement Thermosiphon 3D

An interactive 3D model of how a 33,000 BTU/h vent-free gas log set in a basement heats a five-room first floor through gravity: floor registers, cold-air returns, an open stairwell and doorways. No fans.

**▶ Run it:** https://dallasmanning98-commits.github.io/basement-thermosiphon-3d/

![Iso view](docs/iso.png)

## What it does

- **Pressure-network airflow.** Each zone has a pressure. Every opening (registers, return ducts, stairwell, doors, envelope leaks) is an orifice whose flow depends on the pressure difference at its height, including the weight of the air column inside it. The pressures are solved each step so mass balances in every room. Air rising through the registers has to come back down the returns, stairs or leaks, the way a real gravity loop works.
- **Two-way exchange** through large openings: Epstein's correlation for horizontal openings (stairwell, registers) and the neutral-plane formula for doorways.
- **Two-node rooms** (air + structure), basement stratification, wall/window/ceiling losses, and stack-driven infiltration.
- **Modulating burner** with an on/off band like the log set's thermostat, plus gas use and cost.
- **Live mode** runs on the real clock and pulls current outdoor temperature and wind from [Open-Meteo](https://open-meteo.com) for an address you type in. On start it replays the last 48 h of real weather so the house begins at realistic temperatures.
- **3D view** (three.js): orbit, preset views (iso, plan, section, per floor), exploded floors, air particles driven by the computed airflow and colored by temperature, and per-opening CFM labels.

![Exploded view](docs/explode.png)

## Using it

Open `index.html` in a modern browser. It needs internet to load three.js and, in Live mode, weather.

- **Live mode:** type your address and press **Set**. It's looked up with OpenStreetMap Nominatim from your browser and saved only in that browser's local storage. Nothing is sent anywhere else.
- **What-if tests:** uncheck Live to get manual outdoor temperature, wind and speed (up to 3600×).
- **Calibrate:** open *Building parameters* to set R-values, window areas, leakage and burner size for your house.

## Assumptions to check

- Return ducts drop to 1 ft above the basement floor by default. If yours are bare floor grilles, change *Return construction*. It makes a big difference.
- Room areas, wall areas and windows are estimates. Edit them to match your house.
- Pilot ≈ 1,000 BTU/h and low fire = 50 % are assumptions.

This is an educational model, not a sizing or safety tool. Follow the manufacturer's manual for vent-free heater sizing and ventilation, and keep a CO alarm in the basement.
