# Sameer & Muraffah — Wedding Invitation

Two complete offline copies of the invitation:

| Side | File | URL |
| --- | --- | --- |
| Groom | `index.html` | `/` |
| Bride | `sameer-and-muraffah-wedding/index.html` | `/sameer-and-muraffah-wedding/` |

**Open either `index.html`** (double-click). That's it.

Each page includes:

- Opening card + tassel pull animation
- Petal animation, gold burst effects
- Background music + tick / scratch / reveal sounds
- Scratch-to-reveal date, countdown, calendar, venue, Urdu/English toggle
- WhatsApp RSVP button

The bride page has Muraffah's name first, her family first, and the bride-side
RSVP footer ("Awaiting to welcome all family members" with +92 300 4206556 and
+92 327 4877272, no names). Its RSVP button dials +92 300 4206556 directly.
The groom page keeps the original order.

All fonts, images and sounds are embedded inside each `index.html`, so they work
without internet. The `img/`, `sfx/` and `fonts/` folders contain the original
asset files as a backup.

To change names or dates, open the page in a text editor and search for
`const CFG=`. The `v` section holds the names, and `events` holds the date and
venue. Internet is only needed for the Google Maps / Google Calendar /
WhatsApp buttons.
