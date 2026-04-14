# Pathologist Reasoning-Guided Report Generation Challenge (REG²)

*Phrases marked ⟨PENDING_TECH_METRIC:…⟩ await Technical/Metric team approval.*

## Important dates

**🕐 Timezone:** Times are given in **Korea Standard Time (KST)** and **Coordinated Universal Time (UTC)** for the same instant. **KST = UTC+9** year-round.


| Milestone | 📅 Date (2026) | ⏰ Time (KST / UTC) |
|-----------|----------------|---------------------|
| 📝 Registration opens | 15 April | 18:00 KST / 09:00 UTC |
| 📦 Training dataset release | 11 May | 18:00 KST / 09:00 UTC |
| 🔧 Debug phase 1 opens | 11 May | 18:00 KST / 09:00 UTC |
| 🔧 Debug phase 1 closes | 14 June | 18:00 KST / 09:00 UTC |
| 🧪 Test phase 1 opens | 15 June | 18:00 KST / 09:00 UTC |
| 🧪 Test phase 1 closes | 29 June | 18:00 KST / 09:00 UTC |
| 🧪 Test phase 2 opens | 30 June | 18:00 KST / 09:00 UTC |
| 🧪 Test phase 2 closes | 20 July | 18:00 KST / 09:00 UTC |
| 🏆 Top-3 teams announced (MICCAI 2026) | 8 October | TBD (see MICCAI programme) |

**📎 Additional deadlines** (workshop, proceedings, camera-ready) — **TBD** on the official challenge pages.

The **Top-3** ranked teams will be officially announced during the **MICCAI 2026** conference event (**8 October 2026**). **Certificates of Merit** will be awarded to the top five performing teams. Additional monetary awards — pending confirmation from societies, industrial partners, and MICCAI SIGs.

---

## Notice

Official notices (policy, data access, deadlines, or platform changes). **Newest first.**

> ### 📌 1 April 2026 — Save the dates
>
> **REG²** will follow the timeline in **Important dates** above. Workshop, proceedings, and camera-ready deadlines remain **TBD** and will be posted when confirmed.

---

## Updates

Short news and release announcements. **Newest first** (latest at the top).


> ### 📢 1 April 2026 — Welcome to REG²
>
> **Pathologist Reasoning-Guided Report Generation Challenge (REG²)** builds on **REG2025** by benchmarking diagnostic reasoning alongside report generation. Follow **Notice** and **Updates** for releases and rule changes.

---

## Challenge overview


**REG²** is a benchmark for generating pathology reports from gigapixel-scale **whole slide images (WSIs)** while making ⟨PENDING_TECH_METRIC: the diagnostic reasoning process⟩ explicit. The challenge builds on **REG2025**, which measured report generation quality but relied on metrics that only partially reflect clinical needs. **REG²** asks participants to produce not only reports but ⟨PENDING_TECH_METRIC: structured reasoning aligned with pathologist exploration and reportability decisions⟩. An agenda that connects naturally to **agentic AI** (planning, tool use, and multi-step decision-making) while addressing the scarcity of ⟨PENDING_TECH_METRIC: rigorous medical reasoning evaluation data⟩.

### Motivation

Pathology examination is often the **final confirmation** and gold standard in diagnosis, and the written report is central to downstream clinical decisions. Producing that report is difficult: pathologists must synthesize enormous WSIs and attend to **fine-grained, clinically decisive** features. Recent **vision–language** models have shown strong results on automated report generation despite gigapixel complexity. **REG2025** established a useful baseline where finalists achieved encouraging performance under that setting.

However, **REG2025** evaluation leaned on **surface-level lexical** scores (e.g., ROUGE-L, BLEU-4) and **shallow semantic** tools (e.g., SciSpacy, OpenBioLLM). Those metrics **do not capture** what matters clinically: **clinical correctness**, **negation** and **omission of safety-critical findings**. **REG²** is designed to close that gap by making ⟨PENDING_TECH_METRIC: diagnostic reasoning central to data and evaluation⟩. It focuses on how pathologists explore evidence, compare diagnoses, and decide what belongs in the report.

### From REG2025 to REG²

**REG2025** focused on how well models **matched reference reports**. **REG²** extends that goal by integrating ⟨PENDING_TECH_METRIC: a reasoning trajectory⟩ that precedes and supports the report: the same kind of structured thinking pathologists use to justify conclusions and explain them to colleagues. Modern **agentic** systems are well suited to decompose such workflows, but the community still lacks **standardized, clinically grounded** ⟨PENDING_TECH_METRIC: benchmarks for reasoning on WSIs⟩. **REG²** aims to ⟨PENDING_TECH_METRIC: supply that reasoning benchmark and compare agentic vs non-agentic approaches on a common footing⟩.

---

## Participation rules (high-level) [TO BE DECIDED BY TECHNICAL TEAM]

- ✅ **Pre-trained weights** — Allowed unless a future official rule states otherwise; follow the latest **Notice** on the challenge platform.
- ⚠️ **External training data and annotations** — Policy (including whether additional datasets beyond the released challenge data are permitted) will be stated in the official rules; until then, treat as **TBD** and rely on the published participant agreement.
- 🤖 **Automation** — Submitted methods are expected to run **without interactive human input** during inference unless a phase explicitly allows otherwise.
- ⚖️ **Fairness** — Organizers’ institutions may participate according to the published policy (e.g., ineligible for prizes or listed separately). Leaderboard and test labels follow the rules posted with the evaluation server.
- 📤 **Submissions** — Limits for validation versus final test phases, container or code requirements, and licensing will be defined in the official submission guide.
