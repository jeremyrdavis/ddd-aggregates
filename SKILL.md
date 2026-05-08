---
name: ddd-aggregates
description: >
  Use when designing or modifying an aggregate root in a Quarkus DDD project — picking the identity strategy
  (UUID, typed ID wrapper, Long), writing a factory method, declaring fields and their visibility, enforcing an
  invariant inside the root, choosing how to reference another aggregate, mapping a value object via @Embeddable,
  adding @Version for optimistic locking, or raising a domain event from inside the aggregate. Trigger on
  @Entity classes, public mutable fields on persistent classes, setters on aggregates, *Validator companions,
  direct references between aggregate roots (e.g. Customer customer field on Order), or new(...) calls on an
  aggregate from outside. Excludes the layering and term definitions (use ddd-foundations), value-object internal
  shape (use ddd-value-objects), domain-event payload and dispatch rules (use ddd-domain-events), and the
  Quarkus mechanics of @Transactional placement and Dev Services (use quarkus-persistence).
---

# DDD Aggregates Skill

How to design an aggregate root in a Quarkus DDD project. The aggregate is the unit that enforces its own
invariants and the boundary of one transaction.

**Foundational principle.** The aggregate enforces its own invariants. Anything outside the aggregate that
"validates" or "checks before mutating" is a signal that the invariant does not actually live in the aggregate.
The aggregate's public surface is the set of legal operations; private state plus domain methods is how you
guarantee that surface is exhaustive. Public fields, public setters, and external `*Validator` classes are
different shapes of the same anti-pattern: they let invalid state exist as long as nobody asks.

**Red Flags — STOP if you find yourself thinking:**

- About to declare a `public` mutable field on an `@Entity` class (`public Status status;`).
- About to add a `setStatus(...)` (or any other setter) on an aggregate root.
- About to add a separate `*Validator` class that "checks the entity is valid" before persistence.
- About to reference another aggregate root by object (`Customer customer` field) instead of by ID
  (`CustomerId customerId`).
- About to call `new Order(...)` from a service method instead of `Order.place(...)` (or another named factory).
- About to use `Long id` for an aggregate whose identity has domain meaning (UUID generated upstream, externally
  assigned identifier, typed-wrapper requirement).
- About to put `@Transactional` on a method *inside* the aggregate — the aggregate doesn't know about transactions.
- "It's a small / CRUD-shaped service — the rich-aggregate ceremony is over-engineering."
- "Panache's idiom is public fields — why fight the framework?"

If any of these surface, re-read Core Rules and Excuse / Reality before typing.

---

## When to Use

- Designing a new aggregate root or modifying an existing one.
- Picking the identity strategy: `Long` via `PanacheEntity` vs UUID / typed wrapper via `PanacheEntityBase`.
- Writing the factory method that constructs a valid initial state.
- Deciding whether an invariant lives in the aggregate or somewhere else.
- Choosing how to reference another aggregate root (always by ID).
- Embedding a value object via `@Embedded` + `@Embeddable`.
- Adding `@Version` for optimistic locking.
- Raising a domain event from inside an aggregate when state changes.

**Out of scope**: layering and package placement (use `ddd-foundations`); the internal shape and equality of
value objects (use `ddd-value-objects`); domain-event payload conventions and CDI dispatch (use
`ddd-domain-events`); `@Transactional` placement and Dev Services (use `quarkus-persistence`); the
Quarkus mechanics of `@Embeddable` records and Panache base classes (covered in `quarkus-persistence` — the
*choice* of `PanacheEntity` vs `PanacheEntityBase` for an aggregate is here).

---

## Core Rules

1. **The aggregate is the only entry point to its internal state.** No public fields, no setters. Mutation
   happens through named domain methods (`cancel()`, `markFulfilled()`, `addLine(...)`) that enforce the
   invariants of that operation.
2. **Private state, public domain methods.** Fields are `private`; expose what callers need via accessor methods
   (`status()`, `total()`) — not via getters that mirror every field. The aggregate decides what's visible.
