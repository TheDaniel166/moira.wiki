<!-- Generated from wiki/05_research/astrodynes/astrodynes_source_assessment_2026-04-09.md by scripts/sync_git_wiki.py. Do not edit directly. -->

# Astrodynes Source Assessment (2026-04-09)

Status: source review completed; primary manual located

Purpose:
- assess whether the newly supplied Astrodynes PDFs are sufficient to admit a
  source-faithful Astrodynes/Cosmodynes subsystem into Moira
- separate what is now explicit from what remains computationally missing
- preserve the distinction between the Hermetic Astrodynes doctrine and the
  already-admitted Garcia-style harmograms family

---

## 1. Sources Reviewed

Reviewed files:
- `C:\Users\nilad\Downloads\369218140-01-Astrodynes-Planets.pdf`
- `C:\Users\nilad\Downloads\486602558-Astrodynes.pdf`
- `C:\Users\nilad\Downloads\Astrodyne-Manual.pdf`
- `tmp/25garcian.html` for comparison against the existing harmograms family

Source character:
- `369218140-01-Astrodynes-Planets.pdf` is a Church of Light instructional
  class handout focused on interpretation and example chart output.
- `486602558-Astrodynes.pdf` is Dennis Sutton's 2019 explanatory ebook. It is
  explicitly secondary and states that its content is referenced to
  Brotherhood of Light Course 16 (`Stellar Healing`) and `The Astrodyne Manual`.
- `Astrodyne-Manual.pdf` is the primary Hermetic source needed for source
  lineage. It presents the governing calculation rules, worked examples, house
  power table, zodiacal and parallel aspect procedures, sign and house rollups,
  and harmony/discord derivation rules.
- `tmp/25garcian.html` documents Miguel Garcia Ferrandez's Fourier/harmogram
  work and is not the same doctrine family as Hermetic Astrodynes.

Conclusion:
- the manual materially changes the source position
- it does not collapse the distinction between Astrodynes and harmograms

---

## 2. What Is Now Explicit

These points are now explicit enough to document confidently:

- Astrodynes/Cosmodynes in this source lineage are the Church of Light /
  Hermetic astrology measurement family attributed to Elbert Benjamine and
  W. M. A. Drake in 1946.
- The measured objects are:
  - planets
  - aspects
  - signs
  - houses
- The measured quantities are:
  - astrodynes = power
  - harmodynes = harmony
  - discordynes = discord
- House-position power is explicit, including the cusp-power table:
  - 6: 6.50 to 7.00
  - 5: 7.00 to 7.50
  - 3: 7.50 to 8.00
  - 2: 8.00 to 8.50
  - 12: 8.60 to 9.30
  - 9: 9.30 to 10.00
  - 8: 10.00 to 10.90
  - 11: 10.90 to 11.90
  - 4: 12.00 to 14.00
  - 7: 12.50 to 14.50
  - 10: 13.00 to 15.00
  - 1: 13.00 to 15.00
  - M.C. and Asc. house-position power: 15.00
- The house-position interpolation formula is explicit:
  - compute distance from nearest cusp
  - multiply by the house variation
  - divide by house size in zodiacal degrees
  - add to weaker cusp or subtract from stronger cusp as applicable
- Zodiacal aspect power is explicit in formula:
  - use the wider effective orb of the two bodies/houses involved
  - Mercury keeps the ordinary planetary orb, but when within orb its power is
    computed as if Sun/Moon occupied its position
  - astrodynes of a zodiacal aspect equal the distance from the orb limit,
    expressed in degrees plus decimal minutes
- Parallel aspect power is explicit in formula:
  - perfect parallel equals the power of the perfect conjunction in the more
    powerful house occupied by one of the two planets
  - parallel orb limit is 60 arcminutes
  - power decreases linearly to zero at 60 arcminutes from perfect
- Planet harmony is explicit in governing factors:
  - harmonious aspects
  - essential dignity
  - mutual reception
- Planet discord is explicit in governing factors:
  - discordant aspects
  - essential debility
- Aspect harmony/discord is explicit as aspect power translated by aspect type,
  then modified by involved planets:
  - Venus: one-quarter harmony contribution
  - Jupiter: one-half harmony contribution
  - Mars: one-quarter discord contribution
  - Saturn: one-half discord contribution
- Essential-dignity bonuses/penalties are explicit in scale:
  - degree of exaltation: +4
  - exaltation: +3
  - home: +2
  - harmony: +1
  - degree of fall: -4
  - fall: -3
  - detriment: -2
  - inharmony: -1
