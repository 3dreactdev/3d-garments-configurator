# Kit Builder

Design a strip, see it on the real garment in 3D, and know exactly what turns up
in the box.

Open `index.html`. One file — no install, no server, no internet. Double-click
it and it runs.

![The configurator with the shirt loaded](screenshots/01-default-shirt.png)

## What you get

- **The garment, not a flat mock-up.** Spin it, watch the cloth catch the light,
  check the fit — before anyone commits club money to fifteen shirts.
- **Colour, straight away.** Main colour and trim repaint as you pick them.
  Nothing is pre-rendered, so every combination in the catalogue is already there.
- **Artwork that crosses the seams.** Prints go into the garment's own sewing
  pattern, so they wrap like the finished kit instead of stopping at a panel edge.
- **Names, numbers, badges, sponsors and initials.** Pick a spot on the front or
  back schematic and the garment turns round to show it. Numbers and names are
  set in type, so every colour in the palette can be printed.
- **The kit survives a refresh.** Close the tab mid-design and it is still there
  when you come back. One button clears it, and it says exactly what you are
  about to lose before it does.
- **Only the controls that make sense.** A shirt offers designs and trim. Socks
  offer one colour, because that is all a sock can carry.
- **Works on a phone in a car park.** Big touch targets, readable contrast, and
  motion you can turn down.

![The socks, which take a single flat colour](screenshots/11-socks-no-artwork.png)

Nothing is fetched from the internet while it runs — no fonts, no environment
maps, no decoders. The same build works on a hosted shop, on a laptop at a club
meeting, and on a stand with no signal.

## Want this for your own range?

If you sell teamwear — a kit supplier, a club shop, a printer taking club orders
— this is the same builder pointed at your catalogue: your garments, your
colours, your designs, on your site or handed to a rep on a laptop at a club
meeting. Open an issue on this repository, leave your email address, and say what
you sell and roughly how many products or send a email 3dreactdev@gmail.com. We come back with what a build would take
for your range — the section below is the short version of what we would ask for.

## What we need from you

**3D models, one per product — glTF or GLB, exported with UVs on.** Everything
else (colours, designs, print positions) is data we set up and change
without touching a model.

- **Panels separate and named** — front, back, sleeves, ribbing. A garment
  exported as one merged shape can only be given one colour.
- **UVs unlock the artwork.** Without them a garment still sells, but only in a
  single flat colour.
- **Leave colour and artwork out of the model.** The builder paints its own
  texture onto your UVs every time a choice changes, so a multicoloured kit is
  the normal case — panels, stripes and trim all come from that paint. Baked
  textures would mean one file per combination; this way a single model covers
  the whole catalogue. Send it with a plain material and no mesh compression.
- **Around 200k triangles is plenty.** Denser is fine — we simplify anything that
  does not carry artwork. One sock went from 40 MB to under half a megabyte with
  no visible difference.

## The screenshots

`screenshots/` is a walk through one kit, start to finish — navy shirt, yellow
trim, the Shard design, every print element added in turn. Read in order it
shows what a customer actually does.

| File | What it shows |
| --- | --- |
| [01 — the shirt as it opens](screenshots/01-default-shirt.png) | Before anything is chosen. |
| [02 — colours](screenshots/02-colours-navy-yellow.png) | Main colour navy, trim yellow. Two slots, whole catalogue. |
| [03 — player name](screenshots/03-player-name-back.png) | LEWANDOWSKI across the upper back. Picking a back zone turned the garment round on its own. |
| [04 — squad number](screenshots/04-squad-number.png) | Number 9, set in type rather than fixed digit artwork. |
| [05 — sponsor](screenshots/05-sponsor-front.png) | A two-line sponsor on the chest in the second of three faces. The garment turned back to the front. |
| [06 — initials and front number](screenshots/06-initials-and-front-number.png) | Initials on the right chest, number on the front, both together. |
| [07 — club badge](screenshots/07-club-badge.png) | A badge uploaded from the customer's own machine. The file never leaves the browser. |
| [08 — the finished back](screenshots/08-back-name-and-number.png) | Name and number on the design. |
| [09 — after a reload](screenshots/09-after-reload-persisted.png) | The same kit after a full page reload. Only the badge needs choosing again — its image was never uploaded anywhere to restore from. |
| [10 — clearing it](screenshots/10-clear-confirm-dialog.png) | The clear button naming what it is about to remove: the sponsor, the name, the number, the initials. |
| [11 — socks](screenshots/11-socks-no-artwork.png) | No designs, no trim, no print — the model has no UVs, so those controls are not offered rather than offered and doing nothing. |
| [12 — on a phone](screenshots/12-mobile-390.png) | 390 px wide. Garment above, controls below, thumb-reachable. |

Between 11 and 12 the personalisation is gone: switching product clears it,
because the previous garment's print positions may not exist on the next one.

## About this build

A preview, not the finished shop. Design a kit and turn it round properly — but
there is no basket and no checkout.
