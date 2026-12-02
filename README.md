### Frank Martin · AI research and data engineering

I build systems that let AI agents do research a person can trust, and the data pipelines that research stands on:
persistent Claude and GPT agents, independent cross-model verification, formal proofs where they're possible,
point-in-time data with recorded provenance, and measurements of the whole loop.

#### AI research systems

**[Spider Lab](https://github.com/fpfrankma/SpiderLab)**: the orchestration layer. Agents work as persistent research
sessions over a git-backed registry of questions, claims and evidence. A crash-safe work queue paces them to their
model budgets. Each claim is checked by blind derivation, adversarial audit and computational reproduction on a
different model family. Lean 4 proofs are judged by an automated kernel check. A scorecard benchmarks the lab
against its own baseline.

**[Fractional coloring of four-cycle-free planar graphs](https://github.com/fpfrankma/fractional-coloring-planar-graphs)**: A result produced through SpiderLab, including Lean 4 proofs of exact fractional chromatic numbers for a recursive family at every depth, approaching 33/10. Includes reproducible computational certificates, formal proofs and documented verification limitations. Research priority remains open.

**[When More Worlds Make PIMC More Exploitable](https://github.com/fpfrankma/pimc-search-pathology)**: a paper with its
code and archived observations. Four studies on Kuhn poker, Leduc poker and Liar's Dice test what selection bias does
and does not explain about perfect-information Monte Carlo search. A Rust harness with no external dependencies
reproduces them.

**[Preregistered game-AI study](https://github.com/fpfrankma/tcg-paper2-prereg)**: SHA-256 commitments to a study's
design, published before its results, on a deterministic simulator of the Pokémon Trading Card Game
([tcgresearchproject.org](https://tcgresearchproject.org)). Every result is indexed, with how it was checked, in
[research-notes](https://github.com/fpfrankma/research-notes).

#### Data engineering

**[GE500](https://github.com/fpfrankma/GE500)**: a market-data platform for the Grand Exchange, Old School RuneScape's
player-driven market. An hourly, self-healing collector has fed PostgreSQL since September 2026, with provenance on
every row. A point-in-time engine builds a 500-item traded-value index and 13 sector indices back to 2019, tests
enforce no look-ahead, and a Next.js site reads only published read models. Over 2019–2026, supplies rose 71.3%
while equipment rose 3.7%.

**[market-lab](https://github.com/fpfrankma/market-lab)**: a point-in-time SEC EDGAR event store, 1.9 million Form 4
insider filings, where research code can only read what was knowable at the time. Event studies run under written
preregistrations, and the ledger keeps every failed trial.

**[Dohyo Data](https://github.com/fpfrankma/dohyo-data-public)**: an open, source-cited dataset of sumo results:
331 tournaments and 10,479 bouts, each tied to the document it comes from (CC BY 4.0).

M.S. Computer Science · B.S. Mathematics · Python, Rust, TypeScript, PostgreSQL, Lean 4, PyTorch
