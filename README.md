# Do Not Stop

A mobile-first, map-based outdoor game prototype. It uses GPS or a manually selected map location for the player marker, a camera still plus Google Gemini to pause the simulated monster indoors, and OpenStreetMap/CARTO for the map and mapped walkways.

## Run locally

Serve this directory from `localhost` or an HTTPS host (camera and location permissions require a secure context), then open `index.html` on a phone. For example:

```sh
python3 -m http.server 8000
```

In Setup, paste a Google AI Studio API key. The app keeps the key only in page memory, sends it directly to Google, and discovers a stable Gemini Flash model available to that key. Restrict the key in Google AI Studio; a browser app cannot keep a client-side key secret.

## Safety and data limits

This is a walking-only game. Do not run, cross roads to reach a marker, enter private property, or play where it is unsafe. A GPS fix is optional: pan and zoom the map, then choose "Use Map Center as Starting Point" when GPS is unavailable or inaccurate. GPS accuracy is not used to block gameplay, so approximate or manual locations can make distances, proximity warnings, and win/caught results wrong; neither location nor the camera model's indoor/outdoor guess is a safety system. OpenStreetMap does not guarantee sidewalk completeness, land ownership, public access, or current conditions. Random placement uses only mapped pedestrian ways and tagged sidewalks and refuses to start when it cannot find suitable mapped locations. Check each location yourself.

The camera is requested only when starting a run or tapping its preview, used to capture a still about every five seconds, and stopped when a run ends. The image is sent to Google's Gemini API for classification. Location stays in the browser and is used to retrieve nearby map data from Overpass.
