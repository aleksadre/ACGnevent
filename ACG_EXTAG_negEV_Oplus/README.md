# Runnig Examples using ACGtk

## Overview

The **ACGtk** (ACG Development Toolkit) provides a set of tools to facilitate working with Abstract Compositional Grammars (ACGs). You can install and use it to develop and execute grammar-based applications.

## Installation

### Option 1: Installing ACGtk

You can install the **ACGtk** by following these steps:

1. Visit the [ACGtk GitLab page](https://gitlab.inria.fr/ACG/dev/ACGtk).
2. Follow the installation instructions provided there.

### Option 2: Installing via Nix Package Manager

Alternatively, you can install the **ACG-toolkit** using the Nix package manager.

1. Install Nix by following the instructions here: [Install Nix](https://nix.dev/install-nix).
   
2. Once installed, start a Nix shell with the following command:

   ```bash
   nix-shell -p acgtk
   ```

## Usage

### Step 1: Create an acgo Executable

To create an **acgo** executable from your grammar file (`ACG_EXTAG_negEV.acg`), run the following command:

```bash
acgc -o ACG_EXTAG_negEV.acgo ACG_EXTAG_negEV.acg
```

### Step 2: Running ACG

Once you have the **acgo** file, you can run the ACG interpreter by executing:

```bash
acg
```

### Step 3: Loading the File

After starting the ACG interpreter, load the previously generated **acgo** file:

```bash
load ACG_EXTAG_negEV.acgo;
```

### Step 4: Running Lexicons on a Term

You can run two lexicons (`LeX_ENTAGtoNS` and `TAGEN_to_derived`) on a term (e.g., `Closure (B_smiles_NEG I_s I_VPaneg I_vp B_Eva)`) of type `T`:

```bash
realize lexicons = LeX_ENTAGtoNS, TAGEN_to_derived < "Closure (B_smiles_NEG I_s I_VPaneg I_vp B_Eva): T ";
```

### Option 2: Running Example Scripts

You can also run all of the examples from a script file. To do so, first generate the **acgo** file:

```bash
acgc -o ACG_EXTAG_negEV.acgo ACG_EXTAG_negEV.acg
```

Then, execute the example script:

```bash
acg examplescripts_ACG_EXTAG_negEV
```

### Without Installing and Running:

You may find output of the acg examplescripts_ACG_EXTAG_negEV command, in the file examplescripts_ACG_EXTAG_negEV_formatted.pdf




## Notes on the encoding

We have three versions of infinite verbs, e.g.:

```
    B_tosmile  : Sa' -> S;
    B_tosmile2 : Sa -> VPa -> Sa'-> S;
    B_tosmile3 : Sa -> VPa -> Sa'-> S;
```

While the types show that B_tosmile doesn't allow for VP adjunctions, B_tosmile2 and B_tosmile3 allow for them, enabling to analyze sentences such as 'Adam wants to **not** smile'. While the types of B_tosmile2 and B_tosmile3 are the same, there is a semantic difference between them, in the following sense: B_tosmile2 is interpreted with the existential event quantifier, whereas B_tosmile3 is interpreted with the universal one (see Discussion 4.1. in the paper). For the sake of illustration, one can try to interpret the following terms with LeX_ENTAGtoNS (after loading the acgo file ```load ACG_EXTAG_negEV.acgo```.)

```bash
realize lexicons = LeX_ENTAGtoNS < "Closure (B_tosmile2 I_s I_vp (B_wants_inf_NEG I_s I_VPaneg I_vp B_Eva)):T"   ;
```

Exev e. (((want_e e) & (arg0 e eva)) & (**Exev y. ((smile_e y) & (arg0 y eva)) & (th_claual e y))**) & (Actual e) : t

```bash
realize lexicons = LeX_ENTAGtoNS < "Closure (B_tosmile3 I_s I_vp (B_wants_inf_NEG I_s I_VPaneg I_vp B_Eva)):T"   ;
```

```
Exev e. (((want_e e) & (arg0 e eva)) & (**Allev y. (smile_e y) & ((arg0 y eva) > (th_claual y e))))** & (Actual e) : t
```

## The signatures and lexicons

The following signatures and lexicons are defined to build the ACG architecture (in `ACG_EXTAG_negEV.acg`):
```
lexicon LeX_ENTAGtoNS(TAG_EN): negevhol
lexicon LeX_eTAGtoNS(TAG_E): negevhol
lexicon TAGEN_to_derived(TAG_EN): trees
signature TAG_E
signature TAG_EN
lexicon TAG_EN_to_E(TAG_EN): TAG_E
lexicon TAG_EN_to_derivations(TAG_EN): derivations
lexicon TAG_derivations(TAG_E): derivations
signature derivations
lexicon derived_trees(derivations): trees
signature negevhol
signature trees
```