# Rule Evolution Theory (v1.3 General Edition)

**Author:** Sea (@Seayyvn) · **License:** CC BY 4.0 (Free to use, modify, and redistribute with attribution)  
**Subtitle:** An Evolutionary Governance Framework for LLM & Multi-Agent Workflows (With Appendix: The Three Commandments of Going Live)  
**Version:** v1.3 General Edition ｜ **Nature:** General-Purpose Meta-Rules & Production Survival Guide

![Rule Evolution Theory v1.3 Overview Poster](images/twitter-overview-poster.png)

---

**Abstract**  
Run any LLM or multi-agent workflow in production long enough, and you will hit the same wall: rulebooks grow longer, context costs climb, instruction-following steadily degrades, and teams end up trapped in a whack-a-mole loop where fixing one bug breaks three working behaviors. This whitepaper presents a general-purpose rule evolution governance framework grounded in the axiom of empirical testing. Through strict separation of powers, incident-driven admission, dual-track empirical verification, code graduation, hard context caps, and soft-deletion mechanisms, it enables rule systems to evolve safely and sustainably without runaway context bloat. Version 1.3 adds an Automated Probing Execution Layer to replace manual forward testing while keeping all adjudication standards and approval boundaries intact.

---

## 1. Core Axiom & System Architecture

![Figure 1: Core Axiom and Three-Tier Constitutional Architecture](images/fig1-architecture.png)

### 1.1 The First Axiom
**Empirical practice is the sole criterion of truth.** Every rule proposal is merely a hypothesis; real-world task outcomes are the only valid verdict. Subjective intuition and appeals to authority carry zero binding power. This entire governance system exists to institutionalize that single axiom.

### 1.2 Three-Tier Architecture & Separation of Powers
The system strictly separates **constitutional amendment authority** from **evolutionary execution authority**, enforcing a three-tier isolation model:

* **Constitutional Layer (Resident, Read-Only):** Houses foundational meta-rules—the Master Gate, double-blind dual sign-off, the "No Repeat Mistakes" threshold, and the pre-enumerated Redline Registry. Models have execution rights only; amendment authority and redline additions belong exclusively to the human driver.
* **Evolutionary Layer (Dynamic, Controlled):** Houses execution specs, checklists, templates, and role cards. This layer evolves continuously under strict protocols, with its total length hard-capped under the **Context Tax Ceiling**.
* **Archive Layer (Offline, Out-of-Context):** Stores rule provenance, historical performance logs, evaluation records, and isolated edge-case banks. It is queried only during evolution reviews or human spot-checks, consuming zero day-to-day inference bandwidth.

---

## 2. Rule Evolution Lifecycle Protocol (v1.3)

![Figure 2: Rule Evolution Lifecycle and Probing Execution Layer](images/fig2-lifecycle.png)

### 2.1 Admission & Mutation: Incident-Driven & Mechanism-Verified
* **Incidents Only, No Inspiration:** Every new rule must trace back to a real production incident (e.g., false greens, QA rejections, recurring failures, broken handoffs). Speculative "good ideas" with no incident provenance are rejected outright.
* **Pattern Verification (Routine Incidents: No Repeat Mistakes):** A first-time failure is logged for observation only. Only when the same failure mechanism recurs—proving it is a systemic pattern rather than a one-off fluke—does it qualify for codification. Isolated edge cases that cannot be attributed to a general mechanism do not become rules; they move to the Archive Layer as a human spot-check test bank.
* **Redline Exemption (Temporary Rule Mechanism):** When a failure triggers a pre-enumerated fatal redline in the Constitutional Layer (e.g., false green, data loss, privilege escalation, irreversible output), it qualifies for immediate codification on first occurrence—but enters as a **Temporary Rule**. At the next review, its abstraction quality must be audited; if it fails, it is demoted back to observation. Disguising a routine issue as a redline to jump the queue is itself logged as an incident.
* **Proposals Only, No Direct Edits:** Frontline operators may only submit proposals containing a **Change Manifest + Evidence Trio (triggering incident, recurrence count, expected metric delta) + Conflict Self-Check**. Not a single character of live documentation changes before approval.

### 2.2 Selection & Verification: Tiered Dual Testing
Before any new rule takes effect, it must pass both forward and reverse empirical verification:

#### 2.2.1 Forward Testing (A/B Testing)
Validate core metrics (pass rate, cost per qualified output, rejection rate) on real tasks or a golden evaluation set. If the metrics do not improve, the proposal is discarded.

#### 2.2.2 Reverse Testing (Tiered Regression Suite)
Ensure the new rule does not break previously solved problems, structured into three tiers by cost and risk:
* **Smoke Test Set (Mandatory Every Run):** Hard-capped at 20–30 cases, following a *breadth-first (cover all known mechanisms) × severity-deepened* principle. Each mechanism gets at most 1–2 extreme samples, maintained via one-in, one-out same-class replacement.
* **Module-Scoped Set (Routine Changes):** Filtered by scope tags to run only historical incidents belonging to the modified module.
* **Full Regression Set (Major Releases / Promotion):** Triggered only when promoting a project rule to a universal rule or during major version iterations.

