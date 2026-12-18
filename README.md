# IIT Bombay campus map (unofficial)

A fast, installable campus map for phones: search (short forms like H12, MB, VMCC work), walking directions with turn-by-turn steps, your own nicknames and saved spots, live location with a compass arrow, a trail of your last 10 minutes of walking, a "where am I" card showing the place you're in or nearest to and your speed, and your own added places (tap the pin + button).

Open it at **https://anshuldeshmukh80-prog.github.io/iitb-campus-map/** and add it to your home screen:
- Android (Chrome): tap **Install** in the banner, or menu ⋮ → *Install app*.
- iPhone (Safari): tap **Share** → *Add to Home Screen*.

## Techfest 2026 schedule

`events.json` holds the Techfest schedule (15–18 Dec 2026), typed in from the printed brochure. Search any event name to jump to its venue, or tap a **Day** chip to see that day's events by start time, with a marker on each venue. Times were read off the brochure's timeline bars, so most are approximate to about half an hour.

Each event looks like this (`place` is a map place id or name; `at` is `[lat, lon]` for spots with no named place):

```json
{"id": "tf26-d3-117", "name": "Robowars", "when": "2026-12-18T09:00", "end": "15:00", "place": "w52511383", "venue": "SOM", "org": "Techfest · Robowars", "day": 3}
```

Nicknames, places and events you add yourself, and the walk trail, are stored only on your own phone.

Not affiliated with IIT Bombay. Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available under the Open Database License.
