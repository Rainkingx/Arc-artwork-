# ARC Artwork

Remote character portrait catalogue for ARC (Archive · Read · Collect).

## Updating portraits

- Upload portrait WebP files to the repository root (recommended 600 × 900).
- Map ARC character IDs to filenames in `manifest.json`.
- Increase the manifest `version` whenever artwork changes to refresh image caches.
- ARC's development integration refreshes the catalogue every six hours when character screens are opened, keeps the last successful catalogue, and falls back to Metron or a placeholder.
- Only distribute artwork with appropriate permissions and attribution. Rights for the currently supplied portraits have not been independently verified.

The application integration requires an updated APK once; subsequent artwork changes do not require a new APK.
