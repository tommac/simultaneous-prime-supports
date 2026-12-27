# Simultaneous Prime Supports for Unit Equations and Arithmetic Specializations

**[Published in certXiv.org](https://certxiv.org/abs/certxiv:2612.00199v1)** · certxiv:2612.00199v1 · 2026-12-27

Tom Maciejewski · [Linked PDF](article.pdf) · [LaTeX source](article.tex) · [Original verification snapshot](https://github.com/tommac/simultaneous-prime-supports/tree/1be74cf8b64d8739df3f29d615b26ab01492d559)

certXiv reports TCB-2 for the article. The TCB-2 replay checked finite computations at the linked commit. The general theorems rely on the written proofs.

A computable sequence of monic polynomials of increasing prime degrees simultaneously preserves solution sets over many polynomial rings and after arithmetic specialization at every algebraic input. A separate estimate bounds the number of exceptional partners of one prime ideal on a fixed support.

The script checks finite cases only. The general mathematical arguments are written proofs.

## Replay

Use Python 3.9 or later with only its standard library.

~~~sh
shasum -a 256 -c SHA256SUMS
python3 -I -B check_simultaneous.py
~~~

## Suggested citation

Tom Maciejewski. “[Simultaneous Prime Supports for Unit Equations and Arithmetic Specializations](https://certxiv.org/abs/certxiv:2612.00199v1).” *certXiv*, 2026, certxiv:2612.00199v1. [BibTeX](citation.bib)

The distribution PDF adds a clickable edition link on page one. The archived edition at certXiv preserves the original submission. The mathematical text is identical.
