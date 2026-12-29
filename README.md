# Tsootr examples

Complete, commented code examples that complement [the book](https://github.com/tsootr/book/blob/main/README.md) and the [standard library reference](https://github.com/tsootr/lang/blob/main/docs/std/README.md). Those keep their examples short; this directory has longer ones that show a feature in context.

## Conventions

- Every example outside `projects/` is a single, standalone Tsootr source file. Once the compiler exists, run it with `tsootr run examples/traits/eq.tsr`, and run its tests with `tsootr test examples/traits/eq.tsr`.
- Each file starts with a comment explaining, in plain words, what the feature does and when you need it, with a link to the book chapter or standard library page. No knowledge of another programming language is assumed.
- Each file has a `main` that prints results, with the expected output in `// Output:` comments, and `test` blocks that check the same behaviour. That way the expected results are executable.
- The examples follow the current reference exactly. When the reference changes, the examples change with it.

## Projects

Complete projects with several modules, a `tsootr.toml` and tests, each explained step by step in a chapter of the book. Run their tests with `cd examples/projects/shorty && tsootr test`.

| Project | What it is | Chapter |
|---|---|---|
| [shorty](projects/shorty) | a link shortener: HTTP API, SQLite with migrations, API key, configuration, container image | [20](https://github.com/tsootr/book/blob/main/20-project-link-shortener.md) |
| [logstat](projects/logstat) | a command-line tool that summarises access logs: subcommands, standard input, tables, JSON, exit codes | [21](https://github.com/tsootr/book/blob/main/21-project-log-analyzer.md) |
| [tinygen](projects/tinygen) | a text generation service on the GPU: model loading, batching, KV cache limits, streaming with Server-Sent Events | [22](https://github.com/tsootr/book/blob/main/22-project-text-generation.md) |

Three more were written to try the memory model, and use only what the compiler and its library have today, so `tsootr run` and `tsootr test` work in them. What they showed is in the [trial of the memory model](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/memory-model-trial.md).

| Project | What it is |
|---|---|
| [ledger](projects/ledger) | a command-line tool that reads a file of transactions and shows balances: a parser with line numbers, a tree of accounts, tables |
| [tasks](projects/tasks) | a service with a router, a store in memory and several clients that change the same task |
| [crawler](projects/crawler) | visits a simulated site with several workers: depth limit, timeouts, retries, broken links |

One is an emulator: a program that behaves like another machine. Public test programs say whether such a program is right, so it is a good test for the compiler too. It comes with a small game: `cd examples/projects/chip8 && tsootr run . -- run programs/catch.hex --keys programs/catch.keys` plays a recording of it in the terminal.

| Project | What it is |
|---|---|
| [chip8](projects/chip8) | runs programs for CHIP-8, a very small machine from 1977: instructions as an enum, bits and bytes, a picture in the terminal, recorded keys, tests with a table of cases |

One is a web service with a command line that talks to it ([std/http](https://github.com/tsootr/lang/blob/main/docs/std/http.md)). It works with `curl` too; the first lines of `main.tsr` show how.

| Project | What it is |
|---|---|
| [notes](projects/notes) | short notes kept by a web service: routes, errors as responses, a store as a capability, an HTTP client, and tests without a network |

One shows how to call a library written in C ([calling C](https://github.com/tsootr/lang/blob/main/docs/reference/calling-c.md)). It needs the library zlib, `libz.so.1`, which nearly every Linux system has.

| Project | What it is |
|---|---|
| [gzip](projects/gzip) | reads and writes compressed files: declarations of C functions, handles that are released automatically, errors, tests with real files (`tsootr test --integration`) |

One is a trial: how much of a kernel can be ordinary code, without addresses? It grows with the [design](https://github.com/tsootr/bootstrap/blob/main/docs/internals/plans/kernel-building-blocks.md), and nothing of it is promised to stay.

| Project | What it is |
|---|---|
| [kernel](projects/kernel) | building blocks for a kernel: a table whose entries are named by checked numbers, and a queue of such entries; a value that exists once, with its lock; flows of code that take turns on one processor; registers of devices; pages with an owner, with the tables that map them; and pages that a device has until it confirms the end |

## Standard traits

A *trait* is a named set of abilities that a type can have, such as "can be compared with `==`" or "can be printed". Most can be generated with `@derive(…)` ([05](https://github.com/tsootr/book/blob/main/05-structs-and-enums.md#attributes-and-derive)). All of them can be written by hand with `impl Trait for Type` ([09](https://github.com/tsootr/book/blob/main/09-traits-and-generics.md)). The required methods of each trait are listed in [built-in types reference](https://github.com/tsootr/lang/blob/main/docs/reference/built-in-types.md#core-traits).

| Example | Trait(s) | What it gives a type |
|---|---|---|
| [eq.tsr](traits/eq.tsr) | `Eq` | comparison with `==` and `!=` |
| [ord.tsr](traits/ord.tsr) | `Ord` | ordering: `<`, `>`, sorting, `min`/`max` |
| [hash.tsr](traits/hash.tsr) | `Hash` | use as a `Map` key or in a `Set` |
| [show.tsr](traits/show.tsr) | `Show` | text for users: `"{x}"` |
| [debug.tsr](traits/debug.tsr) | `Debug` | text for developers: `"{x:?}"` |
| [copy.tsr](traits/copy.tsr) | `Copy` | explicit duplicates with `.copy()` |
| [plain.tsr](traits/plain.tsr) | `Plain` | implicit copies, like numbers |
| [default.tsr](traits/default.tsr) | `Default` | a default value: `T.default()` |
| [drop.tsr](traits/drop.tsr) | `Drop` | cleanup when a value is destroyed |
| [send.tsr](traits/send.tsr) | `Send` | safe to use from another task |
| [error.tsr](traits/error.tsr) | `Error` | can be returned with `fail` |
| [iterator.tsr](traits/iterator.tsr) | `Iterator`, `Iterable` | produces values one by one; usable in `for` |
| [from.tsr](traits/from.tsr) | `From`, `TryFrom` | conversions between types |
| [operators.tsr](traits/operators.tsr) | `Add`, `Sub`, `Mul`, `Div`, `Rem`, `Neg` | arithmetic operators |
| [index.tsr](traits/index.tsr) | `Index` | read access with `x[k]` |
| [contains.tsr](traits/contains.tsr) | `Contains` | the `x in value` test |
| [data.tsr](traits/data.tsr) | `Data` | conversion to and from JSON and TOML (and YAML) with one derive |

## Templates

| Example | What it shows |
|---|---|
| [page.tsr](templates/page.tsr) | an HTML page with `html"…"`: a layout, a component with a slot, `:for`/`:if`/`:else`, a form, an HTTP handler, and tests that query the rendered HTML ([std/html](https://github.com/tsootr/lang/blob/main/docs/std/html.md)) |

## Real-time

| Example | What it shows |
|---|---|
| [chat.tsr](realtime/chat.tsr) | a chat room over WebSockets, a live "people online" counter over Server-Sent Events, a broadcast channel shared by all connections, and in-memory tests ([std/http](https://github.com/tsootr/lang/blob/main/docs/std/http.md#websockets)) |

## Images

| Example | What it shows |
|---|---|
| [uploads.tsr](image/uploads.tsr) | an avatar upload endpoint: header check with `image.probe`, orientation fix, several WebP sizes plus a JPEG fallback, metadata removal, a `Semaphore` limiting concurrent work, and tests with images built in code ([std/image](https://github.com/tsootr/lang/blob/main/docs/std/image.md)) |

## Redis

| Example | What it shows |
|---|---|
| [cache.tsr](redis/cache.tsr) | cache-aside reads with `r.cached`, invalidation with `del` and `publish`, a rate limit shared by every instance, a job queue on a stream with a consumer group, and tests with `Redis.in_memory()` and `FakeClock` ([std/redis](https://github.com/tsootr/lang/blob/main/docs/std/redis.md)) |

## Archives

| Example | What it shows |
|---|---|
| [export.tsr](archive/export.tsr) | a zip export streamed to the browser without temporary files, a safe import of uploaded `.zip`/`.tar.gz` bundles, and tests with archives built in memory, including a hostile one ([std/archive](https://github.com/tsootr/lang/blob/main/docs/std/archive.md)) |

## Binary data

| Example | What it shows |
|---|---|
| [events.tsr](wire/events.tsr) | an order event log with `@derive(Wire)`: framed messages in a file, a type that changed over time and a test that old data still decodes, a fast scan with views, and export as Protocol Buffers ([std/wire](https://github.com/tsootr/lang/blob/main/docs/std/wire.md)) |

## Command-line tools

| Example | What it shows |
|---|---|
| [admin.tsr](cli/admin.tsr) | admin commands in the service's own binary: subcommands with `@derive(Cli)` and the service configuration flattened in, a confirmation and a password prompt that fail instead of hanging in scripts, a table that turns tab-separated when piped, a progress bar on a backfill, and tests with `cli.parse_from` and `CaptureStdio` ([std/cli](https://github.com/tsootr/lang/blob/main/docs/std/cli.md), [std/term](https://github.com/tsootr/lang/blob/main/docs/std/term.md)) |

## Logging

| Example | What it shows |
|---|---|
| [pipeline.tsr](log/pipeline.tsr) | a `Logger` with a JSON log file, readable warnings on stderr, two processors (add a version field, drop health checks), a custom sink that writes each distinct error once, and tests of the exact output under `MemFs`, `FakeClock` and `CaptureStdio` ([std/log](https://github.com/tsootr/lang/blob/main/docs/std/log.md)) |

## Math

| Example | What it shows |
|---|---|
| [invoice.tsr](math/invoice.tsr) | money with `Decimal`: exact literals, line totals, VAT rounded with an explicit rounding mode, a bill split with `allocate`, JSON with exact digits, statistics on order values, and a property test that no cent is lost ([std/math](https://github.com/tsootr/lang/blob/main/docs/std/math.md)) |

## Writing libraries

| Example | What it shows |
|---|---|
| [crc32c.tsr](libs/crc32c.tsr) | a checksum library written entirely in Tsootr: compile-time lookup tables, bit methods, 4-byte reads with no bounds checks, a simple reference version, published test values, property tests and benchmarks ([18](https://github.com/tsootr/book/blob/main/18-writing-libraries.md)) |

## GPU

| Example | What it shows |
|---|---|
| [rmsnorm.tsr](gpu/rmsnorm.tsr) | a `@kernel` with a group-wide sum, the same operation from `std/gpu/ops`, quantized weights, a tiny model generating tokens with a recorded `Graph`, and tests on the CPU with `CpuGpu` at several subgroup sizes ([19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md)) |
| [tiles.tsr](gpu/tiles.tsr) | tile kernels (`@tile_kernel`): a matrix product and a row softmax written block by block, tested on the CPU and on `CpuGpu.npu()`, a CPU device that behaves like a Huawei Ascend NPU ([19](https://github.com/tsootr/book/blob/main/19-gpu-programming.md#tile-kernels)) |

## Tests

The compiler in [bootstrap](https://github.com/tsootr/bootstrap/blob/main/README.md) tests the examples, and has this repository as a submodule. There are no checks here.

## Licence

[MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), as you choose.
