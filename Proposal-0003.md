# Proposal 0003 — The presentation and the manifest

| | |
|---|---|
| **Status** | Draft — for team review |
| **Author** | Fabian Kloosterman |
| **Date** | 2026-08-07 |
| **Repository** | ridescoredc-models (the presentation and the manifest), ridescoredc-website (capabilities) |
| **Decides** | how the frontend learns what to draw, and where each fact about a layer lives |
| **Depends on** | [[Proposal 0002\|Proposal-0002]] — dataset descriptions are what the manifest resolves against |
| **Related** | [[0004\|Proposal-0004]] (values the user controls), [[0006\|Proposal-0006]] (how the manifest is produced and published) |

---

## 1. Summary

Everything the map needs that the data does not contain is authored by hand in
**the presentation**: which columns are published, what to call them, how they are
drawn, what appears on click, how layers are grouped. There is one presentation,
beside the pipeline. Deploying resolves it against the data package's
dataset descriptions and publishes the result as **the manifest**, which the
browser downloads on load. The frontend hardcodes one list — the **capabilities**
it has — and learns everything else from the manifest, so a new layer over data
that already exists appears on the map with no frontend change.

## 2. Context

The live map's knowledge of its layers is spread across a tile function, a
TypeScript type and a React component:

- **The popup field list exists three times** — the tile function's `SELECT`, the
  `RoadProps` type, and the popup HTML — and the three disagree.
  `parking_presence` is carried in every tile and displayed nowhere.
- **The tile endpoint name and the tile layer name differ** (`ridescore_v1_tile`
  versus `roads`) and both are hardcoded in the frontend. Renaming one and not
  the other is what turned the live map grey.
- **The slider parameters map to the score columns** one for one, but that
  mapping is written in the SQL function and again in the frontend's slider list,
  and nowhere as a single fact.
- **The only level-of-detail handling that exists** is on the crashes layer, in
  the frontend: a heatmap fading from z12 to z18 while points fade in from z15.
  The road network has none.

## 3. Problem

- **Adding a layer requires a frontend change**, however ordinary the layer is. A
  second score over the same streets means editing the SQL, the type, the popup
  and the sidebar.
- **A fact stated three times eventually disagrees**, and nothing notices until a
  user sees it.
- **A wording or palette correction touches code**, so it queues behind a deploy
  of the whole frontend.
- **Nothing checks a layer against the data it claims to draw.** A layer naming a
  column that no longer exists fails in the browser, on the live site.

## 4. Proposal

### 4.1 One authored artifact, one derived

```
  data package              the presentation           the deployment's
  (dataset descriptions)    (authored)                 own addresses
        │                        │                            │
        └────────────────────────┴────────────────────────────┘
                                 ▼
                             the manifest
                                 ▼
                              browser
```

**The presentation** says everything about a layer that the data does not: which
column is published, what to call it, how it is drawn, what a popup shows, how
layers are grouped and ordered. It is authored by hand, lives in
`ridescoredc-models` beside the stages and their descriptions, and points at
columns the package already describes without restating what they mean.

It sits there rather than in the website repository because it is checked against
dataset descriptions, and because a new score then arrives as one change: the
stage, its description, and how it is drawn. What the *frontend* owns is its
capability list (§4.4), which is a claim about the frontend rather than about the
data.

There is one presentation, because there is one website. A second site showing a
subset of the same data would duplicate most of it, and is what would reopen this
choice.

**The manifest is the presentation, resolved**: merged with what the package says
each column is, with every default expanded, and with the endpoint addresses left
open for the server that will serve it. The two are the same content in two
states, one authored and one derived — nothing is stated in the manifest that a
person wrote somewhere else. §4.6 says how it is produced; putting it into service
is proposal 0006.

The manifest describes **data and capabilities**. Navigation, history and layout
stay with the frontend, because encoding one specific UI into the data contract
is the coupling this design exists to avoid.

### 4.2 Vocabulary: geography, source, layer

The manifest has three sections rather than one flat list, mirroring how MapLibre
is organised and how the database is arranged.

| | What it is | Example |
|---|---|---|
| **geography** | a set of things being drawn, and how they are identified | road segments, census blocks, crash reports |
| **source** | where geometry comes from, and what travels with it | a tile endpoint |
| **layer** | one value, drawn one way | "low-stress reachability" |

**Several layers over the same geography share one source**, so a map showing two
scores for census blocks fetches the block outlines once. One geometry table per
geography with narrow score tables joined to it is the same arrangement in the
database, so the manifest describes an arrangement that already exists.

**Geographies are an open set.** Reachability may use census blocks, bikeability
a hex grid, something else neighbourhoods. Anything treating geography as a
choice between segments and areas needs reworking the first time a second polygon
set appears.

**A geography's identifier is carried into the map's feature id.** That is what
lets a value fetched separately attach to a shape already drawn, and it is the
one piece of MapLibre plumbing the manifest has to be explicit about.

### 4.3 What a presentation looks like

