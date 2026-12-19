# dainyeo.com

Dain Diana Yeo's portfolio, served by GitHub Pages at [dainyeo.com](https://dainyeo.com). A push to `main` publishes it in about a minute.

## What is where

- `index.html`: the whole page. Its styles are at the top, then the home page, then one `<article>` per project, then a short script that opens and closes a project.
- `img/<project>/`: that project's pictures, `01.jpg`, `02.jpg` and so on in the order they show, and `cover.jpg` where the tile on the home page has a picture of its own.
- `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`: the icon in the browser's tab and on a phone's home screen.
- `CNAME`: the domain, for GitHub Pages.

## Changing something

- **A text:** open `index.html` on GitHub, press the pencil, change the words, commit.
- **A picture:** upload the new file into the project's folder under the same name.
- **One more picture in a project:** upload it as the next number, and add a line like its neighbours inside that project's `<div class="pv-g">`:
  `<img src="img/water-dress/03.jpg" alt="Water Dress — image 3" loading="lazy" decoding="async">`
  (`class="w"` makes it span both columns, `class="f"` the full width of the screen).
- **A new project:** copy a tile in `<section class="grid">` and an `<article>`, and give both the same name (`href="#my-project"` and `data-id="my-project"`).

Keep pictures as separate files. A page exported from Claude as one file carries every picture inside itself (12.5 MB when this one was): it works, but a visitor's phone must fetch all of it before the first picture shows, and Google reads only the first 2 MB.
