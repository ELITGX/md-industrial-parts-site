# MD Industrial Parts — Marketing Site

A single-page marketing site for **MD Fabricación de Refacciones Industriales**, a Mexico
City machine shop that manufactures custom replacement parts for production lines.

**Role:** sole developer — build, content structure, deployment prep.
**Goal:** turn a plant-maintenance search into a quote request.
**Audience:** maintenance and purchasing managers in Spanish-speaking industry, which is why
the site copy is in Spanish.

Source lives in a private client repository. A walkthrough is available on request.

![Home](docs/01-home.png)

---

## The problem

The shop's customers are maintenance engineers with a machine already stopped. They are not
browsing — they need to know within seconds whether this shop can make the part, in what
material, to what tolerance, and how fast. The site is organised around answering exactly
that, in that order:

1. **Hero** — what they make, plus the three numbers that qualify the shop: response under
   24 h, 1,200+ orders completed, typical tolerance ±0.02 mm.
2. **Services** — CNC machining, custom fabrication and reverse engineering of obsolete
   parts, industrial maintenance, CAD/CAM design.
3. **Industries** — eight sectors with real photographs of parts the shop has produced.
4. **Process** — quote to delivery, so buyers know what happens after they write in.
5. **Quality** — dimensional inspection, material certificates, batch traceability, 5S.
6. **Contact** — a quote form asking for material, dimensions, quantity and use.

The industry grid does the heavy lifting. A pharmaceutical buyer recognises their own
equipment in the photo and stops evaluating whether the shop is credible.

![Industries](docs/02-industries.png)

![Quality](docs/03-quality.png)

## Stack

React 19 · Vite 7 · Tailwind CSS 3 · Vitest + Testing Library · ESLint 9 (flat config)

Deliberately no framework beyond React. The site is one page with no routing, no data
fetching and no authentication; Next.js or Astro would have added a build story with nothing
to show for it. Vite builds it in about a second.

## Structure

```
src/
├── FabricacionRefaccionesMD.jsx   Page composition — owns asset resolution
├── FabricacionRefaccionesMD.test.jsx
├── components/                    One component per section
│   ├── Header.jsx   Hero.jsx   Services.jsx   Industries.jsx
│   └── Process.jsx  Quality.jsx  Contact.jsx  Footer.jsx
└── assets/images/                 Photography and logo, resolved by the bundler
```

Section components are presentational and receive resolved image URLs as props. Asset
resolution happens in exactly one place, so the bundler stays the single source of truth for
image paths.

## Engineering notes

### A build that only worked on Windows

The hero image was imported as `inicio.jpg` while the file on disk was `inicio.JPG`. Windows
and macOS use case-insensitive filesystems and resolve it happily. Linux does not — so the
production build failed on CI and on every deploy target, while working perfectly on the
machine it was written on.

The fix is a one-character rename. The interesting part is preventing a recurrence, because
the same class of bug can reappear with any new asset. The site resolves images through the
bundler:

```js
const industrySrcMap = import.meta.glob('./assets/images/*', {
  eager: true,
  query: '?url',
  import: 'default',
});

const fromSrc = industrySrcMap[`./assets/images/${file}`];
const fromPublic = `/assets/industries/${file}`;   // fallback
return { name, src: fromSrc ?? fromPublic };
```

When the glob lookup misses, the code silently falls back to a `public/` path that is not
deployed — so a broken import degrades into a broken image rather than a loud error. A test
now asserts that **no rendered image resolves to a `/assets/` fallback**, which turns that
silent failure into a failing build:

```js
expect(img.getAttribute('src'), `unresolved asset: ${img.alt}`).not.toMatch(/^\/assets\//);
```

### A test file that never ran

The project shipped with `FabricacionRefaccionesMD.test.jsx`, which imported `vitest` and
asserted that two imports were strings. There was no test runner in `package.json` and no
`test` script, so it had never executed — a file that looked like coverage and provided none.

I wired up Vitest with jsdom and Testing Library and replaced it with four tests that check
things capable of breaking: every nav anchor has a matching section id, the hero headline and
both calls to action render with the right `href`, the industry grid renders one card per
industry, and the asset guard above.

### A header covering its own content

The header is `fixed` at `h-20`, and the hero had only `py-16` of top padding. On desktop the
eyebrow badge cleared it by a few pixels. On mobile, where the company name wraps to two
lines, the badge rendered *behind* the header:

| Before | After |
| --- | --- |
| Badge hidden under the fixed header | Badge clears it at every width |

Fixed by padding the hero for the header it sits under, rather than nudging the badge.

### Assets go through the bundler, not `public/`

Photography is imported rather than dropped in `public/`, so every file gets a content hash
and can be served with a long cache lifetime. The trade-off is that adding a photo requires a
rebuild — acceptable for a site whose content changes a few times a year.

![Mobile](docs/04-mobile.png)

## Honest limitations

- **The contact section still holds placeholder company data** — phone `(55) 0000 0000` and a
  "map / workshop photo" placeholder, pending the client's final details. The form has no
  backend yet; wiring it to a form service or a serverless handler is the next step.
- **Content is Spanish only.** The client sells domestically, so i18n was not built. Adding
  it would mean extracting the copy currently inline in the section components.
- **The metrics in the hero are the client's claims**, not measured by me.

## Full page

![Full page](docs/05-full-page.png)
