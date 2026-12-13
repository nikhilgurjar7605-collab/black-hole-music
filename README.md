# Black Hole Music

A responsive, cinematic music-player interface inspired by the reference image.

## Run locally

Open `index.html` in a browser, or serve the folder with any static file server:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Included

- Overlapping, selectable cover-art cards
- Atmospheric teal background and translucent glass-style player dock
- Play/pause, previous/next, seek and volume controls
- Queue panel and basic track search
- Responsive layout for mobile and desktop

## OurMoments museum route

A separate interactive romantic museum experience has been added without changing the music-player homepage.

- Route: `/s/s50jAl/`
- Source: `s/s50jAl/index.html`
- Includes the postcard intro, illustrated transition, scrapbook, archery interaction, three-knock door, scratch-to-reveal gallery, 3×3 photo puzzle, love-note wall, sealed letter, optional voice-message playback, promises and downloadable keepsake.
- Visitors can upload their own photos and personalize names, opening text, letter and relationship date in the browser.
- The uploaded photos and edits are local to that browser session; this static route does not upload personal media to a server.

## Do You Love Me? experience

A separate, mobile-friendly 16-question romantic experience is available at `/love/` (source: `love/index.html`). It includes original inline bear-and-panda-inspired illustrations, a progress bar, accessible Yes/No choices, back navigation that preserves answers, a celebratory result, confetti, replay and reset controls. It uses plain HTML, CSS and JavaScript with no added dependencies or external artwork. The existing music player and museum route remain separate and unchanged.

## Customizing

Edit the `tracks` array near the bottom of `index.html` to change track titles, artists, cover artwork and audio URLs. The museum route's default names and copy are in `s/s50jAl/index.html`.

The music player uses sample audio and remote artwork for demonstration. Replace them with audio and images you own or are licensed to use before publishing a public music service.
