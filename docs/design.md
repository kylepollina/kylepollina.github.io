# Design spec

What the site should look and feel like, and the calls already made. Read this before changing how anything looks. How it's built is in [rendering.md](rendering.md); how to add photos is in [albums.md](albums.md).

## The idea

Every page is the same journal (Dec 2026): a dithered left column with the name, and a plain feed of posts on the right. The dither is the identity, kept to the name and the left column. Photos are shown in color. If a new page doesn't feel like it belongs to the home page, it isn't done.

## Principles

1. **Everything shares one surface.** Same paper, ink, dots and light band on every page, and the same journal layout (`journal.css`).
2. **Dither is for looking; real text is for reading.** Headings are drawn in dots. Anything a person actually reads is solid HTML text.
3. **Nothing may trail the scroll.** A canvas fixed to the window repaints after the page moves. Whatever sits on it next to real content looks broken. This has decided more than any other rule, see [rendering.md](rendering.md#the-scroll-lag-rule).
4. **Photos are in color.** Since Dec 2026 no page dithers its photos; the dots belong to the left column. (Before, photos rested in two tones and came to color on hover: `photos.js`, now unused.)
5. **Movement means alive.** Wiggles and Kaleido's videos play on their own.
6. **Still layouts, interesting shapes.** Variety comes from the shapes of the photos, not from tilting, scrolling sideways or moving them around.
7. **The same rule for every album.** Whatever we decide for one page applies to all of them.

## Look

| | Light | Dark |
|---|---|---|
| Ink | `#111` | `#d6d0c0` |
| Paper | `#ece8dc` | `#161513` |

The theme follows the system setting. These colors live in two places that must match: `site.css` and `THEMES` in `dither.js`. The paper's fade toward the bottom of the window is the same strength in both themes (`grain`).

- **Headings:** the name is Fraunces 800 drawn in dots with a soft glow. Post titles are solid Fraunces 800.
- **Reading text:** IBM Plex Mono, solid ink, 18px (16px on phones), left-aligned in the feed, at most 38em wide.
- **Date lines:** IBM Plex Mono italic, 16px, solid.
- **Dots:** 2px (1.5px on phones). Always a whole number of device pixels.

## Page anatomy

**The journal (Dec 2026), on every page.** The home page shows everything; the others show part of it. Chosen for the home page as a journal, so visitors see what Kyle makes without clicking through. Chosen over an index, a tile grid and pastel versions; the mockups (home-a to home-e4.html) are in git history, at commit 163b90e.

- **Left column (a third of the page on wide screens, up to a 110rem layout):** the same header as on phones, scaled with the column using container units (`cqi`): the photo is 30% of its width and the name fills the rest on one line. A photo of Kyle as a rounded square (`me.webp`, metadata stripped) on the left; beside it the name in dots on one line, a line about Kyle, and the site's pages. github and instagram are in the HTML but hidden for now (no email). Tried and rejected in Jan 2027: this header over one centered column (the sidebar should stay on the left), and the photo beside a two-line name with pages, bio and links under both. On wide screens it's sticky, so the name stays in view while the feed scrolls. Its dots are drawn in a canvas inside the `h1`, so it doesn't trail.
- **Right column, the feed:** one post per project, app or album, newest first. Each post has a date and a small type tag (project, app, photos) on one line above the title, taking no horizontal space (it used to be a 7rem margin column), a solid Fraunces title, a few lines, sometimes three photos, and links out.
- **The feed is plain paper.** The canvas has `data-quiet=".feed" data-quiet-full`, so the texture, glow and mouse trail stay on the left and fade out softly toward the feed, and the trail fades fast once the mouse moves into the feed. The paper textures behind many small text blocks were what clashed.
- **Photos on the home page are in full color**, with no dither. Kaleido's videos play on their own.
- **One accent color**, rust (`#b4471f` light, `#e5895a` dark), for tags, dates, links and title hover. Everything else is ink and paper.
- **No full-width reading text on this page** (like a centered footer): dither.js clears the texture around every `.prose`, which cut a box into the left column.
- On phones it's one column, the name on top, and the texture behaves as on other pages.

**Home:** every post: projects, apps and albums.

**Photography:** the favorites wall at the top (a few favorites at random, in one of three layouts that fill 6 columns and 4 rows exactly, cropped somewhere random, different on every load), then album posts, newest first. An album post has a few lines, a `mosaic` of about eight photos (wide, tall and big spots), and "see the whole album →".

**Apps:** only the app posts, the same as on the home page. Leave photos out of a post for an app that only has screenshots (like Stackies), since those aren't nice pictures. A post's title links to the app's own page here, with its GitHub link beside it.

**App pages** (`apps/flyers.html`, `apps/stackies.html`, `apps/kaleido.html`, Jan 2027): each app gets a page in the journal instead of a landing page of its own design. The intro post has the app's icon beside its title, the pitch, a line of requirements, one big screenshot or video, and links to install and GitHub. Then posts for how it works, features (a list: a Fraunces name, then a line), screenshots with captions, and install (the build commands in a box). Screenshots are fine here; this is where they belong. The words come from the old landing pages in each app's `docs/` folder. Flyers is the exception (Jan 2027): only the intro post, in Kyle's own words, with four iPhone screenshots of real flyers in a row.

**No about page** (deleted Dec 2026): the left column says who Kyle is. The font credits went with it.

**Album pages** (like `photography/stereogram.html`): the album's intro as the first post, then each part of the album as a post with a smaller title ("part 1" above it) and its photos at their own shapes, in grids of two, three or four.

**Pages links:** under the name on every page: home, photography, apps. No about link: the left column already says who Kyle is. The page you're on is rust with a dot and isn't a link. On an album page, photography is marked but stays a link. The name links home.

## How photos behaved (until Dec 2026)

Kept for reference: `photos.js` is no longer loaded by any page.

| Action | What happens |
|---|---|
| At rest | Two-tone dither, at the page's dot size |
| Hover | Color in 0.4s. After the mouse leaves: holds, then fades back over 1.5s, so you can sweep across them and watch them settle. Still photos hold 10s, so they stay colored while you look around. Animated photos hold 2s, because many moving at once is overwhelming, except on the apps page, which holds 10s |
| Click or tap | Stays in color until clicked again |
| Wiggle or video | Still while dithered, moves only in color. A video rewinds once the dither is back |
| Phone | Tap only. Nothing colors itself |

The cursor stays a normal arrow over photos.

## Interactions on the surface

- **Light band:** a diagonal band sweeps across the headings about every 9 seconds, with a slow ripple through the letters.
- **Mouse trail:** leaves a thicker, twinkling patch of dots that fades in about 3 seconds. It shows behind prose too, but the paper texture and heading glow don't.
- **Links:** go solid on hover. Links in prose are underlined.

## Tried and rejected

Don't bring these back without a new reason.

| Idea | Why it failed |
|---|---|
| Dithered body text | Unreadable, especially while scrolling |
| Real text with a dithered shadow under it | The shadow lagged the text on scroll. "Looks terrible" |
| Sideways-scrolling album strips | Kyle doesn't want these on any album |
| Tilted, scattered prints as a header | Disliked. A still grid with varied crops was what was wanted |
| A big feature photo in album previews | Disliked on both albums that had it |
| Hand cursor over photos | Removed right after adding it |
| Instant fade back to dither | Too quick to sweep across photos and enjoy them |
| Wiggles animating while dithered | Less alive than still-until-colored |
| Kyle's handwriting (`fonts/MyHand/`) as the font for the whole site | Headings looked good, but small text was hard to read and bigger sizes didn't fit. The font is kept for a smaller part of the site later; the attempt is on the `handwriting-font` branch |
| Full-window name on the home page, linking out to subpages | Didn't show who Kyle is or what Kyle makes without clicking through. Replaced by the journal (Dec 2026) |
| Dithered titles in the home feed, and paper texture behind it | The texture's plain patches around each block of text clashed with the dots. The feed is plain paper with solid titles |
| A favorites post in the home feed | Kyle didn't want it there. The favorites wall stays at the top of the photography page |
| Light band coloring photos on phones | "Looks pretty awful". Replaced by tap only |
| Headings on the fixed canvas on phones | Lagged badly when scrolling, see [rendering.md](rendering.md#the-scroll-lag-rule) |

## Decided, for now

- **Old pages:** `old-site/writing/` and `old-site/interactive/` are still online in the old style. Nothing on the new site links to them, and their old URLs don't redirect. Kyle wants it that way.

Open work lives in `TODO.md`, not here.
