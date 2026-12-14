# Sharp Fourth-Moment Widths of Equal-Weight Nonnegative Moment Fibers

Atsuo Sadahiro · Independent Researcher · [ORCID 0009-0007-0245-0426](https://orcid.org/0009-0007-0245-0426)  
STRING-P1 · v1.0.0 · 14 December 2026

This repository accompanies the preprint on the sharp fourth-moment width of equal-weight nonnegative vectors at fixed first, second and third power sums. It preserves the exact versioned manuscript and executable verification supplement.

## Files

- `STRING-P1-v1.0.0.pdf` is the 11-page manuscript.
- `STRING-P1-v1.0.0.zip` is the complete author package. It contains the identical PDF, main.tex, two verification scripts, input data, certificates, reference outputs, integrity manifests, and license notices. The README inside the frozen ZIP describes the preparation stage.
- `SHA256SUMS` covers these two files.

## Reproduce the finite checks

Use Python 3.10 or later and SymPy 1.14.0. Run the following in a fresh directory containing the PDF, ZIP and manifest.

```sh
sha256sum -c SHA256SUMS
unzip STRING-P1-v1.0.0.zip -d string-p1
cd string-p1
sha256sum -c SHA256SUMS
cd supplement
sha256sum -c SHA256SUMS
python verify.py
python audit43.py
sha256sum -c SHA256SUMS
```

The two implementations use the same mathematical input data. Expected check counts are 223,044 and 139,177. The analytic reduction still requires human examination. The manuscript is primarily AI-generated. The author reports understanding the main theorem only. Independent peer review, formal proof verification, and priority have not been established.

## License scope

The article and original verification data are designated CC BY 4.0. The original checker code is designated MIT. See [LICENSE-SCOPE.md](LICENSE-SCOPE.md) and [LICENSE-MIT.txt](LICENSE-MIT.txt) for exact coverage and exclusions. Dependencies keep their own terms.
