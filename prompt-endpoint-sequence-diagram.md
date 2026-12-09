# Prompt: endpoint sequence diagram (compact, low-context)

Copy below the line, replace `<ENDPOINT>` with one route or use case, e.g.
`POST /products`. One diagram per endpoint — never per module. Use a fresh chat each time.

---

Generate a summarized Mermaid sequence diagram for `<ENDPOINT>` in this TypeScript API, to be
imported into draw.io. Goal: the order of calls and the one decision that matters. Nothing
else. If the flow turns out to be a straight controller → service → repository pass-through
with no branching, external call or retry, say so and recommend not drawing it — the class
diagram already covers that.

## Discover cheaply — read at most two method bodies

```sh
rg -n --type ts "(get|post|put|patch|delete)\(['\"].*<path>" src
rg -n --type ts -A 25 "<handlerName>\s*\(" <controller file>
rg -n --type ts -A 30 "<serviceMethod>\s*\(" <service file>
rg -n --type ts -o "this\.\w+\.\w+\(" <controller file> <service file> | sort -u
```

Read the handler and the one service method it calls. That is the budget. Do not open the
repository implementation, the external services, or the ORM — you only need the name of the
call that crosses into them. Never echo code back to me.

## Lifelines

Lifelines are **runtime objects, so use the implementations**: `ProductServiceImpl`, not
`ProductService`. Interfaces never appear in a sequence diagram.

- Max **6 lifelines**: the caller (`actor`), the controller, the service, at most two
  collaborators (repository, external service), and the database or third party.
- Alias long names: `participant S as ProductServiceImpl`.
- **Stop at the first boundary.** One message into an external service or the database and
  one return; never draw their internals.

## Omit entirely

DTO construction, validation helpers, mappers, logging, metrics, guards and middleware, ORM
internals, dependency resolution, and every return that carries no information. Draw a return
arrow only when the value changes what happens next.

## Limits

Max **15 messages** and **2 blocks**. One error path only — the most likely one. If the flow
needs more, emit the main path and name the second diagram that would cover the rest.

## Syntax for draw.io

Open with `sequenceDiagram` then `autonumber`. Declare `actor Client` for the caller and
`participant S as ProductServiceImpl` for the rest.

| Line                      | Means                          |
| ------------------------- | ------------------------------ |
| `A->>B: call(args)`       | synchronous call               |
| `B-->>A: Result`          | return                         |
| `A-)B: notify()`          | async, nothing awaited         |
| `A->>A: validate(dto)`    | self-call                      |
| `Note right of S: text`   | note, `<br/>` for line breaks  |

Blocks close with `end`: `alt`/`else` for exclusive outcomes, `opt` for sometimes, `loop` for
repetition, `par` for concurrency.

**Activation:** use explicit `activate` / `deactivate`, and close them *after* `end`. The
`->>+` / `-->>-` shorthand breaks inside `alt` because Mermaid processes messages linearly and
each branch would deactivate the same lifeline twice.

Do not use `box`, `create`/`destroy participant`, links, or HTML beyond `<br/>`.

## Output

Write `<endpoint>-sequence.mmd`, raw with no code fences. Verify it parses:

```sh
npx @mermaid-js/mermaid-cli -i <endpoint>-sequence.mmd -o /tmp/p.png
```

Then reply with only: what you omitted (max 5 bullets) and any findings — calls made inside
loops, missing error handling, a repository reached directly from the controller, writes
outside a transaction. Do not restate the diagram in chat.

## Target format

```
sequenceDiagram
    autonumber
    actor Client
    participant C as ProductControllerImpl
    participant S as ProductServiceImpl
    participant I as InventoryService
    participant R as MongoProductRepository

    Client->>C: POST /products (CreateProductDto)
    activate C
    C->>S: create(dto)
    activate S

    S->>I: getStock(sku)
    activate I
    I-->>S: available: number
    deactivate I

    alt enough stock
        S->>R: create(data)
        activate R
        R-->>S: Product
        deactivate R
        S-)I: reserve(sku, qty)
        S-->>C: ProductResponseDto
        C-->>Client: 201 Created
    else out of stock
        S-->>C: OutOfStockError
        C-->>Client: 409 Conflict
    end

    deactivate S
    deactivate C
```

Start with the `rg` commands.
