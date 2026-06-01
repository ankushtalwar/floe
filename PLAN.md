# Six-Month Plan: Vector & Hybrid Search on Object Storage

> Start date: _____________ (pick a Monday two weeks out)
> End date: _____________ (start date + 26 weeks)
> Daily commitment: 2 hours, every weekday morning, before work
> Weekly commitment: One 4-hour Saturday morning block
> Total weekly hours: ~14
> Total project hours over 6 months: ~330

---

## The point of this project

By the end of six months I will have:

1. Become a credible Rust systems programmer
2. Built and shipped an open-source vector + hybrid search engine on object storage with credible benchmarks
3. Written substantive public technical work (a deep blog post or workshop paper)
4. Made real connections with people in the infrastructure community
5. Clarity on whether this is the path I'm saying yes to — and therefore what I'm saying no to

**The artifact matters. The skills matter more. The clarity matters most.**

---

## The bet I'm making

Storage and compute are disaggregating across every category of data infrastructure, with object storage as the universal substrate and clever software on top. I'm betting that being deeply skilled at building systems in this pattern is one of the most valuable infrastructure skills of the next decade. Vector search is the specific vehicle for learning that pattern. The pattern transfers to time-series, graph, document, and KV stores. The skills compound for ten years.

---

## The non-negotiables

Three things I will protect, like religion:

1. **2 hours every weekday morning, same time, before family and work wake up.** No exceptions except genuine emergencies (sick child, family crisis). Tired doesn't count. Unmotivated doesn't count. Bad sleep doesn't count.

2. **One 4-hour Saturday morning block.** Same protection level. Family adjusts around this for six months.

3. **Sunday evening 15-minute reflection.** Three questions written down: what I shipped, what I learned, what's the one most important thing for next week. Non-negotiable because this is how I see progress and adjust.

The other days off (Sunday daytime, evenings) are for family and rest. I will not work in the margins. Sustained discipline beats heroic sprints.

---

## Setup phase: the two weeks before Day 1

Use this time to remove all friction so Day 1 is just work, not preparation.

- [ ] **Family conversation with wife.** Tell her what I'm doing, why, what I need (protected mornings + one Saturday block for 6 months), what she gets (a clear endpoint, a stronger version of me, real artifacts at the end). Have this conversation explicitly, not implicitly.
- [ ] **Set up dev environment.** Install Rust (rustup), VS Code or RustRover, the rust-analyzer extension. Get cargo working. Write a hello world.
- [ ] **Set up GitHub repo.** Public from day one. Commit early, commit often. Username/repo: ______________
- [ ] **Get a cheap cloud VM for testing.** Hetzner, DigitalOcean, or Linode — $20/month for a decent box. We'll need this for benchmarks and S3-style storage later.
- [ ] **Sign up for an S3-compatible storage account.** Cloudflare R2 (free egress, cheap), Backblaze B2, or AWS S3. Budget ~$10/month.
- [ ] **Get an OpenAI API key with $20 of credit.** For generating embeddings during the project. Or use Cohere's free tier.
- [ ] **Find a peer.** One person doing serious technical work on a multi-month commitment. Post in r/rust, Hacker News Who's Hiring, relevant Discords, LinkedIn. "Looking for biweekly check-in partner for a 6-month deep technical project." One yes is what I need.
- [ ] **Bookmark these resources:**
  - The Rust Book: https://doc.rust-lang.org/book/
  - Rustlings exercises: https://github.com/rust-lang/rustlings
  - HNSW paper: arxiv.org/abs/1603.09320 (Malkov & Yashunin)
  - BM25 reference: https://en.wikipedia.org/wiki/Okapi_BM25 (then deeper)
  - Tantivy source code: https://github.com/quickwit-oss/tantivy
  - LanceDB source code: https://github.com/lancedb/lancedb
  - Turbopuffer blog: https://turbopuffer.com/blog
