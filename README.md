# Bisimulation Equivalence of Tree-Like Structures

[Stefan Göller](mailto:stefan.goeller@uni-kassel.de) · [Anna Maiworm](mailto:anna.maiworm@uni-kassel.de)

**Zenodo DOI** [10.5281/zenodo.25545435](https://doi.org/10.5281/zenodo.25545435)

This repository contains the [LaTeX source](main.tex) of our paper on the
complexity of deciding whether two states are bisimilar. We give a parallel
algorithm for strong bisimilarity on graphs of bounded tree-width. Weak
bisimilarity remains P-complete even at tree-width two.

Our [separator lemma](3.tex#L169) explains how to discard regions of a graph
without changing which remaining vertices are bisimilar. It suffices to
adjust the outgoing edges and colors at the separator. The same lemma
underlies our parallel algorithm and our polynomial-space algorithm for
graphs compressed by straight-line programs (SLPs).

## Main results

| Input | Problem | Complexity | Proof |
| --- | --- | --- | --- |
| Graphs of bounded tree-width | Strong bisimilarity | In **AC¹** | [§4](5.tex#L102) |
| Graphs of bounded tree-width and bounded outdegree | Strong bisimilarity | In **SAC¹** | [§4](5.tex#L419) |
| Graphs of tree-width at most two with one visible action | Weak bisimilarity | **P**-complete | [§5.1](6.tex#L40) |
| Graphs of clique-width at most two with two edge labels | Strong bisimilarity | **P**-complete | [§5.2](6.tex#L214) |
| Graph SLP of output rank two | Bisimilarity of the two output pins | In **PSPACE** | [§6.2](4.1.tex#L1098) |
| Two nonlinear tree SLPs | Bisimilarity of the roots | **PSPACE**-complete | [§6.4](4.2.tex#L428) |
| Two nonlinear tree SLPs | Unordered tree isomorphism | **PSPACE**-complete | [Rooted](4.5.tex#L19) · [Unrooted](4.5.tex#L122) |

We measure both width parameters on the underlying undirected graph.
For the parallel algorithms, the edge alphabet may vary with the input.
No tree decomposition is required as part of the input.

The [introduction](1.tex) states the results in full. The
[preliminaries](2.tex) define the notation, and the [conclusion](7.tex)
lists three open problems.

## Build the paper

Use a TeX distribution with pdfLaTeX, `latexmk`, TikZ, and the `knowledge`
and `todo` packages. Run the following command from the repository root.

```sh
latexmk -pdf main.tex
```

The output is `main.pdf`. [main.tex](main.tex) sets the section order
and contains the bibliography. [notions.tex](notions.tex) defines the
links between terms and their definitions. The TikZ sources for the
[weak bisimilarity reduction](fig-weak-bisimulation.tex) and the
[tree SLP construction](fig-tree-slp-rules.tex) compile with the paper.
