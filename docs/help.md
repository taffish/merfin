taf-merfin 1.1-r2

Usage:
  taf-merfin [TAF-APP-OPTION]
  taf-merfin merfin [MERFIN-ARGS...]
  taf-merfin meryl [MERYL-ARGS...]
  taf-merfin -- [MERFIN-ARGS...]
  taf-merfin <COMMAND> [COMMAND-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream help:
  taf-merfin merfin
  taf-merfin -- 
  taf-merfin meryl -h
  taf-merfin merfin --version
  taf-merfin meryl --version

Recommended examples:
  taf-merfin meryl count k=21 reads.fa output reads.meryl
  taf-merfin merfin -hist -sequence assembly.fa -readmers reads.meryl -peak 30 -output assembly.kstar.hist -threads 8
  taf-merfin merfin -dump -sequence assembly.fa -readmers reads.meryl -peak 30 -output assembly.kstar.dump -threads 8
  taf-merfin merfin -completeness -sequence assembly.fa -readmers reads.meryl -peak 30
  taf-merfin merfin -polish -sequence assembly.fa -readmers reads.meryl -peak 30 -vcf calls.vcf -output merfin-polish -threads 8
  taf-merfin -- -hist -sequence assembly.fa -readmers reads.meryl -peak 30 -output assembly.kstar.hist

Main Merfin modes:
  -filter         Filter variants by missing k-mers
  -polish         Score variants for polishing with k*
  -loose          Polishing mode without k*, least conservative
  -strict         Polishing mode without k*, most conservative
  -better         Legacy polishing mode without k*
  -hist           Generate a 0-centered k* histogram
  -dump           Dump readK, asmK, and k* per base
  -completeness   Compute expected-copy-number k-mer completeness

Common Merfin arguments:
  -sequence PATH   Assembly or consensus FASTA/FASTQ
  -readmers DB     Meryl database built from reads
  -seqmers DB      Optional pre-built meryl database for the sequence
  -peak N          Haploid peak estimate, required outside -filter mode
  -prob PATH       Optional lookup table of fitted copy probabilities
  -vcf PATH        Variant calls for -filter, -polish, -loose, -strict, -better
  -output PREFIX   Output path or prefix, depending on mode
  -threads N       Number of worker threads
  -memory N        Memory limit in GB for k-mer lookup tables

Notes:
  - This command runs Merfin inside the TAFFISH container image.
  - The default command is merfin, so option-leading calls can use
    "taf-merfin -- -hist ..."; command-mode examples should name the
    executable explicitly, such as "taf-merfin merfin -hist ...".
  - The image also includes meryl because Merfin workflows require meryl
    databases. Use "taf-merfin meryl ..." to count, inspect, or transform
    k-mers in the same container environment.
  - TAFFISH wrapper help and version are handled by taf-merfin itself. The
    packaged upstream version is also recorded as 1.1 in
    /usr/local/share/doc/merfin/VERSION. This r2 image patches the upstream
    source-tarball version fallback so "taf-merfin merfin --version" no longer
    reports the stale "snapshot (v1.0)" string.
  - Input FASTA/FASTQ and VCF files may be uncompressed or compressed with
    gzip, bzip2, or xz; those decompression tools are included in the image.
  - GenomeScope 2.0 is recommended upstream for estimating peaks and fitted
    probability tables, but it is not bundled in this image. Generate those
    files with a separate tool or app and pass them to Merfin.
  - Downstream polishing steps such as bgzip/tabix/bcftools consensus,
    wigToBigWig conversion, plotting, and large workflow scripts are not
    bundled as supported runtime tools. Compose them with other TAFFISH apps
    or local workflow steps when needed.
  - Input and output paths should be accessible from the current working
    directory or from mounted user paths.

Container:
  image: ghcr.io/taffish/merfin:1.1-r2
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64, linux/arm64

Upstream:
  project: Merfin
  source:  https://github.com/arangrhie/merfin
  release: https://github.com/arangrhie/merfin/releases/tag/v1.1
  license: Apache-2.0
  citation: Formenti et al. 2022, doi:10.1038/s41592-022-01445-y, PMID:35361932