- [ ] **Pick start date and put it in calendar with all 130 morning sessions blocked.** Make them recurring. Make them sacred.

---

## Phase 1 (Weeks 1-8): Foundations

**Phase deliverable:** A working Rust vector search engine with HNSW, persistent storage, and benchmarks against a Python baseline. Public on GitHub. One blog post explaining what I built.

**The point of this phase:** Learn Rust by building. Prove to myself I can sustain morning discipline for 8 weeks. Build the foundation that everything else sits on.

### Weeks 1-2: Rust by doing

- [ ] Work through the Rust Book chapters 1-10, typing every example (not just reading)
- [ ] Complete the first 30 Rustlings exercises
- [ ] Build small tool 1: CSV parser that reads a file, parses it, prints summary statistics
- [ ] Build small tool 2: Tiny HTTP server using axum or actix
- [ ] Build small tool 3: File deduplication tool (hash files, find duplicates, report)
- [ ] First blog post (short, 500 words): "Why I'm spending 6 months on systems infrastructure"

**Week 2 checkpoint:** Can I write basic Rust without constant lookups? If no, slow down. Spend another week on fundamentals. The plan is wrong if it forces me to fake competence.

### Weeks 3-4: Brute-force vector search

- [ ] Download a real embeddings dataset. Recommended: pre-computed embeddings from MSMARCO (1M passages) or generate embeddings from Wikipedia articles using OpenAI's text-embedding-3-small
- [ ] Build a Rust program that loads embeddings into memory
- [ ] Implement cosine similarity search (linear scan over all vectors)
- [ ] Implement query interface: take a query, embed it, return top-K nearest
- [ ] Add basic benchmarking: measure throughput and latency
- [ ] Optimize: use SIMD intrinsics (look into `std::simd` or the `wide` crate), parallelize with rayon
- [ ] Compare against a numpy implementation. Document the speedup.
- [ ] First commit to GitHub. Make the repo public. Push regularly.

**Week 4 checkpoint:** I should have a working brute-force vector search that's faster than numpy. If not, debug honestly — is it Rust skill, is it algorithm understanding, is it tooling?

### Weeks 5-6: HNSW from scratch

- [ ] Read the HNSW paper carefully. Take notes. Implement it on paper before in code.
- [ ] Implement HNSW in Rust, starting simple (only one layer, then multi-layer)
- [ ] Reference: read `hnswlib` C++ source or `instant-distance` Rust source for guidance, but don't copy-paste
- [ ] Add the index to my search engine. Benchmark against the brute-force version on the same dataset.
- [ ] Recall vs latency tradeoff: measure both. Plot the curve.

**Week 6 checkpoint:** Do I have working HNSW that's significantly faster than brute force at acceptable recall? If yes, real progress. If no, this is where many people quit — push through, the next two weeks are easier.

### Weeks 7-8: Persistence and write-up

- [ ] Design a simple on-disk file format for the index
- [ ] Implement save/load. The index should be persistable and re-loadable.
- [ ] Add a CLI: `index build`, `index query`, `index benchmark`
- [ ] Run on a 1-10 million vector dataset. Measure indexing time, query latency, memory usage.
- [ ] **Second blog post (substantive, 1500-2500 words): "Building a vector search engine in Rust from scratch."** Cover the HNSW algorithm, the design decisions, the benchmarks, what surprised me. This is the first piece of substantive public work.
- [ ] Post to Hacker News, r/rust, Twitter. Engage with comments.

**End of Phase 1 checkpoint (Week 8):**
- Working vector search engine in Rust ✓
- Public on GitHub with documentation ✓
- One substantive blog post published ✓
- 8 weeks of morning discipline sustained ✓
- Honest assessment: did this feel hard but rewarding, or hard and draining?

**Decision point:** If this phase was a slog I forced myself through, I should think hard about whether this is the right path. If this phase was hard but I'm excited to continue, I'm in the right place.

