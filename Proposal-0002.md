# Proposal 0002 — Dataset descriptions

| | |
|---|---|
| **Status** | Draft — for team review |
| **Author** | Fabian Kloosterman |
| **Date** | 2026-08-07 |
| **Repository** | ridescoredc-models |
| **Proposes** | how a dataset is described (meta-data) |
| **Depends on** | proposal 0001 — stages, datasets and data packages |
| **Related** | proposal 0003 — creates a served manifest from descriptions; proposal 0005 — builds database tables from data descriptions |

---

## 1. Summary

Every dataset a stage writes gets a **dataset description**: a committed YAML file
beside the stage, stating what each column means, its unit, where it came from,
how rows are keyed and how they relate to other datasets. `ridescore describe`
seeds it from data the pipeline has produced and merges into it thereafter; the
author writes the prose. Every build checks the data against the data description
and fails on disagreement. Every data package carries a copy of the data description,
which is what lets a package explain itself to someone who will never see this repository.

## 2. Context

Proposal 0001 produces datasets and bundles them into packages that record how they were produced. Nothing in it records what the data *means*. This proposal adds that part.

## 3. Problem

**A dataset does not carry enough information for anyone to interpret the data.** The
files record column names, types and values. They do not say what a column
measures, in what units, where it came from, or how to read a missing value. A
data package adds how the data was produced, which is not the same thing: a
reader can see which sources were fetched and when, and still not know what
`parking_presence` records.

**The frontend cannot show anything about the data it draws unless somebody hardcodes
that information into the frontend.** A label, a unit on a legend, a sentence explaining a score in a popup — each has to be written into the website by hand, because there is
nowhere else to read it from. That means the same fact is written twice, the two
drift, and every new column needs a frontend change before anyone can be told what
it is.

## 4. Proposal

### 4.1 What a dataset description is

A **dataset description** states what a dataset is: each column, what it means or
where it came from, its units, how rows are keyed, how they relate to other
datasets. It is a claim about data, so it lives with the stage that produces the data,
in the repository as a committed file, and is copied into every data package. When the pipeline is executed, the data is checked against its description.

### 4.2 Creating and updating dataset descriptions

`ridescore describe <dataset>` reads a dataset the pipeline has already produced
and writes or updates its description file. When run against a dataset with no
description, it creates one. When run again after the data changes, **it merges rather
than overwrites**:

- **adds** an entry for each new column, with the machine-known fields filled and
  every prose field set to the marker `TODO`;
- **updates** machine-known fields in place — type, nullability, key, geometry;
- **marks** a column the data no longer carries, rather than deleting it silently;
- **never rewrites a field a person wrote.**

The `ridescore describe` command then reports what it changed and what needs the author's attention. The author is responsible for writing the missing descriptions.

`ridescore describe --validate` checks that every description file is well formed and carries
no remaining `TODO`. It reads no data, so it runs in CI on every change.

### 4.3 Checking the agreement between data and data description

Every `ridescore build` compares what data a stage produced against its description
and fails the run on any disagreement — a missing or unexpected column, a type that does
not match, a duplicate or null key, the wrong geometry type or projection, or a value
outside a column's declared `range`.

**A declared domain is a claim, not an observation.** `describe` seeds `range`
from the data it first sees, and the author then sets what the column is allowed
to hold. That is what makes it worth checking: an observed range re-derived from
each run can never be violated, while a declared one catches the run that
produces a score of 140.

**Build order is data first, description second.** An author gets the computation
right with no description at all, then generates one from the result and writes
the prose that cannot be automatically determined from the data by `ridescore describe`.

#### The check gates the package, not the stage

A stage that adds a column disagrees with the description that existed before it
did, and `describe` needs the new data to record the column. That looks circular
and is not, because **the check runs after a stage's output has been written**. A
build that fails conformance still leaves the stage's output in the working
directory, so `describe` always has something to read. What the failure withholds
is the package: nothing is bundled and nothing is published.

So the loop is the one in proposal 0001 §4.5 — build,
describe, build — and the failure says what to do:

```
  road_segment: data and description disagree
    + parking_setback   int16    (in the data, not in the description)
    - slow_street                (in the description, not in the data)
  run: ridescore describe road_segment
```

`ridescore describe <dataset>` runs the stage first if its output is not current,
so the loop can also be entered from the other end: change the stage, run
`describe`, and the data is produced and the description updated in one step.

`describe` fills in what a machine can know and marks every new prose field `TODO`, so getting past conformance is easy and getting to a publishable package still requires somebody to say what the new column means.

**A description edit costs a re-bundle, not a rebuild.** Prose is not part of a
stage's cache key, so correcting a sentence recomputes nothing; `ridescore bundle`
copies the corrected descriptions into a package built earlier, and only the
description half of the version moves.

The grammar reserves room for future extensions, such as description of computations used to derive a columns's values, which would support a later proposal on user-adjustable weights in the front-end.

### 4.4 Nothing in a description depends on data values

A description states a dataset's shape and what it means: columns, types, keys,
geometry, units, prose, and the domain each value may take. None of that moves
when a source is refetched and the numbers change.

The rule matters beyond tidiness. Proposal 0006 generates serving SQL and a
manifest from a package's descriptions and the presentation, and a generated
bundle is reusable across every package sharing a shape and a description
revision **only because no part of it depends on values**. A description field
derived from the data would silently break that.

### 4.5 What a description file looks like

A dataset description file is a yaml text file. Here is an example, and the minimal grammar is described in Appendix A.

```yaml
dataset: road_segment
title: The DC road network, as segments
description: >
  One row per roadway block, carrying the geometry and the street
  attributes that models score.

key: [segment_id]
geometry:
  column: geometry
  type: LineString
  crs: EPSG:4326

columns:
  - name: segment_id
    type: string
    nullable: false
    description: Identifier of the roadway block.
    source: DDOT roadway blocks, field BLOCKKEY

  - name: speed_limit
    type: int16
    unit: mph
    description: >
      Posted speed limit. Filled from the road class where the
      source does not state one.
    source: DDOT roadway blocks, field SPEEDLIMIT
```


### 4.6 The package version gains a third part

Proposal 0001 versions a package `shape.values`. A description is a third thing
that can change on its own, so it gets a third part:

```
  3 . 7 . 2      shape 3, 7th data build, 2nd description revision
```

| Part | Moves when | Resets |
|---|---|---|
| shape | a column is added, removed, renamed or retyped | — |
| values | the numbers change and the shape does not | on a shape change |
| **description** | prose, a unit or a declared domain changes | on a shape change |

**Values and description are independent.** A refresh moves the middle part and
leaves the last alone; correcting a sentence does the reverse. Neither resets the
other, because neither implies the other. A shape change resets both, since a new
shape forces both a rebuild and a new description.

## 5. What this adds to Proposal 0001

Each of these amends 0001 rather than replacing anything in it:

| In 0001 | Amendment |
|---|---|
| §4.1, the CLI | gains `ridescore describe` and `describe --validate` |
| §4.1, the Python API | gains `describe_dataset(frame)`, the core of the command with no file writing, so the generated half of a description is testable |
| §4.2, the stage interface | the library applies the conformance check of §4.3 to whatever a stage returns |
| §4.2, the stage cache | a description is not part of a stage's cache key — changing prose recomputes nothing. The conformance check runs against a stage's output whether that output was computed or reused, so an edited description is re-checked without a rebuild |
| §4.3, datasets | one dataset, one producing stage, **one description** |
| §4.4, the data package | `datapackage.json` carries a copy of every description, and the grammar version of Appendix A.7 |
| §4.4, the package version | gains a third part: `shape.values.description` — see §4.6 |
| §4.4, bundling | `ridescore bundle` is what makes that cheap: a corrected explanation is fixed by re-bundling what a build already produced, with no stage re-run and no numbers moved |
| §4.5, the contribution flow | gains the describe step between the first and second `build` |
| §4.6, loading | a table is built from the description rather than from the parquet schema, so its shape is stated in one place and checked |