3. **Construct via a static factory, not `new`.** A method like `Order.place(id, customerId, lines)` validates
   inputs and returns a fully-constructed, valid aggregate. The constructor is `protected` (Hibernate needs a
   no-arg constructor); external callers never see it.
4. **The factory enforces creation invariants.** Empty line list? Mixed currencies? Missing customer ID? The
   factory throws — it does not return a partially valid aggregate that a downstream `validate()` will repair.
5. **Domain methods enforce transition invariants.** `cancel()` checks the current state and throws if cancellation
   is illegal *before* mutating. Each method states its precondition and either succeeds in full or throws — no
   half-applied state changes.
6. **Reference other aggregates by ID, never by object.** `CustomerId customerId`, not `Customer customer`. Object
   references drag the other aggregate into your transaction (one-aggregate-per-transaction violation), conflate
   identity with reachability, and turn aggregate boundaries into JPA association graphs.
7. **Use typed ID wrappers when the ID has domain meaning.** `record OrderId(UUID value) {}`. The wrapper makes
   `placeOrder(OrderId, CustomerId)` impossible to call with arguments swapped. Prefer it over raw `UUID`/`Long`
   parameters that are easy to confuse.
8. **Use `PanacheEntity` for `Long` ids; `PanacheEntityBase` for UUIDs and typed IDs.** `PanacheEntity` gives a
   generated `Long id` for free; `PanacheEntityBase` lets you declare your own `@Id` (UUID, typed wrapper,
   composite key). The choice belongs at the aggregate level — pick one strategy per aggregate and stick to it.
9. **`@Version` on the aggregate root for optimistic locking.** A `Long version` field with `@Version` lets
   Hibernate detect concurrent modifications and throw `OptimisticLockException`, which an `ExceptionMapper`
   translates to 409 Conflict (per `quarkus-rest`). Skip versioning only if the aggregate is genuinely
   single-writer.
10. **Embed value objects with `@Embeddable` + `@Embedded`.** `Money`, `Address`, `EmailAddress` are value
    objects — no identity, equality by value, immutable. Annotate as `@Embeddable` records and embed in the
    aggregate with `@Embedded`. Validation lives in the canonical constructor (covered by `ddd-value-objects`).
11. **Raise domain events from inside the aggregate; dispatch them from the application service.** When `cancel()`
    succeeds it appends an `OrderCancelled` to a `pendingEvents` list inside the aggregate. The application
    service drains that list and publishes after the transaction commits (`AFTER_SUCCESS` — see
    `ddd-domain-events`).
12. **One aggregate per transaction.** A `@Transactional` use case loads, mutates, and persists *one* aggregate
    plus its embedded value objects. If two aggregates need to change consistently, the model is wrong — use a
    domain event and `AFTER_SUCCESS` to update the second one in a separate transaction.
13. **No `@Transactional` inside an aggregate.** The aggregate doesn't know about transactions. The application
    service owns the boundary (covered by `quarkus-persistence`).

---

## Canonical Example

The `Order` aggregate root in a `com.example.orders.domain` package, exercising every Core Rule above.

