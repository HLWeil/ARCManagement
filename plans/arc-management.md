# ARC management stack

This page is a starting point for discussion. It lists the projects, the core
requirements and the shape of the public API.

## 1. Projects and how they connect

| Project | Public namespaces | Depends on | Native packages |
|---|---|---|---|
| `src/ARCBaseModel` | `ARCBaseModel` | Fable.Core | `arc-base-model` / `arc_base_model` |
| `src/PolyglotSQLite` | `PolyglotSQLite` | Microsoft.Data.Sqlite (.NET), better-sqlite3 (Node), stdlib `sqlite3` (Python) | `polyglot-sqlite` / `polyglot_sqlite` |
| `src/ARCManagement` | `ARCManagement` (Session, ManagedGraph, operation groups, DatasetYaml)<br>`ARCtrl` (workspace `ARC`) | ARCBaseModel, PolyglotSQLite, YAMLicious | `arc-management` and `arc-management/arctrl` / `arc_management` and `arc_management.arctrl` |

- All three libraries target .NET Standard 2.0 and are transpiled with Fable to
  JavaScript/TypeScript and Python. Native callers use the packages directly
  and never touch generated files or Fable helpers.
- The packages share one copy of the model classes, so an object created with
  `arc-base-model` is accepted by `arc-management`.

## 2. Core requirements

These are numbered so they can be referenced in discussion.

**Base model**

- **B1** Implements the shared entities and the three base profiles (process
  provenance, semantic designation, administrative) as in `docs/spec/`. One
  `Dataset` type carries the properties of all profiles and can nest
  recursively.
- **B2** Values are immutable. Properties are getter-only, collections are
  frozen, and edits create copies.
- **B3** IDs are optional. The base model never generates or infers them.
- **B4** Values, object references, order and duplicates are kept as supplied.
  There is no deduplication or merging by name or ID.
- **B5** No storage, graph indexes, traversal, codecs or IO in this layer.
- **B6** Works natively in .NET, JS/TS and Python: plain options, numbers,
  arrays/tuples and domain-named alternatives instead of generic unions.
- **B7** All of the base types inherit from `EntityObject`, which carries `Type`, `Id`, `AdditionalTypes` and
  extension properties. The extension property values are the set of values depictable in json or sql.

**Management**

- **M1** A session owns one SQLite connection, either in memory or in a file.
- **M2** One database holds many ARC entries. Each entry is a graph with exactly
  one root Dataset. Domain IDs are scoped to one entry.
- **M3** An entry can also hold standalone objects that the root does not reach.
  They persist in SQLite but are not exported to files.
- **M4** SQL is the source of truth. Reads return fresh immutable values, and a
  value never changes after it is returned.
- **M5** Every operation runs in one transaction. A failure changes nothing, and
  an operation that changes nothing leaves no history entry. Commits from other
  connections are picked up automatically.
- **M6** Undo/redo is linear, stored in SQLite and survives closing and
  reopening, including on another runtime.
- **M7** Edits take base model objects and return updated immutable objects.
  Supplied objects are never modified. Missing IDs are assigned only to the
  stored copies.
- **M8** Every write is validated. Link targets must exist with the right kind,
  the root cannot be deleted, and deletion cascades or is blocked by fixed rules.
- **M9** The API and the database format are the same on all three runtimes.

**Codecs**

- **F1** A detached YAML codec (ProcessCore shape) reads and writes Datasets
  without SQL, IO or ID assignment.

## 3. Immutable base model

The 13 entity classes are `Dataset`, `Process`, `Sample`, `Data`, `Recipe`,
`FormalParameter`, `Annotation`, `Descriptor`, `DefinedTerm`, `DefinedTermSet`,
`Agent`, `Organization` and `ScholarlyArticle`. All derive from `EntityObject`,
which also represents generic typed objects and carries `Id`, `AdditionalTypes`
and extension properties. Spec alternatives are `AnnotationValue`,
`EntityReference`, `RecipeIntendedUse` and `DefinedTermSetReference`.

Constructors take the required fields, and optional fields are named arguments.
Each property has a static `with<Property>` copy.

```fsharp
open ARCBaseModel

let leaf = Sample("leaf 1")
let renamed = Sample.withName(leaf, "leaf 1a")              // new object, leaf is unchanged
let temperature = Annotation("temperature", value = AnnotationValue.Number 21.5, unit = "°C")
let measurement = Process("measurement", input = EntityReference.Sample renamed, parameterValues = [temperature])
let root = Dataset(["my-arc"], title = "Drought study", processes = [measurement], conformsTo = ["process-provenance"], id = "./")
```

Constructors and copies cannot build cycles. Cycles come from management links
and from YAML `@id` references.

## 4. PolyglotSQLite

A small portable SQLite library: connections, the five SQLite value types,
statements, nested transactions and table CRUD on .NET, Node and Python. It knows
nothing about ARCs. ARCManagement is its only consumer here. See
[the PolyglotSQLite guide](../docs/project/polyglot-sqlite.md).

## 5. ARC session (`ARCManagement.Session`)

A session is a database of ARC entries. It is in memory or a file.
`createFile` only creates a new file. `openFile` only opens a schema version 5
database and never migrates.

