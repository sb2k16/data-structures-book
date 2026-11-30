# Data Structures on Systems — Audit Findings

2026-09-19 · @Someone

This audit covers all 23 chapters of *Data Structures on Systems* (`sb2k16/data-structures-book`, \~125,000 words), split across two content stores: `chapters/*.md` (12 files) and the rewritten `web/src/pages/chapters/*.mdx` (11 files). Each chapter gets two passes.

**Technical accuracy.** Every quantitative claim — complexity classes, benchmark ratios, cache/latency numbers, claims about how Redis, Postgres, OpenSearch, or the Linux kernel actually work — is checked against known figures and systems fundamentals. Findings are flagged as **wrong** (stated as fact and false), **overclaimed** (directionally right, magnitude off), **unsupported** (plausible but stated with false precision and no source), or **contestable** (a working engineer would push back on the framing).

**Voice.** Separately, each chapter is scanned for the specific tells that make it read as machine-written rather than something you sat down and wrote: heavy em-dash use, bolded topic-sentence listicles run in rule-of-three cadence, self-congratulatory transitions ("the part most books skip"), "Let's ..." openers, and aphoristic one-liners that sell the idea rather than explain it. None of these are technically wrong — they're why this doesn't sound like you.

Each section below gives a verdict, the technical issues found, and representative voice tells (not exhaustive — once a pattern is named for a chapter, assume it recurs unless noted otherwise). The Synthesis section at the end pulls out what repeats across all 23 chapters, since fixing the same handful of patterns everywhere will do more than editing chapter-by-chapter from a blank slate.

## Foundations

### Introduction

*chapters/introduction.md · 873 words*

**Verdict: technically clean, voice is the whole problem.** Nothing here is actually wrong. It reads like back-cover copy for the book, not like you setting it up yourself.

**Technical**

- "the array is often forty times faster" (line 10) doesn't match the complexity-analysis chapter's own array-vs-list benchmark, which says "10–50×." Pick one number and use it consistently, or drop the specific multiplier here and let the measured chapter carry it.
- The "through-line" — array → linked list → hash table → tree → B-tree → LSM-tree → consistent hashing, "landing us back at the hashing idea we started with" — is a teaching device, not a history. These structures weren't invented in that sequence to fix each other; a reader who knows the actual history may read it as overselling. One clarifying phrase ("here's a useful way to think about the order, not the order they were invented in") would fix it.

**Voice tells**

- The six-bullet "An array gives you X by sacrificing Y" list is uniform rule-of-three cadence — every bullet has the same shape. Real writing varies it.
- "Let's begin where every performance conversation should" as a closing line — a classic LLM transition; not something you'd say out loud.
- Aphorism density in under 900 words: "the constant factors... are frequently the entire story," "the real test of a book like this: whether you *return* to it." Ad-copy rhythm for what should be a plain statement of intent.

### Complexity Analysis

*web/src/pages/chapters/complexity-analysis.mdx · 2,489 words*

**Verdict: mostly solid, one real error, one weak example.** The mechanics (Big-O definition, amortized analysis, the insertion-sort-below-16 claim, the mistakes-interviewers-love table) are all correct and worth keeping. Two things need fixing before you'd want your name on them.

**Technical**

- **Wrong:** "a quadratic one does a trillion — the difference between instant and *next week*." `n²` at `n=1,000,000` is `10^12` operations — the trillion figure is right — but a modern CPU does `10^9–10^10` simple ops/sec, so a trillion operations is minutes to roughly an hour, not a week. This is the kind of number a reader will actually run and catch you on. Fix the framing or give a real wall-clock estimate.
- **Contestable example:** "`std::sort` beats a hand-written `O(n)` bucket sort on most real inputs, because its constant is tiny and the bucket sort's is not." Bucket sort is only `O(n)` under distributional assumptions (roughly uniform keys over a known range) that most real inputs don't satisfy — when they do hold, a well-written bucket sort wins. The point being made (constant factors matter) is right; this example argues it badly and a reader who's implemented bucket sort will push back. Swap in a cleaner same-class comparison.
- Everything else checks out: the log/linear/quadratic arithmetic, the L1-vs-main-memory "about a hundred times" figure (matches the standard \~1ns vs \~100ns numbers), the 10–50× array-vs-list figure (consistent with the introduction chapter once that one's fixed), the `push_back` amortized-O(1) analysis, and the insertion-sort-below-\~16-elements claim (true of GCC's introsort implementation).

**Voice tells**

- Bolded topic-sentence bullets again: "Drop constants.", "Drop lower-order terms.", "Sequential work adds; nested work multiplies."
- Self-congratulatory framing: "Here is the sentence that trips up most people who learned Big-O from a textbook," "the interesting part — the part most books skip —" — sets up the author as more insightful than other books rather than just explaining.
- "That is genuinely most of the notation" — the word "genuinely" doing reassurance work is a recurring tic; expect it elsewhere.
- Heavy em-dash rate throughout — roughly one every 2–3 sentences in places.

## Linear Structures

### Basic Data Structures (Arrays)

*web/src/pages/chapters/basic-data-structures.mdx · 1,642 words*

**Verdict: technically clean.** Nothing factually wrong. AoS/SoA, `reserve()`, amortized doubling, and the production examples (`std::vector`, NumPy, columnar stores, Kafka-as-log, ring buffers) all check out.

**Technical**

- No errors found. The two-pointer/sliding-window/prefix-sum interview content is standard and correct.

