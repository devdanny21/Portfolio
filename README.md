<div align="center">

# Danny · Portfolio

**A fast, single-file portfolio on pure black: an intro whose letters assemble in 3D, light running through 3D glass fibre, a scroll-driven flight from a FRITZ!Box into the data center and along its cables, and 3D models you can rotate and open.**

<p>
  <img src="https://skillicons.dev/icons?i=html,css,js" alt="HTML5, CSS3, JavaScript" height="40" />
</p>

</div>

---

## About

This is the personal portfolio of **Danny**, apprentice IT specialist for system integration (Fachinformatiker für Systemintegration) at [Wobcom](https://wobcom.de) in Wolfsburg, and developer. It presents selected projects, a repository browser for [github.com/devdanny21](https://github.com/devdanny21), a career timeline, skills and contact details.

The whole site is one `index.html` file. There is no framework, no bundler and no package manager.

## Features

**Design**
- Pure black with light in glass fibre. White draws structure; colour only appears where something moves or carries data. The colours follow the strand order of the German fibre standard DIN VDE 0888 (red, green, blue, yellow, white, ...)
- Hairlines instead of cards
- German and English: a DE / EN switch in the header translates the whole page and remembers the choice. Without a saved choice, the browser language decides (German browsers get German, all others English). `?lang=de` or `?lang=en` in the URL forces a language
- Typography: Archivo as a variable font; its width and weight axes react to scrolling and to the cursor
- Fully responsive, from phone width up to wide desktops

**Motion**
- Intro: the letters of "Hi, I'm Danny." fly in from different depths and angles and assemble into the name. Scrolling scatters them towards you, and letters near the cursor widen and lift
- The intro sentence lights up word by word as you scroll; section titles widen from condensed to expanded
- Hero: a bundle of 72 glass fibres with light pulses fans out behind the name and opens further as you scroll
- FRITZ!Box monitoring: a scroll-driven 3D flight in six steps. A fibre leads from the router to a row of five racks in AS9136. Seen from behind, the row shows how the cables run: fibre and copper from above on trays, network cables down the side of each rack, power from below through the raised floor. Then a server slides out and unfolds into the VM with its services, two layers of pangolin scales close around it, and a Grafana dashboard rises at the end. The racks are a simplified model, not Wobcom's actual layout, and the charts are examples, not live data
- 3D models on `<canvas>` (no library). Drag or use the arrow keys to rotate them; they pause when off screen
  - A server rack that assembles as it scrolls in: fibre panel, switch, patch panel, firewall, servers, console, storage and UPS slide in one by one, LEDs flicker, and packets travel along the cables. Each part has its name beside it. Click a part (or press Enter for the next one) to pull it out, see its inside and read what it does; Escape pushes it back
  - The shrinking tile platform from Don't Get Pushed Off, with players falling as the rings drop
  - The cyber-attack mind map from the open day at BBS II Wolfsburg: pulses run along the branches, a DDoS flood converges, ransomware locks nodes one by one and a phishing hook bobs. Click a branch (or press Enter) to show its five sub-topics
- Skills as animated line icons that play when the grid flips in and again on hover: the Docker whale stacks its containers, the Pull Shark fin circles, Tux waddles, the Claude spark redraws and the Claude Code creature walks
- The repository list turns like a drum as its rows scroll into view
- Magnetic primary button
- Scroll progress bar and sticky header with scroll-spy navigation
- Animated career timeline: each entry has its own fibre colour, the line fills while you scroll and each node pulses when reached
- Count-up numbers for repositories and player peak
- The copyright year in the footer updates itself

**Interaction**
- Spotlight hover on every row that follows the cursor
- Underlines that draw on hover, arrows that slide in, titles that shift
- Repository filter (All, Own, Forks) with a sliding indicator and animated list changes
- Live repository sync: on load the page asks the GitHub API for the public repositories and adds any that are missing, with their GitHub description and language, and updates the counts. If the request fails, the static list stays
- Copy-to-clipboard button for the Discord name with a text fallback

**Care for users**
- `prefers-reduced-motion` turns off all animation and shows content immediately; the 3D flight becomes one still picture per step
- Semantic landmarks, labelled controls and visible keyboard focus
- `localStorage` access is wrapped in `try/catch`, so the page works with blocked storage
- All content stays visible when JavaScript is unavailable; scripts only add motion and interaction

## Tech stack

| Part | Choice |
| --- | --- |
| Markup | Semantic HTML5 |
| Styling | Plain CSS with custom properties as design tokens |
| Behaviour | Vanilla JavaScript (`IntersectionObserver`, `ResizeObserver`, `requestAnimationFrame`, Canvas 2D with a small hand-written 3D projection) |
| Fonts | [Archivo](https://fonts.google.com/specimen/Archivo) (variable width and weight) via Google Fonts |

## Project structure

```text
.
├── index.html        the entire site: markup, styles and scripts
└── README.md
```

## Getting started

Open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server 8080
```

Then visit <http://localhost:8080>.

## Customise

Everything lives in `index.html`.

| What | Where |
| --- | --- |
| Colours, easing and fonts | the `:root` block at the top of the `<style>`; the fibre colours are in `FIBER` in the script and in the `--c` values of the `.key` lists |
| Greeting and intro sentence | the two `.ln` lines in `h1.name` (split into letters by `splitName`) and `.say` (the sentence that lights up) |
| FRITZ!Box monitoring | `article.lab` in `#projekte`: the texts are the `li` elements in `.lab-steps`, with one camera per step in `CAMS` (the last value is the zoom in portrait format); the services in the VM are in `STACK`, trays, raised floor and power runs in `ROOM`, and the server that holds the VM is `HOST` |
| Rack contents | `MIXED` (the rotating rack, also the middle one in the data center) and `ROW` (the whole row): parts from top to bottom with their height in units, 20 in total, for example `big2` for a server with two units. Every rack needs a `fiber`, a `switch` and a `patch`. Names and explanations are in `GEAR`, the drawings in `ART` |
| Featured projects | the two `article.feature` blocks (platform and mind map) and the `article.row.item` after them in `#projekte` |
| 3D models | `heroModel`, `labModel`, `rackModel`, `drawPlatform` and `drawMind` in the script; `cabinet()` draws one rack, `painter()` paints solid parts from back to front, `orbit()` handles drag, inertia, keys, hover and click |
| GitHub repositories | the `a.repo` elements with their hand-written descriptions; set `data-kind="own"` or `data-kind="fork"` |
| Career timeline | the `article.tl-item` elements in `#werdegang` |
| Skills | the `li.sk` tiles in the four `.sk-grid` lists; each has an inline SVG icon (class `i-…`) whose parts are animated by the `.go .i-…` rules |
| Contact details | the `#kontakt` section |
| English texts | the German text is the default content; each translated element has its English text in a `data-en` attribute. To add a text, write it in German and put the English version in `data-en` |

When you add or remove a static repository row, update the numbers in the three `data-count` attributes of the filter tabs and in the GitHub fact. Repositories added by the live sync update these counts on their own.

Custom properties drive the scroll and pointer effects: `--p` is set on `.hero` and `.say`, `--f` on each timeline entry, `--s` on each section title, `--r` on each repository row and `--h` on each letter of the greeting.

## Deploy

**GitHub Pages**

1. Push the repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and the `/ (root)` folder, and save.
4. The site is available at `https://<username>.github.io/<repository>/` after a minute.

**Netlify, Vercel, Cloudflare Pages**

Create a project from the repository, leave the build command empty and set the publish directory to the repository root.

## Browser support

Current versions of Chrome, Edge, Firefox and Safari. The page needs CSS custom properties, `clamp()`, container query units, variable fonts, `:focus-visible`, `IntersectionObserver` and Canvas 2D.

## Credits

- Font: Archivo, licensed under the [SIL Open Font License](https://openfontlicense.org)
- Design and code: Danny

## Contact

- GitHub: [@devdanny21](https://github.com/devdanny21)
- Discord: `@ma3402`