```fsharp
open ARCManagement

use session = ARCSession.createFile "collection.sqlite"  // or Session.createInMemory() / Session.openFile path
let graph = session.createArc(root)                   // stores a copy, root itself stays unchanged
let imported = session.importYaml(yamlText)           // decode and store as a second entry
for arcGraph in session.ARCs do                     // metadata only, no graph is loaded
    printfn "%s -> root %s" arcGraph.ArcId arcGraph.RootEntityId
let same = session.openArc(graph.ArcId)               // the same ManagedGraph while it is open
```

- `ArcId` is generated by the repository and is independent of the root's ID.
- `graph.Model` is the current root Dataset with everything it reaches.
- Closing a graph or the session never exports. Values already returned stay
  valid.

## 6. Editing a graph (`ManagedGraph`)

Each ARCGraph has a `History`, through which Actions are undone and redone. 

To edit the model, we have one operation group per entity type, plus `Entity` for generic
objects and extension properties, available through static classes. Every group follows the same
pattern:

| Member | Returns | Meaning |
|---|---|---|
| `create(required args)` | stored value | Create from the required fields |
| `add(value)` | stored value | Insert a new object graph. An existing ID fails |
| `upsert(value, ?recursive)` | stored value | Insert, or replace the object's own fields. Nested stored objects are only linked unless `recursive` is true |
| `get(id)`, `list()` | value(s) | Read current state |
| `delete(value)` | unit | Delete with cascade and protection rules |
| `set<Property>(value, replacement)` | updated value | Change one property. An option clears it |
| `add<Item>` / `remove<Item>(value, target)` | updated value | Change one occurrence in a collection |

Subjects are identified by their `Id`. A setter applies to the current stored
state, so an older value is a valid handle and does not overwrite newer fields.

```fsharp
let graph = session.createArc(Dataset(["process-provenance"], ["my-arc"]))

// Standalone objects: stored in the entry, not reachable from the root yet
let sample = graph.Sample.create("leaf 1")                // Id assigned to the stored copy
let step = graph.Process.create("measurement")
let linked = graph.Process.setInput(step, Some(EntityReference.Sample sample))
graph.HasSessionOnlyObjects                               // true

// Put them into the hierarchy
let root' = graph.Dataset.addProcess(graph.Model, linked)
graph.HasSessionOnlyObjects                               // false

// An older value is fine as a handle: the input set above is kept
let renamed = graph.Process.setName(step, "measurement 1")

// Bring your own objects: new nested objects are inserted, the sample's own fields replaced
let annotated = Sample.withAdditionalProperties(sample, [Annotation("leaf area", value = AnnotationValue.Number 12.0)])
let stored = graph.Sample.upsert(annotated)

// Generic objects and extension properties
let device = graph.Entity.create("Instrument")
let device' = graph.Entity.setProperty(device, "serial", Entity.Text "SN-42")
```

Each call is one transaction and, if it changes something, one history entry:

```fsharp
graph.History.undo()                    // reverts the last operation
graph.History.redo()
let arcId = graph.ArcId
session.close()

use later = Session.openFile "collection.sqlite"
let resumed = later.openArc(arcId)
resumed.History.CanUndo                 // true: history survives the restart
```

The same calls from native code:

```js
import { Session } from "arc-management";
import { Dataset } from "arc-base-model";
const graph = Session.createInMemory().createArc(new Dataset(["process-provenance"], ["my-arc"]));
const sample = graph.Sample.setName(graph.Sample.create("leaf"), "leaf 1");
```

```python
from arc_management import Session
from arc_base_model import Dataset
graph = Session.create_in_memory().create_arc(Dataset(["process-provenance"], ["my-arc"]))
sample = graph.Sample.set_name(graph.Sample.create("leaf"), "leaf 1")
graph.Sample.upsert(sample, recursive=True)
```

## 7. YAML and workspace

```fsharp
let text = DatasetYaml.encode(root)       // detached: no SQL, no IO, no IDs assigned
let copy = DatasetYaml.decode(text)       // equal IDs in one document are one object
let exported = graph.toYaml()             // root graph only, with every managed ID

open ARCtrl
use arc = ARC.create("./my-arc", root)    // creates .arc/arc.sqlite and owns its session
let s = arc.Sample.create("leaf 2")       // same operation groups as ManagedGraph
arc.save()                                // writes arc.yml; history and standalone objects stay in SQLite
use reopened = ARC.openFolder("./my-arc", "auto")   // "auto", "sql" or "yml" decides on conflicts
```

`ARC.bind(graph, folder)` and `ARC.importFolder(session, folder)` attach a folder
to an entry in a shared session.

## 8. Open work and discussion points

Points worth discussing:

- **Grouping operations.** Each call is its own transaction and undo step, and
  there is no public way to group several calls into one step. Do editors need
  that?
- **Identity across reads.** Two reads may return distinct objects for the same
  entity. Callers compare by `Id`. Is that enough for UI consumers?
- **Cross-ARC queries.** All entries share one database, but there is no public
  query API across them.

Out of scope: shared mutable entities, selective undo, collaborative editing,
browser SQLite, remote database servers and schema migrations.
