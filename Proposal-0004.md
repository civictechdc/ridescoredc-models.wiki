# Proposal 0004 — User-adjustable parameters

| | |
|---|---|
| **Status** | Draft — for team review |
| **Author** | Fabian Kloosterman |
| **Date** | 2026-08-07 |
| **Repository** | ridescoredc-models and ridescoredc-website |
| **Decides** | how a value that depends on user input is declared, computed and served |
| **Depends on** | [[0002\|Proposal-0002]] (the description grammar this extends), [[0003\|Proposal-0003]] (the presentation grammar this extends) |

---

## 1. Summary

Two things are declared rather than coded. A **recipe** states how a stored score
is combined from its components, in the dataset description, so the weights are
written once beside the explanation of what the number means. A **formula** states
how a value is recomputed from those components using numbers the user supplies,
in the presentation, so the browser can draw the right controls. A formula is
either **live** — its parameters ride with every tile request, so the map recolours
as a slider moves — or **invoked** — it runs once and returns a result set attached
to shapes already drawn. Both emit from one declaration, and the emitted SQL is
tested against an independent evaluation of the same declaration in Python.

## 2. Context

This is not a new feature. The live map already has seven sliders that re-weight
a score, served by a SQL function called `update_score`, and the seven parameters
map one for one onto seven score columns.

What exists today:

- **Two `update_score` functions in the deployed database, and they differ.** The
  same drift as the pipeline drift in [[0001|Proposal-0001]]
  §2, one layer up.
- **Three defects in the deployed function.** No `COALESCE` on parameters, so one
  missing weight nulls every score and the map goes grey with no error. No
  `COALESCE` on columns, so one null column nulls that segment. No guard on
  all-zero weights, which raises a division-by-zero.
- **The weights exist in three places** — the SQL function, the frontend's slider
  list, and the model that computed the components — with nothing tying them
  together.

## 3. Problem

- **A user-adjustable value cannot be a stored column**, because it differs per
  user, so something has to describe how to produce it.
- **The same combination is expressed twice** — once in the pipeline that stores
  the published score, once in SQL that recomputes it per request — and the two
  drift, silently, because nothing compares them.
- **The frontend cannot know what controls to draw** without being told the
  parameters, their ranges and their defaults, so today it hardcodes them.
- **An expensive computation has no home.** Reachability answers a question about
  one origin the user picked; joining a matrix on every tile request is the same
  work done thousands of times for one answer.

## 4. Proposal

### 4.1 Two declarations, not one

They look alike and are not the same thing.

| | **Recipe** | **Formula** |
|---|---|---|
| Declared in | the dataset description ([[0002\|Proposal-0002]] A.6) | the presentation ([[0003\|Proposal-0003]] A.5) |
| Evaluated | when the pipeline runs | per request |
| Produces | a stored column | a value that exists only for one user |
| Answers | what the published score is | what the score would be if you weighted it your way |

A recipe is what makes the published RideScore reproducible from its components.
A formula is what makes the sliders work. Keeping them separate is what stops
"the score" from meaning two things.

### 4.2 The recipe

```yaml
columns:
  - name: ridescore
    type: float32
    description: The published combined score, 0–100.
    recipe:
      op: weighted_sum
      missing: drop_and_renormalise
      range: [0, 100]
      terms:
        speed_limit_score: 0.4
        lane_count_score: 0.3
        facility_score: 0.3
```

The stage evaluates the recipe and stores the result as an ordinary column, so
nothing downstream treats it specially. `missing: drop_and_renormalise` states
the rule the model already follows — a street is scored on what is known about
it, and a component nobody knows is dropped with the rest renormalised rather
than counted as zero.

Weights summing to 1 is checked when the description is validated.

### 4.3 The formula

```yaml
layers:
  - id: ridescore_v1
    dataset: ridescore_v1_scores
    column: ridescore
    formula:
      op: weighted_sum
      mode: live
      missing: drop_and_renormalise
      terms:
        speed_limit_score:
          label: Traffic speed
          describes: Posted speed limit on the street.
          range: [0, 4]
          default: 0
        facility_score:
          label: Bike facility
          describes: Whether there is a lane, a path, or nothing.
          range: [0, 4]
          default: 0
```

A layer with no `formula` draws its stored column, which is every layer in 0003.

**`describes` is required on every parameter.** It is what lets the public "how
the score is calculated" page render from the manifest rather than being
transcribed by hand and going stale.

### 4.4 `live` and `invoked`

The difference is **what the parameters belong to**, and it decides where the
computation runs.

