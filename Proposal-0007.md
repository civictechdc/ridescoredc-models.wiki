# Proposal 0007 — The base bike road network

| | |
|---|---|
| **Status** | Draft — for team review |
| **Author** | Fabian Kloosterman |
| **Date** | 2026-08-13 |
| **Repository** | ridescoredc-models |
| **Proposes** | where the OSM-based base bike road network is computed, and how it is shared between models |
| **Depends on** | [[0001\|Proposal-0001]] — stages, datasets and data packages |
| **Related** | [[0002\|Proposal-0002]] describes the datasets this produces. PR [#8](https://github.com/civictechdc/ridescoredc-models/pull/8) (to be closed) |

---

## 1. Summary

Ride Score DC computes **one base bike road network** from OpenStreetMap, as a
geography stage in its own pipeline (0001 §A.3). Every safety model — BNA's level
of traffic stress and connectivity, `ridescore_v1`, and any model added later —
reads that network as a dataset rather than building its own.

The computation is not written from scratch: it exists in `bikescore-bna`. But that
library implements the BNA methodology, and a road network is not part of any scoring
method — it is what every method needs before it starts. This proposes extracting the
network construction into a **method-agnostic library** that both projects build on,
and consuming BNA's stress and connectivity from `bikescore-bna` unchanged, as one
model among several.

## 2. Context

The notebook, and PR [#8](https://github.com/civictechdc/ridescoredc-models/pull/8)
which ported it, score **DDOT roadway blocks** — the city's own street centrelines,
carrying posted speed limits, lane counts and bike-lane fields. PR #8 will not be
merged; the network it scores is not the network we are adopting, so nothing it
produced is a useful baseline for comparison.

`bikescore-bna` is a database-free Python reimplementation of the PeopleForBikes
Bicycle Network Analysis. It builds a segmented, attributed bike network from an
OSM extract and scores it for stress and connectivity. Its stages are ordinary
functions behind thin orchestration wrappers, so its computation can be called
without adopting its pipeline.

## 3. Problem

- **Every model needs the same street network, and none of them should own it.**
  Left alone, each model builds its own geometry, and two scores on the same street
  cannot be compared or shown together.
- **DDOT blocks are not a bike network.** They are the city's road inventory. They
  carry no topology, so nothing that requires routing — reachability, connectivity,
  low-stress islands — can be computed on them at all.
- **The network is not part of a scoring method, but it lives inside one.**
  `bikescore-bna` implements the BNA methodology and lets you customise within that
  frame (Appendix A.3). A segmented, attributed network is what *any* bike-safety
  method needs before it begins — it is the substrate, not the method. Ride Score
  intends to run models that are not BNA models over that network, and those have no
  home in a package defined by BNA's framework.
- **A shared network constrains the models that read it.** The OSM tags loaded and
  the attributes derived are fixed for every model at once, so "add a model" and
  "change the network" are not independent acts.

## 4. Proposal

### 4.1 The network is a Ride Score geography stage

`ridescore.geography.road_network` reads the OSM extract and the analysis boundary
from a snapshot and writes three datasets (Appendix A.1): **`road_segment`**, the
segmented, attributed network; **`road_node`**, its topology; and **`osm_poi`**, the
places people travel to. It is an ordinary compute stage under 0001 §A.5, so it is
ordered, checked, cached and recorded like any other.

`osm_poi` is written here because destinations are extracted in the same pass over
the OSM file that builds the network. Emitting it costs nothing and saves every
downstream model a second parse.

**It does not follow that the network must know what a destination is.** The OSM pass
needs only a filter — which features are worth keeping — and it already records each
kept feature's tags. So `osm_poi` holds every node or closed area carrying one of a
declared set of place-like tag keys (declared by the models that want them, §4.4),
with its geometry and its tags, and **which of
those places counts as a school, a park or a supermarket is decided by the model that
cares**, from the tags, downstream.

This keeps a model's vocabulary out of the network entirely (Appendix A.6), makes
`osm_poi` a general dataset rather than one model's worklist, and means changing what
counts as a destination costs a model re-run rather than another pass over the OSM
extract.

### 4.2 The computation comes from a method-agnostic library

The OSM pass, segmentation and the boundary work — together with the machinery for
deriving attributes, which §4.4 runs as a separate stage rather than as part of
building the network — are extracted from `bikescore-bna` into a library whose
job is *building a bike network from OSM*, and which takes no position on how that
network should be judged. `bikescore-bna` depends on it and applies the BNA
methodology on top; Ride Score depends on it and applies whichever methods it wants,
BNA's among them.

Attribute derivation travels with it as a *capability*, not as a step the network
performs: the registry, the ordering and the imputation tail are machinery, and are
reusable by anyone. **The vocabulary does not travel with them.** Upstream today the
attributes exist because the stress rules reference them — the rules' catalog names
the fields, the attributes produce them, the attributes declare the tags, and the OSM
pass loads what they declared. That demand runs from the scorer to the parser, and a
network library shipping the far end of it would be a BNA library under a neutral
name. So the attribute document stays with `bikescore-bna`, beside the rules that want
it; the library ships no vocabulary.

The exception is what the network needs to *be* a network rather than to be judged:
whether a way can be travelled in both directions, and how long a segment is. Those
are traversal, every consumer needs them, and they stay. **The network derives what
you need to traverse it and nothing you need to score it** — which does mean the
library alone yields segments, topology and the source's tags, and a newcomer brings
or copies a vocabulary rather than finding one included.

Two requirements fall on that library from 0001 rather than from taste. Its
configuration must **serialise**, because our provenance records the values a run
actually used rather than a pointer to where they live (0001 §A.7). And what crosses
its edges should be **data rather than types** wherever a type is not doing real work
— a filter expressed as tag keys, results returned as a table — because every shared
class is a version the two sides have to agree on (A.6).

This is a gain for `bikescore-bna` too. Everything it keeps is then BNA — the
vocabulary, the rules, the destinations, the method — and the substrate it merely
needed is somebody else's problem, maintained by two consumers instead of one.

### 4.3 Stress and connectivity are consumed as they are, and optionally

Ride Score wants BNA's level of traffic stress and BNA's connectivity — that is, it
adopts BNA's correctness criterion for those computations deliberately. There is
therefore nothing to divide: they stay in `bikescore-bna` and are called as a
library. **The split follows the disagreement, and there is no disagreement here.**

**The dependency is not a chain.** Ride Score depends on the network library
*directly*, and on `bikescore-bna` only for the model that wants BNA's answers — an
optional dependency, imported by that model and nothing else. The network must not
arrive through the scorer; if it did, §4.2 would have bought nothing.

So dropping BNA scoring costs one model directory and one optional dependency. What
comes with that decision is BNA's attribute vocabulary, which ships beside its rules
(§4.2) — so a Ride Score that keeps the network and drops the scorer writes an
attribute document of its own. That is §4.4 behaving as intended rather than a
surprise.

### 4.4 An attribute set is a dataset, not a column set

A model is a stage that reads `road_segment` and writes its own scores. BNA's model
declares the extra sources it needs — census blocks, employment, its own
destinations — alongside the network, as 0001 §A.5 permits.

**The network produces no scoring vocabulary.** It writes geometry, topology and the
source's own tags. It does not decide what a road's functional class is, whether it
has bike infrastructure, or what speed to assume where none is posted — because those
are answers a model needs, in the form that model needs them, and the network has no
opinion worth having about them.

**Deriving them is a stage, and its output is a dataset**, keyed to the segment:

```
  road_segment          geometry, the stable key, topology, the retained OSM tags
  bna_attributes        functional class, bike infrastructure, speed, lanes, park …
  <other>_attributes    a different vocabulary, where a model wants one
```

Two models that agree on a vocabulary read the same dataset, and the pipeline's
ordinary reuse means it is computed once. Two that disagree — one wanting a functional
class promoted the way the reference does, another wanting the source's own classes —
each keep their own, which a single shared column set could not express without the
two of them fighting over a name.

**This is 0001 §A.1 applied one level down.** That proposal already separates scores
from the geometry they describe, so several models can score the same streets while
the shapes are stored once. An attribute set is the same kind of thing: derived,
keyed to the geometry, and not the geometry's business.

**Nothing flows upward.** No model configures the network; no model's arrival changes
`road_segment`; adding one never re-reads the OSM extract. The network's own
configuration is the list of tags it retains — a generous fixed list, since OSM's keys
are unbounded — which it owns and records like any other setting (0001 §A.7).

The same rule already governs places (§4.1): the network keeps what looks like a
place and reports its tags; deciding that a given place is a school is a model's job,
downstream. One principle, applied to both.

### 4.5 Customisation is configuration, until it is not

Five of the six things we might want to change about the network are already
configuration we hold (Appendix A.2): which OSM tags are loaded, how attributes are
classified, the boundary, the segment key, and trail clustering. The sixth — **how
ways are split into segments** — is not exposed, and is the one most likely to matter
for a public map (§8).

Under §4.2 that is not a request to another project. It is our configuration to add
to a shared library, which is exactly what extracting it buys.

### 4.6 Fetching is ours, and so is the pipeline

Ride Score fetches **every** source itself, through its own snapshot, including the
OSM extract. This is not a preference: 0001 §A.5 makes `run.get` the only network
access the library offers, and requires each source to be recorded with its address,
the time and a checksum. `bikescore-bna` acquires into a content-addressed cache
under its own record, so anything it downloaded would be absent from our `run.json`.

The same applies to orchestration. `bikescore-bna` keeps its pipeline and its
command-line interface; we keep ours (0001 §A.4). We import computation and nothing
else — no stage runner, no acquisition, no export.

**The line is not "acquisition versus computation".** It falls between the *act* of
fetching and recording — ours always, because that is what provenance means — and the
geographic reasoning that informs it, which has one right answer and is shared. So
three things travel with §4.2 rather than being written twice: deriving the analysis
boundary from a fetched one, clipping an extract to a boundary, and resolving which
published regions cover a boundary and whether they suffice. Each is already
independent upstream of the code that downloads.

That includes **every boundary option** — filling holes, keeping the largest part,
the convex hull, a box or circle clip, replacing the source geometry outright, and
buffering the network clip without moving the scoring boundary. The last two are how
an analysis area larger than the District is expressed, so they are not incidental.
The only change they need is re-homing: the transforms take a whole upstream
configuration object today, and narrow to a boundary configuration plus an output
projection.

What is genuinely written twice is the downloading and recording itself, which is the
provenance boundary and cannot be shared, and the acquisition of census and
employment data that the BNA model needs (§6, Step 4).

## 5. Pros and cons

### 5.1 The proposed solution

**Pros**

- **One network, many models.** Two scores on a street are comparable because they
  describe the same street.
- **Routing becomes possible.** Connectivity, reachability and low-stress islands
  need topology, which OSM segmentation provides and DDOT blocks do not.
- **Neither project's purpose distorts the other.** Parity stops being ambient and
  becomes a configured stance.
- **We do not maintain a fork.** One tested segmentation implementation serves both.

**Cons**

- **We depend on a library extraction that has not happened yet.** Until it does,
  Ride Score depends on `bikescore-bna` directly.
- **DC-specific attributes are lost.** DDOT publishes posted speed limits; OSM in DC
  largely does not, so most segments get an inferred limit (§6, breaking changes).
- **A shared network couples the models.** Adding a tag for one model rebuilds the
  network for all of them.
- **We reimplement acquisition that already exists.** Owning provenance (§4.6) means
  writing our own fetching for the census and employment data the BNA model needs,
  rather than reusing the upstream acquisition that already downloads it.

### 5.2 Alternative: call `bikescore-bna` directly and never extract

Cheapest, and workable for as long as Ride Score's models are BNA's. It stops being
workable when Ride Score runs a model that is not a BNA model over the network, since
the network then has to be reachable without the method — and when a network change
we want has no reason to interest a package built around BNA. §8 names the change
most likely to reach that point first.

### 5.3 Alternative: copy the segmentation into `ridescore`

Full control immediately, at the cost of forking roughly 1,400 lines of code that is
tested against a reference we would no longer track. Divergence is silent and
one-way.

### 5.4 Alternative: compute the network in `bikescore-bna` and consume its output

Keeps one implementation and needs no extraction, but the network then arrives as a
foreign artefact rather than a dataset our pipeline produced — with no description,
no provenance in our `run.json`, and its shape set by another project's release
schedule.

### 5.5 Alternative: split `bikescore-bna` fully — network, stress, connectivity

Attractive on inspection: connectivity depends on network and stress only through a
data contract, not through code (Appendix A.4). Appendix A.5 costs it in full: five
distributions beneath the orchestration package that already consumes this library,
a configuration object that shatters across all of them, a scenario with no owner,
and — decisively — four packages that could not establish their own correctness,
because the compute stages have no unit tests and correctness is asserted end-to-end
against the reference. The extraction proposed in §4.2 follows the one disagreement
that actually exists.

## 6. Implementation strategy

**Step 1 — the pipeline core.** 0001 Phase 1: the stage decorator, the registry, graph
validation before execution, the executor, the dataset store, `run.json`. Exercised
by synthetic stages; no OSM dependency. Carries forward the snapshot layer from PR #8.

**Step 2 — sources and bundling.** The boundary source and its analysis-boundary
transforms; the OSM extract, with the regions to download derived from the analysis
boundary. `bundle`.

**Step 3 — the network stage.** §4.1, built against `bikescore-bna` directly, with
every call into it confined to one module so §4.2's extraction later changes one file.
Segmentation must be reached without trail clustering, which currently sits inside it
and matches on a functional class the network no longer derives (§4.4, A.5) — so this
step either passes trails through untouched or lifts them out.

**Step 4 — the BNA model.** An attribute stage producing BNA's vocabulary (§4.4),
then stress and connectivity per §4.3. Two things to establish here rather than
assume: that deriving attributes *after* segmentation gives the same answers as
upstream's pre-split derivation, which should hold for row-wise attributes and is
worth a check rather than a shrug; and the census and employment sources, which we
acquire ourselves for the reason in §4.6.

**Step 5 — further models.** `ridescore_v1` re-expressed over an attribute set —
BNA's, or its own where it wants a different vocabulary.

Crash data is deferred; it re-enters as its own source and a stage that attaches
counts to `road_segment`.

**Breaking changes.** Ride Score DC has no users yet, and these are noted for the
record rather than as costs to manage.

- **The network changes entirely** — from DDOT blocks to OSM segments. Every score
  moves, and the segment count changes substantially (§8).
- **Posted speed limits become inferred.** DDOT's `SPEEDLIMIT` is replaced by OSM
  `maxspeed`, which is sparse in DC, so most segments take an imputed value.
- **`route_name` and `pavement_condition` disappear.** They are DDOT fields with no
  OSM equivalent.
- **PR #8 is closed**, and the parquet files it produced are discarded rather than
  kept as a baseline.

## 7. What this changes, by role

| Role | Before | After |
|---|---|---|
| model author | builds or assumes their own geometry | reads `road_segment`, declares the columns they use |
| network maintainer | — | owns one stage, and the configuration of a shared library |
| `bikescore-bna` | holds two correctness criteria | holds one, and configures the other |
| data consumer | scores on DDOT blocks, no topology | scores on a routable network |

## 8. Open questions

- **Where does the rule engine live?** Appendix A.6. It is domain-free and needed by
  both packages after the split, which argues for its own; it has no consumer outside
  them, which argues against.
- **Is BNA's segmentation right for a public map?** It splits at every node shared by
  more than one way, including junctions with footways and service roads. The deployed
  map carries roughly 2,800 DDOT blocks; OSM segmentation over DC will produce
  considerably more and shorter segments. This affects tile size, what a user is
  clicking when they leave feedback, and how stable that anchor is. It is the change
  most likely to require §4.5's sixth axis.
- **What does the network retain, and how wide does that get?** §4.4 has the network
  keep the source's tags rather than a derived vocabulary, which trades a designed
  table for a wider one. At the District's scale — on the order of a hundred thousand
  segments — this is comfortable, especially since tag values repeat heavily and both
  parquet and an arrow-backed frame collapse them. The case to measure is the analysis
  area §4.6 anticipates: extending past the District multiplies the row count several
  times over. Measurable at Step 3, and not worth designing around before then.
- **What shape is the node table?** Parse produces every vertex of every way — of the
  order of a million rows for the District — and almost none of them carry a tag.
  Retaining a wide frame across all of them is waste, so the table is plausibly two:
  the vertices, with position only, and the far smaller set that says something. The
  crossing booleans it carries today are a vocabulary, and belong in an attribute
  stage under §4.4 rather than on the network's own output.
- **How is a stable segment key derived?** The upstream segmentation numbers segments
  sequentially by iteration order, which does not survive a rebuild. 0001 §A.1 and
  0005 §4.4 both require a key that does.
- **Which stress scale?** BNA is 2-level with a low-stress threshold of 1; the current
  map shows 4-level LTS. Both are supported; the choice is a product decision.

## 9. Comments

---

# Appendix

## A.1 What the network stage produces

| Dataset | One row is | Carries |
|---|---|---|
| `road_segment` | one stretch of road between two junctions | geometry, the stable key, topology references, and the retained OSM tags |
| `road_node` | one junction | position, and its retained OSM tags |
| `osm_poi` | one place, as the source recorded it | position, and its retained OSM tags |

None of the three carries a scoring vocabulary: no functional class, no bike
infrastructure, no assumed speed, no destination type. Those are derived by a stage
that reads these and writes an attribute dataset of its own (§4.4), so a model that
wants them computed differently is not arguing with the network about it.

Each gets a description under [[0002\|Proposal-0002]].

## A.2 The customisation map

| What we might change | Where it happens | Needs upstream code? |
|---|---|---|
| which OSM tags are retained | the network's own tag list; the parse call takes the tag set | no |
| how attributes are classified | our own attribute stage, over our own rules (§4.4) | no |
| the boundary, including areas outside DC | boundary transforms, applied before parsing | no |
| the segment key | derived in our stage, after segmentation | no |
| trail clustering | the destination entries that define a path | no |
| **how ways are split into segments** | inside the segmentation function | **yes** |

The first five are configuration because the upstream code was written to be driven
from outside — the tag set is a parameter, and every stage reads a prepared analysis
boundary rather than a fetched one. The sixth is why §4.2 exists.

## A.3 What `bikescore-bna` is

Stated here because §3's argument rests on it, and because it is easy to mistake in
either direction.

**It is not a clone of the reference.** It fixes the reference's defects on purpose
and records each one: its deviations module is headed *"Known **intentional**
deviations"*, and a documented deviation is *"an SQL bug bna-core intentionally
fixes."* Where the attribute code reproduces a defect, it does so in shadow columns
alongside the corrected ones, so a comparison can explain the difference rather than
inherit it. Architectural divergence has its own category, for rows the reference
keeps *"as an artifact of its pipeline ordering."* The one-to-one correspondence with
the reference's SQL files is a convenience for explaining and checking the work — it
replicates the algorithm and the methodology, not the design.

**It is also not a general-purpose library.** It implements the BNA methodology:
ordinal stress on segments and crossings, a low-stress subgraph, reachability to
weighted destination categories, a rating out of a hundred. Its considerable
configurability — rule sets, thresholds, destinations, the number of stress levels,
what counts as low stress — is customisation *within* that framework. It will not
compute a score that is not a BNA score, and is not meant to.

**So the boundary is not disagreement, it is layering.** A segmented, attributed
network is what any bike-safety method needs before it starts; it is not part of the
BNA method, and it sits inside the BNA package only because the method needs one. That
is the piece Ride Score needs unconditionally, and the piece its non-BNA models need
too — models that, by the definition above, do not belong in `bikescore-bna`.

## A.4 What the split would and would not divide

Examined before proposing §5.5's rejection:

- The stress computation reaches connectivity as **four integer columns** on the
  segments, plus a declared ordinal scale. The graph configuration already validates
  its low-stress threshold against the number of stress levels, and already documents
  the 4-level case.
- The connectivity code imports **no** network or stress code, with one exception: a
  plain dataclass carrying destination candidates out of the OSM pass.

So the three parts are genuinely separable. They are not separately *packaged* here,
because a data contract is honoured as well across a module boundary as across a
release boundary, and packaging code whose purposes agree buys version matrices and
cross-repository changes with nothing to show for them.

## A.5 What a full modularization would entail

Written out because §5.5 rejects it, and a rejection is only worth anything if the
thing rejected was costed. Line counts are of the upstream library as it stands.

**It would be the second split, not the first.** `bikescore-bna` is already the core
half of an app/core division: a separate orchestration package holds the run store,
content-addressed reuse and the web interface, and a test enforces the one-way
dependency by scanning the syntax tree of every source file. So any further division
happens underneath an existing consumer, which is pinned across all of it.

**The packages.**

| Package | Holds | Lines |
|---|---|---|
| rule engine | matching, decision tables, the loader; analysis tooling as an extra. Which parts each package below would need is in A.6 | ~3,200 |
| network | the OSM pass, attribute classification, segmentation, boundary transforms, region coverage | ~2,600 |
| stress | segment and intersection stress, their rule documents and catalogs | ~870 |
| connectivity | routing graph, reachability, destinations, scores, neighborhood, census, employment | ~3,850 |
| remainder | pipeline, interface, configuration, scenarios, acquisition, export, validation, parity, diagnostics | ~6,400 |

Five distributions, beneath the orchestration package that already exists: six in
total, with a version matrix across them.

**What is not a file move.**

- **The configuration object shatters.** Every compute stage takes the single
  top-level configuration today — verified across the graph, connectivity, census,
  employment, neighborhood, destinations and scores stages. Each package needs its own
  slice, every stage signature changes, and something above them composes the slices.
- **The scenario has no owner.** A complete scenario spans attributes, stress rules,
  destinations and connectivity parameters, so it cannot live in any one package. It
  and the resolver that reads it (~1,270 lines together) stay in the remainder, which
  must learn to compose four configurations instead of holding one.
- **Destinations straddle two packages.** The registry and its matchers are consumed
  by the OSM pass, which extracts candidate places, and by scoring, which uses them.
  Three couplings implement it, of different characters: the pass takes the catalog as
  an argument, hands back a plain record type that scoring imports from it, and the
  intersection-attribute code reaches into the scoring module for two *private*
  helpers that compile terse conditions into predicates. The first two dissolve if the
  interface is data rather than types (§4.1, A.6). The third is a misplaced compiler,
  and belongs with the engine.
- **Trail clustering leaves segmentation.** It is a scoring concept sitting inside the
  topology code, reached through the destination catalog — and it matches on a
  functional class, which under §4.4 the network no longer derives. So this is a
  prerequisite of the design rather than a tidy-up, and it lands in Step 3.
- **Parity cannot be divided.** Validation, deviation reporting and parity comparison
  assert end-to-end agreement with the reference across all four layers at once. They
  stay in the remainder, so the four lower packages ship with no means of establishing
  their own correctness.

**The dominant cost: there are no unit tests to travel with the code.** The suite is
13 files and roughly 2,100 lines, and none of it tests a compute stage. There is no
test of segmentation, stress, the routing graph, or reachability; the driver test
exercises the runner with stub stages. Correctness is established at the top, against
reference exports. Splitting into five packages means five packages that cannot be
tested independently until per-stage unit tests are written — and writing them is a
larger job than the split itself.

**What it would buy.** Of the five boundaries, exactly one separates code whose
purposes conflict: the network layer, wanted by a project with a different definition
of correct (§3, A.3). Stress and connectivity have no second consumer that disagrees
with them — Ride Score adopts their criterion deliberately (§4.3). Four of the five
boundaries would be drawn around code whose purposes agree, which is the case §5.5
declines.

**The cheaper thing that captures most of it.** The upstream project already
demonstrates the pattern: state the permitted direction and enforce it with a test
that reads the source. Module boundaries inside one distribution, guarded that way,
give the ordering discipline of a split at the cost of one test file — and leave every
boundary free to move, which a published package boundary is not.

## A.6 The rule engine

Attribute classification and stress rules are both evaluated by a shared, data-driven
rule engine: match rows, then compute a value from an ordered table with fallbacks.
It is verifiably domain-free — it imports nothing from the rest of the library it
currently sits in.

**It is not one thing, and no consumer needs all of it.** The table below is the
library **as it stands today** — taken from what each module actually imports, and
from where the evaluation actually happens. What could change is in the notes that
follow it.

| Part of the engine | What it is | network | stress | connectivity | pipeline and configuration |
|---|---|---|---|---|---|
| **the predicate model** — clauses, match rows, matchers | frozen types, plus their evaluation against a tag mapping or a frame | declares **and evaluates** | unavoidable — decisions are built out of clauses | declares only — **and need not at all**, see below | — |
| **the decision model** — rules, decision tables, passes | compute a value from an ordered table with fallbacks | ✓ | ✓ | — | ✓ |
| **catalogs and providers** | type a rule set and supply the derived fields it reads | — | ✓ | — | — |
| **the authoring compiler** | turn a written rule document into the models above, and back again for review | ✓ | ✓ | — | ✓ |
| **analysis** — coverage, tracing, contexts, undeclared variables | tooling for people writing rules | — | — | — | ✓ |

Six things follow.

- **Connectivity does no matching; it owns a vocabulary.** A destination type is
  mostly a scoring definition — its category, its weight in that category, its scoring
  parameters, how its instances cluster, and the words used to explain it to a reader
  — and one field of it says how to find such a place in the source data. Those
  predicates are written as terse tag conditions, either in the standard set defined in
  code or in a catalog file resolved city, then project, then bundled. Connectivity
  *declares* them; every evaluation happens in the network package, against tags during
  the OSM pass and against a frame in trail detection. Nothing in the routing graph,
  reachability, scoring or neighbourhood code touches the engine at all.
- **And the shared types are not needed even for that.** The OSM pass extracts places
  on behalf of a consumer it knows nothing about, which looks like an interface in want
  of a shared vocabulary. It is not: the pass evaluates the predicates only to decide
  *whether to keep a feature*, and it already records every kept feature's tags — so
  the classification it performs is recomputable from what it emits. What one side owes
  the other is a filter, and a filter travels as plain data: a set of tag keys, or the
  terse conditions the catalog is already written in. Under §4.1 Ride Score passes the
  first and classifies downstream, which leaves connectivity depending on no part of
  the engine at all. A consumer checking itself against the reference passes the
  second, because which features survive the filter changes its answers.
- **The authoring compiler is a front-end, not a layer.** It is not file reading; it
  compiles rule trees, maps, chains and passes, substitutes variables and expands
  loops, and orders passes topologically. Anything reading a committed rule document
  needs it; anything constructing rules in Python does not — the destination registry
  bypasses it entirely with a small terse compiler of its own.
- **The predicate model is the irreducible core.** Decisions are built out of clauses,
  so anything taking decisions takes it whether it names it or not. Stress imports no
  matcher directly and depends on it completely.
- **Analysis is never on a compute path.** Its only consumers are configuration
  validation and diagnostics. It should be an optional extra under any arrangement,
  packaged or not — it is the largest part and the least often needed.
- **The provider module would have to divide.** It defines the attribute catalog
  beside the intersection catalog, and registers the crossing-context provider that
  only stress uses. Both halves in fact belong with stress: the attribute catalog types
  the very attributes the stress rules demand (§4.2), so nothing here goes to the
  network but the machinery that evaluates it.

This also sizes the awkwardness of §4.2 honestly. With the engine inside the network
package, the destination registry — which is scoring, not network — reaches into it
for three frozen dataclasses; and by the bullet above that reach can be removed
altogether, by passing a filter as data. So connectivity is no argument at all for
separating the engine. Stress is the only one: it needs the decision model, the
catalogs, the providers and the compiler, and it sits on the far side of §4.2's
boundary.

After §4.2's extraction its consumers sit in **both** packages: attribute
classification in the network library, stress rules — and, far more weakly, the
declaration of destination predicates — in `bikescore-bna`. A shared dependency of two
packages is the ordinary case for a third, and the engine is low-churn, which is the
cheapest kind of code to package separately. Against that, it has no consumer outside
these two, and a third package is a third release to cut.

Placing it inside the network library is the alternative, and is coherent — the engine
is how the network's attributes are declared — but it means a change to stress rule
evaluation requires a network library release, which is the awkwardness in plain
terms. Recommended: **its own package**, on the grounds that the split puts consumers
on both sides of it. Left open in §8 because the cost is small either way and the
decision reverses cheaply — the engine already re-exports its whole surface flat, so
moving it changes import paths and nothing else.
