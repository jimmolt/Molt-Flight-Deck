# Flight Weather

Aviation weather display: live flight category (VFR / MVFR / IFR / LIFR) for up to 5 airports near a ZIP code, a 7-day VFR flying outlook, two switchable weather maps (radar, wind, gusts, rain, clouds, temperature, satellite).

**Live:** https://jimmolt.github.io/Molt-Flight-Deck/

- Click the gear (top right) to set the ZIP code, up to 5 airports, and the home airport (✓) that drives the 7-day forecast
- "Copy TV link" in settings makes a link with your settings built in, for the Pi/TV (`?kiosk=1&zip=…&apts=…&home=…`)
- METARs: National Weather Service (api.weather.gov) · Forecast: Open-Meteo · Maps: Windy
- Add `?demo=1` to preview with sample data

Forecast ratings are model-based estimates, not a weather briefing.
