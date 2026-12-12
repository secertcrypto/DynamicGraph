# DyGRA: Secure Dynamic Graph Computation

DyGRA is a C++17 research implementation of a two-party secure graph computation framework for graphs with a fixed vertex set and incremental edge insertions. It separates the computation on a fixed base graph from that on newly inserted edges, avoiding full graph reinitialization when new edges arrive.

The repository includes DyGRA, reusable secret-index access (RSIA), and a two-party [Graphiti](https://eprint.iacr.org/2024/1756) implementation for comparison.

## Overview

DyGRA operates on additively secret-shared graph topology and data under the semi-honest two-party model. Its three phases are:

- **Init:** Initialize the base graph and retain the secret permutation mappings for its vertex, source, and destination orders.
- **Insert:** Compile reusable RSIA read and update states for the source and destination of each new edge, respectively. Previously compiled states and base-graph mappings are retained.
- **Iter:** Process the base graph using Graphiti and the accumulated delta edges using RSIA. Securely decode the delta aggregates, combine them with the base aggregates, and apply the vertex function to obtain the next shared vertex state.

RSIA supports repeated reads and additive updates at a secret-shared index over evolving shared arrays. The implementation uses Spiral PIR and oblivious transfer for reads, and distributed DPFs with an LWR-based almost key-homomorphic PRF for updates.

The `two_party` backend executes all three phases with only two computing parties and no preprocessing helper. The older NPH and RSS3 code is retained for development and legacy benchmarks; it is not the two-party DyGRA configuration.

## Requirements and build

- Linux or WSL on an x86-64 processor supporting AES-NI, SSE4.2, and PCLMULQDQ
- GCC or Clang with C++17 support, CMake >= 3.14, OpenSSL development libraries, and Python 3
- OpenMP (optional)
- Internet access for the initial CMake dependency download (`nlohmann/json` 3.11.3)

On Ubuntu:

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake git libssl-dev python3 ca-certificates

git clone --recurse-submodules https://github.com/secertcrypto/DynamicGraph.git
cd DynamicGraph

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DCRIS_BUILD_INIT2PC=ON -DCRIS_BUILD_RSIA_READ=ON
cmake --build build --parallel 4 \
  --target bench_dynamic_graph bench_rsia bench_FullGraphiti
```

EMP 0.2.5 is built from local sources, rather than installed system-wide. If the EMP source checkout is missing or incomplete, obtain a separate copy and configure CMake with its location:

```bash
git clone --depth 1 --branch 0.2.5 https://github.com/emp-toolkit/emp-tool.git ../emp-tool-0.2.5
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DCRIS_BUILD_INIT2PC=ON -DCRIS_BUILD_RSIA_READ=ON \
  -DEMP_TOOL_SOURCE_DIR="$PWD/../emp-tool-0.2.5"
cmake --build build --parallel 4 \
  --target bench_dynamic_graph bench_rsia bench_FullGraphiti
```

Run the commands below from the repository root. The benchmark workers are placed in `build/benchmark/`.

## Running DyGRA

```bash
python3 benchmark/dynamic_graph/run.py \
  --backend two_party \
  --vertices 100 --base-edges 900 \
  --insert-schedule 0,2,0,2 \
  --application weighted_sum \
  --warmup 1 --repeat 3 --threads 1 --check
```

This example performs four iterations, with cumulative delta-edge counts of 0, 2, 2, and 4. Both processes persist throughout a trial. The script generates reproducible public benchmark inputs and distributes additive shares to the workers. With `--check`, outputs are checked against a plaintext reference outside the measured phases.

**Always specify `--backend two_party` for DyGRA experiments.** The launcher currently defaults to `nph`, which starts an additional helper process.

### Main options

| Option | Purpose |
| --- | --- |
| `--vertices N` | Number of vertices (fixed throughout the execution) |
| `--base-edges B` | Number of original edges |
| `--insert-schedule 0,2,0,2` | New edge counts before successive iterations |
| `--rounds T --insert-per-round k` | Alternative constant-size insertion schedule |
| `--insert-file FILE` | Explicit public insertion fixture |
| `--max-delta D --shift ell` | Upper bound on cumulative insertions and optional encoding shift |
| `--application weighted_sum` | Weighted message passing (default) |
| `--application reachability` | Bounded-hop reachability |
| `--seed 42` | Reproducible benchmark fixture |
| `--warmup W --repeat R` | Excluded warmup trials and measured trials |
| `--threads 1` | Single-threaded worker configuration |
| `--check` | Untimed correctness check after each iteration |
| `--port P --timeout SEC` | Local port and per-trial timeout |
| `--out DIR` | New output directory |

The applications retain the vertex state across iterations and insertions. Weighted message passing computes an edge message from the source value and edge weight, then adds incoming messages to the old vertex value. Reachability propagates Boolean activation from vertex 0. These are integer-ring workloads, not a normalized PageRank implementation.

## RSIA benchmarks

The standalone benchmark isolates RSIA from graph computation and measures setup, read/update compilation, and repeated accesses to a fixed-length shared array.

```bash
python3 benchmark/primitives/run_rsia.py \
  --database-size 256 --batch-size 8 --rounds 5 \
  --repeat 3 --threads 1 --check
```

To introduce additional compiled states between rounds:

```bash
python3 benchmark/primitives/run_rsia.py \
  --database-size 256 --insert-schedule 4,2,0,1 \
  --repeat 3 --threads 1 --check
```

A compiled state refers to a secret address, not an additional array element. The array size remains fixed. The standalone LWR update primitive is approximate; DyGRA recovers exact aggregates through encoding and secure decoding.

## Comparison with Graphiti

The full two-party Graphiti benchmark runs secure initialization on shared topology followed by graph iterations:

```bash
python3 benchmark/graphiti/run_full.py \
  --vertices 100 --edges 900 --rounds 5 \
  --application weighted_sum --repeat 3 --threads 1 --check
```

For dynamic graphs, the reinitialization baseline rebuilds the full current graph after each nonempty insertion batch. It preserves the previous secret-shared vertex values and reuses the existing connection and OT contexts. Compare it with DyGRA using identical inputs and parameters:

```bash
# Graphiti with reinitialization
python3 benchmark/graphiti/run_rebuild.py \
  --vertices 100 --base-edges 900 --insert-schedule 0,2,0,2 \
  --application weighted_sum --max-delta 4 --shift 4 \
  --seed 42 --warmup 1 --repeat 3 --threads 1 --check

# DyGRA with reusable states
python3 benchmark/dynamic_graph/run.py \
  --backend two_party \
  --vertices 100 --base-edges 900 --insert-schedule 0,2,0,2 \
  --application weighted_sum --max-delta 4 --shift 4 \
  --seed 42 --warmup 1 --repeat 3 --threads 1 --check
```

For end-to-end comparisons, include initialization, all insertion or reinitialization phases, and all iterations. The baseline defaults to reinitializing only when new edges are inserted (`--reinit-policy on_insert`). Verify that the workload hash and application modulus in the two metadata files match.

## Cryptographic parameters

Vertex and edge data are represented in $\mathbb{Z}_q$. The current implementation fixes the encoded data ring to $\mathbb{Z}_M$ with a 64-bit word length. Let $D_{\max}$ be the public upper bound on the cumulative number of inserted edges and let $\ell$ be the encoding shift.

| Parameter | Implementation setting |
| --- | --- |
| Original data modulus $q$ | $2^{64-\ell}$ |
| Scaling factor $S$ | $2^\ell$ |
| Encoded modulus $M=Sq$ | $2^{64}$ |
| LWR key modulus $Q$ | $2^{128}$ |
| LWR key dimension $d$ | $512$ |
| LWR PRF output ring | $\mathbb{Z}_M$ |

The shift satisfies $1\leq\ell\leq63$ and $2^\ell>2D_{\max}$. By default, the benchmark sets the capacity to the total scheduled insertions and selects the smallest valid shift. An explicit larger shift is also supported. To compare experiments across insertion schedules, use the same capacity and shift so that the original data ring remains unchanged.

Each approximate LWR update contributes at most one unit of error per coordinate. DyGRA scales messages before updating, accumulates the encoded contributions, and uses a secure carry correction to recover the exact aggregate modulo $q$. The original data word length is $64-\ell$ bits; it is not necessarily constant across runs unless the shift is fixed.

## Measurements and results

The dynamic benchmark reports `init`, `insert`, `iter`, and `total` measurements. The insertion phase includes compilation of new read and update states. Iteration includes base and delta processing, secure decoding, and vertex updates. Protocol setup and preprocessing are counted in the phases that execute them.

For each phase, runtime is the largest local elapsed time among the participating processes. Communication is the total transmitted application payload (bytes), excluding network headers and untimed fixture preparation or output validation. In pure two-party mode, the communication total combines the two-party computation and RSIA counters, with no NPH traffic.

Default output locations:

| Benchmark | Results directory |
| --- | --- |
| DyGRA | `Results/dynamic_graph/` |
| Full Graphiti | `Results/graphiti_full/` |
| Graphiti reinitialization | `Results/graphiti_rebuild/` |

The graph launchers save `metadata.json`, `samples.csv`, `summary.csv`, `parties.jsonl`, and worker logs. Metadata records the workload and parameters; samples contain per-trial phase measurements, and summaries contain aggregated statistics. See the individual benchmark guides for the standalone RSIA results and detailed counter definitions.

## Repository layout

| Path | Contents |
| --- | --- |
| [`src/dynamic_graph/`](src/dynamic_graph/) | Stateful DyGRA engine, delta processing, and exact decoding |
| [`src/rsia/`](src/rsia/) | RSIA read and update protocols |
| [`src/2pc/`](src/2pc/) | Two-party arithmetic, secure initialization, and reusable order transformations |
| [`src/graphiti/`](src/graphiti/) | Graph message passing and application functions |
| [`src/spiral/`](src/spiral/) | Spiral PIR backend |
| [`src/sfssgen/`](src/sfssgen/) | Distributed DPF and LWR-based PRF backend |
| [`benchmark/`](benchmark/) | DyGRA, RSIA, Graphiti, and supporting benchmarks |
| [`test/`](test/) | Protocol and graph correctness tests |
| [`third_party/`](third_party/) | External dependencies |

Further documentation: [DyGRA engine](src/dynamic_graph/ENGINE.md), [dynamic graph benchmarks](benchmark/dynamic_graph/README.md), [RSIA benchmarks](benchmark/primitives/README.md), [Graphiti benchmarks](benchmark/graphiti/README.md), and [two-party backend](src/2pc/README.md).

## Testing and implementation scope

```bash
cmake --build build --parallel 4
ctest --test-dir build --output-on-failure
```

This is research and benchmarking software, not a production-hardened MPC service. The runtime assumes valid secret-shared inputs and does not provide malicious-input validation. Benchmark seeds and plaintext output checks are intended only for public test fixtures.

The paper's graph model excludes repeated ordered endpoint pairs. The current runtime also accepts parallel edges with distinct handles, and the default synthetic generator can sample the same endpoint pair more than once. For experiments specifically restricted to the paper's simple directed graph model, ensure that the input generator produces no repeated endpoint pairs across the base graph and all insertion batches. This restriction is not enforced by the secure engine.

The cached LWR update states can consume substantial memory as both the vertex count and cumulative delta-edge count grow. Start with small workloads before scaling up. The two-party initialization path has an implementation limit of $2^{22}$ vertex and edge rows for the graph it initializes. See the engine and benchmark documentation for further limits.

## License

The repository is released under the [MIT License](LICENSE). Third-party components are subject to their respective licenses.
