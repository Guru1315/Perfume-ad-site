# How it works

ÉCORCE is one long scroll story where **a single 3D glass bottle travels between sections** instead of each section
having its own image. Everything below is how that is held together. (Plain-language and pseudocode only — the
source is private.)

## The page flow

1. **Intro** — the bottle follows the cursor over a dark stage. Press and hold to spray mist; a ring fills; at 100% a
   cream bloom floods out of the nozzle, the site appears underneath and the bottle flies to its place in the carousel.
2. **Home** — ten bottles on a diagonal arc (bottom-left → top-right) over a star-shaped seal with rotating manifesto text.
3. **Fly-in** — the chosen bottle flies into its product page while the other nine fall away.
4. **Product hero** — a two-line editorial title, and the bottle on a travertine plinth with leaves, a flower, cloves and a plum.
5. **Story** — the title bursts apart; story words flip up; the bottle makes one full showcase turn (with a degree counter).
6. **Marquee** — two giant rows of notes and tagline that lean with scroll speed.
7. **Other extraits** — a concave arc of cards; the hero bottle docks into a dashed “Yours” card, the other nine sit in theirs.
8. **Into the scent** — a 3D tunnel of note words the camera travels through.
9. **Composition** — top / heart / base take turns while every note orbits the bottle on a ring of text.
10. **Worn & wanted → ten moods → contact → footer.**

## Layering rule

```
backgrounds / photos   <   DOM text   <   WebGL canvas (the bottle)   <   header
```

The canvas is fixed over the page with pointer events switched off; the DOM does its own hit-testing against the
on-screen boxes the renderer publishes each frame. Photos stay in side lanes so they never fight the bottle.

## One clock

```
on every animation tick(time, dt):
    smoothScroll.update(time)          # Lenis
    scrollTriggers.update()            # GSAP ScrollTrigger
    carouselPhysics(dt)                # glide, snap, colour blend
    domWrites(dt)                      # seal rotation, counters, tunnel, rings
    bottlePoses(dt)                    # where every bottle should be
    if something changed: render()     # WebGL, on demand
```

Nothing else runs its own animation loop, so the DOM and the 3D never drift by a frame.

## A bottle that follows the page

Every section that “holds” the bottle has an invisible placeholder element. Each frame:

```
measure every placeholder's rectangle on screen
find the two placeholders either side of their focus line
blend position, size and rotation between them by how far you've scrolled from one to the other
convert that screen rectangle into a 3D pose
```

- Pinned (sticky) sections report their own focus line, so the bottle docks wherever the layout puts it — mid-screen
  on desktop, the top half of the split-screen story on phones.
- Rotations chain: the story's turn ends where the card dock starts, the tunnel adds one more whole turn, the
  composition sways around it — so the bottle never unwinds between sections.
- Home ↔ product uses the same idea: the carousel pose and the hero pose are both screen rectangles, and a click
  just blends from one to the other.

## The carousels (home arc, card rings)

```
position(i, u):              # u = continuous offset
    d = wrapped distance of card i from the centre
    place on the arc / ring by d   (scale and fade with distance)

drag:     offset follows the pointer, velocity is smoothed
release:  glide with friction, then snap to the nearest card
idle:     slow drift — only while in view, not hovered, and the page isn't scrolling
```

The card rings are CSS 3D with the camera inside the ring, so outer cards are nearer and larger. Their size unit is
`min(1vh, 1.6vw)` so a tall phone still gets a ring that fits.

## Glass, light and the still life

- **Procedural bottles** — five silhouettes × six cap styles, labels drawn with the real fonts on canvases.
- **Real glass** — transmission (refraction) with the liquid inside. A backdrop plane is drawn *only* into the
  refraction pass, so the glass bends the page colour instead of the renderer's default white.
- **Linear pipeline** — the scene renders into a linear half-float target and is tone-mapped once at the end. The
  refraction pass and the main pass then share shader variants (otherwise every material switches programs twice a frame).
- **Still life** — plinth, leaves (alpha-cut, bent planes), gardenia, cloves (instanced) and a plum, merged per material
  into a handful of draw calls; a warm sun casts real shadow maps, redrawn only when something actually moves.
- **Textures** — Poly Haven plaster (with travertine pits drawn over it), walnut veneer and marble; 2K on desktop, 1K on phones.

## Fast first load

```
behind the preloader:
    load fonts, HDRI and textures
    draw the labels
    compile every shader variant (including shadow depth shaders)
    upload every texture, one per task
reveal only when that's done
```

## Mist

Intro mist is a pool of GPU point sprites advected by a curl-like noise field — they grow, swirl and fade, and the
geometry is hidden (no rendering) once the last one is gone. The contact section uses a 2D-canvas version that follows
the cursor and bursts from the orb on click.

## Menu

The Menu button opens a full-screen panel that grows out of the button as a circle. It lists the ten scents — picking
one uses the same flight as clicking a bottle, so the chosen bottle flies to its page — plus every section of the
current page (smooth-scrolled), and the contact details. Esc, Close or any link shuts it.

## Bag and languages

The bag lives in the site's shared state. “Add to bag” on a product hero adds one bottle and slides the bag in from the
right; quantities can go up to 9, and the subtotal is formatted per language (€ 185 / 185 €). Signed out, “Check out”
asks the visitor to sign in first and then brings them straight back to checkout. The bag and the menu never stack —
opening one closes the other.

