# Item and comments

Clicking the `N ago` link of a story opens its discussion page with the story header and nested comments.

## Sub-features

- `item-open` opens `/item/<id>` from the list.
- `item-comments` shows comments or an empty discussion.
- `item-missing` shows not-found for an unknown id.

## How to get to it (user POV)

- On the list, click the `… ago` link under a story title.

## Driving it with verify-web

- **Open.** `$V browser goto /`; `$V browser click 'a[href^="/item/"]'`; `$V browser eval "location.pathname"` starts with `/item/`.
- **Proof.** `$V browser screenshot item-01-open` and `$V browser text` saved to evidence.

## Gotchas

- Comment threads load from the HN API and can be slow; wait for content rather than a fixed sleep.