```yaml
collections:
  - id: safety
    title: Safety
    layers: [ridescore_v1, crashes]

layers:
  - id: ridescore_v1
    dataset: ridescore_v1_scores
    column: ridescore
    title: RideScore
    default_visible: true
    render:
      template: line_score
      scale: { type: sequential, domain: [0, 100], scheme: rdylgn }
      width: { zoom_stops: [[10, 1], [16, 6]] }
      null_value: { label: no data, color: "#999999" }
    popup:
      - { dataset: road_segment, column: route_name, label: Street }
      - { dataset: ridescore_v1_scores, column: ridescore, format: "0.0" }
      - { dataset: road_segment, column: speed_limit }

  - id: crashes
    dataset: crashes
    column: severity
    title: Reported cyclist crashes
    render:
      template: point
      scale:
        type: categorical
        values: { fatal: "#000000", major: "#d7301f", minor: "#fc8d59" }
      radius: { zoom_stops: [[10, 2], [16, 7]] }
```

**What is absent is the point.** The layer never says what `speed_limit` means,
what unit it is in, which geography it belongs to, what shape that geography is,
or where to fetch it. The first three come from the dataset description; the last
from the deployment. A popup entry with no `label` takes the column's title from
its description, so the common case is one line.

Appendix A gives the grammar.

### 4.4 Capabilities

A **capability** is one thing the frontend can do: a drawing template
(`line_score`, `choropleth`, `point`), a scale type, an input control. The
frontend declares the set it has, in one table, and that table is the only list a
frontend developer maintains for a layer to appear.

**The frontend draws the layers it can support and reports the ones it skipped.**
A manifest offering a template the frontend lacks costs that one layer rather
than the map. Resolving the presentation also checks every layer's template
against the declared set, so the ordinary case is caught before anything is
published and the runtime skip is a backstop.

### 4.5 What a change costs

| Change | Edit | Regenerate the manifest | Frontend change |
|---|---|---|---|
| a label, palette, legend or popup field | presentation | ✔ | |
| regrouping or reordering the sidebar | presentation | ✔ | |
| a new layer over a column that exists | presentation | ✔ | |
| a new column to draw | pipeline, then presentation | ✔ | |
| a new *kind* of drawing | frontend, then presentation | ✔ | ✔ |

Only the last row reaches the frontend, and it is a one-off after which further
layers using that template are free. What a change costs the *database* is
[[Proposal 0006|Proposal-0006]].

### 4.6 Generating the bundle

`ridescore generate` reads a data package and the presentation and writes a
**deployment bundle**: the serving SQL for each layer, and the manifest with
endpoint addresses left as placeholders. It uses no database and no credentials,
so it runs in CI, its output can be read and diffed, and a presentation naming a
column the package lacks fails there rather than on a server.

The bundle is a published artifact, signed and versioned like a package. It is
built once and applied unchanged, so what a server runs is what somebody
examined.

**It is generated, never hand-written.** Everything in it comes from the
presentation, the package's descriptions, or a default the grammar defines. That
is what makes the manifest safe as a contract: a hand-written one drifts from the
tables it describes, which is the failure in §2.

**The data package never carries any of this.** A package explains its data to
anyone, including people who will never open our map, so nothing derived from a
presentation belongs inside it. Correcting a legend must not republish data.

### 4.7 Versioning the bundle

A package is versioned `shape.values.description` (proposals 0001 §4.4 and 0002
§4.6). A bundle depends on a package's **shape** and **description**, on the
presentation, and on the generator — **never on data values**. Its version says
so:

```
  package   3.7.2      shape 3, 7th data build, 2nd description revision
  bundle    3.x.2+1    valid over shape 3 with description 2, first bundle
```

The `x` is a contract rather than a convenience: this bundle applies to any
package of that shape and description revision, whatever the data.

| Change | New package | New bundle |
|---|---|---|
| data values | ✔ `3.8.2` | — the existing bundle still applies |
| description prose, a unit, a declared domain | ✔ `3.7.3` | ✔ `3.x.3+1` |
| shape | ✔ `4.0.0` | ✔ `4.x.0+1` |
| presentation | — | ✔ `3.x.2+2` |

So a routine refresh regenerates nothing here, and a legend fix touches no data.
Neither half forces the other to be rebuilt for its own sake.

This holds only because **nothing in a bundle depends on data values** — serving
SQL uses column names, types, keys and geometry; the manifest uses titles, units,
prose and declared domains. Proposal 0002 §4.4 makes that a rule for descriptions,
and it is a rule here too: a presentation field derived from the data would break
the contract silently.

A bundle also records the package it was generated against, the presentation
commit, and the generator version. Those answer "did the appearance change" and
"was this built by the same code", which a version string is the wrong place for.

**Which package a presentation change is generated against** is the one it will
be served with: the newest for dev, the promoted one for a production candidate.
Since the bundle then applies to every data build of that shape and description,
validating against one validates against all.

## 5. What this changes, by role