**Voice tells**

- "Contiguity giveth and contiguity taketh away" — a forced idiom-flip, reaching for a clever turn of phrase rather than just stating the tradeoff.
- Ends with the same formula every chapter so far has used: "Next, \[chapter\] — \[one-clause description of what it solves\]." Once is a nice transition; verbatim across every chapter is a template, not your voice.
- Bolded topic-sentence bullets again ("Default to a dynamic array...", "reserve() when you know the size...").

### Concurrency Fundamentals

*web/src/pages/chapters/concurrency-fundamentals.mdx · 2,196 words*

**Verdict: technically strong, the best-checked chapter so far.** Every specific claim held up: the load-modify-store breakdown of `counter++`, the C++ data-race-is-UB point, mutex happens-before visibility, the four Coffman deadlock conditions, `std::scoped_lock`'s deadlock-free acquisition, false sharing and `alignas(64)`, CAS and the ABA problem, RCU in the kernel. Nothing to correct.

**Technical**

- No errors found.

**Voice tells**

- The dramatized bug scenario — "the bug only shows up on the customer's 64-core machine, at 3 a.m., once every ten million requests" — is vivid but it's the kind of invented specific detail (why 64-core, why 3 a.m., why ten million) that AI writing reaches for to sound concrete without being concrete.
- "There is one skill underneath all of concurrency, and it is worth stating before anything else" — throat-clearing before the point, rather than just making the point.
- Short declarative-pair sentences for emphasis ("Correctness first.") — a recurring rhythm across chapters, not just this one.

### Memory Hierarchy

*web/src/pages/chapters/memory-hierarchy.mdx · 2,425 words*

**Verdict: the strongest chapter so far — worth keeping close to as-is.** The "note on the measurements" and "a benchmark that is not here" sections are the most genuinely valuable writing in the book: admitting the accumulator-dependency-chain bug that made two layouts look identical, explaining why the C++ line-size experiment doesn't survive porting to JS, being upfront that browsers coarsen timers as a Spectre mitigation. That's the voice of someone who actually built and debugged the benchmark, not a description of one. Lean into more of this everywhere.

**Technical**

- "a cache line is... 128 bytes on Apple Silicon" is stated as flat fact. What's actually well-documented is that Apple Silicon's physical line is 64 bytes like other ARM chips, but its prefetcher pairs adjacent lines so it *behaves* like 128 bytes for locality purposes — a real but different claim than "the cache line is 128 bytes." Worth a citation or a rephrase.
- "JavaScript spends roughly half a nanosecond per loop iteration on bounds checks and dispatch" is stated with a precision that reads like a measured number but isn't sourced. Either cite where it came from or soften to an order-of-magnitude claim.
- The chapter never states a multiplier for Loop A vs B — the live benchmark reports it — but its neighbours do, and they disagree: the README says "thirty to sixty times," complexity-analysis says "10–50×" for array-vs-list, linked-lists says "often 30–50×," the introduction says "forty times." The nearest figure in this chapter is a different claim — "typically thirty to a hundred times slower" for DRAM against the level above it (line 80), which is latency, not the loop ratio. A reader will conflate all five. Full treatment in Synthesis.

**Voice tells**

- Lighter here — the honesty about the benchmark's limits crowds out the aphorisms. Still some: "Let's watch it happen," and "This is the single most useful thing to know about performance on modern hardware" (a superlative the content already earns without needing to state it).

### Linked Lists

*web/src/pages/chapters/linked-lists.mdx · 2,082 words*

**Verdict: technically solid, one precision slip.** The node/pointer mechanics, the LRU-cache and intrusive-list examples, and the Floyd's-cycle-detection / dummy-head interview content are all correct — including the specific, checkable claim that Redis approximates LRU via sampling rather than a true list (accurate, and a nice detail to have gotten right).

**Technical**

- "a cache miss: a \~100-cycle stall" mixes units with the rest of the book. Elsewhere memory latency is consistently given in nanoseconds (\~100ns for a DRAM miss). At a 3 GHz clock, 100ns is roughly 300 cycles, not 100 — this understates the stall by about 3×. Convert to cycles consistently everywhere, or keep everything in nanoseconds; right now it silently switches units.
- Same recurring-multiplier issue as memory-hierarchy: "often 30–50×" here vs. "10–50×" in complexity-analysis for the same array-vs-list comparison.

**Voice tells**

- "That's the promise. The catch is..." / "Here is where the theory meets the machine, and where the linked list's promise quietly falls apart" — scene-setting phrases that dramatize before explaining, a repeated device across chapters.
- "Vector versus list: it's almost always vector." — the fragment-for-emphasis pattern (no verb, just a punchy restatement) shows up at least once per chapter now.

### Stacks and Queues

*web/src/pages/chapters/stacks-and-queues.mdx · 1,516 words*

**Verdict: technically clean.** `std::stack` defaulting to `std::deque`, the ring-buffer full/empty disambiguation (the `count` field vs. the wasted-slot alternative), the call-stack/stack-overflow explanation, and DFS-uses-stack/BFS-uses-queue are all correct.

**Technical**

- No errors found.
- Kafka/RabbitMQ/SQS collapsed into "queues at scale" is a simplification that slightly overstates it — Kafka is a log with consumer offsets, not a queue that removes messages on read. Minor, but worth a clause distinguishing them since you'd know the difference and a careful reader might not let it slide.

**Voice tells**

