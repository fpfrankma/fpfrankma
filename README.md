### Frank Martin · AI research engineering

I build systems that let AI agents do research a person can trust: persistent Claude and GPT agents, independent
cross-model verification, formal proofs where they're possible, and measurements of the whole loop.

**[Spider Lab](https://github.com/fpfrankma/SpiderLab)**: the orchestration layer. Agents work as persistent research
sessions over a git-backed registry of questions, claims and evidence. A crash-safe work queue paces them to their
model budgets. Each claim is checked by blind derivation, adversarial audit and computational reproduction on a
different model family. Lean 4 proofs are judged by an automated kernel check. A scorecard benchmarks the lab
against its own baseline.

**[Fractional coloring of four-cycle-free planar graphs](https://github.com/fpfrankma/fractional-coloring-planar-graphs)**:
a result the system produced. It shows that the supremum of the fractional chromatic number over C4-free planar
graphs is at least 33/10, up from the 16/5 of Bielak's 1999 example, with exact certificates and a reproducible
finite check (preliminary release: model-assisted review, literature check not yet complete).

**[Preregistered game-AI study](https://github.com/fpfrankma/tcg-paper2-prereg)**: SHA-256 commitments to a study's
design, published before its results. The underlying work is a deterministic simulator of the Pokémon Trading Card
Game, value-network agents and game-theoretic analysis ([tcgresearchproject.org](https://tcgresearchproject.org)).

M.S. Computer Science · B.S. Mathematics · Python, Rust, Lean 4, PyTorch