| Role | Today | Under this proposal |
|---|---|---|
| model author | asks the frontend team to surface a new score | adds a presentation entry |
| designer | files an issue for a wording or palette change | edits the presentation; only the manifest regenerates |
| frontend developer | adds SQL, a type, a popup entry and a sidebar entry per layer | adds a capability when a genuinely new kind of drawing is needed |
| reviewer | reads three files to check one layer | reads one presentation entry, checked against the description in CI |

## 6. Alternatives considered

| Option | Cost | Why the proposal chooses otherwise |
|---|---|---|
| put the presentation in the data package | a legend fix reprocesses and republishes data | meaning travels with the data, appearance does not; the seam falls between them |
| separate documents for how a layer looks and how the catalogue is organised | a coordination problem between them, and a second contract to version | the website is one thing, so its interface is one document |
| adopt TerriaJS | a whole application's model inherited for a map that already exists | evaluated in `evaluation-terria-dbt.md`; not adopted, though its parameter vocabulary is taken |
| no capability list — draw whatever the manifest names | an unknown template fails in the browser, on the live site | the frontend declares what it can do; unsupported layers are skipped and reported |
| encode navigation and layout in the manifest | one specific UI baked into the data contract | the manifest describes data and capabilities; the frontend owns the visit |
| hand-write the manifest | the authored file and the data drift, which is the problem in §3 | the manifest is derived; only the presentation is written |

## 7. Scope and sequencing

| | Piece | Unblocks | Notes |
|---|---|---|---|
| F1 | the presentation grammar of Appendix A | everything below | |
| F2 | `ridescore generate` — package + presentation → a deployment bundle | CI checking a presentation with no database | put into service by proposal 0006 |
| F3 | CI check: every layer names a column that exists and a template the frontend declares | a broken layer caught before merge | needs F2 to run without a database |
| F4 | the frontend reads the manifest; the capability table replaces its hardcoded layers | new layers with no frontend change | |
| F5 | scaffold a presentation entry from a dataset description | authoring | offers only what the presentation does not mention, never rewrites an authored line, leaves machine-unknowable fields as markers that fail validation |
| F6 | level of detail as a presentation concern | zoom-appropriate geometry for the road network | today simplification is applied when data is built and cannot be undone, so a short block exists at no zoom |

## 8. Open questions

| | Question | Options | Who decides |
|---|---|---|---|
| 1 | How the presentation's files are split as it grows | one file per model plus a site-level file for names and ordering *(proposed)* / a single file | whoever writes F1 |

Everything else this proposal touches — field names, which templates exist
first — is settled by whoever writes F1 and F4.

## 9. How to comment

Posted on both repository wikis, since it constrains both. Comment on either.

**This proposal needs a named reviewer in `ridescoredc-website` before it
merges.** It defines a contract between two repositories and should not be
adopted on one person's reading.

Feedback that would change the design: §4.1 (what belongs in the presentation
rather than the package), §4.2 (the geography/source/layer vocabulary, which is
what the frontend maps onto directly), §4.3 and Appendix A (the grammar), §4.4
(what the frontend hardcodes).

Implementation detail, settled unless someone objects: field names, file
splitting, the initial set of templates.

---

## Appendix A. The presentation grammar

YAML. Two top-level keys: `collections`, which orders the sidebar, and `layers`.

### A.1 Collections

| Field | | |
|---|---|---|
| `id` | required | |
| `title` | required | what the sidebar shows |
| `layers` | required | layer ids, in the order they appear |

A layer named in no collection is not published, which is how a column is
described but kept off the map.

### A.2 Layers

| Field | | |
|---|---|---|
| `id` | required | the layer's name in the manifest and in a URL |
| `dataset` | required | the dataset the value comes from |
| `column` | required | the column drawn |
| `title` | optional | defaults to the column's title in its description |
| `description` | optional | defaults to the column's description |
| `render` | required | see A.3 |
| `popup` | optional | a list of entries, each `dataset` + `column`, with an optional `label` and `format` |
| `legend` | optional | defaults to the column's title and unit |
| `default_visible` | optional | defaults to `false` |
| `minzoom` / `maxzoom` | optional | |

### A.3 Render

`template` names a capability the frontend declares. The remaining fields are
whatever that template takes — a `scale` with a `type`, `domain` and `scheme`;
`width` or `radius` as zoom stops; a `null_value` giving a label and a colour for
rows with no value. A template's fields are part of the capability's definition,
so adding a template adds its fields.

**`null_value` is required on any layer whose column is nullable**, since a
missing value and a low value must not draw the same. The description says
whether a column is nullable, so this is checked rather than remembered.

### A.4 What the author never writes

| | Comes from |
|---|---|
| the geography a layer belongs to, and its shape | the dataset description |
| a column's unit, type and nullability | the dataset description |
| tile and query endpoint addresses, and layer names within them | the deployment |
| the identifier promoted into the map's feature id | the dataset description's key |

Anything in this table appearing in a presentation is an error, not an override.

### A.5 Reserved

A layer whose value depends on something the user supplies will carry a
`parameters` node and a delivery mode. It is reserved here so that
[[Proposal 0004|Proposal-0004]] extends this grammar rather than
changing it. Nothing in this proposal reads it.