- "That sounds like a downgrade. It is the entire point." — the short declarative-pair rhythm used for emphasis, now a clearly established pattern across every chapter read so far.

## Non-Linear Structures

### Trees and Binary Trees

*web/src/pages/chapters/trees-and-binary-trees.mdx · 2,385 words*

**Verdict: technically clean, one recurring unit slip, one currency nit.** The ordering invariant, rotations, the AVL-vs-red-black tradeoff, and the note that `std::map`/`std::set`/Java's `TreeMap` are red-black trees are all correct.

**Technical**

- "the CPU stalls for \~100 cycles fetching a line from main memory" — same units problem flagged in linked-lists: the rest of the book states memory latency in nanoseconds (\~100ns), and 100ns is closer to 300 cycles at 3GHz. This exact phrase recurs in at least linked-lists and hash-tables too — it's the book's default way of describing a cache miss, not a one-off, and should be fixed everywhere at once (Synthesis).
- The Linux CFS claim ("keeps runnable tasks in a red-black tree keyed by virtual runtime") was accurate for CFS, but Linux 6.6 (2023) replaced CFS's core algorithm with EEVDF for most systems — worth a "historically" qualifier or a version note.

**Voice tells**

- "Here is the uncomfortable part, and it is the book's whole thesis in miniature" — self-aware scene-setting, the same device as "the part most books skip" elsewhere.
- The chapter announces its own punchline in the opening paragraph ("why databases don't actually use binary trees") and then delivers exactly that at the end — a tidy, pre-announced structure that reads more like an essay written to an outline than someone explaining something they know.

### String Search Algorithms

*chapters/string-search-algorithms.md · 2,460 words*

**Verdict: the cleanest chapter in the book, technically.** Every worked example survives being run by hand — I traced the Boyer-Moore search and the LPS table character by character and both are exactly right, including the shift arithmetic. Two things to fix, neither in the algorithms.

**Technical**

- **Overclaimed:** "This is the algorithm behind `grep`, `ripgrep`, and `ag`." GNU grep is a fair claim (Boyer-Moore over `memchr`). ripgrep is not — its literal search runs on SIMD (`memchr` and the Teddy multi-substring algorithm in the `regex` crate), which is a different idea from bad-character skipping, and it's the reason ripgrep is fast. Naming it here credits Boyer-Moore for a win SIMD earned. The Modern Optimizations chapter makes the SIMD argument properly, which makes the collision worse.
- **Dangling references:** "these are the concurrency invariants from [Chapter 4] (see Section 3.5.3)" and, a sentence later, "(Section 3.5.10)." No section numbering like that exists anywhere in the book — it's left over from a pre-renumbering draft. A reader who goes looking finds nothing.
- Verified correct and worth leaving alone: the Boyer-Moore trace of `"TATGTG"` in `"GCAATGCCTATGTGACC"` (mismatch at `text[3]`, shift of 2, then the whole-pattern jump past the absent `C` to the match at position 8), the LPS array for `"ABABCABAB"`, the Aho-Corasick failure-link explanation and its `sh`→`h` / `she`→`he` example, and every row of the complexity table.

**Voice tells**

- "Here is the field. The shape matters more than any individual cell" — sorting-algorithms opens its table with "Here is the field. Memorize the shape of it, not the individual cells." Two chapters, one sentence, barely disguised.
- "The trade they all make is the same one" followed by a five-item rule-of-three list, then the same pivot ("That payoff is not free and not always worth it") the other algorithm chapters use.

### Recursion and Backtracking

*chapters/recursion-and-backtracking.md · 2,738 words*

**Verdict: technically clean.** No errors found. The call-stack framing is the right one and the details are correct: the 1–8 MB thread stack (consistent with the figure dynamic-programming uses), the point that C++ does not *guarantee* tail-call optimization even where GCC and Clang perform it at `-O2`, the heap-allocated explicit stack as the fix for depth that scales with `n`, and the cross-reference to Chapter 19 for divide and conquer.

**Technical**

- No errors found.

**Voice tells**

- "Every book tells you recursion 'uses the stack.' Here is what that actually means" — the other-books-are-worse move again, and by this chapter it is a reflex rather than a point.
- "turns an exponential search into one that finishes before the heat death of the universe" — the joke that every algorithms text makes.
- "it's a loop wearing a costume — write the loop" — the aphoristic close, one per section.

### Sorting Algorithms

*chapters/sorting-algorithms.md · 3,628 words*

**Verdict: technically strong, and the source of the book's clearest internal contradiction.** The systems half — branch prediction, mergesort's sequential merge versus quicksort's partition, external sorting — is the best argument in the book for why the chapter exists at all.

**Technical**

