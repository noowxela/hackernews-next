# Story list and pagination

A visitor sees a numbered list of Hacker News stories and can move to older pages with `More`.

## Sub-features

- `list-home` shows page 1 at `/`.
- `list-page` shows `/news/<n>`.
- `list-more` follows `More` to the next page.

## How to get to it (user POV)

- Open `/`.
- Click `More` at the bottom of the list.

## Driving it with verify-web

Preconditions: healthy instance.

- **Home.** `$V browser goto /`; `$V browser eval "document.querySelectorAll('a[href^="/item/"]').length"` is greater than 0; `$V browser screenshot list-01-home`.
- **More.** `$V browser click 'a[href="/news/2"]'`; `$V browser eval "location.pathname"` is `/news/2`; screenshot `list-02-page2`.
- **Proof.** Save counts with `$V evidence list-counts.txt`.

## Gotchas

- `/` is a rewrite to `/news/1`, so the address bar stays `/`.
- Story content changes every few minutes.
