# ANIb

`anib` is a pure-Rust implementation of the core two-way ANIb workflow from
Enveomics `ani.rb` (also called the standard BLAST-ANI, see FastANI description [here]()). It embeds [LOSAT](https://github.com/satoshikawato/LOSAT)
as a Rust library, so ANI calculation does not launch `makeblastdb` or `blastn`
processes and does not require an external BLAST installation. This Rust anib is 2x faster than known blast ANI implementions, inlcuding pyANI.

The default calculation matches the Enveomics settings:

- overlapping 1,000-bp fragments at 200-bp steps;
- sensitive `blastn` searches in both directions with dust masking disabled;
- one best passing hit per fragment;
- minimum alignment length 700 bp and identity 70%;
- reciprocal best fragment matches;
- the Enveomics post-hoc identity correction (`0.8621`); and
- at least 50 reciprocal hits.

## Build

LOSAT requires Rust 1.92 or newer.

```bash
RUSTFLAGS="-C target-cpu=native" cargo build --release
```

Build with TurboANI-compatible vector plots:

```bash
RUSTFLAGS="-C target-cpu=native" cargo build --release --features visual
```

## Usage

Single pair:

```bash
anib -q query.fna.gz -r reference.fna.gz -t 12 -o ani.tsv -T ani.legacy.tsv
```

Rectangular query-by-reference comparison:

```bash
anib --ql queries.txt --rl references.txt -t 12 -o ani.tsv
```

An all-versus-all upper triangle is automatic when only one list is supplied:

```bash
anib --ql genomes.txt -t 12 -o ani.triangle.tsv
```

With both lists, `--triangle` requires identical paths in identical order:

```bash
anib --ql genomes.txt --rl genomes.txt --triangle -t 12 -o ani.triangle.tsv
```

Each reported row contains:

```text
query  reference  ANI  ANI_SD  reciprocal_fragments  fragments_in_smallest_genome
```

For a single pair, `-T/--tab` writes the original four numeric Enveomics
columns without the two path columns. It can be used with or without `-o`.

Pairs with fewer than `--hits` reciprocal fragments are not written in list
mode. Pair order is deterministic. `--threads` defaults to all logical CPU
cores. For one pair, LOSAT receives all requested
threads. For list input, ordinary worker threads run independent one-thread
LOSAT comparisons, avoiding nested Rayon thread pools.

## Visualization

With the `visual` feature, a single-pair run can reproduce the TurboANI plot
layout from reciprocal BLAST tabular alignments:

```bash
anib -q query.fna.gz -r reference.fna.gz -t 12 -o ani.tsv \
  --visualize comparison.pdf
```

This writes:

- `comparison.pdf` and `comparison.svg`: map plus identity plot;
- `comparison.map.pdf` and `comparison.map.svg`: positional homology map;
- `comparison.identity.pdf` and `comparison.identity.svg`: fragment identities;
- `comparison.conserved.pdf` and `comparison.conserved.svg`: ribbon map;
- `comparison.map`: fragment and contig coordinates; and
- `comparison.blast.tsv`: reciprocal forward BLAST tabular HSPs used by the plots.

PDF files are generated from SVG and remain vector graphics.

## Validation

On a real Streptomyces pair with BLAST-ANI near 85%, Enveomics `ani.rb` using
LOSAT and this in-process implementation both reported ANI `82.74`, SD `5.71`,
11,527 reciprocal fragments, and 38,015 fragments in the smaller genome. All
11,528 lines of the Enveomics alignment table, including its header, were
byte-identical.

On the same 12-thread macOS run with explicit `-task blastn`:

| Implementation | Wall time | Peak RSS | Speedup vs BLAST+ |
|---|---:|---:|---:|
| Enveomics + NCBI BLAST+ 2.17.0 | 231.92 s | 567.4 MiB | 1.00x |
| Enveomics + LOSAT 0.2.0 | 187.11 s | 215.0 MiB | 1.24x |
| In-process Rust ANIb + LOSAT 0.2.0 | 185.07 s | 627.8 MiB | 1.25x |

The library integration removes process and temporary-database dependencies,
but it does not materially outperform the LOSAT command-line pipeline on this
large pair. Its higher peak memory comes from retaining both overlapping
fragment FASTAs and LOSAT result objects in memory.