- **Contradicts another chapter:** the `(lo + hi) / 2` overflow "lived in the JDK's binary search for nine years." Searching-algorithms says the same bug sat in "the Java standard library's binary search… for roughly two decades." Nine years is right for the JDK (shipped in 1.2, found in 2006); two decades fits the *Programming Pearls* lineage, which that sentence also names. Divide-and-conquer sides with this chapter and says nine. Two against one — fix the searching chapter, not this one.
- **Contradicts another chapter, again:** here, counting and radix "beat every comparison sort" when they apply; complexity-analysis uses `std::sort` beating "a hand-written `O(n)` bucket sort on most real inputs" as its constant-factors example. This chapter states the distributional caveat correctly in its own parenthetical. The two claims can coexist only if the reader notices which inputs each is talking about, and nothing points that out.
- **Conflated:** "`std::sort` uses **median-of-three** (or median-of-medians) pivots." Median-of-three is the pivot heuristic libstdc++ actually uses; median-of-medians is the deterministic `O(n)` selection algorithm, which no production sort uses for pivots because its constant is far too large. The parenthetical makes them sound interchangeable.
- **Loose:** "Heapsort is not stable, and stability is a property of the implementation, not just the name." Heapsort's instability is inherent to sifting, not an implementation choice.
- Verified correct: the `~2·log₂(n)` introsort depth limit, the ~16-element threshold *and* the detail that introsort leaves small subarrays unsorted for one final insertion pass over the whole array (this is genuinely how libstdc++ does it and most descriptions get it wrong), the 15–20-cycle misprediction penalty, Timsort in Python and for Java objects, dual-pivot quicksort for Java primitives, `std::stable_sort` as a merge sort, and the counting/radix bounds.

**Voice tells**

- "Here is a result that startles people the first time they see it" — the reveal-framing, third chapter running.
- "the part most treatments skip" — the same construction as complexity-analysis's "the part most books skip."
- "That is the real lesson of this chapter, and it recurs throughout systems work" — the chapter grading its own significance.
- "Bubble sort has no virtues worth the page" — a line written to be quoted.

### Hash Tables and Hashing

*web/src/pages/chapters/hash-tables-and-hashing.mdx · 2,460 words*

**Verdict: technically strong**, including specific, checkable claims that hold up: `std::unordered_map`'s chaining requirement is a real consequence of the standard's iterator/reference-stability guarantees (a favorite point among C++ performance engineers), Java 8's HashMap treeification at 8 entries per bucket is correct, Go's 8-slots-per-bucket design is correct, and the OpenSearch/Elasticsearch fixed-shard-count-at-creation claim is accurate — directly in your own domain and worth double-checking for that reason alone, and it checks out.

**Technical**

- "commonly 0.7, 0.75, or for the fastest tables 0.5" has it backwards for the tables named two paragraphs earlier: SwissTable-style implementations (`absl::flat_hash_map` and similar) are fast *because* SIMD probing lets them run at a high load factor (commonly \~0.875), not a low one — 0.5 wastes half the array for no benefit once probing is cheap. Worth checking against the actual abseil source before publishing this number.
- The recurring "\~100 cycles" cache-miss phrase again (Synthesis).

**Voice tells**

- "The hash table asks a bolder question" — anthropomorphizing the data structure as an agent with intent, a device used elsewhere too (the array "forces you," the tree "refuses the choice").
- "and there is always a catch" — a small aside doing a lot of rhetorical work to sound wry.

### Graphs

*web/src/pages/chapters/graphs.mdx · 5,386 words of prose (6,700 lines with its four-language code)*

**Verdict: the outlier.** Every other chapter in `web/src/pages/chapters/` was rewritten for the site; this one was moved there. It is the longest chapter in the book, it is the only one whose cross-references are wrong, and it is the only one missing the furniture the rest of the rewritten set shares. The algorithms themselves are fine — it's the migration that didn't happen.

**Technical**

- **Wrong chapter numbers, four of them.** "Trees (Chapter 6)" — trees is Chapter 8; 6 is linked lists. "Both classic algorithms are greedy (Chapter 16)" — greedy is 18; 16 is Heaps, Tries, and Beyond. "[Chapter 3.6]", "[Chapter 13]" and "[Chapter 3.5]" are pre-renumbering references to memory-hierarchy (5), searching (15) and concurrency (4). Worth being precise about the blast radius: the *link targets* still work, because `remarkRewriteLinks` rewrites the legacy `NN-name.md` paths — I confirmed `href="/chapters/memory-hierarchy"` in the built `web/dist/chapters/graphs/index.html`. So nothing 404s; the visible text just names the wrong chapters.
- **Wrong in the edge case:** "Every bridge forces an articulation point at one of its ends, but not the reverse." Not for an isolated edge — in a two-vertex component both endpoints have degree 1, the edge is a bridge, and neither endpoint is an articulation point. The standard statement needs the degree-greater-than-1 qualifier.
- **A fourth set of cache numbers:** "a single cache-friendly load (~5–10 cycles)" against "a cache miss of 50–200 cycles." Both are more defensible than the book's default `~100 cycles`, which is the problem — see Synthesis.
- Verified correct, and there is a lot of it: the Kruskal and Prim traces (both reach weight 11 on the same graph, and the edge sets agree), the Dijkstra trace and its final distances, Kahn's topological trace, the `low[v] > disc[u]` / `low[v] >= disc[u]` bridge-versus-articulation conditions and the root's two-children rule, Union-Find's `O(α(n))` with path compression plus union by rank, Kosaraju versus Tarjan, and 0-1 BFS with the deque.

**Structural**

- No `InProduction`, no `InterviewChecklist`, no Takeaways, and no "Next, …" hand-off — the only custom chapter without them. It ends on "The next chapters build on this foundation, moving into searching algorithms and more advanced structures," which is the voice of a generic chapter break, not this book's.
- Title Case headings ("When the Relationships Are the Data", "Representations: The Memory Decision That Governs Everything") against sentence case everywhere else.
- Heading levels skip h2 → h4 under Topological Sorting and in the DFS/BFS sections, so the chapter's table of contents renders with holes in it.

**Voice tells**

