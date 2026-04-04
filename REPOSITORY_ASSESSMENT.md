<!-- Generated from wiki/00_foundations/REPOSITORY_ASSESSMENT.md by scripts/sync_git_wiki.py. Do not edit directly. -->

# Repository Assessment

## Purpose

This document applies the
[`00_SUBSYSTEM_CONSTITUTIONALIZATION_PROCESS.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/00_SUBSYSTEM_CONSTITUTIONALIZATION_PROCESS.md)
doctrine across the current Moira repository and identifies which subsystems
would benefit most from constitutionalization next.

This is not a popularity ranking and not a file-size ranking.

It is a scan for:

- real computational cores
- existing doctrine hidden in code
- meaningful result vessels and service surfaces
- enough subsystem coherence that the constitutional process can apply cleanly
- enough maturity that the next phase can be justified without phase-skipping

**Last updated**: 2026-04-03 (dispositorship Phase 12 closed inside dignities.py)

---

## 1. Scan Doctrine

constitutional process applies most strongly to subsystems that already exhibit most of these:

- a real authoritative engine
- non-trivial doctrine or scoring logic
- result vessels or service objects
- helper growth around a coherent domain
- existing test surface
- some public usage or package exposure

constitutional process applies less strongly to files that are primarily:

- pure math primitives
- thin wrappers over another engine
- catalog/data access modules
- auxiliary search helpers that belong to a larger engine

Those files may still be hardened, but usually as part of a larger subsystem
rather than as independent constitutional targets.

---

## 2. Already Constitutionalized or Close

These subsystems already have explicit backend constitutions or are operating
close to that standard.

### Fully constitutionalized

- [`aspects.py`](https://github.com/TheDaniel166/moira/blob/main/moira/aspects.py)
  Documented by [`ASPECT_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/ASPECT_BACKEND_STANDARD.md)
