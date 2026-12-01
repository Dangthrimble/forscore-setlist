# Using the tools

Back to [README](../README.md).

## Usage

```bash
4ss2open4ss <file.4ss>
txt2open4ss <file.txt>
4ss2open4ss --version
txt2open4ss --version
```

Use `--` before a filename that begins with a hyphen.

Each conversion writes a sibling file named `* (forScore12plus).4ss` (Open Setlist is only readable in forScore 12+), prints the output path, and exits. `--version` prints `<command> <version>` and exits `0`. `--help` and `-h` print usage and exit `0`.

Exits:

- `2` — bad usage
- `1` — read / convert / write error
- `0` — success

### `4ss2open4ss`

Setlist items are classified as:

| Element | Source cues |
|---------|-------------|
| `score` | PDF `FilePath` |
| `bookmark` | `Bookmark` / type fields |
| `placeholder` | `Placeholder` |

Classification checks `Placeholder` first, then bookmark markers, then a `.pdf`
`FilePath`.

### `txt2open4ss`

Blank and whitespace-only lines are skipped. Each non-blank line becomes a `<placeholder title="..." />`.

## Open Setlist output

Both commands write an Open Setlist document that forScore 12 and later can
import:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<forScore kind="setlist" version="1.0" title="Setlist title">
	<score title="Score title" path="score.pdf" />
	<bookmark title="Bookmark title" path="score.pdf" />
	<placeholder title="Placeholder title" />
</forScore>
```

The root element must be `forScore` with `kind="setlist"` and `version="1.0"`.
The `title` attribute becomes the setlist name. Child elements are:

| Element | Attributes | Notes |
|---------|------------|-------|
| `score` | `path` required; `title` optional | `title` is the placeholder text if forScore cannot find the score |
| `bookmark` | `path` and `title` required | forScore matches both values against an existing bookmark |
| `placeholder` | `title` required | A text placeholder with no score |

forScore matches score entries by `path`, and bookmark entries by both `path`
and `title`. It tries an exact match first, then a case-insensitive match, then a
diacritics- and case-insensitive match.

Native setlists distinguish an **item bookmark**, which covers a page range and
behaves like a virtual score, from a **page bookmark**, which points to a single
page. Open Setlist 1.0 has no attributes for the native `First Page` and
`Last Page` fields, so both kinds become `<bookmark>` elements and forScore
matches the existing bookmark by path and title. The page range is not recreated.

## Input limits

Both commands accept at most **100 entries**. In a text file, blank and
whitespace-only lines are ignored and do not count towards the limit.

The native `.4ss` path also applies these limits:

- compressed input: 2 MiB;
- decompressed plist: 4 MiB;
- object-graph depth: 64;
- individual title or path: 16 KiB.

A setlist with 101 entries is rejected rather than truncated. If you have a
legitimate setlist that needs more than 100 entries, open an issue with the
fixture at <https://github.com/Dangthrimble/forscore-setlist/issues>.
