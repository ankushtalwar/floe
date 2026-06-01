# floe

A vector and hybrid search engine on object storage, written in Rust.

> **Status: work in progress — week 0 of 26.** This is a 6-month learning
> project. The first version that does something useful will land around
> week 4. The first version worth using will land around week 16. Read
> [PLAN.md](./PLAN.md) for the full arc, including timelines and
> deliverables.

## What this is

`floe` is an open-source vector + hybrid (vector + lexical / BM25) search
engine designed around the disaggregated storage-and-compute pattern: the
index lives on object storage (S3, R2, MinIO, etc.) and a clever software
layer on top makes queries fast despite the cold-storage tax. The
architectural inspiration is [Turbopuffer](https://turbopuffer.com/blog).

The longer bet behind this project: storage and compute are disaggregating
across every category of data infrastructure, with object storage as the
universal substrate. Being deeply skilled at building systems in this
pattern — for vector data, time-series, graphs, documents, KV — looks
like one of the most valuable infrastructure skills of the next decade.
This project is the vehicle for learning that pattern, with the artifact
as a credible by-product.

## What this is not (yet)

- Not a production search engine. Not even close. Don't deploy this.
- Not faster than [LanceDB](https://github.com/lancedb/lancedb),
  [Qdrant](https://github.com/qdrant/qdrant), or
  [pgvector](https://github.com/pgvector/pgvector). It will be benchmarked
  against them honestly in week 16; expect to see where it loses.
- Not a finished or polished tool. The README will say so until it stops
  being true.

## What works today

| Phase | Weeks  | Status     | What ships |
|-------|--------|------------|------------|
| 1     | 1-8    | in progress | Brute-force vector search, then HNSW from scratch, then on-disk persistence and a CLI |
| 2     | 9-16   | not started | BM25 lexical search, score fusion, move storage to S3-compatible object storage, one deep optimization |
| 3     | 17-24  | not started | Polish, the substantive write-up, community engagement |

The Sunday-evening reflections in [PLAN.md](./PLAN.md) and the commit log
are the source of truth on actual progress.

## Try it (eventually)

Once there's something to try, the rough flow will be:

```bash
cargo install --path .         # local install, no crates.io publish yet
floe index build --input vectors.parquet --output index.floe
floe query "how do vector indexes work" --index index.floe --top-k 10
```

Right now `cargo run` just prints a placeholder. That's the honest state.

## Building from source

```bash
git clone https://github.com/ankushtalwar/floe.git
cd floe
cargo build
cargo run
```

Requires a recent Rust toolchain. Get one from [rustup.rs](https://rustup.rs).

## Project layout

```
floe/
├── Cargo.toml
├── README.md            this file
├── PLAN.md              the full 6-month plan, why and how
├── WORKFLOW.md          beginner git workflow I'm following
├── LICENSE-MIT
├── LICENSE-APACHE
└── src/
    └── main.rs          program entry point (placeholder for now)
```

## License

Dual-licensed under either of:

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or http://www.apache.org/licenses/LICENSE-2.0)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or http://opensource.org/licenses/MIT)

at your option. This is the standard Rust ecosystem dual-license.

## Author

[Ankush Talwar](https://github.com/ankushtalwar). I'm new to Rust as of
the start of this project; commits will reflect that learning curve, and
I'm leaving the rough edges in rather than rewriting history. The point
is to show real work happening.

If you're working on something adjacent (search, retrieval, RAG
infrastructure, object-storage data systems), I'd love to talk. Open an
issue or reach out.