---

## Phase 2 (Weeks 9-16): Make it interesting

**Phase deliverable:** A hybrid search engine (vector + lexical) running on object storage with thoughtful caching, indexed over a meaningful corpus, with benchmarks against existing systems.

**The point of this phase:** Move from "I built a vector search engine" to "I built infrastructure that does something interesting." This is where the work becomes mine.

### Weeks 9-10: Add lexical search (BM25)

- [ ] Read about BM25, TF-IDF, inverted indexes. Understand the data structures.
- [ ] Study Tantivy's source code (Rust implementation of Lucene-style search). Read the inverted index implementation.
- [ ] Implement a basic inverted index in my engine
- [ ] Implement BM25 scoring
- [ ] Add query parsing (simple at first: just term queries)
- [ ] Test on the same dataset as vector search — now I can compare results
- [ ] Implement score fusion: combine vector and lexical scores. RRF (reciprocal rank fusion) is a good starting point.

### Weeks 11-12: Move storage to object storage

- [ ] Install MinIO locally (S3-compatible storage on my machine, no cloud costs)
- [ ] Use the `object_store` crate from Apache Arrow / Rust ecosystem
- [ ] Refactor index storage to write to object storage instead of local disk
- [ ] Read Turbopuffer's blog posts on the architecture pattern
- [ ] Implement a basic caching layer: in-memory cache of recently-accessed index pages
- [ ] Measure cold vs warm performance. The gap will be huge. This is the problem to solve.

### Weeks 13-14: Deep dive on one optimization

Pick ONE of these and go deep. Don't try all of them.

Options (rank by interest, pick the top one):
- [ ] Intelligent prefetching: predict which index pages will be needed and fetch ahead of time
- [ ] Tiered caching: hot data in RAM, warm data in local SSD, cold data in object storage
- [ ] Compression: store index data compressed (zstd, lz4), decompress on the fly
- [ ] Better file format: design a format that's optimized for sequential reads from object storage (large pages, columnar layouts)
- [ ] Query planning: rewrite queries to minimize object storage reads
- [ ] Filtered search: efficient combination of vector search with structured metadata filters

**This week-pair is where the original work happens.** The previous weeks were learning. Now I'm making decisions nobody told me to make, based on what I observed in my own benchmarks. This is the work.

### Weeks 15-16: Serious benchmarking and write-up

- [ ] Build a proper evaluation suite. Use a real dataset (BEIR, MS MARCO) with real queries and relevance judgments.
- [ ] Benchmark my engine against: pgvector, LanceDB, Qdrant (running locally). Be honest about results — where am I better, where am I worse, why?
- [ ] Measure not just latency but cost: my engine on object storage vs. existing solutions on local disk or specialized infrastructure
- [ ] **Third blog post (substantive, 3000+ words): the design and benchmarks.** This is the credentialing piece. Make it good. Diagrams, code, numbers, honest comparisons.
- [ ] Post widely. Engage seriously with feedback.

**End of Phase 2 checkpoint (Week 16):**
- Hybrid search engine on object storage ✓
- Made real design decisions of my own ✓
- Benchmarked rigorously and honestly ✓
- Written substantively about the work ✓
- 16 weeks of morning discipline ✓

