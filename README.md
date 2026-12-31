<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&height=50&section=header&text=Hello%20Ji!%20Namaste%20🙏&fontSize=25&fontColor=fff" width="100%" alt="Hello Ji! Namaste" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=22&pause=1000&color=36BCF7&center=true&vCenter=true&width=850&lines=AI+Evaluation+%26+Research+Engineering;Frontier+Models+%7C+Coding+Agents+%7C+STEM;Benchmark+Design+%7C+Scorers+%7C+Failure+Analysis;RTL+Verification+%7C+Python+%7C+Systems+Engineering" alt="Animated technical focus" />
</p>

<p align="center">
  <img src="https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExb3NlMGVuMXhscDRzZjEwdG1rcmd2Njl2Z3ltZHJidWVyb2c5eHo2cSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/Ws6T5PN7wHv3cY8xy8/giphy.gif" alt="Typing at a keyboard" width="300" />
</p>

<h1 align="center">Shubham Singh</h1>

<p align="center">
  <strong>AI Evaluation Engineer · Benchmark & Task Design · Systems Verification · Software Engineering</strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/singhsubm/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/singhsubm"><img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://leetcode.com/u/singhsubm/"><img src="https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
</p>

---

## 🔬 Core Focus & Engineering Specialization

I work across **AI evaluation, benchmark task engineering, deterministic grading, agent reliability analysis, and systems-level verification**. My focus is turning open-ended engineering problems into tasks with observable outcomes, reproducible environments, defensible references, and checks that distinguish a genuinely correct solution from a plausible-looking one.

### 🎯 Agentic Evaluation & Task Design

- **Multi-step agent workflows:** Design and analyse tasks involving tool use, state changes, context retention, recovery from failed actions, and consistency across a sequence of constraints.
- **Terminal and environment-based tasks:** Work with realistic command-line workflows, repository state, build systems, process behaviour, filesystem constraints, and reproducible Linux environments.
- **Software engineering tasks:** Study bug-fix tasks, regression behaviour, reference patches, hidden tests, and the distinction between a patch that passes visible checks and one that preserves intended behaviour.
- **STEM and engineering reasoning:** Build tasks around numerical interpretation, scientific evidence, computational modelling, and engineering decisions that require more than surface-level pattern matching.

### 🧪 Deterministic Grading & Verifier Engineering

- **Outcome-based scoring:** Map task requirements to independently measurable checks rather than grading superficial action sequences.
- **Reference and negative controls:** Compare a known-good implementation against plausible near-misses, incomplete attempts, and boundary-case failures.
- **Verifier integrity:** Inspect test collection, hidden-test isolation, artifact paths, exit codes, and whether the grader measures the requirements stated in the prompt.
- **Failure attribution:** Separate model capability failures from environment problems, ambiguous instructions, invalid tests, and scorer defects.
- **Reproducibility:** Keep task inputs, setup steps, commands, expected outputs, and limitations documented so results can be independently inspected.

### 📈 Reliability, Robustness & Failure Analysis

- Repeated-trial analysis for stochastic model behaviour.
- Pass rate, pass@k, uncertainty summaries, and per-task instability.
- Model and category comparisons without hiding the underlying attempt-level data.
- Failure patterns such as partial completion, tool-argument drift, missed constraints, incorrect assumptions, and inconsistent outputs.
- Clear separation between synthetic demonstration data and measured benchmark results.

### 🏗️ Scientific Computing & Systems Verification

- **OpenFOAM / CFD:** Multiphase slot-die coating, operating-envelope analysis, parameterised case generation, compressible annular air seals, and buffered labyrinth seals.
- **C17 and low-level systems:** Memory/runtime behaviour, process and filesystem boundaries, sanitizers, concurrency, and deterministic regression checks.
- **RTL and AXI:** Burst sequencing, response ordering, backpressure, stream buffering, reset/status behaviour, and simulator-driven verification with Cocotb.
- **Full-stack engineering:** API design, authentication/authorization, input validation, frontend workflows, and practical developer tooling.

---

## 🧭 Evaluation Harness Architecture

The following diagram describes the evaluation workflow I use when designing and reviewing agent tasks. It is a conceptual workflow, not a claim that every stage is implemented in one public application.