- Mixed, and that is the tell: the opening two paragraphs and the representations section are in the book's voice ("Big-O picks the representation, but memory layout picks the winner"), while the algorithm sections are flat reference prose with "Think of it like exploring a maze" and step-by-step tables. Two registers in one chapter.

## Algorithm Design

### Dynamic Programming

*chapters/dynamic-programming.md · 3,231 words*

**Verdict: one flatly wrong number, in the chapter's most memorable sentence.** Everything else holds up, including the systems section, which is the part of this chapter that justifies its place in this book rather than a general algorithms text.

**Technical**

- **Wrong:** "`fibonacci(40)` makes about a trillion calls." The naive recursion makes `2·F(41) − 1` calls — about **331 million**, not 10¹². The call tree grows as φⁿ (≈1.618ⁿ), not 2ⁿ; the `O(2ⁿ)` in the very next sentence is the loose upper bound, and this sentence quietly treats it as the count. It is off by a factor of roughly 3,000, and it is the single easiest number in the book for a reader to check — instrument the function with a counter and it takes thirty seconds. (331 million calls is still a devastating number for `fib(40)`; the honest figure makes the point just as well.)
- **Unsupported chain:** "A miss costs \~100–300 cycles and sequential access is roughly 10× faster than random, so tabulation is often 2–3× faster despite identical Big-O." Three numbers, none sourced, multiplied into a fourth. Directionally right; stated as though measured.
- The `~100–300 cycles` miss figure is the book's third variant (Synthesis).
- Verified correct: the backwards-versus-forwards capacity loop as the entire difference between 0/1 and unbounded knapsack (stated more clearly here than in most textbooks), LIS via patience sorting at `O(n log n)`, the 1–8 MB stack figure, the rolling-array space reductions, and all three in-text chapter numbers.

**Voice tells**

- Lighter than most chapters — the material is mechanical and the prose mostly lets it be.
- "Two properties have to hold for the trick to work, and together they are the whole test for whether something is a DP problem" — the this-is-the-whole-thing framing, which by now appears in most chapters.

### Searching Algorithms

*chapters/searching-algorithms.md · 2,463 words*

**Verdict: strong, and the source of the other half of the JDK contradiction.** The linear-beats-binary argument is the book's thesis in its sharpest form and the chapter knows it.

**Technical**

- **Wrong:** the overflow bug "sat undetected in the Java standard library's binary search (and in Jon Bentley's *Programming Pearls*…) for roughly two decades." Two decades is right for the algorithm's published history; the JDK shipped it in 1998 and Bloch found it in 2006. Sorting-algorithms and divide-and-conquer both say nine years, for the JDK specifically. As written this chapter attributes the two-decade figure to the standard library.
- `100–300 cycles` for a miss and `~15-cycle` for a misprediction — the miss figure disagrees with four other chapters (Synthesis); the misprediction figure is fine.
- Verified correct: all six in-text chapter numbers (2, 8, 9, 11, 12, 16 — every one matches the manifest), the jump/exponential/interpolation bounds and their preconditions, the `lowerBound`/`upperBound` arithmetic for first/last/count/insertion-point, the inclusive-versus-half-open convention discussion (the most useful page in the chapter), and the interpolation-search overflow and flat-range guards.

**Voice tells**

- "Here is the sentence that separates the textbook from the machine" — complexity-analysis has "Here is the sentence that trips up most people who learned Big-O from a textbook." Same construction, same job, two chapters.
- "That instinct is wrong often enough to be dangerous." / "Below it, *just scan the vector.*" — the italicised imperative close.

### Heaps, Tries, and Beyond

*chapters/advanced-data-structures.md · 3,910 words*

**Verdict: the broadest chapter, and accurate on the hard parts.** It covers eleven structures without getting any of the theory wrong, which is genuinely difficult. The problems are all in the performance claims layered on top.

**Technical**

- **Wrong:** the heap table's "Build heap | O(n) | ~log n" cache-miss cell. Build-heap sifts down over the whole array — it touches every one of the `n` elements, so it takes on the order of `n / 16` misses for 4-byte keys on a 64-byte line, not `log n`. The `0–2` for insert/extract is right, which makes the `~log n` look like a typo that hardened into a table row.
- **Unsupported:** "it runs 2–3× faster than a pointer-based priority queue of the same `O(log n)` and uses about half the memory," and "a pointer-based tree of the same height would chase 2–5 cache lines per level." Both read as measurements. Neither is sourced, and this is a book with a live benchmark harness — these are two of the easiest claims in it to actually measure.
- Verified correct, including the parts most treatments get wrong: the Count-Min sketch parameters (`w = ⌈e/ε⌉ = 272`, `d = ⌈ln(1/δ)⌉ = 5`, ~1,360 counters at ε = δ = 0.01 — I checked the arithmetic), the Fibonacci heap's `O(1)` amortized decrease-key and its consequence for dense-graph Dijkstra (`O(V log V + E)`), the skip list's ~2 levels per element, Redis using skip lists for sorted sets, Ukkonen/SA-IS/DC3 for suffix structures, path copying at `O(log n)` per version, and the sparse table's idempotence requirement.

**Voice tells**

- "The skill isn't memorizing these structures — it's recognizing…" — the not-X-but-Y construction, which appears in most chapter openings.
- "genuinely" twice in one chapter, both times doing reassurance work.

### Problem Solving Strategies

*chapters/problem-solving-strategies.md · 2,479 words*

