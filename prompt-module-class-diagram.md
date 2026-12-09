# Prompt: module class diagram (compact, low-context)

Copy below the line, replace `<MODULE>` with the module path. Use a fresh chat per module.
If a module is large, point `<MODULE>` at a subfolder instead of widening the budget.

---

Generate a summarized Mermaid UML class diagram for the `<MODULE>` module of this TypeScript
API, to be imported into draw.io. Goal: show the layering and wiring, nothing else.

## Discover cheaply — do not read whole files

Work from the output of these, in order. Open a file only when the output is ambiguous, and
read declarations, not bodies. Never echo code back to me.

```sh
rg --files <MODULE>
rg -n --type ts "^\s*(export )?(abstract )?(class|interface) \w+" <MODULE>
rg -n --type ts "\b(extends|implements)\b" <MODULE>
rg -n --type ts -A 8 "constructor\(" <MODULE>
rg -n --type ts "useClass|provide|bind|register|@Module" <MODULE>
rg -n --type ts "from ['\"](\.\./|@|src/)" <MODULE>
rg -n --type ts -o "this\.\w+\.\w+\(" <MODULE> | sort -u
```

The fourth finds dependencies living outside the module. The last lists every method this
module calls on an injected field — that is how you get the consumed surface of an external
service without reading the service. For an inherited base, open its declaration file for the
signatures only; never read its implementation.

## Include

Repository / service / controller **interfaces** (`<<interface>>`), their implementations,
generic and abstract bases (`<<abstract>>`), the composition root, and the injection edges.

**Also include anything from outside the module that this module inherits from or has
injected** — the global `Repository<T>`, a shared abstract repository base, a service owned by
another module. These are the module's real coupling and belong on the diagram.

Stereotype them `<<external interface>>`, `<<external abstract>>` or `<<external service>>`,
declare them before the module's own classes so they land on one side, and show members by
what the module actually gets from them:

- **Bases the module inherits from** (`Repository<T>`, a shared abstract repository): show
  their member declarations, max 6. That contract is inherited by everything below it, so it
  is the most load-bearing content on the diagram. Mark abstract members with `*`. If the base
  has more than 6 members, keep the ones this module overrides or relies on.
- **External services that get injected**: show only the methods this module actually calls,
  max 4. That is the consumed surface, and it is the useful part — not the service's full API.
  If you cannot determine the calls, leave the box empty rather than guessing.
- **Anything else external**: collapsed, zero members.

**Stop at the first external box.** Read a base's declaration file for its signatures, but
never read its implementation, never draw what an external class itself extends, implements
or injects, and never draw an external implementation — only its contract. The module that
owns it is responsible for wiring it.

If more than four external services are injected into this module, draw them and report it as
a finding; that is coupling worth naming.

## Omit entirely — no boxes, no arrows

DTOs, entities, value objects, enums, mappers, schemas, framework base classes, generated or
model types, constructors, getters, setters, private helpers.

## Limits

8–12 boxes including the external ones. Max 4 members per box for the module's own classes,
preferring methods unique to this module over inherited CRUD; 6 for an inherited base, 4 for
the consumed surface of an external service. Boxes with no members are fine. Over budget:
drop members before dropping boxes, then emit the core diagram and name the second diagram
that would cover the rest — do not cram.

## Arrows

```
A <|-- B   B extends A
A <|.. B   B implements A
A o--  B   A has B injected
A ..>  B   A instantiates or only passes B
```

Two invariants: injection edges must end on an interface, and only the composition root may
point at an implementation. If the code breaks either, draw reality and report it as a
finding. Label generic inheritance `: extends (T = X)`.

## Syntax for draw.io

`classDiagram` then `direction LR`. Generics use tildes, never `<` `>`: `Repository~T~`,
`Promise~X[]~`; repeat the tildes in relations. No `namespace`, `note`, `click`, `style`,
`:::`, or HTML. Members use `+ - #`, trailing `*` abstract, trailing `$` static.

## Output

Write `<module>-class-diagram.mmd`, raw with no code fences. Verify it parses:

```sh
npx @mermaid-js/mermaid-cli -i <module>-class-diagram.mmd -o /tmp/p.png
```

Then reply with only: what you omitted (max 5 bullets) and any findings. Do not restate the
diagram in chat.

## Target format

```
classDiagram
    direction LR
    class Repository~T~ {
        <<external interface>>
        +findById(id) Promise~T~
        +findAll(filter) Promise~T[]~
        +create(data) Promise~T~
        +delete(id) Promise~boolean~
    }
    class BaseRepository~T~ {
        <<external abstract>>
        #Collection~T~ collection
        +findById(id) Promise~T~
        #toDomain(doc)* T
    }
    class PricingService {
        <<external service>>
        +quote(sku, qty) Promise~Money~
    }
    class XRepository {
        <<interface>>
        +findByFoo(foo) Promise~X~
    }
    class XRepositoryImpl {
        -XModel model
        +findByFoo(foo) Promise~X~
    }
    class XService {
        <<interface>>
        +create(dto) Promise~XResponse~
    }
    class XServiceImpl {
        -XRepository repository
        +create(dto) Promise~XResponse~
    }
    class XController {
        <<interface>>
    }
    class XControllerImpl {
        -XService service
        +post(req, res) Promise~void~
    }
    class XModule {
        <<composition root>>
    }
    Repository~T~ <|-- XRepository : extends (T = X)
    BaseRepository~T~ <|-- XRepositoryImpl : extends (T = X)
    XRepository <|.. XRepositoryImpl : implements
    XService <|.. XServiceImpl : implements
    XController <|.. XControllerImpl : implements
    XControllerImpl o-- XService : injected
    XServiceImpl o-- XRepository : injected
    XServiceImpl o-- PricingService : injected (other module)
    XModule ..> XControllerImpl : instantiates
    XModule ..> XServiceImpl : instantiates
    XModule ..> XRepositoryImpl : instantiates
```

Start with the `rg` commands.
