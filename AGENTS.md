# Winter Honeymoon 2026: notes for agents

- `index.html` is the whole itinerary (served by GitHub Pages), `slide/index.html` is the slide deck, and `files/A-Winter-Honeymoon-Vienna-to-Prague.pdf` is a print of `index.html`. Rebuild the PDF with every itinerary change.
- The day maps read the JSON in `<script type="application/json" id="tripmap-data">`. Each day lists its pins (`ll` is [lat, lon]; `visits` holds [time, slot title]) and `seq`, the route order. When a slot's time, title or place changes, update its pin too. Write the JSON back with `json.dumps(d, ensure_ascii=False, separators=(",", ":"))` so the file keeps its format.

## Rebuilding the PDF

1. Serve the folder: `python3 -m http.server 8765 --bind 127.0.0.1`.
2. Make a temporary copy, `.pdf-build.html`, and add `<style>@media screen { .tripmap .map { height: 300px !important; } .tripmap.big .map { height: 420px !important; } }</style>` before `</head>`. With a 764 px window, this makes each map the size it has in print (686 x 300 px), so Leaflet fits the pins at that size and none are cut off.
3. Print it with headless Chrome:
   `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --no-first-run --user-data-dir="$(mktemp -d)" --window-size=764,1000 --no-pdf-header-footer --virtual-time-budget=30000 --print-to-pdf=files/A-Winter-Honeymoon-Vienna-to-Prague.pdf http://127.0.0.1:8765/.pdf-build.html`
4. Delete `.pdf-build.html`. Check the page count with Ghostscript and look at the pages you changed: `gs -q -dNOPAUSE -dBATCH -sDEVICE=png16m -r60 -dFirstPage=N -dLastPage=N -sOutputFile=page.png <pdf>`.

Known print quirk: when a timeline card breaks across two pages, Chrome sometimes draws the card's place label over its last line. A small wording change before the card moves the break.
