# Varnate

Varnate is a fast functional annotator for VCF variants, written in Rust: it
adds Sequence Ontology consequences, HGVS.c/HGVS.p nomenclature, and
loss-of-function/NMD predictions to each variant, and can build its own
annotation database from a GTF/GFF3/RefSeq file and a reference FASTA.

This repository holds the prebuilt binaries. The source code is kept private.

> **A personal project.** I write Varnate at home, in my spare time, with a lot
> of help from AI coding assistants. It is tested against public truth sets, but
> treat it like any research tool: check its output before relying on it, and
> please report anything that looks wrong.

## Download

Get the archive for your system from the
[Releases](https://github.com/gbbarra/varnate-releases/releases) page and check
it against `SHA256SUMS`:

| Archive | System |
| --- | --- |
| `x86_64-unknown-linux-musl` | Any Linux (static, no glibc requirement) |
| `x86_64-unknown-linux-gnu` | Linux with glibc |
| `aarch64-apple-darwin` | macOS, Apple Silicon |
| `x86_64-apple-darwin` | macOS, Intel |
| `x86_64-pc-windows-msvc` | Windows 10/11, x64 (`.zip`) |

```
tar xzf varnate-<version>-<target>.tar.gz
sha256sum -c SHA256SUMS --ignore-missing
```

Put `varnate` (or `varnate.exe`) on your `PATH`.

## Quick start

```
varnate download --list
varnate download GRCh38 --data-dir ./varnate-data
varnate ann GRCh38 input.vcf.gz --data-dir ./varnate-data -o annotated.vcf.gz
varnate index annotated.vcf.gz
```

To build a database from your own annotation instead:

```
varnate build mydb --gtf genes.gtf --fasta genome.fa --data-dir ./varnate-data
```

`varnate --help` and `varnate <command> --help` list every option.

## License

Varnate is free for any noncommercial use under the
[PolyForm Noncommercial License 1.0.0](LICENSE): personal projects, education,
academic and public research, and use by nonprofit, governmental, and
public-health organizations.

On top of that license, any organization, companies included, may use Varnate
for research whose results are intended for publication.

Using Varnate in a company's routine operations (production pipelines, clinical
or diagnostic reports, products or services for others) needs written
permission. Just ask: gbbarra@gmail.com.

## Not a medical device

Varnate is research software. It is not a medical device, has not been
cleared or approved by any regulatory agency, and must not be used on its own
to make clinical decisions.

## Citation

If Varnate helps your work, please cite it:

> Barra, G.B. Varnate: variant annotator, version 0.2.3 [Software]. Zenodo,
> 2026. https://doi.org/10.5281/zenodo.24766245
