# Design spec

What the site should look and feel like, and the calls already made. Read this before changing how anything looks. How it's built is in [rendering.md](rendering.md); how to add photos is in [albums.md](albums.md).

## The idea

The whole site is one living, two-tone dithered surface, not a fun home page with static pages behind it. The dither is the identity: if a new page doesn't feel like it belongs to the home page, it isn't done.

## Principles

1. **Everything shares one surface.** Same paper, ink, dots and light band on every page.
2. **Dither is for looking; real text is for reading.** Headings are drawn in dots. Anything a person actually reads is solid HTML text.
3. **Nothing may trail the scroll.** A canvas fixed to the window repaints after the page moves. Whatever sits on it next to real content looks broken. This has decided more than any other rule, see [rendering.md](rendering.md#the-scroll-lag-rule).
4. **Color is the reward.** Photos rest in two tones and come alive when you reach for them. The home page is the exception: its photos are always in color (see Home below).
5. **Movement means alive.** Wiggles and videos are still while dithered and move only in color. The change from still to moving is the effect.
6. **Still layouts, interesting shapes.** Variety comes from the shapes of the photos, not from tilting, scrolling sideways or moving them around.
7. **The same rule for every album.** Whatever we decide for one page applies to all of them.

## Look

| | Light | Dark |
|---|---|---|
| Ink | `#111` | `#d6d0c0` |
| Paper | `#ece8dc` | `#161513` |

The theme follows the system setting. These colors live in two places that must match: `site.css` and `THEMES` in `dither.js`. The paper's fade toward the bottom of the window is the same strength in both themes (`grain`).

- **Headings:** Fraunces 800, drawn in dots with a soft glow, and centered.
- **Reading text:** IBM Plex Mono, solid ink, 18px (16px on phones), in a centered column 36em wide. Text inside the column stays left-aligned, except on album pages, where it's centered.
- **Date lines:** IBM Plex Mono italic, 16px, solid.
- **Dots:** 2px on subpages, 3px on the home page, 1.5px and 2px on phones. Always a whole number of device pixels.

## Page anatomy

**Home (Dec 2026):** a journal, so visitors see what Kyle makes without clicking through. Chosen over an index, a tile grid and pastel versions; the mockups are on the `home-alternatives` branch.

- **Left column:** the name in dots, links to the site's pages, a line about Kyle, and links to github and instagram only (no email for now). On wide screens it's sticky, so the name stays in view while the feed scrolls. Its dots are drawn in a canvas inside the `h1`, so it doesn't trail.
- **Right column, the feed:** one post per project, app or album, newest first. Each post has a date and a small type tag (project, app, photos) in the margin, a solid Fraunces title, a few lines, sometimes three photos, and links out.
- **The feed is plain paper.** The canvas has `data-quiet=".feed" data-quiet-full`, so the texture, glow and mouse trail stay on the left and fade out softly toward the feed, and the trail fades fast once the mouse moves into the feed. The paper textures behind many small text blocks were what clashed.
- **Photos on the home page are in full color**, with no dither. Kaleido's videos play on their own.
- **One accent color**, rust (`#b4471f` light, `#e5895a` dark), for tags, dates, links and title hover. Everything else is ink and paper.
- **No full-width reading text on this page** (like a centered footer): dither.js clears the texture around every `.prose`, which cut a box into the left column.
- On phones it's one column, the name on top, and the texture behaves as on other pages.

**Subpages:** a back link at the top left, then a centered heading over a centered column. With or without prose, every subpage is laid out this way.

**Photography page (Dec 2026):** the same journal as the home page (`journal.css`), with only photo posts: albums newest first, then a post linking to instagram. An album post has a few lines, a `mosaic` of about eight photos in color (wide, tall and big spots), and "see the whole album →". The name links back home.

**Pages links:** under the name on both journal pages, "home" and "photography". The page you're on is rust with a dot and isn't a link.

**Apps page:** the heading, then a section per app, newest first: a centered title linking to the app's own site, a date line, a short description, a few photos, and a link out. Leave the photos out for an app that only has screenshots (like Stackies), since those aren't nice pictures. The full story lives on the app's site, not here.

**Album pages:** a back link to photography, then the title, date and text, then every photo. The layout can suit the album, like the titled sections on stereogram.

## How photos behave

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
| A favorites wall (random favorites, random crops) on the photography page and in the home feed | Removed Dec 2026. Albums carry the photography page. The photos are still in `photography/favorites/` |
| Light band coloring photos on phones | "Looks pretty awful". Replaced by tap only |
| Headings on the fixed canvas on phones | Lagged badly when scrolling, see [rendering.md](rendering.md#the-scroll-lag-rule) |

## Decided, for now

- **Old pages:** `old-site/writing/` and `old-site/interactive/` are still online in the old style. Nothing on the new site links to them, and their old URLs don't redirect. Kyle wants it that way.

Open work lives in `TODO.md`, not here.
