# ACG Negative Event Grammar Files

This repository contains ACGtk grammar files and example scripts for negative-event semantcs analyses associated with `ACG_EXTAG_negEV` and `ACG_EXTAG_negEV_Oplus`.

## Repository contents

- `ACG_EXTAG_negEV/` — grammar version without the constant `⊕`.
- `ACG_EXTAG_negEV_Oplus/` — grammar version that includes the constant `⊕`.

Each directory contains:

- `ACG_EXTAG_negEV.acg` — the grammar file.
- `examplescripts_ACG_EXTAG_negEV` — example commands for the ACG interpreter.
- `examplesformatted.odt` — formatted example output.
- `README.md` — installation and usage notes for that grammar variant.

## About the grammar variants

There are two directories: `ACG_EXTAG_negEV` and `ACG_EXTAG_negEV_Oplus`. 

The main difference is that `ACG_EXTAG_negEV` contains a grammar that does **not** include the constant **⊕**, while `ACG_EXTAG_negEV_Oplus` includes it. The distinctions between these are discussed in Section 6 in the paper.

Each directory contains an executable for the grammar file (`ACG_EXTAG_negEV.acg`) as well as a `Readme.md` with instructions for installing ACGtk, running the grammars, and executing examples.

## Basic usage

Install ACGtk, then compile and run a grammar variant from inside one of the grammar directories:

```bash
acgc -o ACG_EXTAG_negEV.acgo ACG_EXTAG_negEV.acg
acg examplescripts_ACG_EXTAG_negEV
```

See the `README.md` file inside each grammar directory for fuller installation and example-running instructions.

