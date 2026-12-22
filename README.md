# KEEP_DARK [- อาร์ต -]

IT Security & IT Audit consultant based in Thailand · [keep-dark.com](https://www.keep-dark.com/)

## Open source: Thai language support in the ArtCraft suite

I contribute fixes that make Thai work properly across the [ArtCraft](https://getartcraft.com/) suite
of open-source creative apps (Rust): line breaking between Thai words, keeping vowels and tone marks
attached to their letters, cursor movement by grapheme cluster, Thai fonts, legacy TIS-620 / Windows-874
files, and Buddhist-era dates.

**28 pull requests across 17 repositories, 8 merged so far.**

### Merged

| App | Change | Available in |
|---|---|---|
| Craft Anything | [Keep Thai and other scripts in project folder names](https://github.com/storytold/craft-anything/pull/2539) | v0.7.0 |
| Craft Anything | [Keep project folder names inside the byte limit](https://github.com/storytold/craft-anything/pull/2580) | v0.7.0 |
| DesignCraft | [Move the caret and Delete by grapheme cluster](https://github.com/storytold/designcraft/pull/3326) | v0.23.0 |
| FigCraft | [Keep Thai vowels and tone marks in their word](https://github.com/storytold/figcraft/pull/2745) | v0.21.0 |
| DeckCraft | [Thai distributed alignment spreads space between clusters](https://github.com/storytold/deckcraft/pull/2353) | nightly |
| PhotoCraft | [Keep Thai vowels and tone marks in their word](https://github.com/storytold/photocraft/pull/17935) | nightly |
| WordCraft | [TH Sarabun New and TH SarabunPSK stand in for each other](https://github.com/storytold/wordcraft/pull/7766) | nightly |
| PdfCraft | [Draw Thai in XFA dynamic forms instead of '?'](https://github.com/storytold/pdfcraft/pull/8661) | next release |

### In review

20 more pull requests are open, including Thai line breaking (DeckCraft, FilmCraft, EffectCraft),
Buddhist-era dates and Thai number formats (GridCraft, WordCraft), Thai baht functions (GridCraft),
reading TIS-620 / Windows-874 files (craft-libs, VectorCraft), a bundled Thai UI font (ArtCraft Launcher)
and a Thai UI translation (craft-i18n).

[All my ArtCraft pull requests →](https://github.com/pulls?q=is%3Apr+author%3Amastel2+org%3Astorytold)
