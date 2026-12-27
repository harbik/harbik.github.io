# harbik.com — Project Reference

Website of Harbers Bik LLC, the scientific consulting company of Elisabeth Bik
and Gerard Harbers. Built with Zola and hosted on GitHub Pages at
[www.harbik.com](https://www.harbik.com).

The design follows [gerardharbers.com](https://www.gerardharbers.com)
(local project: `../gerardharbers`): Cabin font, the same color tokens with
light and dark mode, and a "NAME ◆ NAME" wordmark.

---

## Stack

| Layer | Technology |
|---|---|
| Static site generator | [Zola](https://www.getzola.org/) 0.21.0 |
| Templating | Tera (Zola built-in) |
| Styling | SCSS → CSS (Zola built-in compiler) |
| Hosting | GitHub Pages, deployed by GitHub Actions on push to `master` |

---

## Directory Layout

```text
content/              # Markdown source
  _index.md           # Homepage: intro text, link groups and book groups (front matter)
  herman.md           # Book page for "When the Planes Brought Food"
  17eyes.md           # Book page for "Seventeen Eyes"
templates/            # Tera HTML templates
  base.html           # Shared head, logo header and footer
  index.html          # Homepage
  page.html           # Regular page
  section.html        # Section: title, optional text, tiles linking its pages
  book.html           # Book page: cover, editions with price, ISBN and buy button
  404.html            # Not-found page
  teramacros/hb.html  # Logo, mail icon, copyright
sass/style.scss       # All styles, compiled to /style.css
static/               # Copied verbatim to the site root
  CNAME               # Custom domain for GitHub Pages
  herman/buy/         # Short link to the Stripe checkout (see "Short Links")
  img/books/          # Book covers, 800 px wide JPEG
  img/authors/        # Author photos, 600 px wide JPEG
  data/, img/         # Published assets — keep their paths stable, other sites link to them
.github/workflows/deploy.yml  # Build and deploy workflow
public/               # Build output — git-ignored, never edit directly
```

---

## Editing the Homepage

The homepage links are defined in `content/_index.md` front matter as
`[[extra.groups]]`, each with a `title` and a list of `links`
(`title`, `subtitle`, `url`). The intro text is the Markdown body of that file.
The contact email is set in `config.toml` under `[extra]`.

## Harbik Press Books

The "Harbik Press" group in `content/_index.md` lists books as covers. A book on
this site is referenced by its page (`{ page = "herman.md" }`); an external
book gives its own `title`, `subtitle`, `cover`, `cover_alt` and `url`.

A book page uses `template = "book.html"`. Each binding is an `[[extra.editions]]`
entry with `format`, `price` and `isbn`. A Kindle ebook has no ISBN: give it
`kindle = true` instead, which shows "Kindle edition" and keeps its link on amazon.com
in the stores listed in `noKindle` in the store script (they sell no Kindle books). Its buy button is greyed out until the
edition gets a `buy_url`; remove `buy_note` ("To be released soon.") at the same time.
A `buy_url` is an amazon.com link (`https://www.amazon.com/dp/<code>`). A script in
`book.html` swaps in the visitor's own Amazon store (amazon.nl, amazon.de, …), chosen
by the browser's time zone, and keeps amazon.com for everyone else. A store is listed
in that script only after checking the book is on sale there. Before adding a new
edition's `buy_url`, check that it is listed in all those stores too: new listings
can reach the other stores a few days after amazon.com.
An optional author photo (`author_photo`, `author_photo_alt`, `author_photo_credit`)
is shown above the quote. `bulk_note` (Markdown) is shown below the buy buttons.

The text and facts on `content/17eyes.md` come from the book project
(local project: `../the-measure-of-color`): the description from
`cover/KDP_DESCRIPTION.md`, ISBNs and list prices from `cover/barcodes/README.md`.
Its cover, `img/books/17eyes.jpg`, is made from `cover/v9-seventeen-yellows/17eyes.png`.

**Do not rename `content/17eyes.md`.** Its URL, `harbik.com/17eyes`, is in the QR code
and the text on the back cover.

**Do not rename `content/herman.md`.** Its URL, `harbik.com/herman`, is printed on
the book jacket. The `aliases` entry keeps the earlier URL, `harbik.com/herman-schaap`,
working as a redirect.

## Short Links

A short link is a page that sends the visitor on to an address elsewhere. GitHub
Pages cannot redirect on the server, so each one is a small HTML file under
`static/`, copied to the site as it is: it redirects with a `meta refresh` and a
line of script, and shows a plain link for a browser that does neither. It is marked
`noindex` and, being a static file, stays out of the sitemap.

| Short link | File | Goes to |
|---|---|---|
| `harbik.com/herman/buy` | `static/herman/buy/index.html` | Stripe checkout for the hardcover, used at book signings |

To change where one goes, replace the URL in the two lines marked "destination" in
its file. **Do not move or rename a short link:** it may be printed or in a QR code.
A QR code should hold the full form, `https://www.harbik.com/herman/buy/`, which
skips the two hops from `harbik.com` and from the missing closing slash.

## Adding Pages

- **Single page:** add `content/<slug>.md` with `title` and `description` in the
  front matter. It is served at `/<slug>/` using `page.html`.
- **Section with several pages:** add `content/<section>/_index.md` (with `title`)
  and one `.md` file per page. The section page lists its pages as tiles.

---

## Build & Publish

```bash
zola serve    # Local preview at http://127.0.0.1:1111
zola build    # Outputs to public/
```

Push to `master`. The workflow in `.github/workflows/deploy.yml` builds the site
with Zola (version pinned in the workflow) and deploys `public/` to GitHub Pages.
It can also be run manually from the Actions tab.

The repository's Pages setting must be **Source: GitHub Actions**
(Settings → Pages → Build and deployment).
