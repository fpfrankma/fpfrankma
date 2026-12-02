### Frank Martin

**Research Engineering · AI Systems · Applied Mathematics**

Software engineer with six years of professional development experience, an M.S. in Computer Science and a B.S. in
Mathematics.

I build computational research systems and reliable data infrastructure, with an emphasis on reproducibility,
statistical rigor and verification. My work spans persistent AI agents, formal mathematics, game theory,
quantitative research and point-in-time data engineering.

#### AI Systems & Computational Research

**[SpiderLab](https://github.com/fpfrankma/SpiderLab)**  
Autonomous research orchestration with persistent Claude and GPT agents, a Git-backed registry of claims and evidence,
crash-safe work queues and model-budget-aware scheduling. Structured verification through blind derivation,
adversarial review, cross-model auditing and computational reproduction. Lean 4 kernel verification for formalized
mathematical claims and a scorecard measuring research performance against baseline.

**[Fractional Coloring of Four-Cycle-Free Planar Graphs](https://github.com/fpfrankma/fractional-coloring-planar-graphs)**  
Mathematical research conducted through SpiderLab, including Lean 4 proofs of exact fractional chromatic numbers for a
recursive family at every depth, approaching 33/10. Includes computational certificates, formal proofs and documented
verification limitations. Novelty relative to prior literature remains under investigation.

**[When More Worlds Make PIMC More Exploitable](https://github.com/fpfrankma/pimc-search-pathology)**  
Computational research paper investigating selection bias and exploitability in perfect-information Monte Carlo
search. Four studies across Kuhn poker, Leduc poker and Liar's Dice, with archived observations and a dependency-free
Rust reproduction harness.

**[TCG Research Project](https://tcgresearchproject.org)**  
Computational game-AI research using a deterministic Pokémon Trading Card Game simulator. Study designs are committed
through [SHA-256 hashes](https://github.com/fpfrankma/tcg-paper2-prereg) before results are produced, with documented
verification procedures and research outcomes indexed in [research-notes](https://github.com/fpfrankma/research-notes).

#### Data Engineering & Quantitative Research

**[GE500](https://github.com/fpfrankma/GE500)**  
An end-to-end market intelligence platform for the Old School RuneScape economy.

- Hourly, idempotent and self-healing PostgreSQL ingestion with row-level provenance.
- A point-in-time 500-item traded-value-weighted index and 13 sector indices, with reconstructed history extending to
  2019.
- Temporal integrity tests, source-distribution-shift handling and deterministic analytics.
- Next.js publishing layer consuming precomputed analytical read models.

**[Market Lab](https://github.com/fpfrankma/market-lab)**  
A quantitative research platform built around point-in-time SEC EDGAR data, processing approximately 1.9 million
insider filings and 3.5 million non-derivative transactions.

- Temporal data interfaces designed to prevent look-ahead bias.
- Event studies, factor regression, Newey–West inference and transaction cost modeling.
- Historical security identity resolution and delisting-bias controls.
- Written preregistrations, placebo experiments, holdout budgets and a permanent ledger of negative results.

**[Dohyo Data](https://github.com/fpfrankma/dohyo-data-public)**  
An open, source-cited dataset of competitive sumo results containing 331 tournaments and 10,479 bouts, with documented
source provenance. Released under CC BY 4.0.

#### Technical Focus

**AI & Research:** Agent orchestration, experimental design, game theory, statistical inference, formal verification  
**Engineering:** Distributed systems, data pipelines, fault tolerance, reproducible computation  
**Languages & Tools:** Python, Rust, TypeScript, PostgreSQL, Lean 4, PyTorch

#### Education

- M.S. Computer Science
- B.S. Mathematics