- Mutual reception bonus is explicit:
  - each planet receives +5 harmodynes
- Sign and house scores are explicit as additive rollups from planets plus
  partial ruler contributions, using algebraic net harmony/discord.

---

## 3. What Still Needs Transcription or Confirmation

The source position is now much stronger, but one gap still matters before a
fully verified implementation claim.

Still needing exact transcription or confirmation:

- the standalone mutual-reception table in directly captured form
- confirmation whether the manual PDF ever contained that table visually or
  whether it must be sourced from a companion Church of Light artifact
- enough worked examples to validate a code implementation term by term

This is no longer a doctrinal uncertainty about the family itself. It is now a
transcription and validation problem.

### 3.1 Reconciliation update (2026-07-06)

The full manual text (pages 1-51) was re-supplied and audited term by term. The
worked examples in the manual body were captured into
`wiki/05_research/astrodynes/astrodynes_worked_examples_capture_2026-07-06.md`.
This changes the gap list above as follows:

- "enough worked examples to validate term by term" is now **closed for the
  discrete natal calculations** (house-position power, zodiacal aspects, parallel
  aspects, sign and house roll-ups, sign harmony), each captured with inputs and
  published outputs. A full-chart output oracle (the author's nativity) also
  exists but is output-only until its input positions are captured.
- the "standalone mutual-reception table" is still not visually captured, but the
  manual names concrete mutual-reception pairs in its worked chart, so the derived
  rule can now be **validated against source examples** rather than only derived.
- the dignity discrepancy surfaced by the audit was resolved on 2026-07-12 by
  direct inspection of the Church of Light table: Mercury's Astrodyne
  exaltation is Aquarius 15, agreeing with the manual's worked calculation.
  The earlier Virgo reading was a conventional-Western transcription error.
  The same inspection corrected several Venus, Jupiter, and Neptune entries;
  see the natal source capture, Section 5.
- three full worked parity charts with captured birth data (Trump, Gandhi,
  Walters) were also supplied; see
  `wiki/05_research/astrodynes/astrodynes_parity_oracle_charts_2026-07-06.md`.
  They give input-captured end-to-end oracles (secondary/software source) whose
  six-way power checksums pass, but none tests the Mercury dignity above.

---

## 4. Admission Judgment

### 4.1 What can now be admitted

The following can be admitted as research truth:

- Hermetic Astrodynes/Cosmodynes are a distinct, supportable doctrine family.
- They are not interchangeable with Garcia-style harmograms.
- Moira now has enough primary-source material to define the computational
  surface of the subsystem in broad executable terms.
- The manual is sufficient to move the topic out of "missing primary source"
  status and into "implementation/transcription" status.

### 4.2 What cannot yet be admitted

The following must remain deferred:

- parity claims against Church of Light or Hermetic astrology software/manuals
  before the remaining tables are transcribed and tested
- any claim that every numeric table entry has been captured from source before
  that transcription is complete

Reason:
- the governing method is now present, but some referenced tables still need
  exact transcription/confirmation before a code implementation can be called
  source-complete

---

## 5. Recommended Repository Position

Recommended Moira position after this review:

- treat natal Astrodynes/Cosmodynes as implementation-unblocked for SCP Phase 1
- do not approximate any still-untranscribed table entries
- enter a source-transcription phase before engine coding
- require validation against manual examples before public admission of parity

---

## 6. Immediate Next Requirement

- use the transcribed natal source packet in
  `wiki/05_research/astrodynes/astrodynes_natal_source_capture_2026-04-09.md`
  to define the Phase 1 natal policy surface
- obtain one or more authoritative worked examples for validation

Additional supporting sources still useful:

- Brotherhood of Light Course 16 (`Stellar Healing`)
- the 1946 `The Rising Star` sequence

Minimum acceptance bar for implementation:

- exact table transcription
- executable formulas matching the manual
- enough worked examples to reproduce authoritative totals

---

## 7. Verification Notes

Reviewed directly:
- extracted text from both supplied PDFs using the project `.venv`
- extracted text from `Astrodyne-Manual.pdf` using the project `.venv`
- existing harmograms code and research notes
- existing roadmap deferral entry

Not performed:
- this historical assessment predates full-chart end-to-end parity validation;
  the later executable three-chart corpus is documented in
  `astrodynes_three_chart_parity_validation_2026-07-12.md`