```text
┌──────────────────────────────────────────────────────┐
│              1. Problem & Target State               │
│  Realistic task · Constraints · Observable outcomes  │
└──────────────────────────┬───────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────┐
│             2. Reproducible Environment               │
│  Pinned tools · Inputs · Sandbox · Resource limits    │
│  Known starting state · Explicit network boundaries  │
└──────────────────────────┬───────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────┐
│                3. Agent Execution                     │
│  Tool calls · Filesystem changes · Commands · Logs   │
│  Intermediate state · Final artifact                 │
└──────────────────────────┬───────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────┐
│              4. Deterministic Verification            │
│  Reference comparison · Hidden checks · Invariants   │
│  Negative controls · Boundary & regression tests     │
└──────────────────────────┬───────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────┐
│                5. Evidence & Analysis                 │
│  Per-check result · Partial score · Failure cause    │
│  Repeated trials · Model/category summary            │
└──────────────────────────────────────────────────────┘
```

**Core principle:** a score is meaningful only when the task is solvable, the reference is valid, and the verifier measures the intended outcome.

---

## 🏆 Featured AI Evaluation Projects

### 1. 🧰 [Agent Evaluation Toolkit](https://github.com/singhsubm/new-one)

**Task-data validation, weighted output checks, and deterministic report generation**

- Validates JSONL task and attempt records.
- Supports weighted `contains`, `not_contains`, `equals`, and regular-expression checks.
- Distinguishes a full task pass from a partial weighted score.
- Produces per-model and per-category summaries.
- Reports missing tasks, unknown task references, duplicate IDs, and other data-quality issues.
- Exports machine-readable JSON and Markdown reports.

**Engineering note:** this toolkit scores supplied outputs; it does not execute untrusted model code or prove that a rubric is semantically complete.

### 2. 📊 [Agent Reliability Lab](https://github.com/singhsubm/SHOP)

**Repeated-trial analysis for stochastic AI-agent evaluations**

- Calculates pass rates with Wilson score intervals.
- Computes task-level pass@k when enough attempts are available.
- Identifies tasks with mixed passing and failing outcomes.
- Produces model-wise and category-wise reliability summaries.
- Includes deterministic bootstrap summaries for numeric scores.
- Validates input records before analysis.

**Engineering note:** the included demonstration records are synthetic. Repeated attempts on the same task may be correlated, so the simple intervals are explicitly documented as descriptive rather than cluster-adjusted inference.

### 3. 📈 [Agent Evaluation Console](https://github.com/singhsubm/popX)

**Browser interface for inspecting evaluation reports**

- Imports reports generated by the Agent Evaluation Toolkit.
- Displays task counts, scored attempts, pass rate, and mean latency.
- Compares models and task categories.
- Filters and searches attempts by task, model, category, and outcome.
- Exposes individual check-level pass/fail results.
- Shows missing/unknown/ambiguous task diagnostics.
- Exports filtered attempt data to CSV.

**Engineering note:** this is a report-inspection UI. It does not execute benchmarks or independently validate the grader behind a report.

### 4. 📚 [Evidence-First Document Assistant](https://github.com/singhsubm/Smart_Assistant)

**Page-aware document retrieval and question answering**

- Extracts page-level text from PDFs and text documents.
- Uses overlapping chunks while preserving page and word-offset provenance.
- Ranks candidate passages using BM25 lexical retrieval.
- Loads transformer models lazily.
- Displays source passages alongside candidate answers.
- Includes an abstention path when retrieval is empty or the model score falls below a configured threshold.

**Engineering note:** the extractive model score is not a calibrated probability. OCR is not implemented, and lexical retrieval can miss paraphrases.

---

## 🌊 Computational Fluid Dynamics & OpenFOAM Engineering

Five distinct completed task case studies cover coating-flow stability, automated simulation setup, and turbomachinery sealing. The build dates below are reproduced from the company-supplied task inventory; they are **project build dates**, not the dates on which these public case-study summaries were published to GitHub.

