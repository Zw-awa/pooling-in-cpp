# pooling-in-cpp

> Learn the pools. Swim in C.

[中文 README](./README.zh-CN.md)

Pooling is one of those ideas that looks simple from far away and turns sharp the moment you touch real code.

This repository is a study of pooling techniques in C and C++.
Not a unified library. Not a silver bullet. Not a framework trying to flatten every resource into one API.

Just pools, one by one.

Built small first.
Then built again with more weight:
more safety, more pressure, more concurrency, more realism.

## What This Repo Is

This is a curated learning repository for resource pooling techniques.

Each category is studied as its own thing:

- `memory_pool`
- `object_pool`
- `thread_pool`
- `connection_pool`
- `buffer_pool`
- `string_pool`
- `intern_pool`
- `model_pool`

Each category will grow in stages instead of jumping straight to a "final" implementation:

- `01_minimal`: the core idea with as little machinery as possible
- `02_basic`: basic ownership, invariants, and cleanup
- `03_safe`: stronger boundaries, error handling, and RAII-friendly design
- `04_concurrent`: multi-threaded access, contention, and coordination
- `05_advanced`: tuning, specialization, instrumentation, and tradeoffs

The point is not to worship the advanced version.
The point is to see what each extra layer is buying, and what it costs.

## What This Repo Is Not

- Not a production-ready pool library
- Not an "awesome list" made of links only
- Not a claim that pooling is always good
- Not an attempt to force unrelated pools into the same abstraction

Some resources want pooling.
Some tolerate it.
Some absolutely do not deserve it.

This repo is here to make that boundary visible.

## Questions Every Pool Must Answer

Every pool in this repository should answer the same set of questions:

1. What resource is actually being pooled?
2. Why is that resource worth reusing?
3. What does the smallest useful implementation look like?
4. What breaks first in the naive version?
5. What does each later version add, and why?
6. What are the failure modes?
7. When should this pool not exist at all?

If a pool cannot answer those questions clearly, it is probably hiding complexity instead of managing it.

## Structure

The repository is organized by pool type first, and maturity second.

```text
pooling-in-cpp/
  README.md
  memory_pool/
    01_minimal/
    02_basic/
    03_safe/
    04_concurrent/
    05_advanced/
  object_pool/
    01_minimal/
    02_basic/
    03_safe/
    04_concurrent/
    05_advanced/
  thread_pool/
    01_minimal/
    02_basic/
    03_safe/
    04_concurrent/
    05_advanced/
  connection_pool/
  buffer_pool/
  string_pool/
  intern_pool/
  model_pool/
```

Inside each category, the goal is to keep three things close to each other:

- code
- notes
- tradeoffs

That way the repository stays readable as a study, not just as a pile of source files.

## Learning Style

This repo prefers progression over presentation.

That means:

- start with the crude version
- keep the invariants obvious
- let the weaknesses show
- fix one class of problem at a time
- compare versions instead of pretending the final version came from nowhere

Good learning repos do not hide the rough edges.
They leave the tool marks on purpose.

## Why C and C++

Because pooling is easier to respect when the language makes the costs visible.

Allocation, ownership, lifetime, fragmentation, contention, locality, cleanup, reuse:
in C and C++, none of these stay theoretical for long.

That is exactly the point.

## Planned Categories

The current roadmap is intentionally broad, but the implementation depth will be uneven by design.

First priority:

- `memory_pool`
- `object_pool`
- `thread_pool`
- `buffer_pool`

Then:

- `string_pool`
- `intern_pool`
- `connection_pool`

Later, with more system context:

- `model_pool`

Not every category needs the same amount of code.
Some deserve full implementations.
Some are better studied through boundaries, constraints, and architecture notes.

## Design Rules for This Repo

- Keep examples small before making them clever.
- Prefer explicit ownership over hidden magic.
- Do not unify APIs unless the unification teaches something real.
- Add complexity only when a previous version fails for a concrete reason.
- Notes matter as much as code.
- Benchmarks are useful only when the measurement setup is honest.

## Status

The repository is just getting into the water.

The shape is simple:
collect, implement, compare, refine.

One pool at a time.

## License

TBD