**Decision point:** Is this work generating excitement (mine, other people's)? Is the artifact something I'm proud of? Could this be the foundation of a startup, or is it more useful as a credential for the next thing?

---

## Phase 3 (Weeks 17-24): Ship, engage, decide

**Phase deliverable:** Public engagement with the work, conversations with potential users and adjacent builders, and a clear next-step decision.

**The point of this phase:** Convert the work into relationships and clarity. The artifact is the door. Now I walk through it.

### Weeks 17-18: Polish for real users

- [ ] Treat the GitHub repo as a product. README that explains what this is, who it's for, how to use it.
- [ ] Documentation: getting started, architecture overview, performance characteristics, when to use this vs alternatives
- [ ] Example use cases with code samples
- [ ] Make installation trivial (cargo install or docker run)
- [ ] Fix the embarrassing things that real users will hit immediately
- [ ] Add tests. Real ones, not just "it compiles."

### Weeks 19-20: The substantive piece

This is the work that credentials me. Pick ONE format:

- [ ] **Option A: Deep technical blog post (5000+ words).** Architecture, algorithms, benchmarks, design decisions, lessons learned. Diagrams. Honest assessment of tradeoffs. Posted on personal blog with cross-posts to Hacker News, r/rust, r/MachineLearning.
- [ ] **Option B: Arxiv preprint.** More formal, more rigorous, citable. Targeted at MLSys / search / database workshop venues.
- [ ] **Option C: Workshop paper submission.** Submit to a relevant workshop (ML retrieval workshops, systems for ML workshops, RAG workshops).

Whichever I pick, the bar is: this is the best technical writing I've ever produced. It's the artifact I point to for the next several years.

### Weeks 21-22: Engage with the community

- [ ] Email 10 people whose work I cited or built on. Tell them what I built, ask for feedback. Most won't respond. 2-3 will, and those conversations will be valuable.
- [ ] Reach out to 5 potential users: people building RAG systems, agent frameworks, search systems at startups. Offer to help them with retrieval problems. Learn what they actually struggle with.
- [ ] Attend one in-person meetup or virtual conference (search, databases, ML systems)
- [ ] Engage actively on the issues people raise on my GitHub repo
- [ ] If anyone wants to contribute, work with them. Review PRs seriously.

### Weeks 23-24: Reflect and decide

- [ ] Write a long reflection (just for myself, doesn't have to be public): what worked, what didn't, what I learned about myself, what I learned about the field
- [ ] List the options for the next six months:
  - Start a company in this space
  - Continue open source work and build a bigger artifact
  - Pursue a research affiliation or paper
  - Pivot to an adjacent infrastructure area
  - Conclude this isn't the path and pivot more dramatically
  - Some combination
- [ ] For each option, write what the next six-month plan would look like
- [ ] Have one conversation with someone whose judgment I trust about which direction makes sense
- [ ] Make the decision. Write it down. Commit to it explicitly.

**End of Phase 3 / End of project (Week 24-26):**

The deliverables I should have:
- A working, polished, open-source vector + hybrid search engine on object storage
- 3-4 substantive blog posts published
- One major piece of public technical work (deep post, preprint, or workshop paper)
- Relationships with 5-10 people in the infrastructure community
- 24+ weeks of sustained morning discipline
- Clear next-step decision

The questions I should be able to answer:
- Do I want to spend the next 5 years in this kind of work?
- Am I capable of the technical depth required? (The work itself will have answered this.)
- What's the path forward — startup, research, deeper open source, or something else?
- What am I saying yes to and what am I therefore saying no to?

---

## Accountability structure

**Daily:** 2 hours every weekday morning. Same time. Streak counter visible. Don't break the chain.

**Weekly (Sunday evening, 15 minutes):** Written reflection answering three questions:
1. What did I ship this week? (Specific. Commits, lines, completed tasks.)
2. What did I learn this week? (Technical, but also about myself, the field, the work.)
3. What's the one most important thing for next week?

Keep a running document. At the end of six months I'll have 26 entries — that's the real record of what happened.

**Biweekly (every other Friday):** 30-minute call with my peer. Compare notes, share blockers, push each other. If they're 2 weeks ahead, learn from them. If I'm 2 weeks ahead, articulate what I learned.

**Monthly:** End-of-month conversation with Claude (or trusted advisor). Review progress against the plan. Adjust if needed. The plan is a guide, not a contract — if I'm learning something that says "actually the right thing is X instead of Y," adjust deliberately. Drift is bad; deliberate adjustment is good.

**Monthly public post:** End of each month, post publicly about what I shipped this month. Three sentences plus a link to the code or writing. Tweet, LinkedIn, personal blog — doesn't matter where. The point is public commitment forcing me to have something to show.

---

## Designing against my failure modes

I said my failure modes are boredom and not caring. Three defenses built into the plan:

**Variety:** Pure learning → building → optimizing → shipping → engaging. The work changes texture every 8 weeks. I'm never doing the same thing too long.

**Visible progress:** Daily commits, weekly written reflections, monthly public posts. I'll see progress accumulating, which is the antidote to "this isn't going anywhere."

**External engagement built in from Phase 2:** I'm not doing this alone in my apartment for 6 months. By month 4 I'm engaging publicly. By month 5 I'm having conversations. By month 6 I'm part of a community. The pure-discipline-alone phase is only the first 8 weeks.

**If I get bored at month 2:** That's signal. Maybe wrong topic. Have an honest conversation with myself or my peer or Claude.

**If I get bored at month 4:** Usually means I need more external engagement, not more discipline. Lean into the community engagement earlier.

---

## Things I will NOT do

To make this plan work, I have to be explicit about what I'm not doing:

- I'm not going to also start learning a different programming language during this
- I'm not going to also try to read 30 books unrelated to this
- I'm not going to also pursue a different side project
- I'm not going to optimize for impressing people on Twitter daily
- I'm not going to compare my Week 4 to someone else's Year 4
- I'm not going to extend the daily commitment beyond 2 hours just because I'm energized — I'll burn out
- I'm not going to skip the weekly reflection because "nothing happened this week"
- I'm not going to work through my Sunday day off unless there's a genuine deadline

Six months is finite. The point is to do one thing deeply, not many things shallowly.

---

## What I'm saying yes to, and therefore no to

By committing to this plan, I'm saying yes to:
- Becoming a serious Rust systems programmer
- Going deep on infrastructure that's foundational to AI
- Building a credentialing artifact
- Sustained morning discipline
- The version of me that ships hard things

And I'm therefore saying no to:
- Other technical directions for the next 6 months (ML research, web dev side projects, etc.)
- Casual evening tech reading not related to this
- Sampling many new tools and frameworks
- Being a generalist
- Living comfortably in optionality

This is the point. The "no"s are not losses — they're the cost of having a "yes" that means something.

---

## A note to myself

Six months is long enough that I'll forget why I started. When I want to quit, when the work is boring, when life intrudes, when I doubt whether this matters — I'll re-read this section.

I'm doing this because I want to know what I'm capable of. Not what I imagine I could do if circumstances were different — what I can actually build with my actual hours over six actual months. The output is the artifact, but the deeper output is self-knowledge. I'll know who I am after this in a way I don't yet.

I'm doing this because I believe this slice of history — the AI infrastructure being built right now — is one of the most consequential technological shifts in human history, and I want to participate in it, not watch it. Six months of disciplined work won't make me Norman Borlaug. But it will make me someone who has done real work in the right place at the right time, which is the prerequisite for everything that comes after.

I'm doing this because I want to find out if I can commit. The commitment matters more than the topic. If I can sustain morning discipline for six months on something hard, I'll know things about myself I can't currently know.

I'm doing this for my son too. He will know that his father built things, that hard work is sustainable, that you don't have to wait for permission to do serious work in the world.

When I want to quit, I will read this and decide whether the reason to quit is genuine or whether it's just the work getting hard. The work getting hard is when it's working. Quitting then is quitting when I'm closest to the lesson.

---

## Final check before Day 1

- [ ] Wife conversation done?
- [ ] Dev environment set up?
- [ ] GitHub repo created?
- [ ] Calendar blocks set for 130 morning sessions?
- [ ] Peer found (or actively searching)?
- [ ] Resources bookmarked?
- [ ] Start date locked in?

When all these are checked, Day 1 begins.

Good luck.
