# matmulcatalog_schemes

The data of [matmulcatalog](https://github.com/solven-eu/matmulcatalog), a research-grade
catalog of fast matrix multiplication schemes: every explicit scheme, lineage stub and pinned
upstream reference, plus the third-party archives the catalog is built from. The code, the
catalog page and the paper live in the main repository, which mounts this one as a git
submodule at `src/main/resources/catalog/`.

| Directory | Content |
|---|---|
| `schemes/known/` | Imported schemes (FMM-Lille, Perminov, AlphaTensor, contributed repositories, …) and pinned `Upstream(...)` stubs |
| `schemes/derived/`, `constructed/`, `curated/` | Schemes this project builds (recombination, projection, Kronecker, …), mostly lineage stubs replayed on demand |
| `schemes/bud-bases/`, `margin-bases/` | Alternative-support bases used by the serendipitous constructions |
| `external/` | Third-party archives read by importers (KGP LITA `.npz`, Schwartz–Zwecher 2025) |
| `frontiers/`, `intermediate_binaries/` | Search state and precomputed tables used by the engine |

The file format (canonical JSON written by `MatrixJsonFormatter`) is described in the main
repository's README, "JSON scheme format". How to send schemes, or to have your own repository
followed by the catalog, is in its
[CONTRIBUTING.md](https://github.com/solven-eu/matmulcatalog/blob/master/CONTRIBUTING.md).

## Working with it

```bash
git clone --recurse-submodules https://github.com/solven-eu/matmulcatalog.git
# or, in an existing clone of the main repository:
git submodule update --init
```

A pull request here is checked against the main repository's code (canonical formatting of the
changed files, field claims). The main repository's sync job commits imported schemes here and
then advances its submodule pointer.

## History

This repository was split out of the main one on 2026-12-11 with `git filter-repo`. Every
commit that touched these files keeps its author, date and message. History before
2026-06-16 ("Reset project") had no scheme files at these paths.

## Licence

See [NOTICE](NOTICE): schemes this project builds are CC BY 4.0 ([LICENSE](LICENSE)); imported
schemes and third-party archives keep their upstream licence, named in each file's `source` and
in the main repository's REFERENCES.md.
