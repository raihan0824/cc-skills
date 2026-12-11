# Executive deck: themes, template and method

For a short deck aimed at a chief or other non-technical leader. The themes are the deck themes of the learn-llm-lms
repository (the built-in themes in `web/src/styles/slides.css` and the instance themes in `themes/`), rebuilt as plain
HTML so a deck needs no app.

Everything is in `assets/deck/`:

- `template.html`: 1920 x 1080 (16:9), seven themes chosen with `data-theme` on `<html>`.
- `wall-template.html`: 3600 x 1080 (10:3) Lintasarta v2, only for a wide LED / wall screen.
- `art/lintasarta/` (Cloudeka 2025 template: logos, cover photo and panel, network lines, leaf motif) and
  `art/lintasarta-v2/` (skyline, ribbon, batik corners, wayang, content wash, logos).
- `fonts/`: Fira Sans, Source Serif 4, IBM Plex Sans, Inter (all OFL, licences beside them). Lintasarta's own typeface is
  not licensed for this use, so Fira Sans stands in, as in learn-llm-lms.

## 0. Pick the theme

| Theme | Look | Head / body font | Use it for |
|---|---|---|---|
| `executive` | white slides, navy cover, teal accent | Source Serif 4 / Inter | the default for a leadership briefing |
| `blue` | white, deep blue cover, corporate blue accent | Source Serif 4 / Inter | corporate or customer-facing decks |
| `editorial` | warm paper, near-black cover, rust accent | Source Serif 4 / Inter | a narrative, essay-like talk |
| `evergreen` | white, deep green cover, teal accent | IBM Plex Sans | sustainability, operations, calm technical |
| `midnight` | dark navy throughout, light blue accent | Source Serif 4 / Inter | a dark room, keynote style |
| `graphite` | dark grey throughout, amber accent | IBM Plex Sans | engineering audiences, dark room |
| `lintasarta` | Cloudeka 2025 template: photo cover, logos, blue strip | Fira Sans | anything for Lintasarta / Cloudeka |
| `lintasarta-v2` | `wall-template.html`, 10:3 skyline template | Fira Sans | a Lintasarta wall screen only |

Set it in the copied file: `<html lang="en" data-theme="executive">`. To compare themes, open the template with
`?theme=<id>` in the URL. The non-Lintasarta themes draw quiet rings on the cover and a short rule before each kicker;
`lintasarta` draws the template's artwork and logos instead (elements marked `.lt-only` / `.plain-only`).

## 1. Set up the deck folder

```bash
D=<deck folder>            # e.g. <repo>/presentations/<name>, not the skill folder
mkdir -p "$D/shots"
cp -R ~/.claude/skills/slides/assets/deck/{art,fonts} "$D/"
cp ~/.claude/skills/slides/assets/deck/template.html "$D/index.html"    # or wall-template.html for lintasarta-v2
```

If the folder sits inside a git repository and the deck should not be committed, add it to `.git/info/exclude`
(local only, changes no tracked file).

## 2. Plan the story before writing

A briefing for a chief is 5 to 7 slides. A proven 5-slide shape:

| # | Slide | Template recipe |
|---|---|---|
| 1 | Cover: name + one-line message | slide 1 |
| 2 | The problem or the thing we build on, and why it matters | slide 2 (flow + cards + red callout) |
| 3 | Our answer and how it works, what we changed | slide 3 (flow + side panel) |
| 4 | Proof: screenshots of the real thing and 4 to 5 big numbers | slide 4 |
| 5 | Scope today, what's next, the decision needed | slide 5 |

When the user lists required content, map every item to a slide before writing, and confirm nothing is missing.

## 3. Write for a chief

- **Titles state the conclusion**, one line, about 36 characters at most (60 px in a 1380 px header). Next to the side
  panel, narrow the header to 1120 px and keep the title shorter.
- **Plain words.** No commands, file paths, protocol names or internal codenames unless the audience knows them. Say
  "waits for a human to approve", not "approval-gated intercept rule".
