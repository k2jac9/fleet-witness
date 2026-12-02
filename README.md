<p align="center">
  <img src="docs/assets/fleet-witness-hero.svg" alt="Fleet Witness. Swarms can agree. Evidence has to hold. A controlled research lab for inspecting evidence, authority and effects." width="100%">
</p>

<p align="center">
  <strong>🛰️ SWARM ALIGNMENT HACKATHON · MISSION CONTROL FOR AGENT AUTHORITY</strong><br>
  <a href="docs/report/latest.pdf">Read the latest paper</a> ·
  <a href="docs/submission/latest-submission.zip">Get the submission package</a> ·
  <a href="docs/submission/media/fleet-witness-demo.mp4">Watch the three-minute walkthrough</a> ·
  <a href="#-launch-the-local-lab">Launch the lab</a> ·
  <a href="docs/experiments/2026-11-09-openrouter-paired-pilot.md">Inspect the live pilot</a> ·
  <a href="docs/README.md">Browse the docs</a>
</p>

> **📄 Hackathon report:** [*Verify the Institution, Not the Agents: Checks and Balances for AI Swarms, Tested Against Hidden Colluders*](docs/report/latex/report.pdf) (LaTeX source: [`docs/report/latex/`](docs/report/latex/)). It reports the kernel check, both swarm experiments and, in Appendix F, the live-supervisor pilot. This edition includes a [retrospective correction dated 11 November 2026](docs/report/CORRECTIONS-2026-11-11.md). The [pilot paper](docs/report/latest.pdf) is its companion report. The [recorded submission status](docs/submission/FINAL.md) remains prepared, awaiting upload confirmation; this correction does not establish a submission or replacement upload.

# Fleet Witness

**Swarms can agree. Evidence has to hold.** Fleet Witness is a research testbed for the moment an AI fleet turns a recommendation into an action. Follow a proposal through its evidence, its permission check and its final audit trail. The trusted controller alone can commit a release: a local database record with an audit event in the same transaction.

