# The D₅ problem

> **Is $D_5(G) \subseteq \gamma_4(G)$ for every group $G$?**
> (*The Kourovka notebook*, Problem 20.84.)

**Solved: yes, for every group.** The proof was found by Max Marchenko and is fully formalized in
Lean 4: **[madoka-wizard/fifth-dimension-subgroup](https://github.com/madoka-wizard/fifth-dimension-subgroup)**
(December 2026). Another proof is due to A. Tursunbaev,
[arXiv:2612.21283](https://arxiv.org/abs/2612.21283).

Here $D_n(G)$ is the $n$-th dimension subgroup over the integral group ring, and $\gamma_n(G)$ is the
lower central series.

This repository holds the built pages of the site <https://ispacex.github.io/d5/>:

* [our partial results](https://ispacex.github.io/d5/d5.html) from before the solution, with coverage
  maps and the archived paper draft;
* [open questions](https://ispacex.github.io/d5/open.html) that we work on now;
* [the Kourovka notebook](https://ispacex.github.io/d5/kourovka.html): who solved what, and how.

The pages are generated. Their sources and the computations are in
[ispacex/dimension-subrings](https://github.com/ispacex/dimension-subrings), our Lean code in
[ispacex/group-dimension](https://github.com/ispacex/group-dimension).