```java
package com.example.orders.domain;

import jakarta.persistence.*;
import io.quarkus.hibernate.orm.panache.PanacheEntityBase;
import java.util.*;

@Entity
@Table(name = "orders")
public class Order extends PanacheEntityBase {

    @Id
    public UUID id;                                   // typed UUID identity (Rule 8)

    @Version
    public Long version;                              // optimistic lock (Rule 9)

    private CustomerId customerId;                    // reference by ID, not by Customer (Rule 6, 7)

    @ElementCollection
    @CollectionTable(name = "order_lines", joinColumns = @JoinColumn(name = "order_id"))
    private List<OrderLine> lines = new ArrayList<>();

    @Enumerated(EnumType.STRING)
    private Status status;

    @Embedded
    private Money total;                              // value object (Rule 10)

    @Transient
    private final List<DomainEvent> pendingEvents = new ArrayList<>();

    public enum Status { PLACED, FULFILLED, CANCELLED }

    protected Order() {}                              // for Hibernate only (Rule 3)

    /**
     * Static factory — the only public way to bring a new Order into existence.
     * Enforces creation invariants (Rule 4).
     */
    public static Order place(OrderId id, CustomerId customerId, List<OrderLine> lines) {
        if (lines == null || lines.isEmpty())
            throw new IllegalArgumentException("an order must have at least one line");
        Currency currency = lines.get(0).unitPrice().currency();
        if (!lines.stream().allMatch(l -> l.unitPrice().currency().equals(currency)))
            throw new IllegalArgumentException("all lines must share a currency");

        Order o = new Order();
        o.id = id.value();
        o.customerId = customerId;
        o.lines = List.copyOf(lines);
        o.status = Status.PLACED;
        o.total = lines.stream()
            .map(OrderLine::lineTotal)
            .reduce(new Money(java.math.BigDecimal.ZERO, currency), Money::plus);
        o.pendingEvents.add(new OrderPlaced(id, customerId));   // raise event (Rule 11)
        return o;
    }

    /**
     * Transition method — enforces the state-machine invariant (Rule 5).
     */
    public void cancel() {
        if (status == Status.FULFILLED)
            throw new OrderCancellationNotAllowedException(new OrderId(id));
        this.status = Status.CANCELLED;
        this.pendingEvents.add(new OrderCancelled(new OrderId(id)));
    }

    public void markFulfilled() {
        if (status != Status.PLACED)
            throw new IllegalStateException("only PLACED orders can be fulfilled");
        this.status = Status.FULFILLED;
        this.pendingEvents.add(new OrderFulfilled(new OrderId(id)));
    }

    // Read accessors — only what callers need (Rule 2).
    public Status status()         { return status; }
    public Money total()           { return total; }
    public CustomerId customerId() { return customerId; }
    public List<OrderLine> lines() { return List.copyOf(lines); }   // defensive copy

    /**
     * Drained by the application service after persist; published at AFTER_SUCCESS.
     */
    public List<DomainEvent> pullPendingEvents() {
        List<DomainEvent> drained = List.copyOf(pendingEvents);
        pendingEvents.clear();
        return drained;
    }
}
```

Companion types (sketch — full coverage in `ddd-value-objects` and `ddd-domain-events`):

```java
public record OrderId(UUID value) {
    public OrderId { Objects.requireNonNull(value); }
}

public record CustomerId(UUID value) {
    public CustomerId { Objects.requireNonNull(value); }
}

@Embeddable
public record OrderLine(String productSku, int quantity, Money unitPrice) {
    public OrderLine {
        if (quantity <= 0) throw new IllegalArgumentException("quantity must be positive");
    }
    public Money lineTotal() { return unitPrice.times(quantity); }
}

public record OrderPlaced(OrderId orderId, CustomerId customerId)   implements DomainEvent {}
public record OrderCancelled(OrderId orderId)                        implements DomainEvent {}
public record OrderFulfilled(OrderId orderId)                        implements DomainEvent {}
```

What this demonstrates:

- **Identity (Rule 7, 8):** `UUID id` on `PanacheEntityBase` plus a typed `OrderId` record at the API boundary.
  Internal storage is the raw UUID (Hibernate-friendly); exchanges across method signatures use the typed wrapper.
- **No setters, no public mutable fields (Rules 1, 2):** state is `private`; the only mutation paths are
  `place(...)` (creation) and the named domain methods (`cancel`, `markFulfilled`).
- **Factory enforces creation invariants (Rule 4):** empty lines and mixed currencies throw before the aggregate
  exists. There is no `validate()` method that callers might forget to call.
- **Cross-aggregate reference by ID (Rule 6):** `CustomerId customerId`, not `Customer customer`. The Order
  doesn't drag the Customer into its transaction.
