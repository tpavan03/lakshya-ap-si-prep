# Distinguish keyed paper attempts from manual review

The paper archive and the editorial test series use different content paths. In the archive, the PDF is the source artifact and the answer sheet is tied to that paper's metadata. Verify the year and booklet before entering answers.

A keyed attempt needs a validated match between the source paper and its answer key. Manual review is appropriate when that match is unavailable; it should not produce a convincing-looking automated score from guessed answers. Compare the archive's provenance notes with the attempt mode rather than assuming that every Start action has the same scoring support.

Keep your source PDF accessible when reviewing. Some reconstructions include their own solutions, which limits their usefulness as a closed-answer mock. If the goal is a clean timed simulation, use Tests and review its clearly labelled editorial status instead.

## Implementation references

- [src/lib/paperAttempt.ts](../../src/lib/paperAttempt.ts)
- [src/components/PaperArchive.tsx](../../src/components/PaperArchive.tsx)
- [docs/paper-provenance.md](../../docs/paper-provenance.md)
