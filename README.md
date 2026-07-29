# Kit Builder

Let a club design its own strip, see it on the garment in 3D, and approve what
they are actually going to receive.

Open `kit-builder.html`. That is the whole thing — one file, no install, no
server, no internet connection. Double-click it on any modern machine and it
runs.

![The configurator with the shirt loaded](screenshots/01-configurator-shirt.png)

## What it does

- **Real garments, not flat mock-ups.** The customer spins the kit, sees the
  cloth catch the light, and reads the fit before committing club money to
  fifteen shirts nobody can return.
- **Colour applied live.** Main colour and trim, repainted the moment they are
  chosen. Nothing is pre-rendered, so a new colourway costs nothing to add and
  every combination in the catalogue is already available.
- **Artwork that follows the pattern.** Designs are drawn into the garment's own
  sewing pattern, so a print crosses seams the way it will on the finished kit
  rather than stopping at a panel edge.
- **The garment decides the controls.** A shirt offers designs and trim; socks
  offer a single colour, because that is all a sock can carry. The customer is
  never shown a control that does nothing.
- **Built for a phone in a car park.** Large touch targets, readable contrast,
  full keyboard operation, and motion that can be turned down.

![The socks, which take a single flat colour](screenshots/02-configurator-socks.png)


## Technologies

| Layer | Choice | Why this one |
| --- | --- | --- |
| UI | React 19 + Vite 8 | Fast dev server; the build is a plain static bundle |
| 3D | three.js 0.185 via @react-three/fiber and drei | Declarative scene graph, no imperative render loop to maintain |
| State | zustand | Holds the customer's choices; catalogue data stays separate |
| Routing | react-router 7 | Clean URLs when hosted, hash routing when run from a file |
| API | Express 5 | The only runtime dependency |
| Database | `node:sqlite` (built into Node 22.5+) | No native add-on, which is what makes the single-file build possible |
| Offline bundle | esbuild | Inlines the app and every model into one HTML file |
| Executable | Node SEA | One binary, for a machine with no Node and no npm |
| Container | Docker | Deployment parity, with the database kept outside the image |

Nothing is fetched from the internet while it runs — no fonts, no environment
maps, no decoders. That is what lets the same build work on a hosted shop, on a
laptop at a club meeting, and on a stand with no signal.

## What we need from you

**3D garment models, one per product.** Everything else — colours, designs,
pricing, print positions — is data we can set up and change without touching the
models.

- **glTF or GLB**, exported with UVs switched on. CLO3D, Browzwear or any
  pattern CAD will do it; the UV layout is the flat sewing pattern, which is
  exactly what the artwork needs.
- **Panels kept separate and named** — front, back, sleeves, ribbing. The names
  are how the builder knows which piece is which, and a garment exported as one
  merged shape can only be given one colour.
- **UVs are what unlock artwork.** A garment without them can still be sold in
  the builder, but only in a single flat colour.
- **No baked textures and no compression.** Colour and print are applied at
  runtime, so the model only needs to carry shape.
- **Sensible detail.** Around 200k triangles is plenty for a garment. Denser
  exports are fine — we weld and simplify anything that does not carry artwork,
  which took one sock model from 40 MB to under half a megabyte with no visible
  difference.

Send a model and we will have it in the builder to look at.

## About this build

A demonstration: the catalogue is fixed at build time, and ordering, the basket
and personalisation are not wired up. What you are looking at is the part that
decides whether a club buys — the garment, the colour and the artwork on screen.
