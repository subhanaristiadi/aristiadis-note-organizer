# Aristiadi's Note Organizer

A clean, lightweight web tool for creating, saving, editing, deleting, and categorizing notes — right in your browser. Everything lives in a single HTML file. Notes are stored locally via `localStorage`, and you can optionally sign in with Google to sync them to the cloud so they open in any browser.

🌐 **Live demo:** https://subhanaristiadi.github.io/aristiadis-note-organizer/

## Features

- **Notes** — Each note stores a **title**, **tags**, **note text**, **date created**, and **date modified**.
- **Card view** — Notes are shown as a responsive grid of cards, each with a title, truncated body, tag chips, and created/modified timestamps.
- **Create / Edit / Delete** — Add a note with the **+** button (bottom-right), edit by clicking any card, and delete via the trash icon that appears on hover (with a confirmation).
- **Tag-based filtering** — A horizontal, scrollable list of tag chips (`All` plus one per tag) to filter notes by category.
- **Full-text search** — Search matches titles, note bodies, and tags.
- **Sorting** — Toggle between *Date created* and *Date modified* (newest first).
- **Local persistence** — Without signing in, data is saved to your browser's `localStorage`, so notes survive reloads on the same device.
- **Google sign in & cloud sync** — Sign in with Google to store notes in Firestore (`users/{uid}/notes`) with real-time sync, so the same notes open in any browser or device. Sign out to return to local notes.
- **First-load sample data** — The app seeds three example notes on the first visit in local mode so it isn't empty.
- **Dark mode** — Toggle light/dark from the header button. The choice is saved in your browser; on first visit it follows your system preference.

## Tech

- **Vanilla** HTML, CSS, and JavaScript — no build step or frameworks.
- Single-file app (`index.html`) with embedded styles and logic.
- **Firebase** (optional cloud sync): Firebase Auth (Google provider) and Cloud Firestore via the modular Web SDK from the Firebase CDN.
- **Responsive** layout: a search bar on desktop, and a tappable search icon that expands the field on mobile.

## Data model

Each note is stored as an object:

| Field        | Description                             |
| ------------ | --------------------------------------- |
| `id`         | Unique identifier                       |
| `title`      | Note title                              |
| `tags`       | Array of lowercase tag strings          |
| `text`       | Note body                               |
| `created`    | Creation timestamp (ms since epoch)     |
| `modified`   | Last-modified timestamp (ms since epoch)|

Local mode keeps data in `localStorage` under the key `aristiadi_notes_v1`. When signed in, each note is a document at `users/{uid}/notes/{noteId}` in Firestore (readable and writable only by its owner through security rules).

## Getting started

No installation or build required.

1. Clone the repository (or just use the live demo above).
2. Open `index.html` in any modern browser.

```bash
git clone https://github.com/subhanaristiadi/aristiadis-note-organizer.git
cd aristiadis-note-organizer
python -m http.server 8080
# then open http://localhost:8080
```

> Google sign in requires `http://localhost` or `https://`, not `file://`. Notes created locally stay in that browser; sign in to sync them and open them in other browsers. Clearing browser storage clears local notes. See `FIREBASE_SETUP.md` for the Firebase Auth and Firestore configuration.

## Usage

- **Add** — Click the black **+** button in the bottom-right corner.
- **Edit** — Click any note card to open it in the editor.
- **Delete** — Hover a card and click the trash icon (confirm to delete).
- **Filter** — Click a tag chip to show only notes with that tag; click **All** to clear.
- **Search** — Type keywords in the search box to find notes by title, text, or tag.
- **Sort** — Use the sort dropdown to order by *Date created* or *Date modified*.
- **Sign in / Sign out** — Use the **Sign in with Google** button in the header to enable cloud sync; **Sign out** returns to local notes.

## Project structure

```
.
├── index.html         # The entire app: markup, styles, and logic
└── FIREBASE_SETUP.md  # Firebase Auth + Firestore setup guide
```

## License

Free to use, modify, and share.
