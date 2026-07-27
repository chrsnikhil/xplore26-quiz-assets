# XPLORE'26 — Tech Quiz assets

Image assets for the Round 3 mini-games, plus the one piece of interface art the
quiz uses. Drop the `quiz/` folder into your app's `public/` so the files land at
`public/quiz/…` and are served from `/quiz/…`, which is where the seed script
points.

```
cp -r quiz /path/to/your-app/public/
```

Nothing here is code. The implementation is in the build guide the coordinator
hands you.

---

## Read this before you draw anything

**A filename must never describe what the picture shows.**

The four Connections tiles are rendered as `<img src="/quiz/connect-1-a.svg">`,
and the puzzle's slug is sent to the browser too. Anyone with the network tab
open reads every path the page requests. So a tile at
`/quiz/connect-python-1.svg` hands over the answer to a puzzle whose entire
point is working out what the four pictures have in common — no solving
required, just looking.

That is not hypothetical. These files were named that way, and all five puzzles
were free to any team that opened devtools. The tiles were blank, which felt
safe; the answer was in the URL the whole time.

Hence the naming below: puzzles are **numbered**, tiles are **lettered**, and
neither says anything about the subject. Keep it that way when you replace them.
The app asserts this — `scripts/verify-quiz.ts` fails if a slug or tile path
stops matching `connect-<n>` / `connect-<n>-<a–d>.svg`.

**Which subject belongs to which number is not in this repo.** It lives with the
coordinator, in `CONNECTIONS` in `scripts/seed-quiz.ts`. Ask them for your
assignment. Don't commit it here, and don't put it in a filename, a commit
message, or an `alt` attribute.

---

## What's actually here

| File | Status | Size | What it is |
|---|---|---|---|
| `quiz/web.svg` | **real** | 508×506 | Cobweb used by the web-shooter UI. Finished — leave it alone. |
| `quiz/connect-<1–5>-<a–d>.svg` | **placeholder** | 640×360 | 20 Connections tiles. Numbered blank frames. **All 20 need replacing.** |
| `quiz/reference-1.svg` | **placeholder** | 512×512 | The picture teams recreate in "Prompt Like a Spider". **Needs replacing.** |

21 of the 22 files are placeholders. They are deliberately obvious — dashed
border, halftone dots, the word PLACEHOLDER — so nobody mistakes a stub for
finished art or ships the event with them still in.

They are *functional* placeholders: the screen lays out correctly, the timing is
real, and the round is fully testable as it stands. You do not need the artwork
to build and test the quiz. You need it to run the event.

Regenerate them any time with `node scripts/make-quiz-placeholders.mjs`.

---

## Connections tiles — the spec

**20 images: 5 puzzles × 4 tiles.** `640×360` (16:9), SVG preferred, PNG or WebP
fine. Keep each under ~200 KB — four load at once on venue wifi.

Each puzzle shows four pictures that share one hidden word. Teams type that
word. So:

- **Pictures, not words.** If a tile contains readable text naming its subject,
  the puzzle becomes reading comprehension. An earlier version of this used
  emoji labels like "🔑 key" and it stopped being a game.
- **One subject per tile**, unambiguous at a glance. These are seen on a
  projector from the back of a room, for a fixed number of seconds.
- **Four genuinely different angles on the word.** The pleasure is the click when
  the fourth one lands, and that needs the four to feel unrelated until it does.
- **Legible on a dark background.** The UI is near-black (`#0f1115`). Line art
  and flat colour read well; dark photographs disappear.
- **No Marvel or Sony material.** Not Spider-Verse stills, posters, logos, or
  character art. The theme is carried by the interface, not by borrowed frames.

Filenames, exactly:

```
connect-1-a.svg  connect-1-b.svg  connect-1-c.svg  connect-1-d.svg
connect-2-a.svg  …                                 through  connect-5-d.svg
```

The letter is just the slot. The four are laid out in a grid and nothing depends
on which is which, so don't encode an intended reading order into them.

---

## Reference image — the spec

**1 image: `reference-1.svg`.** Square, `512×512` or larger — teams recreate it
in an image generator, and generators produce squares.

A vision model scores each team's recreation against this on five criteria:
subject, composition, colour and light, style and medium, and detail fidelity.
That shapes what makes a good reference:

- **Describable, but not trivially.** It should be possible to get most of the
  way with a careful prompt and impossible to nail without a good one. A plain
  red circle scores everyone identically and separates nobody.
- **Distinct on every criterion.** A clear subject, a deliberate composition, a
  colour palette worth naming, an obvious medium. Each one a team can miss.
- **No text in the image.** Generators render text badly, so any team that tries
  loses points for something that isn't their fault.

Once it exists, load it with `npx tsx scripts/set-reference.ts prompt-1
path/to/reference.png` — the judge needs the image data itself, not a URL, so
copying the file into `public/quiz/` is not sufficient on its own.

---

## Fonts — nothing to download

The app loads **Anton**, **Bangers**, **Inter** and **Geist Mono** through
`next/font/google`, which self-hosts them at build time. There are no font files
in this repo and you don't need any.

Do not go looking for a "Spider-Verse font" download. The lettering in those
films is custom and not distributed; sites offering it as a free download are
handing out either a lookalike or somebody's licensed font stripped of its
licence. Anton and Bangers get you the same energy honestly.

---

## Licence

`quiz/web.svg` is a cobweb from **Wikimedia Commons, released under CC0** — public
domain, no attribution required. Recorded here because knowing where an asset
came from is worth more than the requirement to say so.

The placeholders were generated for this project; do what you like with them.

Whatever art you make: keep it original or properly licensed, and write down
where it came from. A CC0 cobweb is a cobweb — a natural object, not anybody's
intellectual property. A frame from a film is not.
