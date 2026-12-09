# TypeScript API class diagrams in Mermaid (draw.io flavour)

Companion to the three diagram files, each of which answers one question and imports
separately into draw.io:

| File                     | Question it answers                                            |
| ------------------------ | -------------------------------------------------------------- |
| `class-diagram.mmd`      | How is the products module layered and wired?                   |
| `contracts-diagram.mmd`  | What data shapes cross the module boundary?                     |
| `relations-legend.mmd`   | What does each arrow mean?                                      |

Everything here is plain Mermaid `classDiagram` syntax, which draw.io can import directly.

## 1. Importing into draw.io

1. Open draw.io / diagrams.net.
2. Menu **Extras → Edit Diagram…** is *not* the one you want. Use **Arrange → Insert → Advanced → Mermaid…**
   (in newer builds it is the `+` toolbar button → **Advanced → Mermaid**).
3. Paste the raw contents of one `.mmd` file (no ``` fences) and press **Insert**.
4. The result is a set of real draw.io shapes and connectors, so you can move, restyle and extend them.

If draw.io is running an older bundled Mermaid and the import fails, remove `direction LR`
first — that is the only line in the file that depends on a recent Mermaid version.

## 2. Answering your actual question

```ts
interface Repository<T> { ... }
interface ProductRepository extends Repository<Product> { ... }   // only declarations
class MongoProductRepository implements ProductRepository { ... }  // the implementation
```

In UML there are two different arrows, and which one you use depends on whether the middle
layer is an **interface** or an **abstract class**:

| TypeScript                       | UML name        | Mermaid  | Looks like                  |
| -------------------------------- | --------------- | -------- | --------------------------- |
| `interface B extends A`          | generalization  | `A <|-- B` | solid line, hollow triangle |
| `class B extends A`              | generalization  | `A <|-- B` | solid line, hollow triangle |
| `class B implements A`           | realization     | `A <|.. B` | dashed line, hollow triangle |

So: `extends` (interface→interface **or** class→class) is always the **solid** arrow,
`implements` is the **dashed** one. The triangle always points at the parent/contract.

If your middle layer only has method declarations and no bodies, it is almost certainly an
`interface` (or an `abstract class` with only abstract members). Both are drawn as a box with
a stereotype on top:

```
<<interface>>      <<abstract>>      <<enumeration>>      <<service>>
```

Any `<<...>>` text works — draw.io renders whatever you write, so you can use `<<dto>>`,
`<<controller>>`, `<<entity>>` to label your layers.

### Variant: middle layer is an abstract class

If `ProductRepository` is an abstract class (so `extends`, like in your snippet), it becomes:

```mermaid
classDiagram
    class Repository~T~ {
        <<interface>>
        +findById(id) Promise~T~
    }
    class ProductRepository {
        <<abstract>>
        #Db db
        +findById(id) Promise~Product~
        +findBySku(sku)* Promise~Product~
    }
    class ProductRepositoryImplementation {
        +findBySku(sku) Promise~Product~
    }

    Repository~T~ <|.. ProductRepository : implements (T = Product)
    ProductRepository <|-- ProductRepositoryImplementation : extends
```

Note the second arrow is solid now, because `class ... extends class` is generalization.

## 3. Members: visibility, type, static, abstract

Inside a `class { }` block, one member per line:

```
+public      -private      #protected      ~package/internal
```

| What you want              | Write                          | Renders as                |
| -------------------------- | ------------------------------ | ------------------------- |
| public field               | `+string name`                 | `+string name`            |
| private field              | `-Date createdAt`              | `-Date createdAt`         |
| protected field            | `#Logger logger`               | `#Logger logger`          |
| method with return type    | `+findById(id) Promise~T~`     | `+findById(id) : Promise<T>` |
| static member              | `+fromEntity(dto)$ Foo`        | underlined                |
| abstract method            | `+toDomain(doc)* T`            | *italic*                  |

Method parameters are free text, so `+update(id: string, dto: UpdateProductDto) Promise~Product~`
is valid if you prefer full TypeScript signatures.

**Generics use tildes, not angle brackets.** `<` and `>` break the parser:

```
class Repository~T~          ->  Repository<T>
+findAll() Promise~T[]~      ->  findAll() : Promise<T[]>
```

When you reference a generic class in a relationship, repeat the tildes:
`Repository~T~ <|.. BaseRepository~T~`. Mermaid has no way to express "binds T to Product",
so the convention used in `class-diagram.mmd` is a label: `: extends (T = Product)`.

## 4. Relationship arrows

| Mermaid   | UML            | Use it for                                                |
| --------- | -------------- | --------------------------------------------------------- |
| `A <|-- B` | generalization | `class B extends A`, `interface B extends A`              |
| `A <|.. B` | realization    | `class B implements A`                                    |
| `A *-- B`  | composition    | B cannot exist without A (value object inside an entity)  |
| `A o-- B`  | aggregation    | A holds a reference to B (injected dependency)            |
| `A --> B`  | association    | A knows about B                                           |
| `A ..> B`  | dependency     | A merely uses B as a parameter / return type (DTOs)       |

Direction matters: the arrowhead is on the side of the symbol. `A <|-- B` means *B inherits A*.
Labels go after a colon: `ProductService o-- ProductRepository : injected (DI)`.

Cardinality is written as quoted strings on each end:

```
Order "1" *-- "0..*" OrderItem : contains
```

## 5. Modules with an interface + implementation at every layer

When controllers and services each have a contract and an implementation, the diagram has
three bands. The rule that makes it readable: **every injection arrow lands on an interface,
never on an implementation.** The only edges touching the concrete classes come from the
composition root — the module file where the DI container is wired.

```
ProductController  <|..  ProductControllerImpl  --o  ProductService
ProductService     <|..  ProductServiceImpl     --o  ProductRepository
ProductRepository  <|..  MongoProductRepository

ProductModule  ..>  all three Impl classes       (the only place that knows them)
```

Naming conventions (`IProductService` + `ProductService`, or `ProductService` +
`ProductServiceImpl`) change nothing structurally. The `<<interface>>` stereotype, not the
name, tells the reader which box is the contract.

### Dependencies that live outside the module

The global `Repository<T>`, a shared abstract base, and services owned by other modules all
belong on the diagram — they are the module's real coupling. Stereotype them
`<<external interface>>`, `<<external abstract>>` or `<<external service>>`, declare them
before the module's own classes so they sit on one side, and show members according to what
the module gets from them:

- **Inherited bases keep their declarations** (max ~6). That contract is inherited by every
  repository below it, so it is the most load-bearing content on the diagram. Hiding it would
  make the subclasses look emptier than they are.
- **Injected external services show only the methods this module calls** (max ~4). The
  consumed surface is the useful part; the service's full API belongs to its own module's
  diagram.
- Anything else external stays collapsed with no members.

Then **stop at the first external box**: read a base's declaration file for signatures but not
its implementation, never draw what an external class itself extends, implements or injects,
and never draw an external implementation — only its contract, because the owning module is
responsible for wiring it. That boundary is what keeps the box count flat while still showing
every edge that leaves the module.

Rules of thumb:

- Place each contract/implementation pair side by side so the `<|..` arrow stays short. The
  long arrows should be the injection ones, because those carry the architecture.
- DTOs connect with dependency arrows (`..>`), not inheritance — they are data shapes crossing
  the boundary, not part of the hierarchy. Give them their own diagram when there are many.
- Don't draw every field. Show the ones that carry meaning for the structure you are explaining.
- A box with no members at all is valid UML (elision) and is the right choice when the point
  is the relationships. `contracts-diagram.mmd` uses a collapsed `ProductService` for this.
- One diagram per module, roughly a dozen boxes max. If every module repeats the same
  hierarchy, draw the pattern once with placeholder names and list the modules in a table.

## 6. Sequence diagrams for the same module

See `sequence-diagram.mmd`. A class diagram shows what the module *is*; a sequence diagram
shows what happens during **one** request. Scope it to a single use case or endpoint — "POST
/products", not "the products module" — and keep it to six or seven lifelines.

The crucial difference: **lifelines are runtime objects, so they are the implementations.**
`ProductService` the interface never appears; `ProductServiceImpl` does. Interfaces are a
compile-time concern and a sequence diagram has no compile time.

```
sequenceDiagram
    autonumber                      optional message numbering
    actor Client                    stick figure, for a human or external caller
    participant S as ProductService alias keeps long names off the diagram

    A->>B: call(args)               solid arrow, synchronous call
    B-->>A: Result                  dashed arrow, return
    A-)B: fireAndForget()           open arrowhead, async / no reply awaited
    A->>A: validate(dto)            self-call, drawn as a loop back
    activate B / deactivate B       the execution bar on the lifeline
    Note right of S: text           use <br/> for line breaks
```

Blocks wrap a range of messages and all close with `end`:

| Block   | Use for                                        |
| ------- | ---------------------------------------------- |
| `alt` / `else` | mutually exclusive outcomes (success vs error) |
| `opt`   | something that happens only sometimes          |
| `loop`  | repetition, labelled with the condition        |
| `par`   | calls issued concurrently                      |

**The one gotcha:** the `->>+` / `-->>-` activation shorthand breaks inside `alt`, because
Mermaid processes messages linearly and each branch would deactivate the same lifeline again.
Use explicit `activate` / `deactivate` and close them *after* `end`, as the example does.

Draw it only when the order of calls is the point — a fan-out to several services, a retry, a
transaction boundary, an error path. If the flow is just controller to service to repository
and back, the class diagram already said it.

## 7. Keeping the diagrams honest

Render a `.mmd` file to an image before trusting it:

```sh
npx @mermaid-js/mermaid-cli -i class-diagram.mmd -o preview.png -w 2200 -b white
```

A syntax error fails the render, so this doubles as a parser check before you paste into
draw.io. The `preview-*.png` files in this folder were produced that way.