**Verdict: technically clean.** No errors. The constraint-to-complexity table (`n ≤ 20` → exponential, `n ≤ 2000` → `O(n²)`, `n ≤ 10⁶` → `O(n log n)`) is the standard competitive-programming heuristic and is stated correctly, and the pattern signals are the right ones.

**Technical**

- No errors found.
- Formatting: "Plain binary search on a sorted array (Chapter [15](…))" puts the word outside the link, unlike every other cross-reference in the book.

**Voice tells**

- "That skill is not talent." — the fragment-for-emphasis pattern, now confirmed in every chapter audited.
- "Get good at the recognition step and the code writes itself, because you have written that code before under a different name" — an aphorism where a plain claim would do.
- The six-step framework is six bolded topic sentences in a row, the densest instance of the listicle pattern in the book.

### Greedy Algorithms

*chapters/greedy-algorithms.md · 2,723 words*

**Verdict: technically clean, one generalization that overreaches.** The exchange argument is introduced once and then reused for scheduling, fractional knapsack, Huffman, and the MST cut property — that is genuinely good pedagogical structure and the proofs are all correct.

**Technical**

- **Contestable:** "there's a theorem that says the greedy algorithm is optimal for *any* problem whose feasible sets form a matroid… it's the reason MST, activity selection, and a whole class of scheduling problems all bow to the same simple loop." The theorem is real and it does explain MST (the graphic matroid). It does not explain activity selection — sets of mutually compatible intervals do not form a matroid, and the chapter's own earlier exchange argument is what proves that case. Listing them together credits the wrong theorem.
- Verified correct: the earliest-finish-time exchange argument, why shortest-job-first and earliest-start-first fail, the fractional-versus-0/1 knapsack "no sliver to swap" explanation (the sharpest version of that point I have read), Huffman's bottom-up merge and its single-symbol edge case, the non-negativity precondition for Dijkstra's greedy choice, and the cut property.

**Voice tells**

- "Say this, not that" — this and sorting-algorithms are the only two markdown chapters carrying the interview-checklist device from the rewritten MDX set, which makes the two stores feel half-merged.
- "Get that right and greedy is a scalpel. Get it wrong and you have shipped a bug" — the parallel-construction pair, one per chapter.

### Divide and Conquer

*chapters/divide-and-conquer.md · 3,175 words*

**Verdict: the most reliable mathematics in the book.** I checked every row of the recurrence table and every Master Theorem case statement, and they are all correct — including the regularity condition in Case 3, which most treatments drop.

**Technical**

- No errors found. Karatsuba's `log₂3 ≈ 1.585`, Strassen's `log₂7 ≈ 2.807`, recursive matrix multiplication's `log₂8 = 3`, quickselect's collapse to `Θ(n)` under Case 3, and binary search's `a = 1` case all check out, as does the framing that the design lever is "shrink `a` or cheapen `f(n)`."
- Sides with sorting-algorithms on the JDK bug ("nine years"), against searching-algorithms.

**Voice tells**

- "That second payoff is the one other books skip, and it is the reason this chapter exists." The other-books move has now been promoted from an aside to the stated justification for a chapter's existence.
- "The art is entirely in steps 1 and 3" / "Everything below is a study in where that line falls" — the chapter narrating its own structure before delivering it.

## Advanced Topics & Storage Engines

### Modern Optimizations

*chapters/advanced-topics.md · 3,019 words*

**Verdict: technically strong — the hardest chapter to fact-check and it holds up.** Every intrinsic, every idiom, and every failure mode is right, and the "which lever do I pull" framing (SIMD does nothing for a memory-bound loop) is the correct instinct to teach.

**Technical**

- **Dead anchor:** false sharing links to `/chapters/memory-hierarchy#false-sharing-and-cache-coherency`. Memory-hierarchy has seven `##` headings and none of them is that one — false sharing is covered in **concurrency-fundamentals** (Chapter 4). The link resolves to the top of the wrong chapter, silently, which is worse than a 404 because nothing reports it.
- **A fourth cache-miss figure:** "stalls \~200 cycles on each miss," against \~100 elsewhere, 100–300 in two chapters, and 50–200 in graphs (Synthesis).
- Verified correct: Muła's first-and-last-byte `sse4-strstr` filter, `_mm256_loadu_si256` being mandatory (and aligned loads on unaligned text being UB, not merely slow), the `__builtin_ctz` / `mask &= mask - 1` bitmask idiom, Shift-And's word-size ceiling and its extension to mismatches and character classes, Horspool's average shift approaching `m`, `alignas(64)` padding with the ~56-byte cost, `perf c2c` and `perf stat -e branch-misses` as the diagnostic tools, and the `__builtin_prefetch(addr, 0, 3)` hint semantics.
- The warning that branchless code loses on *predictable* branches is the kind of caveat that gets left out of optimization writing, and it's right.

**Voice tells**

- Lightest of the markdown chapters — the material is specific enough to crowd out the aphorisms, the same effect memory-hierarchy gets.
- Still: "Knowing which world you are in is most of the battle" and "Prefetching is a scalpel, not a hammer" — one aphorism per section, on schedule.

### Benchmarking and Load Testing

*chapters/benchmarking-and-load-testing.md · 2,878 words*

**Verdict: with memory-hierarchy, the best writing in the book, and for the same reason.** "The noise is one-sided" is a genuinely clarifying frame, the four design decisions in the harness are each justified rather than asserted, and the chapter is honest that hot-cache and cold-cache are different questions rather than pretending one is correct.