| | `live` | `invoked` |
|---|---|---|
| Parameters belong to | the layer | a job |
| There is | one layer, always present | a job returning a result |
| Changing a parameter | re-renders that layer | runs the job again |
| Served by | a tile function; parameters ride with the tile URL | a query endpoint; the result joins to shapes already drawn |
| Example | a score with seven weights | reachability: pick a block, get travel times |

This is not about whether there is a Run button — a `live` layer can have one.
It is about whether a parameter is part of a layer's identity or an argument to a
job.

**Invoking a formula changes what an existing layer shows; it does not add a
layer.** The alternative fills the map with near-identical entries and turns "go
back" into a removal problem. This is the one place the design deliberately
differs from TerriaJS, whose parameters produce a new catalogue item.

### 4.5 One declaration, three emissions

A formula's declaration is emitted three ways, and none of them is hand-written:

| Emission | Used by | Purpose |
|---|---|---|
| SQL | the tile function or query endpoint | serving |
| Python | the test suite | an independent evaluation to compare against |
| a map style expression | the browser, where the data is small enough | recolouring with no request at all |

**The SQL and the Python are compared against each other over real data on a real
PostGIS.** Two implementations of one formula is the situation that produced two
`update_score` functions; the difference here is that both are generated from one
declaration and a test fails when they disagree.

The three defects in §2 are fixed by construction — the emitter coalesces
parameters and columns and guards the zero denominator — and each gets a fixture
so it stays fixed.

### 4.6 Registries

`weighted_sum` is one operation. Adding another means adding one implementation
with its three emissions and its conformance test, rather than editing a reader,
an emitter and a test harness. The frontend's capability list
([[0003|Proposal-0003]] §4.4) gains the operations it can
evaluate in the browser and the controls it can draw.

Recipes and formulas keep separate registries, because an operation that can be
evaluated once over a whole dataset is not necessarily one that can be evaluated
inside a tile request.

## 5. What this changes, by role

| Role | Today | Under this proposal |
|---|---|---|
| model author | the blend lives in Python; the sliders live in SQL somebody else wrote | declares the recipe once, beside what the score means |
| frontend developer | hardcodes seven sliders and their ranges | reads parameters from the manifest |
| whoever debugs a grey map | checks that all seven weights are being sent | the emitter coalesces; the failure cannot happen |
| reviewer | compares Python and SQL by eye | reads one declaration; a test compares the emissions |

## 6. Alternatives considered

| Option | Cost | Why the proposal chooses otherwise |
|---|---|---|
| hand-written SQL per score, as today | two implementations of one formula, drifting | one declaration, emitted |
| every invocation adds a layer, as TerriaJS does | near-identical entries accumulate; "go back" becomes a removal problem | invoking sets a layer's state |
| everything `live` | reachability would join a matrix on every tile for an answer that changes only when the user picks a new origin | cost decides delivery |
| everything computed in the browser | it only works while the data fits, which is true of the road network and not of a reachability matrix | browser evaluation is a third emission, used where it fits |
| load-time transforms in the declaration | a second place computation lives, needing ordering and cycle checks | the pipeline computes; the declaration states the combination |

## 7. Scope and sequencing

| | Piece | Unblocks | Notes |
|---|---|---|---|
| V1 | the recipe node, and its evaluation in the stage | the published score reproducible from its components | extends [[0002\|Proposal-0002]] A.6 |
| V2 | the formula node, and the parameters in the manifest | the frontend drawing controls it was told about | extends [[0003\|Proposal-0003]] A.5 |
| V3 | `weighted_sum` emitted as SQL and Python, with the conformance test | live re-weighting, correct by test rather than by inspection | carries the three fixtures of §2 |
| V4 | `invoked` formulas and query endpoints | selection-driven layers | needs the measurement below |
| V5 | the map style expression emission | recolouring with no request | only where the data fits |

## 8. Open questions

| | Question | Options | Who decides |
|---|---|---|---|
| 1 | How many rows an all-pairs reachability matrix has | — | **measure before V4.** It decides the load path and confirms `invoked` is required rather than merely preferred |
| 2 | Whether the browser emission (V5) replaces the tile function for the road network or sits alongside it | replace, so the tile function stops existing / keep both, choosing per layer | the team, once V3 exists to compare against |
| 3 | Whether a recipe's weights may be changed without re-running the pipeline | no — a changed weight is a new package *(proposed)* / yes, re-evaluated at load | the team |

## 9. How to comment

Posted on both repository wikis. Comment on either.

Feedback that would change the design: §4.1 (recipe and formula as separate
things), §4.4 (`live` versus `invoked`, and invoking setting a layer's state),
§4.5 (three emissions from one declaration, and how they are held together).

Implementation detail, settled unless someone objects: field names, the initial
operation set, which emission is written first.