| Engineering task | Company-listed build date | Modelled problem |
|---|---:|---|
| [Slot-die coating bead release](https://github.com/singhsubm/SHUBHAM_SINGH_PORTFOLIO/blob/main/case-studies/openfoam-cfd/slot-die-release.md) | 26 Dec 2025 | Battery-slurry bead stability and wet-film release decisions |
| [Slot-die operating-envelope bracketing](https://github.com/singhsubm/SHUBHAM_SINGH_PORTFOLIO/blob/main/case-studies/openfoam-cfd/slot-die-envelope.md) | 27 Sep 2026 | Lower/upper releasable film limits at two web speeds |
| [Parameterised slot-die case generator](https://github.com/singhsubm/SHUBHAM_SINGH_PORTFOLIO/blob/main/case-studies/openfoam-cfd/slot-die-generator.md) | 02 Dec 2025 | Generate reusable OpenFOAM cases for in-range speed and film settings |
| [Compressible annular air-seal generator](https://github.com/singhsubm/SHUBHAM_SINGH_PORTFOLIO/blob/main/case-studies/openfoam-cfd/compressible-air-seal.md) | 07 Dec 2026 | Rotor-seal leakage, shaft power, and air-temperature behaviour |
| [Buffered labyrinth-seal assessment](https://github.com/singhsubm/SHUBHAM_SINGH_PORTFOLIO/blob/main/case-studies/openfoam-cfd/buffered-labyrinth-seal.md) | 28 Dec 2025 | Minimum buffer pressure across four operating conditions |

### Modelling and verification themes

- Two-dimensional multiphase coating-bead modelling with `interFoam`.
- Shear-thinning slurry properties, surface tension, and speed-dependent wetting inputs.
- Operating-limit bracketing and mesh-sensitivity checks.
- Parameterised generation of geometry, mesh, fields, and solver configuration.
- Compressible annular-seal modelling with swirl and energy coupling.
- Leakage, shaft-work, mass-conservation, and temperature consistency.
- Buffered labyrinth-seal flow direction and purge-pressure assessment.

### Reported platform outcomes

For the five completed tasks, the task owner reports:

- **Claude Opus 5.6:** full marks in 5/5 runs on each completed task.
- **Neon:** platform-reported outcomes of either 2/5 or 3/5 per task. The individual task-to-score mapping was not retained, so the range is recorded without guessing an allocation.

These are owner-reported platform outcomes, not independent reruns in this public portfolio repository. The public case studies intentionally omit gold solutions, alternate/naive implementations, hidden verifier code, calibration scripts, and answer-bearing data.

---

## 🧪 Benchmark & Verification Design Matrix

| Domain | Environment / artefact | Main properties evaluated | Verification approach |
|---|---|---|---|
| Agent evaluation data | JSONL task and attempt records | Schema validity, task mapping, weighted checks | Deterministic validators and per-check results |
| Agent reliability | Repeated attempt records | Pass rate, pass@k, unstable tasks | Statistical summaries with documented assumptions |
| Report inspection | Imported evaluation JSON | Model/category comparisons and attempt-level evidence | Report-schema validation and UI-level filtering |
| Document QA | PDF/TXT page chunks | Retrieval relevance and source traceability | BM25 ranking, page provenance, and abstention path |
| Slot-die CFD | OpenFOAM multiphase cases | Bead stability, film limits, wetting-line behaviour | Solver outputs, operating-point comparison, mesh checks |
| Compressible seals | Annular/labyrinth CFD cases | Leakage, power, temperature, pressure/flow direction | Conservation checks and reference comparison |
| RTL / AXI | Verilog modules and testbenches | Burst sequencing, response ordering, backpressure | Simulation, directed tests, and regression checks |
| C17 systems | Native binaries and controlled runtime | Memory, concurrency, durability, and filesystem invariants | Compiler diagnostics, sanitizers, and deterministic tests |

---

## 🛠️ Technical Stack & Tooling

| Layer | Technologies & tools |
|---|---|
| **Languages** | Python, Java, JavaScript, C17, C++, SQL, HTML, CSS |
| **AI / evaluation** | JSONL pipelines, deterministic scorers, reference solutions, rubric checks, repeated-trial analysis |
| **Python & data** | NumPy, Pandas, Matplotlib, OpenCV, Streamlit, PyMuPDF |
| **Backend** | Node.js, Express, REST APIs, MongoDB |
| **Frontend** | React, Vite, Tailwind CSS |
| **Systems & runtime** | Linux, Git, Make, Docker, compiler toolchains, sanitizers |
| **RTL verification** | Verilog, AXI, Cocotb, Icarus Verilog, Verilator, Yosys |
| **CFD / simulation** | OpenFOAM, `interFoam`, multiphase and compressible-flow case workflows |
| **Quality & CI** | Pytest, Python unittest, Node test runner, GitHub Actions |

---

## 🔍 Engineering Principles

1. **Measure outcomes, not appearances.** A task should be graded on the required result, not on whether an agent followed one preferred implementation path.
2. **Validate the verifier.** A broken test harness must not be mistaken for a model failure.
3. **Keep negative controls meaningful.** Plausible wrong answers should fail for the intended reason, not because they do not compile.
4. **Preserve evidence.** Keep inputs, outputs, commands, versions, and known limitations close to the result.
5. **Separate capability from infrastructure.** A timeout, unavailable dependency, and incorrect answer are different outcomes.
6. **Report uncertainty honestly.** Synthetic examples, owner-reported platform results, and independently reproduced measurements must be labelled differently.
7. **Protect benchmark integrity.** Do not publish private client data, active answer keys, hidden graders, or credentials.

---

## 📈 GitHub Activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=singhsubm&show_icons=true&rank_icon=github&include_all_commits=true&theme=tokyonight&hide_border=true" alt="GitHub statistics" />
  <img height="165" src="https://github-readme-streak-stats.demolab.com?user=singhsubm&theme=tokyonight&hide_border=true" alt="GitHub contribution streak" />
</p>
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=singhsubm&layout=compact&theme=tokyonight&hide_border=true" alt="Most used languages" />
</p>

## 🏅 LeetCode Badges:

<p align="center">
  <a href="https://leetcode.com/u/singhsubm/">
    <img src="https://assets.leetcode.com/static_assets/others/2550.gif" alt="50 Days LeetCode Badge" width="90" />
  </a>
  <a href="https://leetcode.com/u/singhsubm/">
    <img src="https://assets.leetcode.com/static_assets/marketing/2024-100.gif" alt="100 Days LeetCode Badge" width="90" />
  </a>
  <a href="https://leetcode.com/u/singhsubm/">
    <img src="https://assets.leetcode.com/static_assets/marketing/2024-200.gif" alt="200 Days LeetCode Badge" width="90" />
  </a>
  <a href="https://leetcode.com/u/singhsubm/">
    <img src="assets/leetcode-365.png" alt="365 Days LeetCode Badge" width="90" />
  </a>
  <a href="https://leetcode.com/u/singhsubm/">
    <img src="assets/leetcode-500.png" alt="500 Days LeetCode Badge" width="90" />
  </a>
</p>

---

## 📬 Contact & Engagements

Interested in conversations and opportunities involving:

- AI evaluation and coding-agent task authoring.
- Benchmark/verifier design and scorer validation.
- Model failure analysis and repeated-trial evaluation.
- Python tooling, systems verification, and scientific-computing workflows.

<p align="center">
  <img src="https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExeDc4YnMzNjNqajJtOXhwajBlZ2xlajF2ZzZnczMzNmI2dTg2OGNvbiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9cw/fxnJC3RnipOHMIP9MX/giphy.gif" width="200" alt="Among Us friends" />
</p>

<p align="center">
  <a href="https://www.instagram.com/singh_subm/">
    <img src="https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white" alt="Instagram" />
  </a>
  <a href="https://www.linkedin.com/in/singhsubm/">
    <img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://leetcode.com/u/singhsubm/">
    <img src="https://img.shields.io/badge/LeetCode-%23FFA116.svg?logo=leetcode&logoColor=black" alt="LeetCode" />
  </a>
  <a href="https://www.hackerrank.com/profile/iamshubhamsingh3">
    <img src="https://img.shields.io/badge/HackerRank-%232EC866.svg?logo=HackerRank&logoColor=white" alt="HackerRank" />
  </a>
  <a href="https://www.geeksforgeeks.org/user/singhsubm/">
    <img src="https://img.shields.io/badge/GeeksforGeeks-%232F8D46.svg?logo=GeeksforGeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
</p>

<p align="center">
  <sub>Research-minded engineering · rigorous evaluation · reproducible evidence</sub>
</p>
