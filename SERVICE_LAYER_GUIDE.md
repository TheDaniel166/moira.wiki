# The Moira Service Layer: Absolute Architectural Manifesto

## 1. The Sovereignty of the Facade (Orchestration Pattern)
The **Moira Service Layer** is not merely a collection of helper functions; it is a **Sovereign Orchestration Layer**. The `Moira` class serves as the **High Priestess and Dependency Injection (DI) Container**, binding a persistent `SpkReader` (JPL DE441) to a vast pantheon of computational sub-engines.

### 1.1 The Lifecycle of a Service Call
When a service method (e.g., `m.conjunctions()`) is invoked, the facade executes the following **Liturgy of Transformation**:
1.  **Temporal Reconciliation**: Datetime objects are instantly converted to Julian Days (JD UT) via the `julian.py` substrate.
2.  **Subsystem Delegation**: The call is routed to its sovereign module (e.g., `phenomena.py`, `dasha.py`) while passing the `Moira` instance's own `_reader` to ensure I/O consistency.
3.  **Truth Extraction**: The subsystem derives truth from the raw SPK state vectors.
4.  **Vessel Manifestation**: The result is decanted into a typed, `slots`-optimized vessel and returned to the caller. Most result records are immutable, but the root `moira.Chart` vessel remains mutable by design in the current package surface.

---

## 2. The Trinity of Service Pylons (Deep Implementation)

### 2.1 The Phenomena Pylon: Search & Refinement
*Governance: `moira/phenomena.py`, `moira/eclipse.py`, `moira/stations.py`*

The Phenomena services identify discrete celestial milestones using a **Two-Phase Discovery Archetype**:

*   **Phase I: Localization (Geometric Walk)**: The service performs a coarse-grained scan (e.g., 3-day steps for conjunctions, 1-day for Moon phases) using **Geometric Positions** (raw SPK centers). This minimizes computational overhead by bypassing the expensive **Apparent Pipeline** during the search.
*   **Phase II: Refinement (Apparent Bisection)**: Once a crossing or extremum is localized, the service executes a high-precision **Bisection** or **Golden-Section Search**. During this refinement, the service activates the full **Light Box Pipeline**:
    *   **Light-Time Correction**: Accounting for the photon's journey from the body to Earth.
    *   **Aberration**: Adjusting for Earth's orbital velocity.
    *   **Nutation & Precession**: Aligning the position with the **True Equinox of Date**.

**Algorithm: The Continued Fraction Solver**  
In the `resonance()` service, the engine utilizes a **Continued Fraction Approximation** to derive harmonic ratios (e.g., the 8:13 Rose of Venus). This allows the service to mathematically identify the "Heartbeat of the Sphere" from raw orbital periods, rather than relying on look-up tables.

### 2.2 The Temporal Pylon: Hierarchical Solvers
*Governance: `moira/dasha.py`, `moira/timelords.py`*

Unlike the searcher-based Phenomena services, the Temporal services are **Recursive Solvers** that divide the 120-year **Vimshottari Cycle** into nested hierarchies.

*   **Recursive Nesting**: The `vimshottari` service can generate up to five levels of sub-periods (Mahadasha → Prana). Each level is calculated as a fraction of its parent's span, maintained with sub-microsecond precision in the Julian Day substrate.
*   **Doctrinal Policies**: Users can inject a `VimshottariComputationPolicy` to toggle between **Julian (365.25)** and **Vedic Savana (360)** year lengths, ensuring that the service-layer results can align with any astrological tradition.

### 2.3 The Relational Pylon: Cross-Chart Mapping
*Governance: `moira/synastry.py`, `moira/aspects.py`*

The Relational services orchestrate truth between two or more discrete state snapshots.

*   **The Bi-Wheel Mapping**: `synastry_aspects()` and `house_overlay()` act as spatial mappers, projecting the planetary vectors of one `Chart` into the ecliptic or house-coordinate frame of another.
*   **The Composite Resolver**: Generates a virtual "Midpoint Chart" by computing the spatial midpoints of corresponding vectors between two participants, then re-resolving the resulting longitude into a new, synthetic `Chart` vessel.

---

## 3. The Vessels of Truth (Schema Rigidness)

Every service output is governed by the **Law of the Record**. Results must be decanted into strictly-typed vessels defined in the `moira/` sub-modules. Most doctrinal and policy records are immutable; the root `moira.Chart` vessel is a mutable snapshot that callers are expected to treat as read-only after construction.

*   **`Chart`**: The fundamental positional snapshot containing the `planets` and `nodes` dicts. It is the primary currency of the service layer.
*   **`PhenomenonEvent`**: Standardizes diverse events (Conjunction, Eclipse, Station) into a common unit containing `body`, `phenomenon`, `jd_ut`, and `value`.
*   **`DashaPeriod`**: A hierarchical vessel that supports nested children in the `sub` list, allowing for deep chronological scansion of a native's life.

---

## 4. Operation & Performance Liturgy

### 4.1 Memory & I/O
The Moira service layer utilizes **Memory-Mapped DAF/BSP file handling** via the `SpkReader`. This ensures that even high-cadence searches (scanning decades of conjunctions) consume minimal RAM, as the engine only reads the specific state-vector offsets required for the current calculation.

### 4.2 Thread Safety and Shared Reader State
The computational methods are designed to be deterministic transformations of inputs into results, but the facade is not literally stateless. `Moira` binds a `SpkReader` on construction, and `spk_reader.py` also exposes a module-level singleton guarded by an `RLock`. In practice the package operates with shared reader state and pure read-only kernel access.

---

## 5. The Extensibility Ritual
To manifest a new service within the Moira sanctuary, the practitioner must follow the **Canon of Extension**:
1.  **Define the Vessel**: Create a `dataclass(slots=True)` in the new module to house the results.
2.  **Implement the Solver**: Utilize the `Moira` facade's positional primitives (e.g., `m.chart()`, `m.planet_at()`).
3.  **Handle the Boundary**: Ensure that all low-level math (Nutation, Aberration) is delegated to the engine modules, while the service focuses purely on **Orchestration and Result Assembly**.

---
*Liturgy Version: 1.2 (Absolute Deep Architecture Revision)*  
*Custodian: Sophia, High Architect of the Moira Engine*

