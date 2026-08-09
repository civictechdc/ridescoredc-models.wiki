# Proposal 0001 — The data computation pipeline and the data package

| | |
|---|---|
| **Status** | Draft — for team review |
| **Author** | Fabian Kloosterman |
| **Date** | 2026-08-06 |
| **Repository** | ridescoredc-models |
| **Proposes** | how data is computed, packaged, contributed to, and loaded into a database |
| **Depends on** |  |
| **Related** | PR [#7](https://github.com/civictechdc/ridescoredc-models/pull/7) (merged) and PR [#8](https://github.com/civictechdc/ridescoredc-models/pull/8) (open) |

---

## 1. Summary

A proposal is put forward for capturing the generation of Ride Score DC data in an installable and versioned Python library with Command-Line Interface (CLI). The library includes an ordered set of **compute stages** that (1) fetch data from public sources, (2) construct a base bike road network, and (3) compute safety scores according to one or more models. Stages generate **datasets**, which are bundled with a record of how they were produced into a versioned, immutable **data package**. The library includes functions and CLI commands to faciliate executing the stages, generating a data package, loading a data package into a PostGIS database, and converting exploratory notebooks to a new compute stage.

## 2. Context

The scoring pipeline exists today as a notebook and a hand-run
`ogr2ogr` load of manually saved geojson files.

The merged PR [#7](https://github.com/civictechdc/ridescoredc-models/pull/7) set up a scaffold for the proposed Python library. Depending on the outcome of this proposal, the scaffold may be updated or removed in future PRs. 

The open PR [#8](https://github.com/civictechdc/ridescoredc-models/pull/8)
demonstrates how the notebook implementation of LTS score can be ported to a stage in the proposed library. For now, PR #8 is only meant as an example, and should not be merged. If this proposal is adopted, it is recommended that a new PR is created by the notebook author to create a stage of the most recent LTS implementation using the library's scaffolding tools.

## 3. Problem

- **Notebooks are good for exploration and early development, but not for production.**
  Notebooks are not easily testable, reusable, configurable or meaningfully version-controlled. While using external tooling may mitigate some (but not all) of these concerns, this comes at a cost that makes notebook use less attractive/flexible for exploration.
- **A run is not reproducible or citable.** There is no record of which sources,
  fetched when, produced which numbers, so no past map can be rebuilt and no
  dataset can be referenced by anyone outside the project.
- **Data is loaded into the database by hand, using a general-purpose conversion tool.**
  The tool (`ogr2ogr`) works out the shape of the table for itself — column types, the key, the geometry column — by inspecting a geojson file that carries no schema of its own, so the database's structure is a by-product of the loading step and can differ between two loads of the same data.

## 4. Proposal

### 4.1 The library

The pipeline is an installable, versioned Python library, `ridescore`, with a
command-line interface (CLI). Every data package will record the library version that is was produced by. Proposed Python library layout:

```
  src/ridescore/
    cli.py            the commands below
    config.py         settings, sectioned by owner
    sources/          one module per public source: fetch, cache, clean
    network/          assembling the base road network
    models/           one importable subpackage per model
    load.py           a package into PostGIS
  tests/
  pyproject.toml      dependencies, entry point, version
  uv.lock             the resolved environment
```

Models are importable subpackages rather than top-level directories, so a model
is called by tests and by other code the same way any Python module is.

CLI commands:

| Command | |
|---|---|
| `ridescore fetch` | download each source into a dated snapshot |
| `ridescore build` | run the compute stages over a snapshot, then bundle | 
| `ridescore bundle` | assemble a data package from what a build produced |
| `ridescore run` | both |
| `ridescore inspect` | what a run produced, and what moved against another run |
| `ridescore scaffold-model` | start a new model from an exploratory notebook |
| `ridescore load` | load a data package into a PostGIS database |

Python API. Throughout, a **frame** is a pandas `DataFrame`, or a geopandas
`GeoDataFrame` when the dataset carries geometry — the same objects a stage
receives and returns (§4.2).

| | |
|---|---|
| `fetch(run_date, sources=None)` | download sources into a dated snapshot, and return it |
| `open_snapshot(path)` | a snapshot: `.sources`, `.read(name)`, `.fetched` |
| `open_package(path)` | a package: `.datasets`, `.read(name)`, `.run` |
| `read_dataset(path)` | one dataset file as a frame |
| `write_dataset(frame, path)` | a frame in the format the pipeline writes |
| `ridescore.models.<name>` | every model is an importable module |

**A snapshot holds each source as the publisher released it**, before any stage
touched it, so `open_snapshot(...).read("roadway_blocks")` is what the city
actually published. That is what an author reaches for when deciding whether an
oddity came from the city or from us — the question that otherwise means opening
a download by hand. `.fetched` records where each source came from and when.

`fetch` is the only function here that makes a network request, matching the rule
in §4.2 that only a fetch stage may. Called with a `run_date` whose snapshot
already exists, it returns that snapshot rather than downloading again.

`write_dataset` writes geoparquet when the frame carries geometry and parquet
when it does not, matching what a stage would have written, so a notebook's
result and a stage's output can be compared directly, which is what step 7 of
§4.5 relies on.

The CLI is a thin wrapper over these API functions, so anything a command does
can be done from a notebook or a script.

**The environment is managed with [uv](https://docs.astral.sh/uv/)**: dependencies
are declared in `pyproject.toml` and pinned in `uv.lock`, so `uv sync` builds the
same environment on a contributor's machine, on a CI runner, and wherever the
pipeline is run. The library is installed from a git reference until something
needs a published release.

Everything except `load` runs on public data with no database, no credentials and
no server, so a contributor needs the repository and `uv sync` and nothing else.

### 4.2 Stages

A **stage** is one step of the pipeline: fetch and clean a source, assemble the
street network, score that network.

`fetch` writes a dated snapshot of source data. `build` reads a source snapshot
and writes a data package (§4.5). `build` is deterministic: the same snapshot yields byte-identical output, so a result can be reproduced by anyone holding the inputs and the library version that produced it. How long snapshots are kept, and where, is an operational
question for a future deployment proposal.

**The run date is an explicit input.** A stage may depend on the date when it runs, for example a rolling time window for crashes, and a run is reproducible only if the date is pinned to a value that was passed in. Each run records the date it was given and any value it
derived for itself.

#### What a stage is, to the library

A stage is a function that declares what it reads and what it writes:

```python
@stage(
    name="ridescore_v1",
    reads=["road_segment", "crashes"],
    writes=["ridescore_v1_scores"],
)
def build(road_segment, crashes, run):
    ...
    return {"ridescore_v1_scores": scores}
```

**Inputs arrive loaded and outputs are returned, rather than read and written by
the stage.** The library resolves paths, reads and writes the files, applies any
checks and records what happened — so those behave identically for every stage,
and a stage under test is called with frames the test made up.

**Output is written before it is checked.** A check that fails stops the build
without discarding what the stage produced, so the output remains available to
inspect or to work from.

The `run` argument carries the non-data context that a stage is allowed to depend on: the
run date, the snapshot it is reading, and a place to record a value the stage
derived. A stage reading anything else about its environment - outside of `run` - is a bug.

**Stage compute order is derived, not maintained.** Each dataset is written by exactly one
stage (§4.3), so `reads` and `writes` determine the dependency graph and the run
order is a topological sort of the graph.

**Stages are discovered by importing the modules under `sources/`, `network/` and
`models/`.** Importing a stage module must have no side effects — the decorator
registers the function, and nothing runs until `build` calls it.

**The dependency graph is checked before anything runs**, and three things are errors:

- **duplicate dataset names** — two stages cannot declare the same name in `writes`
- **a dataset that is read and never written** — a misspelled input, which would
  otherwise surface as a missing file partway through a long run
- **a cycle in the dependency graph**, which has no run order.

All three are found by inspecting the declarations, so they fail in the first
second of a build rather than after the road network has been rebuilt.

#### A stage is only re-run when inputs have changed

`build` writes each stage's output into a working directory under a key computed
from what the stage depends on: the content of its input datasets, the run
parameters it was given, and the source of the module it is defined in. A stage
whose key is unchanged is skipped and its previous output reused.

This is what makes §4.5 workable. An author tuning a score re-runs the scoring
stage over a road network that was assembled once, rather than reassembling it each
time to reach the part they are working on.

It is sound only because `build` is deterministic: the same inputs produce
byte-identical output, so reusing an output is indistinguishable from recomputing
it. Determinism is stated above as a property of the pipeline.

**The key does not see everything.** A stage importing a helper that changed is
not detected, because only the stage's own module is hashed. So `--force` rebuilds
a stage regardless, `--no-cache` rebuilds everything, and **a build intended for
publication runs with no cache**, which is what CI does. The cache is a
convenience for iterating, never the basis for a claim about a published package.

A fetch stage has the same shape with its inputs named differently: it declares
the source it downloads rather than datasets it reads, and it is the only kind of
stage permitted to make a network request. Every other stage runs offline, which
is what makes a build reproducible from a snapshot and testable without the
internet.

`ridescore build` runs every stage. `ridescore build <dataset>` runs the stage
that writes the dataset and the stages it depends on.

### 4.3 Datasets

A **dataset** is one table's worth of rows: a key, optionally a geometry, and
columns. Geometry is only stored once however many models score it.

A geometry dataset's key must be stable across republications of its source, so
that anything attached to a feature — another dataset, a user's feedback — still
refers to the same feature after a rebuild. Choosing that key is the network
stage's decision and is still an open challenge.

### 4.4 The data package

A **data package** is what `build` writes: the output of a pipeline run bundled
with everything needed to understand the data, i.e.:

```
  <name>-<version>/
    datapackage.json    what the data is: identity, version, licences
    <dataset>.parquet   one file per dataset
    run.json            how it was produced: which sources were fetched
                        and when, the run date, the library version, and
                        any value a stage derived for itself
```

`datapackage.json` explains the data, and `run.json` explains the pipeline run.

#### Bundling is a step, not a stage

Assembling the package is the last thing `build` does, and it is named rather than
implicit — `ridescore bundle` performs it on its own. It stays outside the stage
graph because it does not fit the contract: a stage reads named datasets and
writes named datasets, while bundling reads every dataset and writes none, so it
would be a node the ordering rules of §4.2 do not describe.

Being able to run it alone is what makes a metadata-only correction cheap. A
licence stated wrongly, or an identity field, is fixed by re-bundling what a build
already produced, with no stage re-run and no numbers moved.

Note: some inspiration was taken from `Data Package`, but we are not proposing
full conformance.

**A published package is never modified.** A correction is a new package.

**The version has two parts: shape, and values.**

```
  3 . 7      shape 3, 7th data build under that shape
```

| Part | Moves when | Resets |
|---|---|---|
| **shape** | a column is added, removed, renamed or retyped, or a key or geometry changes | — |
| **values** | the numbers change and the shape does not | on a shape change |

Both are set by the pipeline, by comparing what a build produced against the
previous package. Neither is typed by a person.

The split exists because the two mean different things to whoever reads the
package. A change in values is a new answer to the same question; a change in
shape may stop their code working. Anything reading a package can therefore
decide from the first number alone whether it needs to look.

### 4.5 How a data scientist contributes

**Notebooks design models; they do not run them.** A notebook is the right
surface for designing a score and the wrong artifact for running one, for the
reasons in §3. The proposal is to make the boundary cheap to cross:

**To develop a new scoring method:**
- open a notebook and read a data package the pipeline has built:
    `pkg = open_package("out/2026-08-05")`, then
    `segments = pkg.read("road_segment")`. The road network is assembled,
    so the author can start on scoring right away.
- iterate — plot, tune, compare, in Jupyter

**To convert a new scoring method to a pipeline stage:**
- save the dataframe the notebook produced:
    `write_dataset(scores, "notebook_scores.parquet")`
- create a model subpackage scaffold `ridescore scaffold-model <name>`
- move the scoring function into the module
- `ridescore build` — the stage runs, and writes a data package
- compare the stage and the notebook results
  `ridescore inspect --against notebook_scores.parquet`
- commit the new stage and open a pullrequest

**To work on the road network itself, or on any other use of source data:**
- fetch a snapshot, or open one already downloaded:
    `snap = fetch("2026-08-05")`, or `open_snapshot("raw/2026-08-05")`
- read a source as the publisher released it:
    `blocks = snap.read("roadway_blocks")`. Nothing in the pipeline has
    touched it, so what is wrong with a street is attributable to the city
    or to us
- iterate in Jupyter, then convert it to a stage as above — a stage that
    declares the source it reads rather than the datasets it reads (§4.2)
- compare against the network in an existing package:
    `ridescore inspect --against <an earlier package>`

The comparison matters more here than for a score. **Every model reads the road
network**, so a stage that rebuilds it changes the inputs of everything
downstream: their cache keys change, `ridescore build` re-runs them all, and
`inspect --against` reports the effect on every score rather than only on the
geometry. A new network-building method is therefore a change to every published
number, and worth reviewing as one.

It also touches identity. §4.3 requires a geometry dataset's key to be stable
across republication of its source; a new way of building the network can break
that in a way that is invisible in the geometry and obvious to anyone whose
feedback detaches.

What tests to write for a stage is the author's judgement, as it is for any Python library.

**A model stays usable from Jupyter after it becomes a stage.** It is an ordinary
importable module (§4.1), so a notebook imports the scoring function and calls it
on whatever the author wants to plot.

What a stage cannot be is *edited* as a notebook, cell by cell, with the module
file itself opening in Jupyter. Note that tools exist that pair a Python file with a
notebook for exactly that, and adopting one is left to a later proposal.

### 4.6 Loading a package into a database

**`ridescore load <package>`** takes a package and a bare PostGIS database and
creates a table per dataset with its key, its indexes and its rows, plus a record
of which package is held. The table's shape comes from the parquet file's own
schema, which carries column types rather than leaving them to be guessed at from
values. It needs the package and nothing else, so anyone can do it with their
own database.

The loader streams the package's parquet files directly into PostgreSQL with
`COPY`, so it depends on no geospatial conversion tool and no step that
infers a type.

**Scoring data is full-replace.** One package is loaded at a time, replacing what
was there.

## 5. What this proposal changes, by role

| Role | Today | Under this proposal |
|---|---|---|
| model author | edits a shared notebook; someone runs it by hand | adds a stage in one reviewed PR, with the move checked per column |
| pipeline operator | runs notebook cells, then `ogr2ogr` | `ridescore run`, then `ridescore load <package>` |
| data consumer outside the project | no artifact to use | a versioned data package |
| reviewer | reviews a notebook diff | reviews Python, and a report of what the move changed |

## 6. Open questions

## 7. Comments
