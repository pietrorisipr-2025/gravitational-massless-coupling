# Reproduce GMC v0.53.0

The root distribution files are canonical members of the local author-approved v0.53.0 candidate ZIP, not downloaded from the record on Zenodo. Their original manifest has been retained without edits. The additional GitHub wrapper manifest covers all files except itself.

## Integrity

From the repository root on Linux/WSL:

```bash
sha256sum -c SHA256SUMS.txt
sha256sum -c GITHUB_SHA256SUMS.txt
```

On Windows use PowerShell `Get-FileHash -Algorithm SHA256 <file>` and compare the results with the manifests. Do not regenerate the manifest to hide a mismatch.

## Rebuild the compact article

Extract `GMC_LATEX_v0.53.0.zip` into a separate working directory. Follow the extracted README and verify its own manifest. With pdfLaTeX and the packages in the preamble:

```bash
export SOURCE_DATE_EPOCH=1796688000
export FORCE_SOURCE_DATE=1
for i in 1 2 3; do pdflatex -interaction=nonstopmode -halt-on-error GMC_PREPRINT_v0.53.0.tex || exit 1; done
```

The bibliography is materialized in `references.tex`, so BibTeX is not required. The documented environment used pdfTeX 1.40.26. Different environments may produce different bytes even for identical content. Keep the distributed canonical PDF unchanged.

## Replay certificates and archived diagnostics

Extract `GMC_SUPPLEMENT_PUBLIC_v0.53.0.zip` into a separate working directory; inspect the code and read its README and ENVIRONMENT.md. Install its pinned requirements in a suitable isolated Python environment. From the extracted directory:

```bash
python -B replay_release.py
```

This is a replay of analytic certificates, alignment checks and diagnostics over archived numerical results, not a new integration of the field equations.

## Optional complete same-solver rerun

From the supplement directory, use an output path outside it that does not already exist:

```bash
python -B run_all_k12.py /path/to/nonexistent/output_dir --jobs 1
```

The launcher repeats four original planar integrations and compares the resulting data with the archived runs. No new independent PDE implementation is supplied. Inspect any discrepancy; do not infer general stability, causality or physical viability from a replay PASS.

The supplemental `paper/` LaTeX source is the historical v0.49.0 manuscript for old audits, not the current v0.53.0 paper. Use the separate LaTeX ZIP for the current preprint. Private AI-review artifacts and internal DELTA archives are not part of this mirror.
