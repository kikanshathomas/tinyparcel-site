# tinyparcel-site

Public marketing site for Tiny Parcel, Ubersoft's Tiny series game number 5
(a top-down idle parcel-sorting game). The intended address is
[tinyparcel.app](https://tinyparcel.app/).

Checked 2026-11-19. `main` holds this README and nothing else. There is no
site to build here, so there is no `docs/` folder and no Pages config on
this branch.

## Current state

GitHub Pages is off for this repository (`has_pages` is false). The domain
`tinyparcel.app` (and `www`) currently points at a Namecheap parking page.
The live sibling, [tinyterminal.app](https://tinyterminal.app/), is the
pattern this site would follow: GitHub Pages for `kikanshathomas.github.io`
plus a custom domain.

The website itself is in two open pull requests, both ready for review.
This file only describes them.

| PR | Branch | What it adds |
|---|---|---|
| [#1 Marketing: Tiny Parcel website v1](https://github.com/kikanshathomas/tinyparcel-site/pull/1) | `marketing/tiny-parcel-site-v1` | Static pages (home, download, privacy, 404), `CNAME` set to `tinyparcel.app`, and a Jekyll config used only to keep internal files out of the build |
| [#2 Content: store package and brand art](https://github.com/kikanshathomas/tinyparcel-site/pull/2) | `content/company-sync` | `content/store/` and `content/brand/`, copied from `ubersoft-company` `games/tiny-parcel/`. Pull request #1 takes the files the pages need and does not commit the `content/` folder |

## How it would be published

After those pull requests land, the site is a static GitHub Pages site
built from `main`. The `CNAME` file on the marketing branch is
`tinyparcel.app`. Jekyll on that branch does not theme the pages. Its
`exclude` list is `CLAUDE.md`, `.claude`, and `content`, and
`require_front_matter: true` copies Markdown that has no front matter
through as a plain file.

Before Pages is turned on, add `README.md` to that exclude list (and
`docs/` if a docs folder is added later). Otherwise this file would be
served at `/README.md`.

Pull request #1 says a merge still leaves the site offline until all of
these are done:

1. The real effective date is filled in on `privacy.html`.
2. QA records a line in `ubersoft-company` `company/audit/cleared.md`.
3. Thomas says go.
4. GitHub Pages is enabled and DNS for tinyparcel.app is pointed at Pages
   (today it is still the Namecheap parking page).

## Relation to tinyparcel-dev

This repository is the public website only.

| Repo | Role |
|---|---|
| [tinyparcel-dev](https://github.com/kikanshathomas/tinyparcel-dev) | Game source. `app/` is the plain JavaScript canvas game and its tests. `design/tiny-parcel/` holds the spec, store text, and brand art. `tiny-core.pin` records the shared Tiny series library |
| [tinyparcel](https://github.com/kikanshathomas/tinyparcel) | Android packaging for Google Play. `main` is still a stub: code arrives by pull request |
| tinyparcel-site (this repo) | The tinyparcel.app website |

Store copy and brand art for the site draft come from
`ubersoft-company` `games/tiny-parcel/` (the same package is in
`tinyparcel-dev/design/tiny-parcel/`). The game is built and shipped from
`tinyparcel-dev` and the Play wrap, once that wrap has code.
