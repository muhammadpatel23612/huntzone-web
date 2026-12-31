HUNTZONE WEB ALPHA - separate browser client, does not modify Android app.

This is an early interoperable web client for the existing Node.js HUNTZONE server.
Features: create/join, player identity, role assignment, ready, start, GPS updates, map/storm display, catch by code/GPS, pause, end, rematch, player lists.
Not full Android feature parity: advanced game settings, moving-storm preview, full alert/audio features, and rich results UI are not included yet.

For iPhone GPS, deploy these files to an HTTPS website. The backend must also be accessible via HTTPS/WSS, not an HTTP LAN address, to avoid mixed-content blocking.
The default http://192.168.0.205:8080 is only for local development where browser security allows it; do not expect Safari GPS to work from an HTTP LAN site.
The browser requires an internet connection for Leaflet and OpenStreetMap tiles. Follow map tile usage policies before broad distribution.
Do not publicly expose the existing alpha Node server without security/privacy review.
The server stores active games in memory and restarting it loses matches.
