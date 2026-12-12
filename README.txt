LANDLINK PWA — VERSION 2

FEATURES
- Buyer and seller records with map pins (green buyers, red sellers).
- India-focused Leaflet/OpenStreetMap map.
- Buyer requirements: preferred area, maximum budget, desired land area/unit, property type, district and notes.
- Seller property details: location, asking price, land area/unit, property type, district, notes and photos.
- Buyer–seller opportunity matching with a transparent heuristic score.
- Search, filters, contact profiles, edit/delete.
- IndexedDB local database and JSON backup/restore including photos.

IMPORTANT: SAFARI DATA DELETION
The live database is stored in Safari/PWA website storage (IndexedDB). iPadOS does not provide a supported way for a normal PWA to guarantee that this storage survives clearing Safari website data. Home Screen installation does NOT create an independent protected database.
To protect records:
1. Tap “Back up database” inside LandLink.
2. Save the downloaded LandLink-backup-YYYY-MM-DD.json file in the iPad Files app, preferably iCloud Drive or On My iPad.
3. Make fresh backups after important changes.
4. If Safari data is cleared or you move devices, open LandLink and tap “Restore backup”, then select the JSON file from Files.
The restore operation merges records by ID; it replaces matching IDs and keeps other current records.
A backup file is a sensitive file containing names, phone numbers, coordinates and property photographs. Keep it private and secure.

MATCHING LOGIC
Matches are suggested, not guaranteed. The app considers:
- location text / district overlap
- property type
- seller asking price compared with buyer maximum budget
- land area and matching unit
Some information may be missing or use different local land units. Always verify exact land measurement, boundaries, ownership, documents, location and price with the parties. A match score is an internal screening aid, not a legal or valuation conclusion.

MAP / INTERNET
The app shell is cacheable, but OpenStreetMap tiles require internet. The map uses OpenStreetMap contributors. Current-location access requires permission and HTTPS.

DEPLOY
Upload all files to the root of a GitHub repository. Enable GitHub Pages from main branch/root. Open the HTTPS URL in Safari and use Share > Add to Home Screen.
