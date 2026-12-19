# Export and restore both exam histories

Open **Profile & backup** and choose **Export JSON** to keep a portable copy. The export includes the supported exam histories, attempts and saved questions. Keep the complete file instead of copying only the summary visible on screen.

To recover a saved export, choose **Import backup**, review its contents and confirm the intended replacement. Export the current destination state first if it contains progress you may still need. Import is a deliberate recovery action, not an automatic merge of every record from two histories.

Earlier Lakshya progress has a compatibility path, but a familiar filename does not prove that arbitrary JSON is valid. The import path validates the format and size. Active tests and writing drafts have their own device storage behavior, so preserve them separately before clearing data or moving to a new device.

## Implementation references

- [src/App.tsx](../../src/App.tsx)
- [src/lib/store.ts](../../src/lib/store.ts)
