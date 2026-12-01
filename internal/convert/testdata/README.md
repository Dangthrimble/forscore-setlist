# Conversion fixtures

Both fixtures are gzipped binary-plist forScore setlists used by the conversion
tests. They contain setlist titles, placeholders and score filenames only; no
score PDFs are included.

- `2026-05-16 Mount Pleasant Baptist.4ss` covers scores and placeholders.
- `2026-12-01 Mixed Items.4ss` covers a score, a placeholder, an item bookmark
  and a page bookmark, in that order.

Open Setlist 1.0 has no way to represent a bookmark's native start and end
pages. Both bookmark types therefore become `<bookmark>` elements identified by
their path and title.

The fixtures are covered by the repository's MIT licence.
