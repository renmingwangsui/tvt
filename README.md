# T2 A3 — Minimal Reproducibility Package

This public repository accompanies the study on information-timed braking-clearance frontiers in a three-vehicle platoon with bounded backup-target differences and positive response lag.

## Download

Download the reproducibility archive:

[T2_A3_MINIMAL_REPRO_PACKAGE.zip](https://github.com/renmingwangsui/tvt/blob/main/T2_A3_MINIMAL_REPRO_PACKAGE.zip)

Direct download: https://github.com/renmingwangsui/tvt/raw/refs/heads/main/T2_A3_MINIMAL_REPRO_PACKAGE.zip

## Scope

The package regenerates the manuscript's vector figures and checks selected numerical enclosures from the frozen tabulated inputs. It does **not** independently re-prove Theorems 1–5, reproduce vehicle experiments, or establish vehicle-specific physical validation. The analytical proofs are provided in the supplementary material.

## Reproduction

1. Download and extract `T2_A3_MINIMAL_REPRO_PACKAGE.zip`.
2. Use Python 3.10 or later and TeX Live with `pdflatex`.
3. Install the Python dependency:

```bash
python -m pip install -r requirements.txt
```

4. Run:

```bash
python reproduce.py
```

The script regenerates the framework and result vector figures and runs `verify_results.py` against the included frozen CSV enclosures and counterexample trace. The default output directory is `generated/`.

## What the numerical checks establish

The validator checks the tabulated enclosures for:
- the continuous-action timely frontier;
- the two-level-action timely frontier;
- the fixed-action interior rear-loss peak and terminal plateau.

These checks verify the supplied numerical tables and trace. They are not an independent proof of the analytical theorems.

## Citation

Please cite the accompanying paper and identify the repository commit or release used.

## License

No general reuse license has been assigned to the authors' code. The bundled Liberation Sans font files retain their original copyright and license notice in the archive. Please check rights and attribution before redistributing any third-party assets.
