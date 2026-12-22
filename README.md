# ANIb

`anib` is a pure-Rust implementation of the core two-way ANIb workflow from
Enveomics `ani.rb` (also called standard BLAST-ANI). It embeds
[LOSAT](https://github.com/satoshikawato/LOSAT) as a Rust library, so ANI
calculation does not launch `makeblastdb` or `blastn` processes and does not
require an external BLAST installation. On the validated 97.55% ANI pair below,
the in-process implementation is 2.18-fold faster than Enveomics `ani.rb` with
NCBI BLAST+ configured for the same sensitive `blastn` search.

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

On a real *Faecalibacterium* genome pair with BLAST-ANI near 97.55%, Enveomics
`ani.rb` with NCBI BLAST+, Enveomics `ani.rb` with LOSAT, and this in-process
implementation all reported ANI `97.548351`, SD `2.917419`, 11,334 reciprocal
fragments, and 14,683 fragments in the smaller genome. The NCBI BLAST+ and Rust
reciprocal-alignment tables were byte-identical, including the header.

The table reports median wall time over three 12-thread macOS runs on the same
decompressed FASTA inputs. NCBI BLAST+ was explicitly run with `-task blastn`;
all methods used overlapping 1,000-bp fragments at 200-bp steps.

| Implementation | Median wall time | ANI | Reciprocal fragments | Speedup vs NCBI BLAST+ |
|---|---:|---:|---:|---:|
| Enveomics `ani.rb` + NCBI BLAST+ 2.17.0 (`-task blastn`) | 18.99 s | 97.548351 | 11,334 | 1.00x |
| Enveomics `ani.rb` + LOSAT 0.2.0 | 14.35 s | 97.548351 | 11,334 | 1.32x |
| In-process Rust ANIb + LOSAT 0.2.0 | 8.71 s | 97.548351 | 11,334 | 2.18x |

The comparison deliberately excludes non-overlapping-fragment estimators: it
benchmarks the same standard, overlapping BLAST-ANI calculation in all three
implementations.
