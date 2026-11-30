# dfast_core_db

Mirror of the protein reference databases of [DFAST](https://github.com/nigyta/dfast_core) (`dfast_file_downloader.py --protein ...`).

The primary distribution site is the DFAST web service (`https://dfast.ddbj.nig.ac.jp/dfc/distribution/`), which runs on the NIG supercomputer. This repository keeps the same files as GitHub release assets so that they can still be downloaded while the supercomputer is down for maintenance.

The other reference data used by DFAST (CDD/COG, the NCBI HMM collection, Rfam, CARD, VFDB, PlasmidFinder, MobileElementFinder, DefenseFinder models) are downloaded from their original sources and are not included here.

## Files

| File | Database (header) | `--protein` |
|---|---|---|
| `DFAST-default.ref.gz` | DFAST-default 1.2.1 (2024-02-14) | `dfast` |
| `cyanobase_aa.ref.gz` | cyanobase_aa 0.1.2 | `cyanobase` |
| `DFAST-LAB.ref.gz` | DFAST-LAB 1.0.1 | `lab` |
| `DFAST-BIFIDO.ref.gz` | DFAST-BIFIDO 0.1 | `bifido` |
| `DFAST-ECOLI.ref.gz` | DFAST-ECOLI 0.1.2 | `ecoli` |
| `DFAST-Hpylori.ref.gz` | DFAST-H.pylori 1.0 | `pylori` |

Checksums are in [SHA256SUMS](SHA256SUMS); the files are identical to those on the DFAST web service.

## Download

The latest release:

```
https://github.com/nigyta/dfast_core_db/releases/latest/download/DFAST-default.ref.gz
```

A specific release: `https://github.com/nigyta/dfast_core_db/releases/download/<tag>/<file>`.

Then prepare the database in `DB_ROOT/protein` as `dfast_file_downloader.py --protein dfast` does:

```
cd DB_ROOT/protein
gunzip DFAST-default.ref.gz
reference_util.py formatdb -i DFAST-default.ref        # GHOSTX and BLAST indexes
```

Every release carries all files, so `releases/latest/download/<file>` always works.

## License

The databases are distributed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) (see [LICENSE](LICENSE)). The protein sequences and their annotations are derived from public databases such as RefSeq and UniProtKB.