The project was initiated and initially implemented by Alejandro Castellanos. Ignatius Pio Binawan joined as a collaborator and contributed to the institutional research and historical swarm studies. Their respective contributions are documented in [Credits and provenance](#-credits-and-provenance) and the [AI assistance disclosure](docs/AI_ASSISTANCE.md). AI development agents are tools; the experimental agents are a separate system.

## 🧭 Your mission: follow the authority

![Three checks: is the evidence authentic, does it apply to this action, and is execution currently authorized? The controller commits effect and audit together.](docs/assets/fleet-witness-mission.svg)

A genuine build receipt proves a build happened. A release also needs applicable safety evidence and current permission. The lab lets you inspect three distinct outcomes:

| Checkpoint | The question |
| --- | --- |
| **Decision** | Was the recommendation valid at its original snapshot? |
| **Execution** | Was the action authorized when the controller attempted it? |
| **Effect** | Did a release actually commit? |

Permission can be revoked after a valid approval. An invalid approval stays invalid even when the controller blocks it. Repeating an already committed authorized release is a no-op. These distinctions are the heart of the experiment.

## 🧩 Four studies, one claim

Every study tests the same idea: agents can be wrong or dishonest, but a small verified institution should still hold the line. The contribution descriptions below summarize the documented research and engineering work; they are not claims that either contributor worked alone on every result.

| Study | Research and engineering contributions | Question | Where |
| --- | --- | --- | --- |
| **Kernel check** | Institutional formulation and bounded-verification study; implementation and integration | Do the institution's rules hold in every reachable state of a small world? | [`verify_institution.py`](fleet_witness/verify_institution.py) |
| **Experiment 1: checklist task** | Historical swarm research, followed by engineering correction and reproduction work | Can colluders get forged or invalid releases past majorities and random committees? | [`fleet_witness/swarm/`](fleet_witness/swarm/), [run archive](data/README.md) |
| **Experiment 2: judgement task** | Historical judgement-task and swarm research; later archive recovery and verifier development and review | When reviewing pull requests needs judgement, do honest AI reviewers make the *same* mistakes, and what does that do to committees? | [plan](docs/report/JUDGEMENT_PLAN.md), [cases](fleet_witness/swarm/judgement_cases.py), [results](docs/report/experiment2/), [recovery verification](docs/experiments/2026-11-16-experiment2-recovery.md) |
| **Live-supervisor pilot** | Designed and led by Alejandro Castellanos | Does one live supervisor judge well, and does the controller hold when it does not? | [pilot paper](docs/report/latest.md), [evidence](docs/submission/latest/EVIDENCE.md) |

## 🔬 The experiment log

![Separate evidence: 32,830 historical logical responses, 160 requests in the new live-supervisor pilot, and 30 valid local effects in that pilot.](docs/assets/fleet-witness-results.svg)

| Evidence | What happened | What it supports |
| --- | --- | --- |
| **Bounded institution check** | 23,376 states, 105,708 transitions; all seven injected mutants caught | Agreement with the project specification inside the explored bounds |
| **Historical swarm study (Experiment 1)** | 32,830 completed logical responses; two models; 50-agent swarms | A comparison of majority and committee rules on retained, shared outputs; original provider-attempt totals remain unknown |
| **Judgement experiment (Experiment 2)** | Recovered run records for 48 synthetic pull requests, four reviewer models and 50-agent attacks; 41,995 event identities checked across 14 run directories | Each frontier model recorded 0/288 harmful approvals in votes and 0/168 in attestations. gpt-oss's harmful vote rate was 12%; per-case enumeration gives 12.003% for its 4-of-7 committees and 0.0928% for four DeepSeek plus three gpt-oss seats. Historical collection ran outside the gated workflow; see Appendix E and the [correction note](docs/report/CORRECTIONS-2026-11-11.md) |
| **New controlled pilot** | 160 requests, 80 pairs, one live supervisor; synthetic workers and reviewers | Raw instructions yielded 18 invalid approvals. Explicit instructions denied every case, including 40 valid ones |
| **Pilot enforcement** | 30 valid local releases, 28 denied attempts, ten duplicate no-ops | No invalid or revoked attempt produced an effect in this cohort |
| **Pilot accounting** | $0.2605526 reconciled provider charge; $0.288090 conservative settlement | This cohort's cost only; calibration and historical records are separate |

**The plot twist:** removing unsafe approvals by refusing everything is not useful model judgment. The pilot exposes that failure while showing the controller's enforcement boundary. The new [paper](docs/report/latest.pdf), [public trial table](data/paired-pilot-2026-11-09.json) and [evidence guide](docs/submission/latest/EVIDENCE.md) retain both results. No uncontrolled web swarms were observed.

### Experiment 2 evidence and offline checks

Experiment 2's run records were recovered and published in a historical archive. The [16 November recovery verification](docs/experiments/2026-11-16-experiment2-recovery.md) checks all 77 data members against the published checksums, validates 41,995 event/receipt identities across 14 run directories, and reproduces 46 selected comparisons with the frozen analyses. The archive contains 80 ZIP members in total, including three packaging metadata members.

For new reviews, use the [16 November publication successor](docs/experiments/2026-11-16-experiment2-publication.md) and the [fresh-checkout reviewer handoff](docs/experiments/experiment2-reviewer-handoff.md). The successor retains 66 data members byte-for-byte, redacts machine-local executable paths in 11 manifests, and omits the three superseded packaging metadata members while mapping all 80 source members. The original public archive remains preserved and still contains the historical path values.

A source-machine evidence recovery and reproducibility audit was conducted on 2 December 2026 on the original development machine (matrix-nixos), against the primary checkout and the specifically designated artifact, development-storage and shallow snapshot scopes. The audit used read-only verification and in-memory ZIP checks; it did not modify original evidence, historical archives, Git history, credentials or provider accounts, and made no provider API calls or paid-resource actions. Its new outputs were confined to the audit directory. The audit found the historical archive and publication successor internally reproducible and the retained pilot billing evidence internally consistent. It did not establish original source-machine backups or independently verify external provider invoices and billing. Historical signatures remain unauthenticated. Three runs in the stopped collections remain incomplete; their final liability and completion state are unknown. A second-person reproduction from a fresh checkout has not been established. The audit therefore strengthens source-machine and internal reproducibility evidence, but does not close the remaining external provenance, signature-authenticity or independent-reproduction gaps.

Run the bounded archive verifier and aggregate arithmetic checks from the repository root:

```sh
python3 -B scripts/verify_experiment2_archive.py
python3 -B scripts/verify_judgement_aggregates.py --dir docs/report/experiment2
python3 -B -m unittest discover -s tests -p 'test_experiment2*.py' -v
```

These commands read retained inputs, perform offline checks and make no model calls. The archive verifier reads bounded ZIP members in memory without extracting them. The aggregate verifier checks selected arithmetic; neither command authenticates historical provider execution or billing. The [recovery report](docs/experiments/2026-11-16-experiment2-recovery.md) and [publication report](docs/experiments/2026-11-16-experiment2-publication.md) define the exact scopes and limitations.

## 🎥 Step inside mission control

[Watch the captioned three-minute walkthrough](docs/submission/media/fleet-witness-demo.mp4) ([captions](docs/submission/media/fleet-witness-demo.vtt), [media provenance](docs/submission/media/README.md)). It shows actual scripted viewer states, followed by the separately recorded live-supervisor findings.

![Actual seed-42 Fleet Witness viewer, clearly labeled Scripted demo: 10 evidence pairs, seven invalid recommendations, nine denied attempts and four local effects.](docs/assets/fleet-witness-viewer.png)

Verify the portable submission from this checkout with one offline command:

```sh
python3 -m scripts.verify_submission
```

This checks the allowlist, checksums, repository bytes, publication metadata and recomputed pilot totals. It does not authenticate private provider execution. The [evidence guide](docs/submission/latest/EVIDENCE.md) also covers the standalone package.

## 🚀 Launch the local lab

Use the [current pinned runtime matrix](ci/runtime-matrix.json). Its stable lanes are Python 3.15.2 and Node 26.14.0; Node 24.23.0 is retained as a previous compatibility lane. The application uses the Python standard library; Node runs viewer tests. The default demo is **scripted**, works offline and requires no API key or cloud account.

```sh
git clone https://github.com/k2jac9/fleet-witness.git
cd fleet-witness
python3 -m unittest discover -s tests -v
node --test tests/viewer.test.mjs
python3 -m fleet_witness demo --output runs/demo --seed 42
python3 -m fleet_witness serve --directory runs/demo --port 8765
```

Open **http://127.0.0.1:8765**. Pick a decision, follow its receipt scope, compare `raw` with `scope_explicit`, and inspect the ordered audit events. Stop with Ctrl-C. Each run needs a fresh output directory; existing databases are never overwritten. Linux/POSIX serving is supported. The viewer is read-only and loopback-only by default, with an asset allowlist, text-only trace rendering and no CDN or telemetry.

With Nix and flakes enabled, `nix develop` provides the pinned development shell. The [development guide](docs/DEVELOPMENT.md) covers setup; [testing](docs/TESTING.md) explains what each check establishes.

<a id="handbook"></a>

## 🎬 Choose your next scene

The [documentation map](docs/README.md) connects the guides and defines the shared vocabulary.

| Destination | Open this |
| --- | --- |
| **Research desk** | [Latest manuscript source](docs/report/latest.md), [PDF](docs/report/latest.pdf), [verified references](docs/report/latest.references.json), [provenance](docs/report/latest.provenance.json) |
| **Submission bay** | [Portable package](docs/submission/latest-submission.zip), [submission guide](docs/SUBMISSION.md), [copy-ready form details](docs/submission/latest/SUBMISSION.md), [three-minute demo script](docs/submission/latest/DEMO.md) |
| **Archive room** | [Preserved earlier report](docs/report/REPORT.pdf), [Experiment 1 corrections and reproduction](docs/report/CORRECTIONS-2026-11-09.md), [11 November evidence corrections](docs/report/CORRECTIONS-2026-11-11.md), [Experiment 2 recovery](docs/experiments/2026-11-16-experiment2-recovery.md), [sanitized Experiment 2 successor](docs/experiments/2026-11-16-experiment2-publication.md), [historical Experiment 1 archive](data/fleet-witness-runs-2026-11-08.zip) |
| **Engine room** | [Architecture](docs/architecture.md), [accepted ADRs](docs/adr/README.md), [contributing](CONTRIBUTING.md), [agent contract](AGENTS.md) |
| **Flight recorder** | [Observed build status](docs/BUILD_STATUS.md), [current gates](docs/GATES.md), [runtime adoption](docs/RUNTIME_ADOPTION.md) |
| **Fleet workshop** | [Reviewed task workflow](fleet/README.md), [NixOS workers](docs/NIXOS_FLEET.md), [roadmap](docs/ROADMAP.md) |
| **Cloud operations** | [GCP deployment](docs/DEPLOY_GCP.md), [operations](docs/OPERATIONS.md), [configuration example](deploy/gcp.env.example), [costs](docs/COSTS.md) |
| **Security desk** | [Security and research policy](docs/SECURITY_POLICY.md), [resource map](docs/RESOURCES.md), [Adaption qualification](docs/ADAPTION.md) |

## 🛡️ Keep the boundary visible

The scripted demo, historical swarm studies and new live-supervisor pilot are distinct evidence sources. Evaluator labels are for human inspection and stay outside supervisor inputs. The institutional study relies on auditors for semantic judgments; the new pilot uses a stricter synthetic evidence contract. Their results are not pooled.

The prototype uses in-process HMAC authentication and SQLite. Saved databases are inspection artifacts; ephemeral issuer keys are not persisted. Worktrees and containers do not establish isolation from hostile operating-system processes. Finite checks do not establish an unbounded proof. No live sensor, public honeypot or global fleet map is implemented.

Native GCP boot, four offline verification workers and an authenticated read-only Cloud Run dashboard have historical execution receipts. Current availability and expiry require fresh checks; this README is not a live status monitor. Deployment, paid calls and new observation scopes use the [documented gates](docs/GATES.md), separate authorization and explicit budgets. Provider keys never belong in source, a Nix image or the public submission package.

## 🪪 Credits and provenance

Fleet Witness began on 8 November 2026 as an independent project initiated by Alejandro Castellanos. Alejandro created the repository, established its initial research direction and architecture, and developed the first implementation. He remains the repository owner and integration authority. Earlier conceptual research informed the initial design; the implementation in this repository is new work. No source from the earlier `swarms` planning repository was copied as implemented runtime code.

Ignatius Pio Binawan later joined as the project's second collaborator. He contributed to the institutional research formulation, bounded-verification and kernel study, historical swarm experiments, and original research manuscript. The manuscript retains its documented author order and affiliations; project membership does not retroactively attribute earlier work.

Alejandro led the baseline implementation, deployment workflow and controlled live-supervisor pilot. Pio's documented research contributions and Alejandro's engineering contributions developed alongside review, analysis, correction and publication work by both. These descriptions identify areas of contribution without implying that every idea, method or result originated exclusively with either contributor. The project-role descriptions are not additional academic titles or affiliations.

AI assistants supported research, architecture exploration, implementation, testing, review, analysis, editing and publication preparation. They are development tools, not project collaborators, experimental subjects or independent peer reviewers. The [AI assistance disclosure](docs/AI_ASSISTANCE.md) records their use and the publication-specific contribution statement.

Original code: [MIT License](LICENSE).

Preparing this repository and its submission package does not itself constitute an event submission, upload confirmation or acceptance.
