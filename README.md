# Rakshanda Afrin — Portfolio Options Hub

Hub: https://rakshanda-portfolio-options.vercel.app/

## Options
1. Current — https://rakshanda-opt-current.vercel.app/ (`current/`)
2. Editorial Archive (newspaper) — https://rakshanda-opt-editorial.vercel.app/ (`editorial-archive/`)
3. Dark Cinematic (full-screen film) — https://rakshanda-opt-dark.vercel.app/ (`dark-cinematic/`)
4. Warm Research Studio (bento dashboard) — https://rakshanda-opt-warm.vercel.app/ (`warm-studio/`)
5. Chooser Landing (circular carousel) — https://rakshanda-opt-chooser.vercel.app/ (`chooser-landing/`)
6. Index (brutal minimal list) — https://rakshanda-opt-reference.vercel.app/ (`reference-index/`)
7. Playful Scrapbook — https://rakshanda-opt-playful.vercel.app/ (`playful-framer/`)
8. Aspect Ratio (`aspect-ratio/`)
9. Finding Aid (`finding-aid/`)
10. House Seats (`house-seats/`)
11. Viewing Table (`viewing-table/`)
12. Footnotes (`footnotes/`)
13. Picture House (`picture-house/`)
14. Song Booklet (`song-booklet/`)
15. Closed Captions (`closed-captions/`)
16. Her Things (`her-things/`)
17. Desktop (`desktop/`)
18. Wander (`wander/`)
19. Night Map (`night-map/`)
20. Zoetrope (`zoetrope/`)
21. First Light (`first-light/`)
22. Long Take (`long-take/`)
23. Shadow Play (`shadow-play/`)

Two options come in several versions, side by side, for Rakshanda to choose from:
`first-light/looks/` (seven colour looks) and `night-map/looks/` (two versions). Once
one is chosen, it replaces the main page and the `looks/` folder can go.

`previous-live/index.html` is the previous live portfolio
(https://rakshanda-afrin-portfolio.vercel.app/).

Images are embedded as base64 data URIs in the HTML files in this repo,
so each `index.html` is self-contained.


## Fix note (21 Dec 2026)
Sites are now multi-file: index.html + img1.jpg... deployed together to Vercel (images verified live 200). Binary JPGs cannot be pushed via the GitHub snapshot connector, so they are not in this repo; chooser-landing/index-embedded.html is a standalone embedded copy that works alone.

## Options 8-19
These sit inside the hub and are linked with relative paths, so deploying the repo root publishes the hub and all of them together.
Each folder is self-contained: `index.html` (inline CSS and JS, no build step), `img1.jpg` to `img8.jpg` (the sample photographs) and `preview.jpg` (the hub card).
The hub's own `img1.jpg` to `img4.jpg` are now in the repo root.
Text in [square brackets] is placeholder for Rakshanda to supply. The fields are listed in `CONTENT-INVENTORY.md`.
`song-booklet/` also has `print1.png` to `print8.png`: two-ink halftone versions of the sample photographs, to be remade when hers replace them.

## Free resources used in options 16-19
- Objects: 3D models from [Poly Haven](https://polyhaven.com/models), CC0 (public domain), rendered to images.
- Weather: [Open-Meteo](https://open-meteo.com/), no key needed. Free for non-commercial use; data is CC BY 4.0.
- Map in `night-map/`: "Delhi and Vicinity", Survey of India, 1912, from the Bibliothèque nationale de France via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Delhi_and_vicinity._1-31.680_-_Published_under_the_direction_of_colonel_S._G._Burrard..._-_btv1b53063627b.jpg), public domain, recoloured.
- Cinema and gallery dates in `night-map/` come from press accounts and Wikipedia, linked on the page ("About this map"). Some accounts disagree, and positions are approximate. Rakshanda should check them.
- Metro tracks, stations and avenues in `night-map/`: © OpenStreetMap contributors (ODbL). Station opening dates: Wikipedia.
- City lights in `night-map/map/built.webp`: World Settlement Footprint Evolution, DLR, CC BY 4.0, adapted. The spread before 1985 is an illustration.
- Place photographs `night-map/place-*.webp`: Wikimedia Commons, credited on each card with its licence, cropped and resized.
- Horse in `zoetrope/`: Eadweard Muybridge, Animal Locomotion, plate 626, 1887, public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Horse_Annie_G._galloping_with_rider_(rbm-QP301M8-1887-626).jpg), background removed.
- Map in `first-light/`: "Eastern Bengal, Assam, Burmah, and parts of China and Siam", Survey of India, 1870, corrected to 1875, from the Bibliothèque nationale de France via Wikimedia Commons, public domain, straightened and recoloured.
- River and state shapes in `first-light/`: © OpenStreetMap contributors (ODbL). State shapes are simplified and approximate.
- Town lights in `first-light/map/built.webp`: World Settlement Footprint Evolution, DLR, CC BY 4.0, adapted. The spread before 1985 is an illustration.
- Film and cinema dates in `first-light/` come from press accounts and Wikipedia, linked on the page ("About this map"). Some accounts disagree. Rakshanda should check them.
- Awards in `first-light/` come from Wikipedia and press reports, linked on the page. Rakshanda should check them.
- World outline on the film cards: Natural Earth, public domain.
- Photographs `first-light/place-*.webp` and portraits `first-light/by-*.webp`: Wikimedia Commons, credited on each card with its licence, cropped and resized.
- Pictures in `long-take/*.webp`: Wikimedia Commons, public domain, CC BY or CC BY-SA, credited with links at the foot of the page. Each is cropped, retouched and placed inside the next; the combined pictures are shared under CC BY-SA 4.0. The film map (`#film-map`) marks 34 films, cinema halls and directors. Its facts come from Wikipedia and press reports, mostly the same ones as `first-light/`, and Rakshanda should check them, along with the reading list. Portraits and place pictures are credited on the page. The one-shot scroll follows the "Renaissance Film" idea in [cinematic-scroll](https://github.com/Motionsites-AI/cinematic-scroll) (MIT); no code or images from it are used.
- Everything in the `shadow-play/` ride is drawn in code; no outside pictures or sounds are used. The ride idea was suggested by hopsec.dev and the look by the cut-paper films of Lotte Reiniger; no code or images come from either. The vehicles and scenery are imagined. Her home state (Assam) and school (Don Bosco) were given by the site owner; the town and year are still needed.
- Fonts: Google Fonts, open licences.
