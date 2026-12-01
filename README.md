# Kamal & Omnia — Wedding Invitation

Animated wedding invitation, Wednesday 27 January 2027, 8:00 PM, AlSaraya Royal Hall, Salah Salem.

| Version | File | Link (once GitHub Pages is on) |
|---|---|---|
| English | `index.html` | https://ahmedgobashy85.github.io/wedding-invitations/ |
| Arabic | `ar/index.html` | https://ahmedgobashy85.github.io/wedding-invitations/ar/ |

Both pages share `music.mp3`, which starts when the ribbon is opened. After that the pages turn by themselves every 7 seconds; guests can pause with the button next to the page counter, or tap/swipe at any time.

To change the music, replace `music.mp3`. To change the timing, edit `AUTO_MS` in each page's script.

## Editing details

Names, date, venue, map link, WhatsApp number and optional photos are in the `CONFIG` block near the top of the `<script>` in each file.

## Publishing

1. Make the repository public: Settings → General → Danger Zone → Change visibility.
2. Turn on Pages: Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save.
