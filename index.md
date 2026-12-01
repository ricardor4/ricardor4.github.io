---
layout: page
---

I am Ricardo Rodriguez Reveco, a PhD student in the [Symmetric Cryptography](https://informatik.rub.de/symcrypt/) group of [Ruhr-Universität Bochum](https://www.ruhr-uni-bochum.de/), supervised by [Gregor Leander](https://informatik.rub.de/leander/).
I study whether the assumptions behind cryptanalysis actually hold: for example, whether wrong keys behave like random ones in key-recovery attacks, or whether conjectured properties of primitives built on χ (the nonlinear map in SHA-3) are true. More broadly, I am interested in Fourier analysis of Boolean functions and its uses in cryptography and learning theory.

[Google Scholar](https://scholar.google.com/citations?user=X2Smd0sAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0003-6627-686X) · [GitHub](https://github.com/ricardor4)

# Papers #

- **A Spectral Theory of Explanations: Connecting SHAP Values with Formal Explanations** (with Marcelo Arenas and Alejandra Schild). *AAAI Conference on Artificial Intelligence (AAAI-27)*, to appear.  
  We write Boolean classifiers in their Fourier expansion to compare SHAP values with formal explanations. The two disagree because they combine the same spectral terms differently. We prove that no linear attribution index vanishes exactly on irrelevant features, and build a polynomial index that does.  
- **[Settling Conjectures on Linear Structures of Inverse ChiChi Generalizations: Four Proofs and a Counterexample](https://eprint.iacr.org/2026/2379)** (with Hui Wang and Kai Hu). Preprint, 2026.  
  ChiChi is the nonlinear layer of the low-latency cipher ChiLow. We settle five open conjectures about the inverses of its generalizations: four are true, and the fifth is false.  
  [PDF](https://eprint.iacr.org/2026/2379.pdf) · [ePrint 2026/2379](https://eprint.iacr.org/2026/2379) · [BibTeX]({{ '/assets/bib/chichi-eprint-2026.bib' | relative_url }})
- **[A Quasidifferential Analysis of the Wrong-Key Randomization Hypothesis](https://doi.org/10.46586/tosc.a39qdk-ib02a)** (with Tim Beyne, Gregor Leander and Mariia Mutkovina). *IACR Transactions on Symmetric Cryptology (ToSC)* 2026, Issue 3.  
  Differential attacks assume that wrong key guesses behave like a random permutation. We compute the exact wrong-key distribution for PRESENT and GIFT and show that the assumption is false, although Wang's 14-round differential attack on PRESENT is not affected.  
  [PDF](https://eprint.iacr.org/2026/1848.pdf) · [DOI](https://doi.org/10.46586/tosc.a39qdk-ib02a) · [ePrint 2026/1848](https://eprint.iacr.org/2026/1848) · [BibTeX]({{ '/assets/bib/wkrh-tosc-2026.bib' | relative_url }}) · [Slides (HGI 2025 lightning talk)]({{ '/assets/talks/2025/hgi_day_2025.pdf' | relative_url }})

# Talks #

- **Explaining Explainable AI: Boolean Functions and the SHAP–Relevancy Gap** (with Marcelo Arenas). Presented at [*Boolean Functions and their Applications (BFA) 2026*](https://boolean.w.uib.no/bfa-2026/).
- **[Data Complexity and Key Recovery in Differential Cryptanalysis]({{ '/HGI-Talk/' | relative_url }})**. Lightning talk at the HGI Cybersecurity Day 2025, Bochum. [Slides]({{ '/assets/talks/2025/hgi_day_2025.pdf' | relative_url }})


# About me #

Before my PhD, I was a graduate student at [PUC-Chile](https://www.uc.cl/) and the [Millennium Institute for Foundational Research on Data](https://imfd.cl/), and worked as a part-time lecturer at [Universidad Adolfo Ibáñez](https://www.uai.cl/) and PUC.

My research interests are broad, mainly about cryptanalysis and the use of automated tools for it (SAT/SMT/MILP).

I studied mathematics as an undergraduate at [Pontificia Universidad Católica de Chile](https://www.uc.cl/), and did a master's degree in computer science supervised by Prof. [Marcelo Arenas](http://marceloarenas.cl/). Marcelo and I worked on FPRAS algorithms for counting problems in the complexity class #P. Previously, we worked on a complexity analysis of a formalization of Schelling's model of segregation and on combinatorial problems related to blockchains.
