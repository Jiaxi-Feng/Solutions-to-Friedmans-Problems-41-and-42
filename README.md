# Solutions to Friedman's Problems 41 and 42

**Jiaxi Feng and Hexuan Zhang**

[Read the paper (PDF)](Friedman-41-and-42.pdf) · [LaTeX source](main.tex)

We claim to have resolved the nonuniqueness questions left open in Friedman's Problems 41 and 42.

- **Problem 41.** Under the four conditions Friedman states explicitly, there are continuum many solutions that agree on every implication. None of the solutions we construct is closed under uniform substitution. The uniqueness question with this additional requirement remains open.
- **Problem 42.** Every assignment of truth values to the propositional letters has at least two Boolean extensions satisfying the substitutional condition for necessity. The extensions disagree on whether Grzegorczyk's formula is necessary.

## How the proofs were obtained

We solved Problem 42 in collaboration with GPT-5.6 Sol on September 13, 2026. We proposed introducing pairs of mutually accessible points below the endpoints. GPT-5.6 Sol worked out the construction and the main arguments of the proof. Our earlier paper, [*Nonuniqueness of Substitutional Necessity*](https://arxiv.org/abs/2612.16929), gives the original proof.

On December 12, 2026, GPT-6.3 Astra supplied both the new idea and the full solution to Problem 41 under Friedman's four stated conditions.

## Building the paper

Run `latexmk -pdf main.tex` in the repository root with pdfLaTeX and Biber installed.
