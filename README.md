# Syed Faizyab Mujtaba

I prove theorems, work on SAT and MaxSAT solvers, and build systems and security tools in Rust, C++ and Python.

**[See my website](https://not-faizyab.github.io/)**

[Proofs](#proofs) · [Records](#records) · [Solvers](#sat-and-maxsat-solvers) · [Security](#security) · [Projects](#projects) · [ORCID](https://orcid.org/0009-0002-6448-8132) · [Email](mailto:notfaizyab@gmail.com)

## Proofs

| Problem | Result | How it is checked |
| :--- | :--- | :--- |
| **[Two-colour weak Schur numbers](https://github.com/Not-Faizyab/weak-schur-2-colour)** | Exact formula for every k ≥ 5, with all optimal colourings | Lean 4 |
| **[Reset words of Eulerian automata](https://github.com/Not-Faizyab/eulerian-reset-words)** | Shortest reset word is exactly (n² − 5)/2 for every odd n ≥ 5, as conjectured | Lean 4 |
| **[Four-colour weak Schur number](https://github.com/Not-Faizyab/weak-schur-3-4)** | WS₃(4) = 369 | Exhaustive search, with every step re-derived by a separate checker |

**Two-colour weak Schur numbers.** Colour 1, 2, …, N with two colours. W(k) is the least N that forces some k different numbers and their sum to share a colour. For every k ≥ 5:

```math
W(k)=\frac{k(k^2+2k-1)}{2}+(k-1)\max\left\lbrace k-1,\ \max_{0\le s\le k-1}\frac{s(k-2-2s)}{2}\right\rbrace
```

The best earlier lower bound is exact up to k = 19 and too small from k = 20 on. [Paper](https://github.com/Not-Faizyab/weak-schur-2-colour/blob/main/paper.pdf) · [Lean proof](https://github.com/Not-Faizyab/weak-schur-2-colour/blob/main/lean/WeakSchur/Main.lean) · [Zenodo](https://doi.org/10.5281/zenodo.25540318)

**Reset words.** A reset word sends every state of an automaton to the same state. The proof settles the length for a two-letter series first found by Martyugin, and for a wider two-parameter family. [Paper](https://github.com/Not-Faizyab/eulerian-reset-words/blob/main/paper.pdf) · [Lean proof](https://github.com/Not-Faizyab/eulerian-reset-words/tree/main/lean)

**Four colours.** 1, …, 368 can be coloured with four colours so that no colour contains different a, b, c, d with a + b + c = d. 1, …, 369 cannot. The published bounds I found were 304 and 4,116. [Paper](https://github.com/Not-Faizyab/weak-schur-3-4/blob/main/paper/ws3-4.pdf)

## Records

- **[Sorting networks](https://github.com/Not-Faizyab/sorting-network-records):** 34 inputs in 15 layers with 211 comparators. The previous best at that depth was 213. Accepted in [Bert Dobbelaere's list](https://bertdobbelaere.github.io/sorting_networks_extended.html#N34L211D15).
- **[Heilbronn triangle problem](https://math.tejstead.com/heilbronn):** more than 30 of the best known point sets in the square, triangle, circle and convex regions, as of 24 December 2026.

## SAT and MaxSAT solvers

- **[Aperture](https://github.com/YamSln/Aperture):** [merged a fix](https://github.com/YamSln/Aperture/pull/1) to how its CaDiCaL backend handles forced polarity, plus a clause limit for light preprocessing. Aperture ranked first in every weighted anytime track of the MaxSAT Evaluation 2026, before this change.
- **[GlassMax](https://github.com/Not-Faizyab/GlassMax):** my own MaxSAT solver in C++20, built on CaDiCaL's internals. Tested on all 386 instances from the 60-second tracks of the MaxSAT Evaluation 2026, the field's yearly contest, it would have placed **3rd of 19** in both the weighted and the unweighted track, going by the [official results](https://maxsat-evaluations.github.io/2026/rankings.html). In the weighted track, only two versions of Aperture, the winner, did better.
- **[How renaming variables changes a SAT solver's search](https://github.com/Not-Faizyab/CDCL-Trajectory-Sensitivity):** swapping two variable names in one formula moved MiniSat anywhere from 2,845 to 62,320 decisions, a 21.9× spread over 100 swaps. In one case the split traces back to tie-breaking between equally active variables. The paper received feedback from Armin Biere (CaDiCaL, Kissat) and Alexander Nadel (NVIDIA).

## Security

- **NASA Vulnerability Disclosure Program:** reported a vulnerability in NASA infrastructure, validated and fixed. [Letter of recognition](nasa-letter-of-recognition.pdf)
- **[Breach](https://github.com/Not-Faizyab/Breach):** an interpreted language in Rust for researching HTTP request smuggling.
- **[Doomscan](https://github.com/Not-Faizyab/Doomscan)** and **[Doomscan CLI](https://github.com/Not-Faizyab/Doomscan-CLI):** reconnaissance for authorised testing, covering subdomains, open ports and archived endpoints.

## Projects

- **[leanprior](https://github.com/Not-Faizyab/leanprior):** tells you whether a theorem has already been formalised in Lean. It searches more than 5,000 public Lean projects, not only Mathlib. [Search online](https://not-faizyab.github.io/leanprior/)
- **[Arbor](https://github.com/Not-Faizyab/arbor):** a chess engine written from scratch in C++20, with its own search, neural network and trainer. Rated about 3000 in bullet and blitz as a [Lichess bot](https://lichess.org/@/ArborEngine), as of 24 December 2026.
- **[Project Scriptorium](https://github.com/Not-Faizyab/scriptorium):** searchable first-pass transcriptions of 1,365 scans of South Asian and Islamicate manuscripts and early prints from five research libraries. [Live archive](https://project-scriptorium.netlify.app/)
- **Basalt:** linked Markdown notes with a graph view and infinite canvas (inspired by Obsidian), for the [web](https://github.com/Not-Faizyab/Basalt-Web) and [Windows](https://github.com/Not-Faizyab/Basalt-Desktop).
- **[Rover](https://github.com/Not-Faizyab/Rover):** ESP32-CAM rover firmware with live video, driven from a browser.
- **[Gavel](https://github.com/Not-Faizyab/Gavel):** research assistant for Model UN delegates. [Demo](https://gavell.netlify.app/)