- **Value object embedding (Rule 10):** `Money` and `OrderLine` are records with validation in the canonical
  constructor; embedded via `@Embedded` and `@ElementCollection`.
- **Optimistic locking (Rule 9):** `@Version Long version` lets concurrent updates throw cleanly.
- **Domain events (Rule 11):** raised inside the aggregate; the application service drains and dispatches.

---

## Anti-patterns

| Don't | Why it's wrong | Fix |
|---|---|---|
| `public Status status;` (public mutable field on an aggregate) | Anyone with a reference can put the aggregate into an invalid state. Invariants become advisory. | `private Status status;` with a domain method (`cancel()`, `markFulfilled()`) that enforces the transition. |
| `public void setStatus(Status s) { this.status = s; }` | A setter is a domain method with no domain meaning. It accepts any input including the ones that violate the state machine. | Replace with named methods: `cancel()`, `markFulfilled()`. The method's name describes the rule. |
| Separate `OrderValidator` class with `validate(Order o)` called by the application service | The invariant is enforced *only if* callers remember the validator. That's the definition of an invariant that isn't one. | Move the validation into the aggregate's factory and domain methods. The aggregate guarantees its own validity. |
| `Customer customer;` field on `Order` (direct object reference between aggregates) | Drags `Customer` into `Order`'s transaction (one-aggregate-per-transaction violation). Lazy-load surprises and cascade-mode footguns follow. | Reference by ID: `CustomerId customerId;`. If you need Customer data, look it up in the application service. |
| `Long id` on an aggregate whose identity is a UUID generated upstream, or has a typed wrapper | Loses the typed-domain meaning; makes `placeOrder(Long, Long)` callable with arguments swapped at no compile-time cost. | Use `UUID` (or `String`, etc.) on `PanacheEntityBase`, plus a typed wrapper at API surfaces (`OrderId(UUID)`). |
| `new Order()` from a service, fields then set one by one | Bypasses the factory. The aggregate exists in an invalid intermediate state during the assignments — by the time the last setter runs, half the invariants are already broken. | Static factory: `Order.place(...)` validates inputs and returns the fully-constructed aggregate. Constructor stays `protected`. |
| `@Transactional` annotation on a domain method inside the aggregate | The aggregate doesn't know about transactions. Coupling annotation drags JPA semantics into the domain layer. | `@Transactional` belongs on the application service method (per `quarkus-persistence`). |
| `Order.findById(id)` static call inside the aggregate's domain method | The aggregate is mutating itself by reaching into the persistence layer. Concurrent modification, repository coupling, and a circular dependency all follow. | Aggregate methods take what they need as parameters. The application service does the loading and passes domain values in. |

---

## Excuse / Reality

When you catch yourself reasoning around the rules above, look here before you type. The left column is verbatim — what you'll actually say in your head or in Slack. The right column is what defeats it.