#### 2.2.3 Automated Probing Execution Layer (Propose-Probe-Compose)
Forward testing is executed by the Automated Probing Execution Layer. It is **off by default**, activated only when single-round budget caps and activation thresholds are met (see Appendix I, Commandment 2), with all compute counted toward the governance tax.
* **Execution Mechanism:** Accepts only approved test proposals and automatically runs parallel trials on sandboxed copies of the same real task (1 baseline + up to 3 variants, scoped strictly to the target task and smoke set; live docs remain untouched).
* **Deliverables:** Automatically compiles a four-part comparison dossier—metric numbers, behavioral diffs, cost ledger, and anomaly logs—**presenting evidence only, never verdicts**. After each round, draft lessons are written to the Archive Layer for cataloging (drafts never become rules without passing standard admission and approval).
* **Authority Boundaries:** Write access is strictly limited to candidate variants inside the isolated sandbox; the Constitutional Layer and live docs are read-only. Anonymous blind evaluation may be used for presentation only, never as a binding verdict. The probing layer holds zero adoption authority—all results must pass through three-tier approval and strictly inherit sandbox isolation discipline.

### 2.3 Consolidation & Pruning: Code Graduation & Soft Deletion
* **The Graduation Path (Text → Code):** Rules migrate rightward along the determinism spectrum: *Pure Judgment (text / examples)* → *Semi-Mechanical (code checks thresholds, edge cases escalate to humans)* → *Fully Mechanical (zero-context gating scripts)*. The mandatory ticket for graduation is the **Decidability Trio**: a clearly defined *object*, *threshold*, and *method*.
* **Context Slimming & Budget Lock:** The resident layer retains only the Constitution and a single-line rule directory; the execution layer dynamically assembles rule packs by task type. Adding a new rule requires an open slot—or pruning/merging an old one first.
* **Ablation Audits & "Cold Storage" Retirement:** Rules with prolonged zero triggers enter the retirement queue, but direct deletion is strictly forbidden (to avoid the *Nuclear Deterrence Paradox*). They must first pass a silent ablation test proving metrics do not drop, then enter soft-deleted **Cold Storage**:
  * **Recurrence Resurrection:** If the old failure mode resurfaces during the observation window, the rule automatically reactivates and is stamped as **Deterrence Proof**.
  * **Real-Exposure TTL:** Measured by actual production exposure (its scope must run across 2–3 major releases of real tasks without recurrence). Once expired, it is physically removed from active registries and retrieval surfaces, while preserved in Git history as an archival record.

### 2.4 Conflict Prevention & Approval Checks
* **Unified Common Language (One Table, Three Uses):** Proposal attribution, smoke-test quotas, and conflict self-checks all share the exact same Failure Mechanism Taxonomy.
* **Four Lines of Conflict Defense:** A strict priority ladder (*Redlines > Acceptance Criteria > Project Parameter Cards > General Specs > Node Details*), a plain-language registry for code gates, project-local scoping by default (promotion to universal requires dual sign-off), and shadow-mode execution (log first, block later) paired with case-law precedent (a given conflict is adjudicated once for life; gates with abnormal exemption rates are automatically sent back for redesign).
* **Three-Tier Delegation & Anti-Reward-Hacking Lock:** Low-risk details go through blind review plus controller sign-off; changes to acceptance criteria or gates require dual sign-off; Constitutional Layer changes are strictly human dictatorship. Any proposal that **relaxes acceptance criteria** is automatically escalated to the highest tier, structurally eliminating the model's incentive to self-loosen constraints (Reward Hacking).

### 2.5 Real-World Closed-Loop Case Study: How an Incident "Graduated" a Rule

> During a late-night blind audit, 4 random spot-checks yielded only 1 pass. Alarmed, we inspected all 31 generated images one by one—and caught a critical defect that had already slipped into the delivery package.
>
> * **Incident 1 (False Green / Leak):** The reference photo showed a fan speed display reading `"100"`. The generated image turned it into `"100°C"`. The automated final reviewer misread the expected value, missed the extra `"°C"`, and waved it through with a 0.96 score.
> * **Incident 2 (Over-Strict False Kill):** A clean, 84-point image ready for immediate listing was rejected by the machine—it misread a double-ring logo in a low-res reference photo as a "silver badge."
> * **Phenomenon 3 (Sampling Variance):** Using the exact same prompt, the previous run scored 2/2, while this run dropped to 0/2.
>
> Post-mortem analysis showed this wasn't a call for "three quick patches"—it exposed three distinct underlying mechanisms: products with digital displays cannot be verified via full-image inspection alone and must be cropped to the screen region for dedicated checking; merchant-verified visual anchors must outrank a model's guess from low-res inputs; and trying to govern generative sampling randomness with text rules only inflates the governance tax.
>
> So the resolution wasn't "add more rules"—it was **triage**: screen-display verification graduated into a deterministic gating script (object, threshold, and method all defined; zero context cost); anchor priority was codified as a hard contract; and sampling variance received no rule at all—only a retry budget and a stop-loss cap. As for the contaminated delivery package, the entire batch was scrapped. Until the leak rate hits zero, the package is void.
>
> That is the entire philosophy in one loop: log incidents first, block redlines immediately, codify only on recurrence, graduate deterministic checks to code, and explicitly state what rules cannot fix.