**Technical**

- No errors found. `high_resolution_clock` being permitted to alias the system clock, `doNotOptimize` compiling to zero instructions while constraining the optimizer, sizing batches so the timed region dwarfs `now()`'s overhead, latency and throughput not being reciprocals because loads overlap, and reporting the minimum rather than the mean — all correct and correctly reasoned.
- Editing slip: the "Believe a null result" bullet opens with "suspect the benchmark before you believe it" and closes with "If a benchmark tells you an effect does not exist, suspect the benchmark." The same sentence twice, forty words apart.

**Voice tells**

- This chapter earns its superlatives, which is exactly why it doesn't need "This is the chapter the rest of the book leans on" in the first line — the next three paragraphs prove it.
- The accumulator-bug story is the book at its best: a specific mistake, what it reported, and why. More of this.

### B-Trees

*web/src/pages/chapters/b-trees.mdx · 1,488 words*

**Verdict: clean, with one internal inconsistency in the chapter's central argument.**

**Technical**

- **Inconsistent:** the argument for node width is built on the cache line — "a cache miss brings in a whole 64-byte line whether you use one key or sixteen. So — use sixteen." Two paragraphs later the node holds 32 keys, and the benchmark uses 32. Thirty-two 8-byte keys is 256 bytes: four cache lines, not one. Both numbers are defensible in isolation, but "sized to a cache line" is the whole rhetorical move and 32 breaks it.
- **Overclaimed:** "a disk seek is not 100 cycles but ten *million*." A 10 ms HDD seek at 3 GHz is ~30 million cycles; the NVMe SSDs databases actually run on are ~100 µs, or ~300 thousand. The figure is between two eras of storage and matches neither.
- Carries the recurring `~100 cycles` phrasing (Synthesis).
- Verified correct: 32 keys per node giving ~4 levels for a million keys (32⁴ ≈ 1.05M), the B+ leaf linkage as the reason range scans are sequential, 8–16 KB node sizing matching Postgres (8K) and InnoDB (16K), ext4's HTree, Btrfs, LMDB and BoltDB as memory-mapped B+ trees, SQLite, and Lucene's BKD-trees for numeric and geo fields.

**Voice tells**

- "Understanding why is one of the most clarifying moments in systems programming" — a superlative in the second sentence, before the reader has been shown anything.
- "The fix is almost obvious once you see the problem. … So — use sixteen. Or thirty-two." — the dramatised reveal and the fragment-for-emphasis, in consecutive sentences.

### LSM Trees

*web/src/pages/chapters/lsm-trees.mdx · 1,456 words*

**Verdict: clean; one claim that has aged and one that reaches past the evidence.** The write-path explanation is correct and compact, and closing the book's arc back onto consistent hashing works.

**Technical**

- **Dated:** "RocksDB … is the storage layer inside an enormous amount of infrastructure: it backs Kafka Streams' state stores, CockroachDB, TiKV." CockroachDB replaced RocksDB with Pebble, its own Go engine, as the default in v21.1 (2021) — the migration was public and well documented. Kafka Streams and TiKV are still fair. Either drop CockroachDB or mark it as historical.
- **Reaches:** "systems like Cassandra, DynamoDB, and distributed search clusters are built [as] a hash table of machines, each running a log-structured merge tree." The Dynamo paper's consistent hashing is public; DynamoDB's current storage engine is not, and the original Dynamo used pluggable engines including BerkeleyDB. Cassandra and ScyllaDB carry that sentence by themselves.
- Verified correct: the memtable / write-ahead log / SSTable flush / compaction path and its immutability, tombstones for deletes, a Bloom filter per SSTable plus sorted-block indexes as the read-path mitigation, the write/read/space amplification triangle as the real tuning surface, Bigtable as the source of the vocabulary, and Lucene's buffer-flush-merge cycle being LSM-shaped (with "force merge" as compaction under another name).

**Voice tells**

- "There is no free lunch" — the one stock idiom the book had so far avoided.
- "begins from a single, almost stubborn idea" and "one of the most influential ideas in modern systems" — two superlatives in the opening, before the mechanism.
- The closing arc recap ("An array gave contiguous speed but slow middle-inserts; a linked list fixed inserts but lost the cache; …") is the introduction's through-line restated, and inherits the same problem flagged there: it reads as a history of how these structures came to be, and it isn't one.

## Synthesis

Nine patterns account for nearly every finding above. Fixing them centrally is worth more than editing chapter by chapter, and most of them are search-and-replace with a decision attached.

### 1. Pick one cache-miss number and use it everywhere

The book currently quotes five:

| Figure | Where |
|---|---|
| `~100 cycles` | linked-lists, trees-and-binary-trees, hash-tables-and-hashing, b-trees |
| `100–300 cycles` | searching-algorithms, dynamic-programming |
| `50–200 cycles` (and `~5–10` for a hit) | graphs |
| `~200 cycles` | advanced-topics |
| `~100ns` | memory-hierarchy, complexity-analysis |

Worse than the spread is that the most common one is wrong in its own units: \~100 ns at 3 GHz is roughly **300 cycles**, so the book's default phrase understates the stall it is describing by about 3×, in the four chapters where it is doing the most work. The fix is one decision — state the miss in nanoseconds, since that is what memory-hierarchy measures and what survives a clock-speed change — and then one phrasing everywhere else: "\~100 ns, roughly 300 cycles." Eight files.

### 2. Give each multiplier its own sentence

