# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A plain static GitHub Pages site (`https://otherspell-spec.github.io/`) for two Android apps made by JSLAB. There is no build step, package manager, linter, or test suite: every file is served as-is from the root of `main`. To preview locally, open the HTML file in a browser or run `python3 -m http.server` in the repo root.

The owner usually updates the site by uploading files through the GitHub web UI ("Add files via upload") straight to `main`.

## Files

- `index.html` — short intro page listing both apps with Google Play links. Simple light-only styling.
- `install.html` — the install page: one card per app with inline SVG icons, Google Play and 원스토어 buttons, and privacy-policy links. Styled with CSS custom properties and a `prefers-color-scheme: dark` override; each card's accent color comes from `--accent`, set by the `.cam` / `.shr` class.
- `app-ads.txt` — AdMob seller verification. Must stay at the site root with this exact name and content format; store listings point to it, so do not move or reformat it.

All CSS is inline in each page's `<style>`; there are no shared assets.

## App facts used across pages

| App | Package id | 원스토어 link | Privacy policy |
|---|---|---|---|
| 넘버링카메라 | `com.pyung2.numberingcamera` | `https://onesto.re/0001011956` | `https://blog.naver.com/pyung2/224448368420` |
| 폴더째 줄이기 | `com.pyung2.photoshrink` | `https://onesto.re/0001012114` | `https://blog.naver.com/pyung2/224448368886` |

Google Play links are `https://play.google.com/store/apps/details?id=<package id>`. Usage guides and privacy policies live on the Naver blog `blog.naver.com/pyung2`, not on this site.

When changing any of these values, update every page that repeats them.

## Known inconsistencies

- `index.html` calls the second app "사진 용량 줄이기"; `install.html` calls it "폴더째 줄이기".
- `index.html` has no 원스토어 links, no privacy-policy links, and no link to `install.html`.

## Language

All page content is Korean (`<html lang="ko">`). The owner writes in Korean; reply in Korean and prefer plain Korean words over English terms.
