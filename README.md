# CITADEL

**Human oversight · AI control · Evidence-based verification**

CITADEL is a privately developed software system focused on structured AI-assisted workflows, human oversight and evidence-based evaluation of AI-generated work. Developed under the direction of Norina Blomenkamp, it implements a local, human-mediated workflow for preparing tasks, assessing returned results and making guarded acceptance decisions.

The project addresses a practical question relevant to AI Control: **how can substantial work be delegated to AI systems without treating their outputs as sufficient evidence of correctness or as authorisation to act?**

This repository documents selected engineering achievements, implemented control mechanisms and validation experience relevant to future AI Safety research.

## Implemented interface

<p align="center">
  <img src="assets/citadel-interface.png" width="900" alt="Historical German-language CITADEL workspace with a local mock-mode indicator, task preparation, guided workflows and five stages for prompt preparation, sending, response return, review and next step.">
</p>

*Historical screenshot of the implemented CITADEL interface, identified by the project owner. The German-language workspace displays the local mock-mode boundary and guided task workflow. It illustrates the interface, not a recorded validation run.*

The interface separates task preparation, manual handoff, returned responses, review and the next decision. Its displayed status explicitly identifies the local planning mode and the absence of live external calls and automatic execution.

## Control and verification mechanisms

| Mechanism | Implemented behaviour | Research relevance |
| --- | --- | --- |
| Human-mediated delegation | Local task and prompt preparation; explicit manual handoff and result return. | Human authority over execution |
| Quality Gate | Task-sensitive checks for expected evidence, including relevant test, build, scope and safety information. | Evidence requirements and detection of unsupported results |
| Result Guardian | Separate logic for acceptance-oriented outcomes, requests for evidence, corrective work, escalation and archival readiness. | Guarded acceptance and separation of duties |
| Restricted execution | Local policy denies live action, webhook use and automatic execution in the documented policy path. | Least privilege and authority boundaries |
| Workflow state and evidence | Local lifecycle records, archive/discard handling and controlled restoration of paused work. | Traceability and state integrity |
| Separate local verification | Bounded checks in a dedicated local verification worktree. | Evaluation separation and verification reliability |

### Evidence before acceptance

The **Quality Gate** and **Result Guardian** are distinct executable mechanisms, not just written policies. The Quality Gate assesses whether returned work satisfies task-relevant evidence and quality expectations. The Result Guardian evaluates what should happen next, including whether further evidence or a human decision is needed.

This distinction matters because a plausible AI response can still lack supporting tests, exceed the intended scope or leave a safety concern unresolved. The mechanisms provide structured local assessment; they do not establish the truth of arbitrary AI-generated statements or control the behaviour of external tools.

## Conceptual functional overview

```mermaid
flowchart TD
    H[Human task definition and constraints] --> P[Local task preparation]
    P -->|Explicit manual handoff| A[AI-assisted work]
    A -->|Manual result return| Q[Quality Gate: evidence and quality assessment]
    Q --> G[Result Guardian: guarded outcome]
    G --> D[Human-visible acceptance or escalation]
    D -->|Further work needed| P
    D -->|Record outcome| R[Traceable work records]
```

*Conceptual overview of the research-relevant workflow. It does not disclose the complete implementation architecture or imply autonomous external execution.*

**Technology stack:** React, TypeScript, Vite, and local TypeScript test harnesses for contracts, lifecycle behaviour, view models, response fixtures and browser-oriented scenarios.

## Selected validation evidence

| Historical validation exercise | Recorded result |
| --- | --- |
| Park/Resume state-contract harness | **8/8 cases passed; 0 blockers** |
| Run-workspace lifecycle harness | **13 cases; 0 blockers** |
| Simple workspace-view harness | **14 cases; 0 blockers** |
| Production build | **Successful** |
| Offline dependency/toolchain recovery | **Successful historical report** |

The July 2026 records include direct terminal output and saved reports from the separate local verification worktree. The state-contract checks exercised restoration of previous work state, exclusion of paused work from active focus, and refusal to resume terminal or malformed states.

A December 2026 inventory identified more than **100 harness source files** in the orchestration area. This is a source-file count, not a count of executed or passing tests. The historical validation results are reported separately because their coverage may overlap. A successful build establishes buildability in the recorded environment, not production deployment.

## Engineering case studies

### 1. Rejecting a tool integration with insufficient authority separation

A restricted verification relay was explored to allow a development agent to request a bounded set of local checks without general shell access.

During implementation, the intended permission boundary could not be established reliably. The approach was rejected rather than broadening permissions or treating nominal profile separation as sufficient isolation. It was not deployed as an operational relay.

**Research lesson:** least privilege depends on the actual enforcement of authority boundaries, not merely the declared role of an agent. Non-activation is a legitimate control outcome when a required boundary cannot be demonstrated.

### 2. Passing tests without sufficient acceptance evidence

The Park/Resume feature required both correct local state transitions and a working browser interaction. Eight state-contract cases passed, and separate lifecycle, workspace-view and build checks reported successful results.

The project did not treat these results as proof of the required browser interaction. The available browser smoke did not exercise the specific interaction path; final browser-level acceptance remained open in the recovered record.

**Research lesson:** evidence must match the behaviour being claimed. A successful evaluation can be technically valid within its scope while remaining insufficient for a broader acceptance decision.

### 3. Separating evidence assessment from acceptance decisions

CITADEL implemented the Quality Gate and Result Guardian as distinct local software mechanisms. Task-sensitive evidence checks can identify gaps; acceptance-oriented logic can then direct a result toward further evidence, corrective work, escalation or closure.

The implementation is supported by source and fixture-harness records. This is an implemented engineering mechanism, not a measured improvement in AI verification accuracy.

**Research lesson:** separating evidence assessment from acceptance creates a concrete design point for studying false acceptance, false rejection and correlated errors between generation and review.

## Project leadership

**Norina Blomenkamp — Project owner and technical project lead**

I conceived and directed CITADEL to address practical problems in AI-assisted work, including context loss, unsupported results and unclear responsibility for acceptance decisions. My responsibilities included defining requirements and safety boundaries, directing AI-assisted implementation, setting evidence expectations, evaluating proposed approaches and making consequential scope and acceptance decisions.

Examples documented in the project history include requiring explicit human handoff, restricting live execution, rejecting an insufficiently isolated verification integration and refusing to equate successful state-level checks with browser-level acceptance.

AI agents contributed substantially to implementation, testing, analysis and documentation. My contribution lies in the conception, technical direction, evaluation and oversight of that work; this is not a claim of sole manual authorship of the code.

## Relevance to AI Safety and AI Control research

CITADEL provides practical engineering experience with evidence-gated acceptance, restricted permissions, human authority, traceability and functionally separated review. These mechanisms motivate several concrete research questions:

- **Evidence requirements:** Do task-specific evidence checks reduce false acceptance of incorrect or unsupported AI-generated work, and at what cost in false rejection?
- **Review separation:** How do errors correlate across implementation agents, review agents and human reviewers under different oversight arrangements?
- **Authority boundaries:** Which combinations of restricted tools and explicit human decisions improve control without introducing unnecessary review burden?

These are prospective research questions, not completed empirical findings. The project does not establish robustness against strategically deceptive models. The historical verification was local and functionally separated, not independent external certification.

## Evidence and repository scope

The technical claims are based on private implementation records, historical test outputs, saved verification reports and documented engineering decisions. The underlying implementation and evidence artifacts are not publicly released, so the results cannot be independently reproduced from this repository alone.

This documentation-only repository does not release proprietary source code, internal prompts, detailed safety rules, private session records or sensitive configuration.
