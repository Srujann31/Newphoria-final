# Newphoria

A travel planner for short trips in India. Choose a destination and a stay of one to three days to open one of 12 itineraries.

**[Open Newphoria](https://srujann31.github.io/Newphoria-final/) · [Plan a trip](https://srujann31.github.io/Newphoria-final/input.html)**

[![Newphoria’s mountain landscape and trip planner start button](docs/preview.jpg)](https://srujann31.github.io/Newphoria-final/)

## Browse the itineraries

| Destination | One day | Two days | Three days |
| --- | --- | --- | --- |
| Goa | [1 day](https://srujann31.github.io/Newphoria-final/goa1.html) | [2 days](https://srujann31.github.io/Newphoria-final/goa2.html) | [3 days](https://srujann31.github.io/Newphoria-final/goa3.html) |
| Gokarna | [1 day](https://srujann31.github.io/Newphoria-final/gokarna1.html) | [2 days](https://srujann31.github.io/Newphoria-final/gokarna2.html) | [3 days](https://srujann31.github.io/Newphoria-final/gokarna3.html) |
| Ooty | [1 day](https://srujann31.github.io/Newphoria-final/ooty1.html) | [2 days](https://srujann31.github.io/Newphoria-final/ooty2.html) | [3 days](https://srujann31.github.io/Newphoria-final/ooty3.html) |
| Pondicherry | [1 day](https://srujann31.github.io/Newphoria-final/pondicherry1.html) | [2 days](https://srujann31.github.io/Newphoria-final/pondicherry2.html) | [3 days](https://srujann31.github.io/Newphoria-final/pondicherry3.html) |

## How it works

- **Planner** — [input.js](input.js) checks the destination and number of days, then opens a static itinerary. For example, entering `Ooty` and `2` opens [ooty2.html](ooty2.html).
- **Memories** — [memories2.js](memories2.js) resizes selected photos on a canvas and saves them with captions in the browser’s local storage. Clearing site data removes the journal.

## Run locally

From the repository root, run `python -m http.server 8000 --bind 127.0.0.1` and open [localhost:8000](http://localhost:8000). External photos, maps and fonts need an internet connection.

The [original internship prototype](https://github.com/Srujann31/NEWPHORIA) covers Goa and Gokarna.
