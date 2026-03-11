# Guille Comic Reader

A beautiful, single-page comic reader web app that streams comics from the Internet Archive.

Built with love for Guille.

## Features

- 15 comics including Invincible (compendiums + 145 individual issues), Walking Dead, V for Vendetta, Batman, Scott Pilgrim, Maus, Bone, Sandman, Spawn, and more
- Two-page spread mode (desktop) / single page (mobile)
- Keyboard navigation (arrow keys, space)
- Touch gestures (swipe, pinch-to-zoom, double-tap)
- Bookmarks and reading progress saved locally
- Page preloading for smooth reading
- Fullscreen mode
- Dark theme optimized for reading

## How to Use

1. Open the app in your browser
2. Pick a comic from the library
3. Select a volume/issue
4. Read and enjoy!

### Controls

| Action | Desktop | Mobile |
|--------|---------|--------|
| Next page | `Right Arrow` / `Space` | Swipe left |
| Previous page | `Left Arrow` | Swipe right |
| Toggle spread | `S` | Button |
| Zoom in/out | `+` / `-` | Pinch / Double-tap |
| Fullscreen | `F` | Button |
| Bookmark | `B` | Button |
| Back to library | `Escape` | Button |

## Deployment

This is a single HTML file (`index.html`) — no build step needed. Just host it on any static server.

### GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings > Pages**
3. Set source to **main branch** / root
4. Your reader will be live at `https://<username>.github.io/<repo-name>/`

## Tech

- Pure HTML/CSS/JavaScript (no frameworks, no dependencies)
- Images served from Internet Archive's BookReader API
- All data stored in `localStorage`

## License

MIT
