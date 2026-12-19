# harrisonmichaels.com

The source for www.harrisonmichaels.com: plain HTML and one CSS file, with no build step.
GitHub Pages serves this folder exactly as it is.

## Where things are

| File | What it is |
| --- | --- |
| `index.html` | Home page |
| `about/index.html` | About |
| `experience/index.html` | Experience |
| `projects/index.html` | Projects list |
| `projects/sts-horizon/index.html` | STS Horizon project page |
| `contact/index.html` | Contact |
| `404.html` | Shown for any address that doesn't exist |
| `home/index.html` | Sends the old Google Sites `/home` address to the home page |
| `css/site.css` | All fonts, colors and spacing for every page |
| `img/` | Monogram and favicons |
| `CNAME` | Tells GitHub Pages to serve the site at www.harrisonmichaels.com |

Each page's address comes from its folder: `about/index.html` is served at `/about/`.

## Editing text

1. Open the page's `index.html` on github.com and click the pencil icon.
2. Change the words between the tags, for example between `<p>` and `</p>`.
3. Click **Commit changes**. The live site updates within a minute or two.

The navigation and footer are copied at the top and bottom of every page. If you change one, change it on every page.

## Adding a project

1. Copy the `projects/sts-horizon/` folder and rename it, for example `projects/my-new-project/`.
2. Edit the title and text in the new `index.html`.
3. Add a line for it on `projects/index.html` (and on the Home page if you want it there).

## Adding pictures

Put the image in `img/` and add it to a page with:

```html
<img src="../img/my-picture.jpg" alt="A short description of the picture" style="width:100%">
```

Links between pages are relative (`../about/`, `../../css/site.css`), so the site works both at
www.harrisonmichaels.com and at a temporary GitHub address. Use one `../` for each folder level
the page is in: `about/index.html` uses `../`, and `projects/sts-horizon/index.html` uses `../../`.

Keep photos under about 500 KB so pages load fast.

## Colors and fonts

Everything visual is in `css/site.css`. The colors are at the top under `:root`, and dark mode
uses the blocks right after it.

The half-filled circle in the footer, after LinkedIn, switches between light and dark. Visitors get their
device's setting until they click it; after that their choice is remembered in their browser. The
small script that does this is in the `<head>` of every page. Fonts load from Google Fonts: Source Serif 4 for text and
IBM Plex Mono for dates and labels.