## 6. Alternatives considered

| Option | Cost | Why the proposal chooses otherwise |
|---|---|---|
| the description declared in code and dumped to a file | two copies of one fact, and a check to keep them in step | the file is the only copy, seeded from data by `describe` |
| a description emitted at run time | every downstream check becomes as slow as a pipeline run | a committed file, available with no data |
| no description; rely on the parquet schema | types without meaning, units or provenance, and no prose anywhere | a schema says what a column *is*, not what it means |

## 7. Scope and sequencing

| | Piece | Unblocks | Notes |
|---|---|---|---|
| D0 | the grammar of Appendix A, and `describe --validate` | checking a description in CI, with no data | |
| D1 | `ridescore describe` — seeding and merging from produced data | authoring | |
| D2 | the conformance check inside `build` | data held to its description | |
| D3 | descriptions copied into `datapackage.json`, and the second version part | packages that explain themselves | |

## 8. Open questions

## 9. Comments

---

## Appendix A. The dataset description file

One file per dataset, YAML, beside the module that produces it. Every field a
machine can determine is written by `ridescore describe`; every field it cannot
is written by the author and never rewritten.

### A.1 Dataset level

| Field | | |
|---|---|---|
| `dataset` | machine | the dataset's name; matches the file it produces |
| `title` | author | a short human name |
| `description` | author | what one row is, and what the dataset is for |
| `key` | machine | the columns that identify a row, as a list |
| `geometry` | machine | absent for datasets carrying no geometry |
| `references` | author | how this dataset attaches to another |
| `columns` | both | one entry per column, in the order the data carries them |

`geometry` has three fields: `column`, `type` — one of `Point`, `LineString`,
`Polygon`, `MultiLineString`, `MultiPolygon` — and `crs`, as an authority code.

`references` states that this dataset's key points at another dataset's key,
which is what lets a score dataset hang off the geography it scores:

```yaml
references:
  - columns: [segment_id]
    dataset: road_segment
    columns_referenced: [segment_id]
```

### A.2 Column level

| Field | | |
|---|---|---|
| `name` | machine | |
| `type` | machine | from the vocabulary below |
| `nullable` | machine | defaults to `true` |
| `unit` | author | a physical unit, where the number has one |
| `description` | author | what the value means, and how it was arrived at when that is not obvious |
| `source` | author | where it came from — a source and its field, or the stage that computed it |
| `values` | both | for a category column: each permitted value and what it means. Seeded from the data, explained by the author |
| `range` | both | for a numeric column: the domain a value may take. Seeded from the observed minimum and maximum, then owned by the author, who decides what the column is *allowed* to hold |

### A.3 Types

A small vocabulary that maps onto both parquet and PostgreSQL without
negotiation: `string`, `bool`, `int16`, `int32`, `int64`, `float32`, `float64`,
`date`, `timestamp`, `geometry`.

### A.4 Markers

Any author field that `describe` created and nobody has written yet holds the
string `TODO`. A `TODO` anywhere fails `describe --validate`, so an
unexplained column cannot reach a published package. It does not fail `build`,
because a description is allowed to be incomplete while a computation is still
being worked out.

### A.5 What the file does not carry

Provenance belongs to the run, not to the dataset: which sources were fetched,
when, under which licence, and which version of the library built the data are
recorded once per run and travel in the package rather than being repeated in
every description.

### A.6 Reserved

A column produced by a declared computation will carry a nested `recipe` node
naming an operation and its inputs. It is reserved here so that adding it later
extends the grammar rather than changing it. A future proposal defines the
operations and what evaluates them; nothing in this proposal reads the node, and
`describe` never writes one.

### A.7 Versioning the grammar

`datapackage.json` records the grammar as a single integer:

```json
{ "description_grammar": 1 }
```

Once per package rather than once per file, and an integer rather than a
major/minor pair, since there is one dimension of change here. A consumer refuses
a version above the one it knows rather than guessing at it. Description files in
the repository carry no version: they ship with the library that reads them.
