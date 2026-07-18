# Big Data at the Boundary

A research-grade analysis that joins two questions usually kept apart: **how** distributed
engines like Hadoop and Spark actually process data at scale, and **where** optimizing
decisions with big data starts to weaken human judgment, accountability, and privacy — and
who should draw that line. The argument is that the capability and the boundary are the same
conversation, so the piece moves from the engineering to the ethics and ends on a defended
position.

> The core deliverables for this project — a 13-slide narrated deck, its video recording, and
> the full speaker script — are kept private and are not tracked in this repository. This
> README is the shareable write-up of the analysis, evidence, and position.

---

## The two questions

1. **The boundary.** At what point does optimizing decision-making through big data begin to
   undermine human judgment, organizational accountability, and individual privacy?
2. **The authority.** Should that boundary be set by organizational governance, government
   regulation, technological capability, or societal expectations?

**Position in one line each.** For (1), there is no single moment — there are **three
thresholds**, each crossed the instant meaningful human control is removed. For (2), the
honest answer is **not one of the four but all four together**, as a layered, polycentric
model anchored by enforceable regulation.

---

## Part I — The engineering, honestly

**Hadoop** — reliable batch at massive scale. HDFS splits large files into replicated blocks
across commodity servers and survives machine failure; MapReduce (Dean & Ghemawat, 2008)
expresses a job as map → shuffle → reduce, writing intermediate results to disk. Strengths:
fault tolerance, near-linear scale-out on cheap hardware, strong economics for enormous batch
workloads (Shvachko et al., 2010, report Yahoo running 25 PB on HDFS). Limitation: writing to
disk between every step makes it slow for the iterative and interactive workloads modern ML
needs.

**Spark** — in-memory speed and a unified engine. The resilient distributed dataset (Zaharia
et al., 2016) keeps data in memory and organizes work as a DAG, removing most disk round-trips
so iterative and interactive jobs run far faster. One engine handles batch, SQL, streaming, ML
(MLlib), and graph analytics. The trade-off is memory: its speed depends on data fitting in
RAM, which raises hardware cost.

**The honest comparison.** "Faster" is not a universal law. On a nine-node cluster with data
up to 600 GB, Ahmed et al. (2020) found tuned Spark ~2× faster on WordCount and up to 14×
faster on TeraSort — but its advantage **degrades as data grows past available memory**, and
it consumes more memory than Hadoop. The conditional conclusion: Spark wins on iterative,
in-memory, and streaming work; Hadoop stays competitive and cheaper for very large, disk-bound
batch. In practice they are **complementary** — Spark commonly runs on Hadoop's HDFS storage
and YARN resource layers.

---

## Part II — The ethics

Being able to process almost anything, quickly, is exactly why the harder question is not
*can we* but *should we* (boyd & Crawford, 2012). When optimization takes over decision-making,
it pressures three things organizations cannot afford to lose — and each has a locatable
threshold:

- **Judgment** fails when human review stops being real scrutiny and becomes a rubber stamp
  (Parasuraman & Riley, 1997; Mittelstadt et al., 2016).
- **Accountability** fails when no identifiable human can explain or answer for an automated
  decision — opacity plus the problem of many hands (Mittelstadt et al., 2016).
- **Privacy** fails when aggregation and repurposing exceed the context in which consent was
  given — Nissenbaum's (2004) contextual integrity.

The shared trigger: **the line is crossed the instant meaningful human control is removed.**
Naming these thresholds turns a vague worry into an auditable standard.

---

## Position — who draws the line

Following Ostrom's (2010) **polycentric governance**, the choice among the four actors is a
false one; complex problems are handled best by multiple overlapping centers, each doing what
it does best:

- **Government regulation** sets the enforceable floor of rights.
- **Organizational governance** operationalizes and exceeds it — data minimization,
  human-in-the-loop review, audit trails.
- **Technological capability** makes compliance real — privacy by design, access control,
  differential privacy.
- **Societal expectations** continuously recalibrate the floor.

**Regulation is the primary anchor**, because two lines of evidence show the alternatives
under-protect: individual choice is a weak safeguard when preferences are malleable and consent
is shaped by interface design (Acquisti, Brandimarte, & Loewenstein, 2015), and the dominant
commercial logic pushes toward extraction, so the market will not supply strong privacy on its
own (Zuboff, 2015). The obvious objection — regulation is slow and lags technology — is not an
argument against it but the reason it must be **layered** with governance and technical
controls, never used alone.

**Bottom line.** The boundary is a set of human-control thresholds, governed best by layered,
polycentric accountability anchored in enforceable law. Any single locus, chosen alone,
predictably fails.

---

## Repository structure

```
big-data-at-the-boundary/
├── README.md     # the full analysis and defended position
└── .gitignore
```

The narrated deck (`.pptx`), its recording (`.mp4`), and the speaker script are intentionally
not tracked (see `.gitignore`).

---

## References

- Acquisti, A., Brandimarte, L., & Loewenstein, G. (2015). Privacy and human behavior in the age of information. *Science, 347*(6221), 509–513. https://doi.org/10.1126/science.aaa1465
- Ahmed, N., Barczak, A. L. C., Susnjak, T., & Rashid, M. A. (2020). A comprehensive performance analysis of Apache Hadoop and Apache Spark for large-scale data sets using HiBench. *Journal of Big Data, 7*, 110. https://doi.org/10.1186/s40537-020-00388-5
- boyd, d., & Crawford, K. (2012). Critical questions for big data. *Information, Communication & Society, 15*(5), 662–679. https://doi.org/10.1080/1369118X.2012.678878
- Dean, J., & Ghemawat, S. (2008). MapReduce: Simplified data processing on large clusters. *Communications of the ACM, 51*(1), 107–113. https://doi.org/10.1145/1327452.1327492
- Mittelstadt, B. D., Allo, P., Taddeo, M., Wachter, S., & Floridi, L. (2016). The ethics of algorithms: Mapping the debate. *Big Data & Society, 3*(2), 1–21. https://doi.org/10.1177/2053951716679679
- Nissenbaum, H. (2004). Privacy as contextual integrity. *Washington Law Review, 79*(1), 119–157.
- Ostrom, E. (2010). Beyond markets and states: Polycentric governance of complex economic systems. *American Economic Review, 100*(3), 641–672. https://doi.org/10.1257/aer.100.3.641
- Parasuraman, R., & Riley, V. (1997). Humans and automation: Use, misuse, disuse, abuse. *Human Factors, 39*(2), 230–253. https://doi.org/10.1518/001872097778543886
- Shvachko, K., Kuang, H., Radia, S., & Chansler, R. (2010). The Hadoop Distributed File System. In *2010 IEEE 26th Symposium on Mass Storage Systems and Technologies (MSST)* (pp. 1–10). IEEE. https://doi.org/10.1109/MSST.2010.5496972
- Zaharia, M., et al. (2016). Apache Spark: A unified engine for big data processing. *Communications of the ACM, 59*(11), 56–65. https://doi.org/10.1145/2934664
- Zuboff, S. (2015). Big other: Surveillance capitalism and the prospects of an information civilization. *Journal of Information Technology, 30*(1), 75–89. https://doi.org/10.1057/jit.2015.5