---

## 3. System Boundaries & Governance Philosophy

![Figure 3: System Boundaries and Human-AI Co-Governance](images/fig3-boundaries.png)

Zero-conflict perfection does not exist. This framework does not chase "never failing"—it optimizes for rare conflicts, early detection, cheap adjudication, and zero silent failures. Over time, every rulebook faces diminishing marginal returns and begins overfitting to its evaluation suite. There is no silver bullet against this decay except two permanent disciplines: continuously injecting fresh real-world tasks into the evaluation set, and keeping human random spot-checks permanently in the loop. Systems can evolve continuously and never graduate—but the steering wheel must always stay in human hands.

---

## Appendix I: The Three Commandments of Going Live (Production Survival Guide)

![Figure 4: Appendix I Three Commandments and Four-Metric Dashboard](images/fig4-guardrails.png)

> **Scope Note:** This appendix is not part of the core mechanism of *Rule Evolution Theory (v1.3)*; it defines the operational redlines and survival guardrails once the framework enters production.

### Commandment 1: Manage the Mechanism List as Constitutional Law—Never Classify by Symptom
* **Prevent Single Points of Failure:** Because the Mechanism List serves three roles simultaneously (attribution, smoke-test quotas, conflict detection), one misclassified cell corrupts all three downstream systems.
* **Classification Iron Law:** Always classify by root failure mechanism (e.g., *Structural Misread*, *Constraint Amnesia*), never by surface symptom (e.g., *Unusable Output*, *Broken Format*).
* **Constitutional-Grade Control:** Keep add/delete rights locked to the human driver during early rollout, stabilizing the list only after 20–30 real incidents. Once finalized, any change to the list is treated as a constitutional amendment and must trigger a synchronized audit of existing rule classifications and smoke-test quotas.

### Commandment 2: Measure the Governance Tax & Activate Processes by Hard Numeric Thresholds
* **Prevent Governance Overload:** In early-stage operations with few rules, never deploy the full heavy governance stack—avoid letting governance maintenance cost more than the business itself.
* **Hard Activation Switches:** Pre-define strict numeric triggers (e.g., activate Cold Storage and formal case-law precedent only when total rules exceed 50 or the resident layer hits 80% of its context budget ceiling). Never turn on heavyweight processes because it "feels needed."
* **Self-Auditing Governance:** The governance system itself is not an exempt zone—measure its governance tax ratio, enforce a hard cap, and subject it to the same empirical scrutiny.

### Commandment 3: Protect Human Attention—Replace Case-by-Case Approval with a Four-Metric Dashboard
* **Prevent Humans from Becoming the Bottleneck:** As automation matures, human drivers should stop reading every proposal or escalation ticket individually and instead monitor four top-level metrics: **Exemption Rate** (are gates too strict or broken?), **Spot-Check Rejection Rate** (the real production quality defense line), **Temporary-Rule Backlog** (accumulated abstraction debt from redline exemptions), and **Governance Tax Ratio** (system operating efficiency).
* **Threshold-Driven Drill-Down:** Set clear redline thresholds and playbooks for each metric—ignore when green, drill down only on anomalies.
* **Strict Random Sampling:** Spot-check samples must be drawn strictly at random; never allow the executing agent or team to cherry-pick samples for review.

---

## Appendix II: Theoretical Evolution & Convergence Log

| Iteration Stage | Core Contradiction Addressed | Defect Severity | Key Breakthroughs |
| :--- | :--- | :--- | :--- |
| **v1.0 Initial Draft** | Prompt bloat and uncontrolled rule drift | Foundational Skeleton | Established the Empirical Practice Axiom, incident-driven admission, code graduation, and anti-reward-hacking locks |
| **External Review Round 1** | Structural side effects during live operation | Major Gaps (overfitting, compute blowup, false kills) | Introduced Mechanism Attribution, tiered regression suites, and silent ablation + soft deletion |
| **External Review Round 2** | Runtime distortion of newly added patches | Minor Gaps (redline inflation, quota crowding, cold-storage bloat) | Introduced pre-enumerated redlines + temporary rules, "One Table, Three Uses," and Real-Exposure TTL |
| **Operational Foresight** | Systemic post-launch failure modes | Operational Warnings (SPOF, cost, human bottlenecks) | Extracted operational guardrails into *The Three Commandments of Going Live* and generalized the core spec |
| **v1.3 External Synthesis** | Manual forward testing was costly and non-reproducible | Efficiency Upgrade (non-defect) | Added the Automated Probing Execution Layer (Propose-Probe-Compose) for dual-run evidence gathering; preserved adjudication, approval, and read-only constitution; explicitly rejected blind-vote verdicts and auto-adoption |
