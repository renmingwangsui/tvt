# T2 A3 — Minimal Reproducibility Package

This repository accompanies the study on information-timed braking-clearance frontiers in a three-vehicle platoon with bounded backup-target differences and positive response lag.

## Scope

The minimal package is intended to regenerate the paper's vector figures and check selected numerical enclosures from the frozen tabulated inputs.

It does **not** independently re-prove Theorems 1–5, reproduce vehicle experiments, or establish vehicle-specific physical validation. The analytical proofs are provided in the supplementary material.

## Package upload

The source archive is being added as `T2_A3_MINIMAL_REPRO_PACKAGE.zip`. After it is uploaded, extract it in the repository or publish it as a versioned release asset. The canonical repository URL is:

https://github.com/renmingwangsui/tvt

## Reproduction

After adding and extracting the archive, follow the package's `README.md`. The main entry point is:

```bash
python reproduce.py
```

The scripts regenerate the vector figures and verify the supplied frontier-enclosure tables and fixed-action counterexample trace. These checks are not a substitute for the analytical proofs.

## Citation

Cite the accompanying paper and specify the repository commit or release used.

## License

No license for reuse has been assigned yet. Do not assume the contents are licensed for redistribution beyond the rights granted by their original authors and dependencies.
