# ddd-aggregates

An opinionated [Claude Skill](https://agentskills.io/specification) for designing aggregate roots in a Domain-Driven Design project on Quarkus. When an AI coding agent is creating or modifying a domain class that represents a concept with invariants, this skill loads into context and tells it the shape that makes the aggregate enforce its own rules — **as a plain POJO**, with the persistence-layer JPA entity living separately in `<bc>.infrastructure`.

The full guidance lives in [`SKILL.md`](./SKILL.md). The short version:

- **The aggregate is a plain POJO.** Zero `jakarta.persistence.*` imports. No `@Entity`, no `@Id`, no `@Version`, no `@Embedded`, no `extends PanacheEntity`. Domain depends on nothing in your code (per `ddd-foundations`). The persistence-layer JPA entity is a *separate class* in `<bc>.infrastructure`; the repository implementation translates between them (per `ddd-repositories`).
- **The aggregate enforces its own invariants.** No public fields, no setters, no separate `*Validator` class. Mutation is through named domain methods that check preconditions and either succeed in full or throw.
- **Construct via a static factory** (`Order.place(...)`) — never `new Order()` from outside. Constructor is `private`. The factory validates inputs and returns a fully-valid aggregate.
- **Provide a `rehydrate(...)` static method** the persistence layer calls to reconstruct an existing aggregate from stored state. The rehydration path trusts data already passed validation (no `OrderPlaced` re-emitted).
- **Reference other aggregates by ID, never by object.** `CustomerId customerId`, not `Customer customer`. Object references drag the other aggregate into your transaction (one-aggregate-per-transaction violation).
- **Use typed ID wrappers** (`record OrderId(UUID value) {}`) at API surfaces so `placeOrder(OrderId, CustomerId)` can't be called with arguments swapped. (Defined in `ddd-value-objects`.)
- **Carry a plain `long version` field** on the aggregate for optimistic locking. The persistence-layer entity has `@Version`; `OptimisticLockException` translates to 409 Conflict (per `quarkus-rest`).
- **Hold value objects as plain fields** (`private Money total;`) — no `@Embedded` on the aggregate. The persistence-layer entity is the one with `@Embedded` (or with split columns).
- **Raise domain events from inside the aggregate; dispatch them from the application service** at `AFTER_SUCCESS` (per `ddd-services` and `ddd-domain-events`).
- **One aggregate per transaction.** If two need consistent change, the model is wrong — use an event handler in a separate transaction.

The skill also ships an Excuse / Reality table for resisting the rationalizations captured in baseline pressure tests: "Quarkus + Panache active record makes public fields idiomatic — `@Entity public class Order extends PanacheEntity` is the framework-suggested shape," "mapping the aggregate to a separate JPA entity duplicates the field list — DRY says one type," "Hibernate needs a no-arg constructor — records and POJOs with `private` constructors won't work," "private fields + static factory + typed `CustomerId` + `Money` value object feels like over-engineering for a CRUD-shaped service," "validation belongs in a separate `Validator` class for testability."

## Installation

The skill is a single `SKILL.md` file with YAML frontmatter. Drop the directory containing it into your agent's skills location.

### Claude Code

User-level (active across every project):

```bash
git clone https://github.com/jeremyrdavis/ddd-aggregates.git ~/.claude/skills/ddd-aggregates
```

Project-level (active only in one project):

```bash
git clone https://github.com/jeremyrdavis/ddd-aggregates.git <your-project>/.claude/skills/ddd-aggregates
```

### Other agents

| Agent | Skills directory |
|---|---|
| Codex | `~/.agents/skills/ddd-aggregates/` |
| Copilot CLI | follow Copilot's plugin install docs; the skill is loaded by the same `Skill` tool |
| Gemini CLI | follow Gemini's `activate_skill` docs |

Only the directory containing `SKILL.md` is required. The other files in this repo (`README.md`, `LICENSE`) are repo metadata and don't affect skill loading.

## How triggering works

Agents read the `description:` field in `SKILL.md`'s YAML frontmatter to decide whether to load the body of the skill into context. The current trigger fires when the agent is:

- designing or modifying an aggregate root (a domain class representing a concept with invariants)
- picking the identity strategy (typed UUID wrapper, externally-assigned, or — only when the ID has no domain meaning — a plain `Long`)
- writing a factory method or the `rehydrate(...)` static method the persistence layer reconstructs from
- declaring fields and their visibility, or enforcing a state-machine transition
- choosing how to reference another aggregate (always by ID)
- adding a `long version` field for optimistic locking
- raising a domain event from inside the aggregate
- reviewing a diff with **any `jakarta.persistence.*` import or Panache extension on a class in `<bc>.domain`** (a category error — persistence types live in `<bc>.infrastructure`, covered by `ddd-repositories`)
- reviewing a diff with public mutable fields, setters on aggregates, separate `*Validator` companions, or direct cross-aggregate object references

If you want to broaden or narrow that trigger, edit the `description:` field — that's the part agents read every time.

## Companion skills

This skill assumes the layering and term definitions from `ddd-foundations` and pairs with the rest of the DDD bucket:

- **[ddd-foundations](https://github.com/jeremyrdavis/ddd-foundations)** — the layering map (`domain` / `application` / `infrastructure` / `interfaces.rest`) and the package this aggregate lives in.
- **[ddd-value-objects](https://github.com/jeremyrdavis/ddd-value-objects)** — the `Money`, `OrderId`, `CustomerId` types this aggregate embeds and references.
- **[ddd-services](https://github.com/jeremyrdavis/ddd-services)** — application service vs domain service: which one orchestrates this aggregate.
- **[ddd-repositories](https://github.com/jeremyrdavis/ddd-repositories)** — the `OrderRepository` interface that loads and saves this aggregate.
- **[ddd-domain-events](https://github.com/jeremyrdavis/ddd-domain-events)** — what `OrderPlaced` / `OrderCancelled` look like and how the application service dispatches them at `AFTER_SUCCESS`.
- **[quarkus-skill-persistence](https://github.com/jeremyrdavis/quarkus-skill-persistence)** — `@Transactional` placement, the 409 mapping for `OptimisticLockException`, Dev Services for testing.
- **[quarkus-skill-testing](https://github.com/jeremyrdavis/quarkus-skill-testing)** — pure-JVM unit tests for the aggregate's invariants (no `@QuarkusTest`, no Dev Services — the aggregate is a plain Java object).

## Authoring methodology

This skill was developed and verified using the [`superpowers:writing-skills`](https://github.com/anthropics/claude-code-plugins) RED-GREEN-REFACTOR workflow:

1. **RED** — run a multi-pressure scenario against a subagent without the skill loaded; capture the verbatim wavering rationalizations the agent almost acted on (Panache-public-fields-are-idiomatic, over-engineering-for-CRUD, Validator-class-for-testability).
2. **GREEN** — write the skill addressing those specific rationalizations; re-run; verify the agent now picks the right shape and cites the rule.
3. **REFACTOR** — capture any new rationalizations that surface and add them to the rule list, the Anti-patterns table, or the Excuse / Reality table.

The Excuse / Reality table is built from the rationalizations real subagents produced in baseline tests, plus the post-revisit POJO-discipline rationalizations: "the active-record shape is what the framework suggests," "mapping the aggregate to a separate JPA entity duplicates the field list — DRY says one type," "Hibernate needs a no-arg constructor — records and POJOs with `private` constructors won't work." The defeater for all three is the same: domain depends on nothing, the persistence-layer entity is a separate class in `<bc>.infrastructure`, and the repository implementation translates.

## License

MIT — see [`LICENSE`](./LICENSE).

## Contributions

PRs welcome, especially:

- Pressure-test scenarios that surface rationalizations the current skill doesn't address (compliance/auditor framing for "auditor requires every entity to have a setter for ETL," internal-precedent / cargo-cult, exhaustion).
- Coverage for aggregate evolution: schema changes, splitting an aggregate, merging two, deprecating a state in the state machine.
- Guidance for non-Hibernate aggregates (Mongo Panache, in-memory test doubles).

When proposing a rule change, please include the pressure scenario you used to validate it.
