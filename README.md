# CICAN DUBLIN FIELDWORK

A separate mobile-first Progressive Web App for photographic fieldwork across the official four-authority Dublin NIAH register.

**App:** https://cicangeorgealin.github.io/cican-dublin-fieldwork/  
**Public archive:** https://cicangeorgealin.github.io/cican-dublin/

## Catalogue
- Exactly 7,535 unique NIAH registrations, imported from `CicanGeorgeAlin/cican-dublin/data/niah-registered-objects.json`.
- Dublin City 5,692; Fingal 667; South Dublin 790; Dún Laoghaire–Rathdown 386.
- Eight JSON shards keep catalogue requests manageable.
- Source blob SHA: e6e782f4bbb17817106f716a7cc921d7dd695c96.
- All catalogue coordinates are labelled SOURCE_DERIVED_NOT_FIELD_VERIFIED. They are not founder GPS observations.

## Features
- Search/filter all 7,535 objects.
- Google Maps walking directions use the catalogue latitude/longitude.
- Capture up to five fresh high-accuracy GPS fixes; retain samples, accuracy and timestamps.
- Separate visited, photographed, GPS recorded and GPS verified counts.
- Camera/gallery photographs, access and condition notes, point-represents field.
- Encrypt local field records and photographs with PBKDF2-SHA-256 (310,000 iterations) and AES-256-GCM before saving to IndexedDB.
- Export/restore an encrypted backup; app shell and catalogue shards cache for offline use after first successful load.

## Privacy and limitations
This is static GitHub Pages software. It has no server-side private database and does not upload field observations or photographs. The passphrase and key stay in browser memory. The vault belongs to the browser profile/device. Export encrypted backups regularly and keep a second copy safely. If both device data and backups are lost, records cannot be recovered. The repository and app code are public; do not put secrets in them.

Five GPS fixes with median device-reported accuracy <=25 m are labelled GPS VERIFIED. This is a practical fieldwork threshold, not survey-grade certification. Fixes up to 100 m can be retained as GPS RECORDED. Source coordinates are never overwritten. Respect private property, access restrictions and photography rules.

## Use
1. Open the app over HTTPS on your phone.
2. Create a unique passphrase of at least 12 characters.
3. Search/select the exact NIAH object.
4. Open Google Maps and travel to a lawful public viewpoint.
5. Capture GPS and photographs; enter field observations.
6. Save the encrypted record and export backups regularly.
7. Add the app to your phone home screen.

## Development
Run `node --check app.js` and `node --test scripts/test-fieldwork.mjs`.
GitHub Actions runs these checks on pushes and pull requests.