- [`houses.py`](https://github.com/TheDaniel166/moira/blob/main/moira/houses.py)
  Documented by [`HOUSES_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/HOUSES_BACKEND_STANDARD.md)
- [`parans.py`](https://github.com/TheDaniel166/moira/blob/main/moira/parans.py)
  Documented by [`PARANS_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/PARANS_BACKEND_STANDARD.md)
- [`dignities.py`](https://github.com/TheDaniel166/moira/blob/main/moira/dignities.py)
  Documented by [`DIGNITIES_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/DIGNITIES_BACKEND_STANDARD.md)
  and [`DISPOSITORSHIP_BACKEND_STANDARD.md`](DISPOSITORSHIP_BACKEND_STANDARD.md).
  The dignity engine now also owns a fully constitutionalized dispositorship
  subsystem through all twelve phases, with a curated public surface exposed
  from `moira.dignities`.
- [`lots.py`](https://github.com/TheDaniel166/moira/blob/main/moira/lots.py)
  Documented by [`LOTS_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/LOTS_BACKEND_STANDARD.md)
- [`patterns.py`](https://github.com/TheDaniel166/moira/blob/main/moira/patterns.py)
  Documented by [`PATTERNS_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/PATTERNS_BACKEND_STANDARD.md)
- [`transits.py`](https://github.com/TheDaniel166/moira/blob/main/moira/transits.py)
  Documented by [`TRANSITS_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/TRANSITS_BACKEND_STANDARD.md)
- [`progressions.py`](https://github.com/TheDaniel166/moira/blob/main/moira/progressions.py)
  Documented by [`PROGRESSIONS_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/PROGRESSIONS_BACKEND_STANDARD.md)
- [`synastry.py`](https://github.com/TheDaniel166/moira/blob/main/moira/synastry.py)
  Documented by [`SYNASTRY_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/SYNASTRY_BACKEND_STANDARD.md)
- unified-star subsystem centered on [`fixed_stars.py`](https://github.com/TheDaniel166/moira/blob/main/moira/fixed_stars.py) and [`stars.py`](https://github.com/TheDaniel166/moira/blob/main/moira/stars.py)
  Documented by [`STARS_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/STARS_BACKEND_STANDARD.md)
- [`sothic.py`](https://github.com/TheDaniel166/moira/blob/main/moira/sothic.py)
  Documented by [`SOTHIC_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/SOTHIC_BACKEND_STANDARD.md)
- [`eclipse.py`](https://github.com/TheDaniel166/moira/blob/main/moira/eclipse.py)
  Documented by [`ECLIPSE_MODEL_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/ECLIPSE_MODEL_STANDARD.md)
- [`variable_stars.py`](https://github.com/TheDaniel166/moira/blob/main/moira/variable_stars.py)
  Documented by [`VARIABLE_STARS_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/VARIABLE_STARS_BACKEND_STANDARD.md).
  All twelve constitutional phases complete. Added: `VarStarPolicy`, `StarPhaseState`,
  `StarConditionProfile`, `CatalogProfile`, `StarStatePair`, and
  `validate_variable_star_catalog()`. 97 tests passing.
- timing doctrine cluster: [`timelords.py`](https://github.com/TheDaniel166/moira/blob/main/moira/timelords.py) and [`dasha.py`](https://github.com/TheDaniel166/moira/blob/main/moira/dasha.py)
  Documented by [`TIMELORDS_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/TIMELORDS_BACKEND_STANDARD.md)
  and [`DASHA_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/DASHA_BACKEND_STANDARD.md).
  All twelve constitutional phases complete. Phase 12 (Public API Curation) added curated
  `__all__` lists to both modules (35 names in `timelords.py`, 23 in `dasha.py`)
  and expanded the `moira` package surface to expose the full constitutional
  surface of the timing cluster (58 names total).

### Self-constitutionalized (architecture freeze + validation codex in module)

- [`chart_shape.py`](https://github.com/TheDaniel166/moira/blob/main/moira/chart_shape.py)
  Contains a full architecture-freeze declaration, frozen threshold constants,
  detection-order rationale, handle-in-gap doctrine, and a validation codex in
  the module docstring. Has curated `__all__` and a public API test.

- [`void_of_course.py`](https://github.com/TheDaniel166/moira/blob/main/moira/void_of_course.py)
  Contains a full architecture-freeze declaration covering frozen scan/bisection
  constants, traditional and modern body set doctrine, eight-target aspect
  doctrine, crossing-detection formula with guard rationale, and VOC start
  determination doctrine. Includes a twelve-rule validation codex and curated
  `__all__`.

- [`multiple_stars.py`](https://github.com/TheDaniel166/moira/blob/main/moira/multiple_stars.py)
  Contains a full architecture-freeze declaration covering system-type dispatch
  doctrine (VISUAL/WIDE/SPECTROSCOPIC/OPTICAL), Kepler solver constants,
  Thiele-Innes projection doctrine, Dawes resolvability formula, and combined
  magnitude formula. Includes an eleven-rule validation codex and curated
  `__all__`.

---

## 3. Highest-Value Next Constitutional Targets

The timing doctrine cluster (`timelords.py`, `dasha.py`) and `variable_stars.py`
have all been fully constitutionalized. See §2 (Fully constitutionalized) and the
recommendation order update in §6.

There are no remaining medium-value constitutional candidates. `gaia.py` was assessed and
closed at Phase 12 — it is a pure data-access Oracle with Phases 1–3 already
present (thorough module docstring, RITE/MACHINE_CONTRACT on both dataclasses,
derived properties). Full constitutional treatment (Phases 4–11) was determined to be
unwarranted: no behavioral policy, no classical condition scoring, no relational
or network interpretation layer. Phase 12 (`__all__`) was the sole gap and has
been added.

---

## 4. Medium-Value Constitutional Targets

### 4.1 Gaia — Closed

- [`gaia.py`](https://github.com/TheDaniel166/moira/blob/main/moira/gaia.py)

Assessed 2026-03-23. Phases 1–3 already present. Full constitutional treatment not warranted (pure
data-access Oracle, no condition scoring or network interpretation layer).
Phase 12 (`__all__`) added — subsystem is now complete.

---

## 5. Files Better Treated as Supporting Modules, Not Primary Constitutional Targets

These files matter, but usually as dependencies inside a larger subsystem
constitution rather than as standalone constitutional programs.

### Mathematical / astronomical primitives

- [`coordinates.py`](https://github.com/TheDaniel166/moira/blob/main/moira/coordinates.py)
- [`julian.py`](https://github.com/TheDaniel166/moira/blob/main/moira/julian.py)
- [`obliquity.py`](https://github.com/TheDaniel166/moira/blob/main/moira/obliquity.py)
- [`precession.py`](https://github.com/TheDaniel166/moira/blob/main/moira/precession.py)
- [`nutation_2000a.py`](https://github.com/TheDaniel166/moira/blob/main/moira/nutation_2000a.py)
- [`corrections.py`](https://github.com/TheDaniel166/moira/blob/main/moira/corrections.py)

### Helper modules that belong to a parent subsystem constitution

- [`eclipse_geometry.py`](https://github.com/TheDaniel166/moira/blob/main/moira/eclipse_geometry.py)
- [`eclipse_search.py`](https://github.com/TheDaniel166/moira/blob/main/moira/eclipse_search.py)
- [`eclipse_contacts.py`](https://github.com/TheDaniel166/moira/blob/main/moira/eclipse_contacts.py)
- [`eclipse_canon.py`](https://github.com/TheDaniel166/moira/blob/main/moira/eclipse_canon.py)
- [`phase.py`](https://github.com/TheDaniel166/moira/blob/main/moira/phase.py)
- [`spk_reader.py`](https://github.com/TheDaniel166/moira/blob/main/moira/spk_reader.py)
- [`fixed_star_groups.py`](https://github.com/TheDaniel166/moira/blob/main/moira/fixed_star_groups.py)

### Catalog / data surfaces

- [`asteroids.py`](https://github.com/TheDaniel166/moira/blob/main/moira/asteroids.py)
- [`classical_asteroids.py`](https://github.com/TheDaniel166/moira/blob/main/moira/classical_asteroids.py)
- [`main_belt.py`](https://github.com/TheDaniel166/moira/blob/main/moira/main_belt.py)
- [`centaurs.py`](https://github.com/TheDaniel166/moira/blob/main/moira/centaurs.py)
- [`tno.py`](https://github.com/TheDaniel166/moira/blob/main/moira/tno.py)
- [`behenian_stars.py`](https://github.com/TheDaniel166/moira/blob/main/moira/behenian_stars.py)
- [`royal_stars.py`](https://github.com/TheDaniel166/moira/blob/main/moira/royal_stars.py)
- [`varga.py`](https://github.com/TheDaniel166/moira/blob/main/moira/varga.py) *(until wired + tested)*

---

## 6. Repo-Wide Recommendation Order

If the goal is to continue constitutionalizing Moira in dependency-respecting
order, the best next sequence is:

There are no remaining constitutional targets at this time. All identified subsystems have
been constitutionalized or assessed and closed.

Rationale for changes from the previous scan:

- `progressions.py` is now fully constitutionalized and documented by
  [`PROGRESSIONS_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/PROGRESSIONS_BACKEND_STANDARD.md)
- `synastry.py` is now fully constitutionalized and documented by
  [`SYNASTRY_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/SYNASTRY_BACKEND_STANDARD.md)
- the unified-star subsystem centered on `fixed_stars.py` and `stars.py` is now
  fully constitutionalized and documented by
  [`STARS_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/STARS_BACKEND_STANDARD.md)
- `sothic.py` is now fully constitutionalized and documented by
  [`SOTHIC_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/SOTHIC_BACKEND_STANDARD.md)
- `eclipse.py` is now constitutionalized and removed from the pending list
- the timing doctrine cluster (`timelords.py` and `dasha.py`) is now fully
  constitutionalized through all twelve constitutional phases, documented by
  [`TIMELORDS_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/TIMELORDS_BACKEND_STANDARD.md)
  and [`DASHA_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/DASHA_BACKEND_STANDARD.md);
  Phase 12 added curated `__all__` lists and expanded the `moira` package
  surface to expose 58 constitutional names from the timing cluster
- `gaia.py` was assessed 2026-03-23: Phases 1–3 already present; full constitutional process not
  warranted; Phase 12 (`__all__`) was the only gap and has been added — closed
- `variable_stars.py` is now fully constitutionalized through all twelve constitutional process
  phases, documented by
  [`VARIABLE_STARS_BACKEND_STANDARD.md`](https://github.com/TheDaniel166/moira/blob/main/moira/docs/VARIABLE_STARS_BACKEND_STANDARD.md)
- the only remaining medium-value candidate is `gaia.py`

---

## 7. Practical Rule for Future Scans

When evaluating a file or subsystem for constitutional candidacy, ask:

1. Is there a real authoritative computational core?
2. Is there hidden truth that later users would otherwise need to reconstruct?
3. Is there already enough subsystem coherence that preserved truth, typed
   classification, and inspectability would be meaningful?
4. Is the next phase justified by existing lower-phase reality?
5. Is this a subsystem, or only a helper inside a larger subsystem?

If the answer to 1-4 is yes, and 5 indicates a real subsystem, it is a good constitutional process
candidate.

If 5 indicates a helper or primitive, it should usually be constitutionalized
through its parent subsystem instead.