Four figures for what a reader will take as one claim: "thirty to sixty times" (README), "often forty times faster" (introduction), "10–50×" (complexity-analysis), "30–50×" twice (linked-lists). They come from at least two different benchmarks — random-index access inside one array, and array-versus-linked-list traversal — and memory-hierarchy, the chapter that actually measures this, states no multiplier at all because its benchmark reports one live. Either name the benchmark in each sentence ("walking a linked list versus an array," "random indexing versus sequential") or delete the prose numbers and let the live benchmark be the source of truth. The second option is more in keeping with the rest of the book.

### 3. The templated furniture

- **"Say this, not that"** opens the interview checklist in **ten** chapters.
- **"Here is the field…"** opens the comparison table in sorting and string-search, nearly verbatim.
- **"Here is the sentence that…"** opens the key claim in complexity-analysis and searching.
- **"Next, [chapter] — [one clause]"** closes every rewritten chapter but graphs.

A device used once reads as style; used at every occurrence it reads as a template being filled. Keep the interview-checklist headings (they're functional), and vary or cut the three reveal-openers.

### 4. Retire the other-books-are-worse move

"the part most books skip" (complexity-analysis), "the part most treatments skip" (sorting), "the one other books skip, and it is the reason this chapter exists" (divide-and-conquer), "Every book tells you recursion 'uses the stack'" (recursion), "The chapter most books skip entirely" (benchmarking's blurb in `book.ts`). It appears in four parts of the book plus the manifest. It positions the author against a strawman competitor, and in a book whose actual differentiator is a benchmark running on the reader's own CPU, it's the weakest available argument. Cut all five; the material makes the case.

### 5. "genuinely"

Eleven uses across eight chapters, nearly all doing reassurance work ("genuinely most of the notation," "genuinely can't keep up," "genuinely recursive," "genuinely fast"). It's the most distinctive single-word tic in the book. Delete on sight; almost none of them change the meaning of the sentence.

### 6. Two structural rhythms that repeat in every chapter

The **bolded topic-sentence list** ("Drop constants.", "Writes go to memory first.", "Depth is memory.", "Mergesort's access pattern is sequential.") and the **fragment-for-emphasis pair** ("Correctness first.", "That sounds like a downgrade. It is the entire point.", "That skill is not talent.", "Vector versus list: it's almost always vector.") appear in all 23 chapters. Both are effective. Neither survives being the default paragraph shape. The cheapest fix is a pass per chapter that converts one of each back into ordinary prose — the goal is variation, not elimination.

### 7. Two chapters already sound like you

Memory-hierarchy's "a note on the measurements" and benchmarking's null-result story do the same thing: name a specific mistake that was made, say what it reported, and explain why it was wrong. Neither reaches for an aphorism, and both are more convincing than any sentence in the book that asserts the book is convincing. Whatever pass gets made over the other 21 chapters, those two are the target register — and the fastest way to get there is to replace a superlative with the incident that earned it.

### 8. Structural, not prose

- **Graphs is unmigrated.** Wrong chapter numbers, Title Case headings, skipped heading levels, no `InProduction` / `InterviewChecklist` / Takeaways / hand-off, and two registers of prose in one file. It is also the longest chapter in the book. This is the single biggest piece of work the audit found.
- **Three dangling references.** Advanced-topics' `#false-sharing-and-cache-coherency` anchor (the section is in concurrency-fundamentals, Chapter 4), and string-search's "Section 3.5.3" and "Section 3.5.10" from an older numbering scheme.
- **One duplicated sentence** in benchmarking's null-result bullet.
- Worth stating explicitly, since it is the kind of thing an audit usually finds: **no broken links.** The markdown chapters' absolute production URLs and graphs' legacy `.md` paths are both rewritten by `remarkRewriteLinks` at build time — verified in `web/dist/`. The link hygiene here is better than it looks in the source.

### 9. What not to touch

The book's technical high-water marks, all checked and correct, several of them things comparable books get wrong:

- Divide-and-conquer's Master Theorem table, including Case 3's regularity condition.
- String-search's Boyer-Moore and LPS traces — correct character by character.
- Advanced-data-structures' Count-Min sketch parameters and Fibonacci-heap bounds.
- Sorting's account of what introsort actually does at the 16-element threshold.
- Greedy's exchange arguments, particularly fractional-versus-0/1 knapsack.
- Concurrency-fundamentals in full, and benchmarking's harness reasoning in full.
- Graphs' Kruskal, Prim, Dijkstra and Kahn traces, and the bridge/articulation-point conditions.
- Hash-tables' `std::unordered_map` chaining-is-required-by-the-standard point, Java 8 treeification, Go's bucket layout, and the OpenSearch shard-count claim.

### Priority

1. **The eight factual errors**, in descending order of how easily a reader catches them: `fibonacci(40)`'s trillion calls; the quadratic-is-next-week wall-clock claim; the JDK's "two decades"; the SwissTable 0.5 load factor; build-heap's `~log n` misses; the `~100 cycles` unit mismatch across four chapters; the CFS scheduler (EEVDF since Linux 6.6); the Apple Silicon 128-byte cache line.
2. **The three dangling references and the duplicated sentence** — minutes of work each.
3. **The graphs migration** — the largest job, and the one a returning reader is most likely to notice.
4. **The voice pass** — items 3 through 6, worth doing in one sweep across all 23 chapters rather than per chapter, since the whole point is that the repetition is only visible in aggregate.
