# SCAPE° — Wind ist Ausgleich

A browser-only simulation of the land–sea breeze, illustrating the idea that
all wind is just air flowing to equalize a pressure gradient created by
differential heating.

Drag the sun/moon up and down along the rail above the scene — from deep
night up through dawn to full noon. Land heats and cools much faster than
the sea, so the temperature contrast (and its sign) changes continuously as
you drag. Air molecules start out just jiggling randomly with no net
motion; once a temperature gradient exists, they organize into a single
convective circulation cell — rising over the warm side, sinking over the
cool side, with a compensating surface wind (sea breeze by day, land breeze
by night) closing the loop. Small **H**/**T** badges (Hoch/Tief — high/low
pressure) appear once the gradient is strong enough to matter.

**Tageszyklus** drives the sun through a full day–night cycle hands-free so
the whole story — calm, sea breeze building and peaking, calm again, land
breeze building and peaking — plays out on its own; dragging manually always
takes over immediately. **Reset** returns to a calm, dawn-like start.

- Pure client-side canvas + JavaScript — no build step, no server, no
  dependencies beyond a Google Fonts stylesheet.
- Physics: the circulation is driven by an analytic, divergence-free
  streamfunction (so mass is automatically conserved — no artificial
  pile-ups), with amplitude set by a lagged land–sea temperature contrast
  (heating responds to the sun instantly; the resulting wind builds in with
  a short delay, mirroring how the pressure gradient takes a moment to
  develop). Small Brownian jitter plus a per-particle buoyancy term give the
  "molecules start jiggling, then start rising" feel even before the
  organized flow kicks in.
- Design: SCAPE° corporate design (Archivo, thick ink borders, poster-hero
  layout), mobile-first and optimized for touch — matching the sibling
  `chaotic_pendel` project.

Open `index.html` directly, or serve the folder with any static file server.