| Excuse | Reality |
|---|---|
| "Quarkus + Panache active record makes public fields idiomatic — why fight the framework?" | Panache's idiom is removing **boilerplate getters/setters**, not removing **invariants**. `PanacheEntity`'s public-field shape is fine for a 3-column lookup table; it's wrong for an aggregate root with state-machine rules and cross-field invariants. `PanacheEntityBase` is the explicit escape hatch for exactly this case — the framework is asking you to stop writing useless getters, not to give up encapsulation. |
| "Private fields + a static factory + a typed `CustomerId` + a `Money` value object feels like over-engineering for a CRUD-shaped service." | If the requirements list a state-machine transition with a typed exception, a cross-aggregate reference, a multi-field invariant (currency match), and domain events, you don't have a CRUD shape — you have an aggregate. The "ceremony" is load-bearing for every one of those bullets. The over-engineering smell is real for a 3-field lookup table; not real here. |
| "Validation belongs in a separate `Validator` class for testability." | An invariant that's enforced only when the caller remembers to invoke a validator is not enforced. Testability is not improved by moving rules outside the object that owns them — a static factory and a `cancel()` method are trivially unit-testable without a database (no Quarkus, no `@QuarkusTest`, no Dev Services). The validator pattern is a workaround for languages without exceptions and constructors that throw; we have both. |
| "Direct object references between aggregates are simpler than threading IDs through the codebase." | They're simpler at one call site and disastrous everywhere else. A `Customer customer` field on `Order` means: every transaction touching an `Order` also pulls in a `Customer` row; a stale `Customer` from a different transaction can sneak into the lock; the JPA cascade settings now have to be designed across two aggregate boundaries. ID + lookup at the application service is the boring answer that scales. |
| "Setters are how every JPA tutorial models entities — fighting the convention costs more than it saves." | JPA tutorials model *records of data*; DDD aggregates model *invariants*. If the entity is genuinely just a row (a `Country` lookup), setters are fine. If the entity has rules about what state it can be in and which transitions are legal, the setter is a vehicle for breaking those rules silently. Tutorials don't distinguish; you have to. |
| "Adding `@Version` everywhere is paranoid — most updates won't conflict." | `@Version` is a one-line cost for a one-line concurrency safety net that turns a silent corruption (last-write-wins) into a 409 the resource layer can map cleanly. Skip it only when the aggregate is genuinely single-writer (e.g. a per-user shopping cart never touched by a background job). For everything else, the line costs less than the incident. |

---

## Quick Reference

### Choose the Panache base class

| Identity strategy | Base class |
|---|---|
| Generated `Long id` (rapid prototype, simple lookup) | `PanacheEntity` |
| UUID, typed wrapper, externally-assigned identifier, composite key | `PanacheEntityBase` |

### Aggregate-root checklist

When you commit a new aggregate root, every line below should be true:

- [ ] Class extends `PanacheEntityBase` (or `PanacheEntity` only if `Long id` is genuinely fine).
- [ ] Constructor is `protected` (or `private` plus a JPA-friendly proxy strategy); construction is via a static
      factory.
- [ ] No `public` mutable fields.
- [ ] No setters. Mutation is through named domain methods.
- [ ] References to other aggregate roots are by ID (typed wrapper), not by object.
- [ ] `@Version` on the root unless single-writer is a documented invariant.
- [ ] Value objects are `@Embeddable` records; embedded with `@Embedded` or `@ElementCollection`.
- [ ] Invariants are enforced inside the factory (creation) and inside transition methods (mutation).
- [ ] No `*Validator` companion class enforcing rules the aggregate should self-enforce.
- [ ] No `@Transactional` annotation inside the aggregate.
- [ ] Domain events appended to `pendingEvents` from inside the methods that change state.

### Cross-aggregate reference policy

| Need | Do |
|---|---|
| Identify the related aggregate | Hold the typed ID: `CustomerId customerId`. |
| Read data from the related aggregate | Look it up in the application service via its repository; pass the value(s) you need into the aggregate method. |
| Mutate the related aggregate atomically with this one | You can't — and shouldn't. Use a domain event observed at `AFTER_SUCCESS` to mutate the second aggregate in a separate transaction. |
| Display fields from the related aggregate to a client | Map to a DTO in the application service; the resource sees both as DTO fields. |

### Companion skills

- **`ddd-foundations`** — the layering map and the canonical packages where this aggregate lives.
- **`ddd-value-objects`** — the `Money`, `OrderId`, `CustomerId` types this skill embeds and references.
- **`ddd-domain-events`** — what `OrderPlaced` / `OrderCancelled` look like and how the application service
  dispatches them.
- **`ddd-repositories`** — the `OrderRepository` interface that loads and saves this aggregate.
- **`quarkus-persistence`** — `@Transactional` placement, optimistic-lock translation to 409, Dev Services.
- **`quarkus-rest`** — how the application service's DTO crosses the wire.
- **`quarkus-testing`** — pure-JVM unit tests for an aggregate's invariants without `@QuarkusTest`.
