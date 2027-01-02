# Merfin

Merfin uses k-mer counts to evaluate genome assemblies, filter variant calls and polish consensus sequences.

Merfin is developed by the [Merfin project](https://github.com/arangrhie/merfin). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `merfin` · `1.1-r2`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/merfin/1.1-r2/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/merfin) and [GHCR](https://github.com/taffish/merfin/pkgs/container/merfin).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**Merfin 1.1** provides two programs. Select `merfin` after the launcher for k-mer based assembly evaluation, variant filtering and polishing, or `meryl` to count k-mers and inspect databases. GenomeScope and its fitted probability tables are separate.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install merfin 1.1-r2
```

## Quick Start

Place the read FASTA `reads.fa` in a writable directory with space for a new `reads.meryl/` database.

```sh
taf-merfin-v1.1-r2 meryl count k=21 reads.fa output reads.meryl
```

Look for the `reads.meryl/` directory containing the 21-mer counts. This step builds the database only.

## Usage

Show TAFFISH app help:

```sh
taf-merfin --help
```

Show the TAFFISH package version:

```sh
taf-merfin --version
```

Show upstream Merfin usage:

```sh
taf-merfin merfin
taf-merfin --
```

Show upstream build version strings:

```sh
taf-merfin merfin --version
taf-merfin meryl --version
```

Show meryl help:

```sh
taf-merfin meryl -h
```

Build a tiny read k-mer database with meryl:

```sh
taf-merfin meryl count k=21 reads.fa output reads.meryl
```

Run common Merfin assembly evaluation modes:

```sh
taf-merfin merfin \
  -hist \
  -sequence assembly.fa \
  -readmers reads.meryl \
  -peak 30 \
  -output assembly.kstar.hist \
  -threads 8
```

```sh
taf-merfin merfin \
  -dump \
  -sequence assembly.fa \
  -readmers reads.meryl \
  -peak 30 \
  -output assembly.kstar.dump \
  -threads 8
```

```sh
taf-merfin merfin \
  -completeness \
  -sequence assembly.fa \
  -readmers reads.meryl \
  -peak 30
```

Run a variant polishing screen:

```sh
taf-merfin merfin \
  -polish \
  -sequence assembly.fa \
  -readmers reads.meryl \
  -peak 30 \
  -vcf calls.vcf \
  -output merfin-polish \
  -threads 8
```

Option-leading calls can also use the default command with `--`:

```sh
taf-merfin -- -hist -sequence assembly.fa -readmers reads.meryl -peak 30 -output assembly.kstar.hist
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
treated as a command available inside the container image. For normal Merfin
workflows, the clearest form is:

```sh
taf-merfin merfin -hist ...
taf-merfin meryl count ...
```

### Modes

Merfin modes included in this package:

```text
-filter         Filter variants by missing k-mers
-polish         Score variants for polishing with k*
-loose          Polishing mode without k*, least conservative
-strict         Polishing mode without k*, most conservative
-better         Legacy polishing mode without k*
-hist           Generate a 0-centered k* histogram
-dump           Dump readK, asmK, and k* per base
-completeness   Compute expected-copy-number k-mer completeness
```

Common inputs:

```text
-sequence PATH   Assembly or consensus FASTA/FASTQ
-readmers DB     Meryl database built from reads
-seqmers DB      Optional pre-built meryl database for the sequence
-peak N          Haploid peak estimate, required outside -filter mode
-prob PATH       Optional lookup table of fitted copy probabilities
-vcf PATH        Variant calls for variant filtering or polishing modes
-output PREFIX   Output path or prefix, depending on mode
-threads N       Number of worker threads
-memory N        Memory limit in GB for k-mer lookup tables
```

### TAFFISH help

```sh
taf-merfin-v1.1-r2 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/merfin/1.1-r2/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Merfin accepts assembly or consensus sequences in FASTA or FASTQ and variant calls in VCF. These files may be plain or compressed with gzip, bzip2 or xz. Depending on the mode, the output name denotes a file or a prefix.

## Technical Details

Release: [v1.1-r2](https://github.com/taffish/merfin/tree/v1.1-r2) · [Package manifest](https://github.com/taffish/merfin/blob/02cbb19b62c58426ca8639bce16bbc1f08487407/taffish.toml) · Image: `ghcr.io/taffish/merfin:1.1-r2`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [Merfin](https://github.com/arangrhie/merfin), a k-mer
based tool for improved variant filtering, assembly evaluation, and polishing
through k-mer validation.

This repository packages upstream Merfin 1.1 as a TAFFISH tool app. The image
builds Merfin from the upstream `v1.1` source tag and vendors the exact meryl
submodule commits recorded by that tag, so the container exposes both `merfin`
and `meryl` through the versioned `taf-merfin` wrapper.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install merfin
```

Install the exact release:

```sh
taf install merfin 1.1-r2
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Package</summary>

```text
name: merfin
command: taf-merfin
version: 1.1-r2
kind: tool
image: ghcr.io/taffish/merfin:1.1-r2
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, downloads and verifies:

```text
Merfin v1.1 source archive
marbl/meryl commit d8f336f791b92c2a265e70bba9f995621b67d195
marbl/meryl-utility commit 4f84efbb0c907b14f5381fca2356bb11a0a12f53
```

It compiles Merfin and meryl from source, then installs:

```text
merfin
meryl
gzip, bzip2, xz for compressed FASTA/FASTQ/VCF input and output
upstream Merfin README, LICENSE, and scripts under /usr/local/share/doc/merfin
meryl and meryl-utility README.licenses files for bundled source attribution
```

The upstream release archive does not include `.git` metadata. Upstream's
version-generation script otherwise falls back to the stale string
`merfin snapshot (v1.0)` during tarball builds. This `1.1-r2` package patches
that fallback at build time so `merfin --version` and the vendored
`meryl --version` report the packaged Merfin release as `merfin 1.1`. The
bundled meryl provenance remains the upstream Merfin `v1.1` submodule commit
listed above, not a standalone Meryl release version.

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

The image intentionally does not bundle GenomeScope 2.0, Merqury, bcftools,
tabix, wigToBigWig, R plotting dependencies, aligners, or variant callers.
Those are separate workflow steps and should be composed with other TAFFISH
apps or local tools when needed.

</details>

<details>
<summary>Smoke Test</summary>

The TAFFISH smoke metadata checks:

```text
exist: merfin, meryl, gzip, bzip2, xz
test:  packaged Merfin version file reports 1.1
test:  packaged meryl submodule commit matches the upstream v1.1 gitlink
test:  merfin --version and vendored meryl --version report merfin 1.1
test:  Merfin usage exposes v1.1 polishing modes such as -loose and -strict
test:  meryl help is available
test:  merfin links against libgomp for OpenMP runtime support
test:  a tiny offline FASTA can be counted with meryl and analyzed by
       merfin -hist, producing a non-empty histogram and Merfin QV* summary
```

This smoke test validates the container, command wiring, meryl database
creation, and a minimal Merfin histogram path. It does not validate biological
polishing accuracy, large-genome memory behavior, fitted probability tables, or
variant filtering on real VCF inputs.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: Apache-2.0.

### Upstream

- Project: Merfin
- Source: <https://github.com/arangrhie/merfin>
- Release: <https://github.com/arangrhie/merfin/releases/tag/v1.1>
- Wiki: <https://github.com/arangrhie/merfin/wiki/Best-practices-for-Merfin>
- License: Apache-2.0
- Citation: Formenti et al. 2022, doi:10.1038/s41592-022-01445-y, PMID:35361932

The repository wrapper files are licensed under Apache-2.0. Upstream Merfin,
meryl, meryl-utility, bundled source files, and related scripts are distributed
under their own upstream terms.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