All copy sits in one English data file; a French file overlays it with translated copy, product stories and notes.
Components read the copy through a small hook keyed on the current language, so the EN / FR switch re-renders text in
place without touching the 3D scene or the scroll. The few sections that measure their text (word flips, marquee, card
ring, photo arc) rebuild on a switch. The bag and the language are saved in the browser and come back on the next visit.

## Sound

Every sound is synthesised when it plays, with the Web Audio API — the site ships no audio files.

| Moment | Sound | How it is made |
|---|---|---|
| Hold to spray (intro) | A hiss that brightens as the gold ring fills | White noise through high-pass and peaking filters, opened up as the fill grows |
| The bloom | A soft chord with a swell of air | Detuned sine/triangle voices on a D chord through a slowly opening low-pass, plus filtered noise |
| A bottle flies | Glass clink + whoosh | Four inharmonic sine partials, like struck glass; noise through a sweeping band-pass that pans left to right |
| Carousel and card rings | A ratchet tick per bottle or card | A very short band-passed click with a small knock under it; only while the visitor is moving it, never on the idle drift |
| Menu and bag | Swish open / swish close | Short noise sweeps, up for open and down for close |
| Add to bag | A two-note chime | Two glass clinks a fourth apart |
| Language, filters, quantities, checkout, copy email | Taps and a two-note confirm | A short triangle tone that slides down |
| Spray orb (contact) | A short spray | The intro hiss with a valve click |

Everything runs through one master volume and a soft limiter, so overlapping sounds never clip. Effects are
rate-limited, so a fast drag cannot pile up dozens of ticks.

Browsers only allow sound after a click, tap or key press. The engine starts on the first one (on phones that means
lifting the finger, so the very first hold in the intro is silent). When the tab is hidden, audio is suspended. The
header button (the menu row on phones) mutes and unmutes; the choice is saved in the browser.

Menu, bag, language, cart and page flights are all changes to the site's shared state, so their sounds are triggered
in one place — whatever button or key caused the change sounds the same.

## Accounts, orders and security

The scroll pages stay static. The account pages (sign in, create an account, forgotten password, your account, an order,
checkout) are a separate group of server-rendered pages without the 3D scene, so they load instantly and never pay for WebGL.

- **Who talks to the database.** Only the server. Sign-in, sign-up, the bag, checkout and profile changes are server actions;
  the browser never sees a database key or a token. The session is kept in httpOnly, Secure, SameSite=Lax cookies that page
  scripts cannot read, and a small request guard refreshes it and keeps signed-out visitors away from account pages.
- **Accounts.** Email + password on Supabase Auth. New passwords need 10+ characters, may not contain the email name, and are
  checked against known data breaches: only the first five characters of the password's SHA-1 hash leave the server
  (k-anonymity), never the password. Sign-in answers the same way whether the email exists or not.
- **Attempt limits.** Sign-in (per address and per network), sign-up, password resets, password changes and bag saves are
  counted in Postgres, so the limits hold across every server instance. Only the site's server can count an attempt: the
  database checks a secret first. If the counter can't be reached, the action is refused rather than let through.
- **The bag follows the account.** On sign-in, the bag in this browser is merged with the saved one (larger quantity wins);
  later changes are saved a moment after they happen. Signing out clears the bag from that browser, so a shared computer
  doesn't show the last person's bag.
- **Orders.** Checkout sends only the delivery address and a one-time key; the database builds the order from the saved bag
  and the catalogue's prices, inside one transaction with a per-account lock. Sending the same key twice returns the same
  order, so a double click never orders twice. Orders are numbered (EC-001001, …). No payment is taken.
- **Row-level security.** Every table has policies: anyone can read the catalogue; an account can read and change only its
  own profile and bag, and only read its own orders. Orders can't be written directly at all — only through the checkout
  function. Database functions run with an empty search path, and grants are trimmed to exactly what the site uses.
- **Validation.** Every form is checked on the server with strict schemas (lengths, plain text only, a postcode pattern,
  a list of delivery countries), and again by constraints in the database.
- **Headers.** A Content Security Policy that only allows the site's own scripts, styles, images, fonts and requests,
  plus HSTS, no framing, nosniff, a strict referrer policy, a locked-down Permissions-Policy and Cross-Origin-Opener-Policy.
- **Your data.** “Delete my ÉCORCE data” removes the orders, bag and profile, then signs out.

## Installing as an app

- **Manifest and icons.** A web app manifest gives the name, colours, a standalone window, icons (including a maskable one
  for Android) drawn from the header's bottle mark, screenshots for Chrome's install dialog, and a “Your account & orders”
  shortcut on the app icon.
- **The Install button.** Chrome and Edge fire `beforeinstallprompt` once a site meets their install rules. The site keeps
  that event and shows “Install the app” in the menu (in French: “Installer l’app”); one click opens the browser's own
  install dialog. The entry disappears once the app is installed, and never shows inside the installed app.
- **A service worker that stays out of the way.** It caches exactly one file, a self-contained offline card, and only
  answers page loads when the network fails. Pages, sign-in, the bag and orders always come from the server, and form
  posts and other sites' requests are never touched. The worker itself is served with `no-store`, so updates arrive at once.

## Phones

A device tier gives phones 1K textures, a pixel ratio ≤ 1.3, a lighter refraction pass, 2× anti-aliasing and a smaller
shadow map. Every section has a phone layout, and touch works for swipe, tap and press-and-hold.
