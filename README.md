# Beck Enquist · Personal Website

My professional site, built as a climb. `index.html` is the home page and Trail Map. Every other page is one waypoint on the trail.

| File | What it is |
| --- | --- |
| `index.html` | Cover, "Why this site exists" and the Trail Map with buttons to every page |
| `about.html` | Hello, day to day, full résumé, education and skills |
| `video.html` | My personal video and the Humphreys Peak flyover |
| `trailhead.html` | Stage 1 · growing up, family and seeing the world |
| `in-the-trees.html` | Stage 2 · the injury and finding my way back |
| `false-summit.html` | Stage 3 · biochem, Grandma Kathy and switching to finance |
| `summit.html` | Stage 4 · South Africa, the view from the top and Humphreys |
| `growth.html` | Who I Am · how I see myself, how others see me, my data and values |
| `portfolio.html` | Projects |
| `next-climb.html` | Stage 5 · goals, why sustainability finance and contact |
| `assets/site.css`, `assets/pages.css` | All the styling. You rarely need to touch these |
| `media/` | Photos, videos and the résumé PDF |

## Put it online with GitHub Pages (about 10 minutes, no coding)

1. Sign in to github.com. Your username becomes part of the web address.
2. Click **+** (top right), then **New repository**. Name it `persona` (or anything), set it to **Public** and click **Create repository**.
3. Click **uploading an existing file**.
4. Drag in **everything inside this folder**: all the `.html` files, `README.md`, and the `assets` and `media` folders. Wait for every file to finish, then click **Commit changes**.
5. Go to **Settings, then Pages**. Set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, and click **Save**.
6. After a minute or two your address appears at the top, for example `https://YOUR-USERNAME.github.io/persona/`.

## How to update the site later

Open any file on GitHub, click the pencil icon, make the change and click **Commit changes**. The live site updates in a minute or two. Every section in the code is labeled with a comment like `<!-- ========== SECTION 2: Grandma Kathy ========== -->` so you can find it fast with Ctrl+F (Cmd+F on a Mac).

**New résumé.** Upload the new PDF to `media/` with the exact same name, `Beck-Enquist-Resume.pdf`, so every link keeps working. Then update the résumé text in `about.html` (search for `class="resume"`).

**New job or internship.** In `about.html`, find a block that starts with `<div class="r-item">` (for example Global Pacific), copy the whole block, paste it above the others and change the company, title, dates and bullet points. If it's a big chapter of your life, also add a section to `summit.html` or `next-climb.html`.

**New project.** In `portfolio.html`, copy a whole `<section class="chap" ...>` block (each starts with a SECTION comment), give it a new `id` like `id="new-project"`, and change the text and image. Add a matching link to the tab bar near the top of the file (search `class="subtabs"`). On `index.html`, find `WAYPOINT 8: Portfolio` and add a chip like `<a href="portfolio.html#new-project"><i>8.4</i>New Project</a>`.

**New photo.** Upload it to `media/photos/`. To swap a photo without touching code, upload the new one with the same file name as the old one. Keep photos under about 1 MB so pages load fast.

**New goal or next step.** Edit `next-climb.html`, section 1, "Where I'm Going." When a goal comes true (an internship, grad school), move it into the story: add it to `summit.html`, or let it become the new summit and push the old one back.

**Update "My Ask."** On `index.html`, search for `My Ask` and change the sentence (for example from an internship to a full-time role).

**Each year.** Check the graduation wording on `about.html`, the year in the footers (`© 2026`) and the dates in "Why this site exists."

## Keeping it professional over time

- Things that are dated on purpose, like "fall 2026" on the Who I Am page, read as history later, so they can stay.
- When the site starts to feel long, cut before you add. The video and the Trail Map tell the overview, and every page should add something new.
- Make sure every new photo or quote is something you're happy for a future employer to see.
- Use each photo once. The Trail Map cards and the video poster are drawings in `media/art/`, so every photo on the site shows up in exactly one place.
