GPS Map Camera – NH-29 Automatic iPhone FINAL WORKING

This build fixes the GPS Photo generation workflow.

Automatic workflow:
1. Take/select an iPhone photo.
2. The tool first reads GPS coordinates from the photo's EXIF metadata.
3. If EXIF GPS is unavailable, it requests iPhone/Safari location.
4. The coordinates are matched to the embedded NH-29 Package III/IV KML station data.
5. Chainage, project and village/address are filled automatically.
6. Tap GPS Photo तैयार करें.
7. Tap Save to iPhone Photos → iOS Share Sheet → Save Image.

No manual latitude, longitude, chainage, village or project entry is required.

Important:
- iPhone Safari needs Location permission if the original photo does not contain EXIF GPS.
- If opening an HTML file directly from the iPhone Files app prevents geolocation, host the HTML on HTTPS. EXIF GPS still works for location-enabled iPhone photos.
- The KML files supplied by the user are embedded as station data.
- Normal web apps cannot silently write into Photos; the supported iPhone method is Share Sheet → Save Image.