- **Short lines:** card text five to eight words, step text one sentence, lede one sentence.
- **Numbers must be true and checkable.** Take them from the source (database, report), not from memory. Word them so
  they are not overstated: if a count includes duplicates or a mistake, say "confirmed" rather than "removed", and put
  the caveat in the footnote. Admitting one limitation in a footnote builds trust with an executive audience.
- **End with an ask.** The last slide carries a "Decision needed" bar. Tell the user you added it, so they can remove it.
- Name the model or platform used when the user asks for it (the badge on slide 4).

## 4. Capture screenshots of a running web app

- **The browser must be signed in.** Claude's built-in browser pane, the Playwright plugin browser and the user's own
  Chrome each keep separate sessions. A sign-in the user did in their own browser does not reach the other two. If the
  app needs a login, open it in Playwright (`browser_navigate`) and ask the user to sign in in the Chrome window that
  Playwright opened. Do not read password files to type them yourself.
- Use a 1600-wide viewport (`browser_resize` 1600 x 940), then `browser_take_screenshot` with `filename` pointing into
  `$D/shots/`. For a single panel, pass `target` (a CSS selector) to capture only that element.
- Graphs and canvases: zoom in with the app's own controls (for React Flow, click `.react-flow__controls-zoomin` once or
  twice) and capture the `.react-flow` element.
- Crop to the frame's aspect ratio with `sips` (no Python imaging needed):
  `sips -c <height> <width> --cropOffset <y> <x> raw.png --out shots/main.png`.
  Frames in the template: large 1020 x 470 (aspect 2.17), small 678 x 222 (aspect 3.05). Crop away app sidebars, map
  controls and minimaps. Delete the raw captures afterwards.
- Screenshots taken at device scale 1 look soft when text is small. That is fine as a visual; for crisp text, ask the
  user for Retina screenshots and save them over the same file names.
- Playwright writes a `.playwright-mcp/` scratch folder in the working directory; exclude it from git the same way.

## 5. Check every slide visually

Open `index.html` in Claude's browser pane (it previews local files), set the viewport to 1600 x 900, and screenshot each
slide (→ moves to the next slide, End jumps to the last). Look for:

- a title that wraps into the element under it, or a header running under the side panel;
- text overflowing a card or step;
- screenshot labels or placeholders showing through;
- big empty areas (reduce a box's height rather than leaving them).

Fix with the inline `left/top/width/height` of the element; every slide is a fixed 1920 x 1080 board.

If the pane cannot open the file (it only drives files inside the session's folders), screenshot a single slide with
headless Chrome; the `#N` in the URL selects slide N:

```bash
P="$(mktemp -d)"; "$C" --headless=new --disable-gpu --no-first-run --user-data-dir="$P" --allow-file-access-from-files \
  --hide-scrollbars --window-size=1920,1080 --virtual-time-budget=3000 \
  --screenshot="<dir>/slide4.png" "file://$D/index.html#4"; rm -rf "$P"
```

## 6. Export the PDF

```bash
C="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
P="$(mktemp -d)"            # throwaway profile, so the user's Chrome is untouched
cd "$D" && "$C" --headless=new --disable-gpu --no-first-run --user-data-dir="$P" --allow-file-access-from-files \
  --no-pdf-header-footer --run-all-compositor-stages-before-draw --virtual-time-budget=4000 \
  --print-to-pdf="$PWD/<Name>.pdf" "file://$PWD/index.html"
```

The template's print CSS gives one slide per page (16:9, or 10:3 for the wall template). Check the page count (count `/Type /Page` objects) and look at
page 1 with `qlmanage -t -s 1600 -o <dir> <Name>.pdf`. Send the PDF to the user with SendUserFile.

## 7. Sharing

A `lintasarta` or `lintasarta-v2` deck carries Lintasarta and Cloudeka logos. Keep it as local files (HTML folder +
PDF) and do not publish it as a public page or artifact; the user decides where it goes. The other themes carry no
branding. You may delete `art/` from a deck that does not use the Lintasarta themes.
