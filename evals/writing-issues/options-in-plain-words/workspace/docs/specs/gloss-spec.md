# Gloss Specification

**Version:** 0.9 (draft)

## 7. The card

**A card explains one sense of the word the reader selected.** The server picks
the sense that fits the sentence around the selection (§ 6) and sends it as the
card's `sense` event, carrying its `senseId`.

## 19. Pronunciation

**The card's play button plays a recording the server generated.** The device's
own voice is never used.

- **One recording per headword.** The server generates it from the headword's
  `reading`, the first IPA transcription the dictionary gives for the word, and
  stores it under the headword. A later lookup of the same headword plays the
  stored recording.
- **The recording's link travels on the `sense` event**, so the button is ready
  when the card is.
- **`readingsDiffer`** is set at ingest on a headword whose senses give
  different IPA transcriptions, such as *lead* (/liːd/, to guide; /lɛd/, the
  metal) and *bow* (/baʊ/, to bend; /bəʊ/, for arrows). Which recording a card
  plays for such a headword is not decided yet. Until it is, the card plays the
  one generated from the first transcription.
- **Generation is billed per character sent** to the speech service, so each
  recording is paid for once.
