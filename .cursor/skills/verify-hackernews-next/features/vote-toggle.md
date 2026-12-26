# Vote arrow toggle

Clicking the ▲ arrow next to a story toggles its voted style (client-only, not persisted).

## Sub-features

- `vote-on` marks the arrow voted.
- `vote-off` toggles it back.

## How to get to it (user POV)

- Click the ▲ before a story title.

## Driving it with verify-web

- `$V browser goto /`; `$V browser eval "document.querySelector('span[class*=votearrow]').className"` (before); click the arrow with `$V browser click 'span[class*=votearrow]'`; read the class again; it should change to include `votearrow--voted`.

## Gotchas

- The vote is local React state only; a reload resets it. That is expected.
