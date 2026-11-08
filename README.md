# Terminology Consistency Checker

Check a translation against an approved glossary and flag missing or inconsistent terminology — a lightweight QA step for technical, legal and marketing translations.

## What it does

For every source term in your glossary, the script checks:

1. **Does the source term appear in the source text?** If not, the term is irrelevant for this document.
2. **Does the approved translation appear in the target text?** If not, it prints `MISSING`.
3. **Did the translator use more than one variant?** If several known variants appear, it prints `INCONSISTENT` with the list.

## Quick start

1. Open [Google Colab](https://colab.research.google.com) and create a new notebook.
2. Paste the contents of [`terminology checker`](./terminology%20checker) into a cell.
3. Replace the sample glossary and texts with your own.
4. Run it.

No installs, no API keys.

## Configuration

```python
glossary = {
    "safety valve": "zawor bezpieczenstwa",
    "pressure gauge": "manometr",
    "housing": "obudowa",
}

translated_text = """..."""
source_text = """..."""

variant_check = {
    "pressure gauge": ["manometr", "wskaznik cisnienia", "miernik cisnienia"],
}
```

- **`glossary`** — source term → approved target term.
- **`source_text` / `translated_text`** — plain text (or text extracted from DOCX/PDF).
- **`variant_check`** — optional map of source term → all variants you have seen, so the checker can detect inconsistency.

## Output

```text
Terminology check:

OK      'safety valve' -> 'zawor bezpieczenstwa'
OK      'pressure gauge' -> 'manometr'
MISSING 'housing' -> expected 'obudowa', not found

Checking for inconsistent variants:
INCONSISTENT 'pressure gauge' translated as multiple variants: ['manometr', 'wskaznik cisnienia']
```

## Limitations

- Matching is case-insensitive substring matching. It does not understand inflected forms, so Polish case endings can cause false `MISSING` results.
- Diacritics are significant: `zawor` will not match `zawór`. Normalize both sides if your documents use diacritics inconsistently.
- Only checks terms that appear in the glossary — it does not discover new terminology.
- `variant_check` must be maintained by hand.
- The sample texts are plain strings; for real files, extract text first (e.g. `python-docx`, `pypdf`).
