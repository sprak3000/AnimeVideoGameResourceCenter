# Anime Video Game Resource Center Web Site

This is the source code for the [Anime Video Game Resource Center](https://www.lupinencyclopedia.com/avrc/). You can
fork it, build it with [Hugo](https://gohugo.io/), and host a complete reproduction of the site. The site is distributed
via the [MIT license](https://github.com/sprak3000/AnimeVideoGameResourceCenter/blob/master/LICENSE). If you do host
your own version, please acknowledge this repository as the original source.

## Getting Started

### Prerequisites

Install [Hugo](https://gohugo.io/installation/) (v0.145.0+ recommended). For example, on macOS with Homebrew:

```bash
brew install hugo
```

### Clone and Preview Locally

```bash
git clone https://github.com/sprak3000/AnimeVideoGameResourceCenter.git
cd AnimeVideoGameResourceCenter
hugo server
```

Open `http://localhost:1313/avrc/` in your browser. Hugo automatically reloads the page whenever you edit content,
templates, or CSS.

### Build and Deploy

```bash
hugo --minify
```

Hugo writes the complete static site into `public/` (configured for deployment under `/avrc/` in `hugo.toml`). Upload
the contents of `public/` to your `/avrc/` web directory. Legacy `.php` URLs are preserved via 301 redirects in
`static/.htaccess` (copied to `public/.htaccess` automatically during the build).

## Repository Layout

- `hugo.toml` — Site configuration (`baseURL`, taxonomies, JSON search output).
- `content/series/` — One Markdown file per anime series.
- `content/games/` — One Markdown file per game (includes metadata, controls, links, and prose notes).
- `content/systems/` — Hardware overviews and region-lockout notes (shown at the top of matching platform pages).
- `content/faq.md`, `content/thanks.md` — Standalone pages.
- `data/system_order.yaml` — Console launch-date order used on the Systems page and Series pages.
- `static/images/` — Series banners (`images/series/`), game screenshots (`images/games/`), and system photos (`images/system/`).
- `static/.htaccess` — Apache 301 redirects from the legacy PHP URLs.
- `assets/css/avrc.css` — Site stylesheet (fingerprinted by Hugo's asset pipeline).
- `layouts/` — Custom Hugo HTML templates and `index.json` (used by the topbar live search).

## Adding and Updating Content

### Add a New Series

1. (Optional) Place a series image in `static/images/series/` (e.g. `castMySeries.jpg`).
2. Create `content/series/<series-slug>.md`:

```yaml
---
title: "My Series"
slug: "my-series"
image: "images/series/castMySeries.jpg"
links:
  - label: "Useful Link Title"
    url: "https://example.com/"
---
```

### Add a New Game

1. (Optional) Place a screenshot in `static/images/games/` (e.g. `sfcMyGame.gif`).
2. Create `content/games/<game-slug>.md`:

```yaml
---
title: "My Series: Adventure"
slug: "my-series-adventure"
series: "My Series"
series_slug: "my-series"
system: "Super Famicom"
platforms: ["Super Famicom"]
us_title: "Optional US Title"
release_date: "07/08/1994"   # MM/DD/YYYY, MM/YYYY, or YYYY (rendered as YYYY MMM DD)
year: 1994
companies: ["Bandai"]
genres: ["Action"]
price: "¥8,800"
screenshot: "images/games/sfcMyGame.gif"
screenshot_width: 256
screenshot_height: 224
reviews:
  - label: "Review Site"
    url: "https://example.com/review"
faqs:
  - label: "GameFAQs"
    url: "https://example.com/faq"
controls:
  - button: "A button"
    action: "Jump"
  - button: "B button"
    action: "Attack"
---

Write any game notes, gameplay impressions, or tips in Markdown or HTML below the front matter.
```

- `series_slug` links the game onto its parent series page.
- `platforms`, `companies`, and `genres` automatically populate the Systems page, filters, and search index.
- Only include optional fields (`us_title`, `price`, `rerelease_date`, `reviews`, `faqs`, `controls`, `screenshot`) when you have data for them.

### Add a New Platform or System Notes

- To control where a new console appears in launch order, add it to `data/system_order.yaml` using `YYYYMM` (for example, `"Dreamcast": 199811`).
- To attach a hardware overview or region-lockout note to a platform page, create `content/systems/<system-slug>.md` with `platform_match` set to the exact platform name:

```yaml
---
title: "Dreamcast"
slug: "dreamcast"
platform_match: "Dreamcast"
---

Notes about hardware or region lockouts go here.
```

### Update Homepage News, FAQ, or Thanks

- **Homepage Updates**: Edit the `Updates` list in `layouts/index.html`.
- **FAQ / Thanks**: Edit `content/faq.md` or `content/thanks.md`.

## Additional Details

The `static/video` directory holds some old [RealMedia](https://en.wikipedia.org/wiki/RealMedia) files. There might be
some way still to play them, but no efforts on my part have been made to do so.

## Contributing

* [Getting Started](https://github.com/sprak3000/AnimeVideoGameResourceCenter/blob/master/CONTRIBUTING.md)
* [Bug Reports](https://github.com/sprak3000/AnimeVideoGameResourceCenter/blob/master/CONTRIBUTING.md#bug-reports)
* [Feature Requests](https://github.com/sprak3000/AnimeVideoGameResourceCenter/blob/master/CONTRIBUTING.md#feature-requests)
* [Pull Requests](https://github.com/sprak3000/AnimeVideoGameResourceCenter/blob/master/CONTRIBUTING.md#pull-requests)
