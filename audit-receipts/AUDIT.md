# Audit Summary — College Algebra 2e, Spoken Edition

**Audit record.** This summary records the checks the edition passed in its December 2026 audit rounds. The package was rebuilt on December 9, 2026 to complete the chapter-review apparatus and correct the defects a later full re-examination found (see “The December 9 rebuild” below), rebuilt again on December 11, 2026 (the r3 rebuild: the wording correction and the completed chapter-review apparatus in the text, with 426 page recordings rebuilt from the cured text), and its text edition was regenerated from the cured master on December 13, 2026 after the December 12 full re-audit found the shipped texts still carried the pre-correction generation (see “The December 11 r3 rebuild and the December 13 text regeneration” below); the rebuilt package’s own result belongs to the fresh full re-audit that follows the rebuild.

## What was checked

Every one of the 944 page recordings in this edition was transcribed independently and compared passage by passage against the page's text, and every flagged passage was reviewed.

- 944 page recordings checked, covering print pages 1–944 (Preface and Chapters 1–9), 268,386 seconds (74 hours 33 minutes) in all.
- 11,501 checked passages were individually reviewed across two checking rounds: 9,866 were confirmed as faithful recordings whose wording differed only in explainable ways, and 1,635 were confirmed as artifacts of the checking method. **Zero passages were confirmed defective in the recordings.** (Two counts in these receipts measure different units: the production timeline’s 7,367 counts the passages the edition was recorded in; the 11,501 here counts passage comparisons reviewed across the two checking rounds — the same passages counted once per round in which they were compared.)
- The checks also caught four defective *checker transcripts* (print pages 8, 9, 464, 465): the recordings were right and the transcripts were wrong. Those transcripts were replaced and the pages re-checked clean.
- One passage (print page 787) was rewritten to the edition's stated plus-or-minus convention under the owner's ruling, re-recorded, verified by hearing, and re-checked clean.
- Twenty-one print pages (1–6, 74–76, 167, 169, 170, 303, 304, 770–772, 853, 935–937) were missing from the publisher's web source; they were built from the printed book's PDF, carried through the same recording and checking gates as every other page, and are included in the counts above.
- Every page's final gate closed on its evidence: recording present, duration on record, and checking fully resolved on the page's current transcript — 944 of 944, no exceptions.

The printed Answer Key (print pages 945–1060) and Index (1061–1063) are not part of this edition and were not checked, because they were not converted.

## The files in this release

- Page recordings: 944 MP3 files, 268,386 seconds (74 hours 33 minutes) in all.
- Every recording's SHA-256 hash and byte size are listed in `COLLECTION_SHA256.csv` in this folder, together with the ten part zips — 954 entries. The recordings in this release are the recordings described above, as rebuilt on December 11, 2026; every rebuilt recording was verified by independent transcription before it was installed, and the files carry no metadata tags (the empty tag headers earlier files carried were removed at the byte level).
- `PAGE_AUDIO_MANIFEST.csv` in this folder lists every page recording, its duration, and its verified status.

## Text and player files (SHA-256)

- Whole-book text, `book/College-Algebra-2e.txt`: `7a70580b7d79f8ad3586f48c83c20a06d41c15d212cee70d73531f924856a275`
- HTML edition, `book/College-Algebra-2e-Embedded.html`: `a1fe00395f96e5730cc0a180302d5c6d1641e219db5ffe929fffc09c7e4cc16b`
- Offline player, `book/Play-a-Page-Range.html`: `738550778891de81e353121567dbf29773b1d56e98922671bbcf4812add6b8e6`
- Listening player page, `docs/index.html`: `a10bd67ae9009ec5c31f1851a75dd26cd43a70ec502a58f556c7c661e51efcec`

The text edition shipped here is the December 11, 2026 r3 generation — the cured text the rebuilt recordings were made and checked against, page for page — regenerated from the cured master on December 13, 2026, with the Chapter 5 exercise items and the Chapter 9 Key Concepts bullets the master itself had lacked restored from the printed book; every restoration is named in the edition’s production files. Source defects found in the book are disclosed in the text where they occur, never silently fixed.

## The December 9 rebuild

A full re-examination of the shipped package on December 9, 2026 found the chapter-review apparatus incomplete in seven of the nine chapters, the whole-book page index covering only part of the book, stale player pages, and a recurring wording defect in answer blocks. The package was rebuilt whole: the missing Key Terms, Key Equations, and Key Concepts were completed from the printed book in text and recordings; a closing census verified all nine chapter reviews against print (membership, order, and section coverage); the page index was regenerated for all 944 pages; the player pages were regenerated from the final manifest; the wording defect was corrected at the source and every affected recording rebuilt and verified by transcription; and the reader documents were corrected where their claims did not hold. The full remediation record is kept with the edition’s production files.

## The December 11 r3 rebuild and the December 13 text regeneration

A further full examination on December 9–10, 2026 found a recurring wording defect in the text the recordings were made from, and the December 11, 2026 r3 rebuild cured it at the source: the cured master text carries none of the defect’s 725 occurrences, the chapter-review apparatus was verified complete against the printed book in all nine chapters, and 426 page recordings were rebuilt from the cured text and verified by independent transcription before they were installed. The page index and both players were regenerated from the final manifest, and the part zips and these receipts were rebuilt from the rebuilt files.

The full re-audit of December 12, 2026 then found that the package’s shipped text files had not in fact been replaced: the whole-book text, the nine chapter texts, the HTML edition, and the zip text copies still carried the pre-correction December 9 generation, wording defect included, under the rebuilt recordings. On December 13, 2026 the text edition was regenerated from the cured master: the master was first verified against the printed book at every locus the re-audit named, and the items the master itself lacked — Chapter 5 section-exercise items 43, 45, and 50 in Sections 5.2–5.8, Chapter 5 Review Exercises items 43 and 45, their answers, and Chapter 9’s Key Concepts bullets 3–9 for Section 9.5 — were restored from the printed book in the master before regeneration. The whole-book text shipped here is byte-identical to that verified cured master; the chapter texts are its chapter spans; the HTML edition was regenerated from it by the same method that reproduces the previous HTML edition byte for byte from the previous master; and the ten part zips were rebuilt so every text inside them is byte-identical to its loose counterpart. A fresh wording census of every shipped text returns zero occurrences of the cured defect.
