# Changelog

## Unreleased

### Fixed

- `strip_marks` normalises to NFC before it strips, so a decomposed alef with a madda above
  (`U+0627 U+0653`) keeps its letter instead of collapsing to a bare alef.

## 0.1.0

- `strip_marks` removes the vowels, the tanween, the sukun, the shadda, the Quranic annotation
  marks, the tatweel and the superscript alef, with a flag for each group.
- `count_marks` and `has_marks` name and count what is there.
- `vowelisation`, `is_vowelised` and `describe` say how much of the text is marked.
- `canonical` puts the marks in Unicode canonical order so two spellings compare equal;
  `shadda_first` moves the shadda before its vowel for publishers who set it that way.
- `dagger_alef_to_alef` writes the superscript alef out as a full alef.
- A command line for all of it.
