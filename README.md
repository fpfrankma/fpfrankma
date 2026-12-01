### Frank Martin · AI research engineering

I build systems that let AI agents do research a person can trust: persistent Claude and GPT agents, independent
cross-model verification, formal proofs where they're possible, and measurements of the whole loop.

**[Spider Lab](https://github.com/fpfrankma/SpiderLab)**: the orchestration layer. Agents work as persistent research
sessions over a git-backed registry of questions, claims and evidence. A crash-safe work queue paces them to their
model budgets. Each claim is checked by blind derivation, adversarial audit and computational reproduction on a
different model family. Lean 4 proofs are judged by an automated kernel check. A scorecard benchmarks the lab
against its own baseline.

**[Fractional coloring of four-cycle-free planar graphs](https://github.com/fpfrankma/fractional-coloring-planar-graphs)**: A result produced through SpiderLab, including Lean 4 proofs of exact fractional chromatic numbers for a recursive family at every depth, approaching 33/10. Includes reproducible computational certificates, formal proofs and documented verification limitations. Research priority remains open.

**[Preregistered game-AI study](https://github.com/fpfrankma/tcg-paper2-prereg)**: SHA-256 commitments to a study's
design, published before its results. The underlying work is a deterministic simulator of the Pokémon Trading Card
Game, value-network agents and game-theoretic analysis ([tcgresearchproject.org](https://tcgresearchproject.org)).

M.S. Computer Science · B.S. Mathematics · Python, Rust, Lean 4, PyTorch
