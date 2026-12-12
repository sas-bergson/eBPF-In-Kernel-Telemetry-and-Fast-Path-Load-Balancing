# Capstone Track A — eBPF In-Kernel Telemetry and Fast-Path Load Balancing

**Course:** Operating Systems Concepts and Networking Management
**Track:** A (eBPF)
**Repository:** `ebpf-capstone` (one repository per student; separate from Track B)
**Release target:** `v1.0.0` public GitHub repository by end of Week 16
**Format:** Individual work, with peer review via pull requests
**Prior knowledge assumed:** none. Every technical term used in this document is defined in Section 2, and every definition points to the session where the course teaches it properly.

---

## 1. Purpose of This Document

This document is the **contract** for Track A of the capstone. It states what you will build, why each component matters to the course, how it will be evaluated, and how to release it on GitHub. Read it in full before Week 1's first exercise, and re-read it at every milestone.

Track B (SDN edge orchestration) is a **separate document and a separate repository**. You choose **exactly one track in Week 1** and stay on it for the whole term. Do not fork both repositories.

---

## 2. What the Title Means — Vocabulary First

The title of this capstone is four technical terms stacked together. Before reading anything else, you need to know what each one means. This section defines them in plain language, explains why each one matters to the project, and tells you which session will teach you to use it hands-on.

If you read only one section of this document in Week 1, read this one.

### 2.1 The project in one paragraph, without jargon

Every time you load a web page, packets arrive at a computer, and some program on that computer decides what to do with them. Normally that decision is made by ordinary software sitting on top of the operating system. To make that decision, the operating system has to hand each packet up to that software, wait for an answer, and hand the packet back down. That handoff is expensive, and at high traffic rates it becomes the bottleneck.

This project asks you to move the decision **inside** the operating system kernel itself — into a small, safe, sandboxed program that runs before the normal packet-processing machinery. That program will do two things: it will **keep count of the traffic it sees**, so you can measure what is actually happening, and it will **choose which of several servers each new connection should go to**, so that no single server is overwhelmed. Then you will measure whether doing it this way is actually faster than the standard approaches, and by how much.

The technology that lets you put a program inside the kernel safely is called **eBPF**. The counting is called **telemetry**. The server-selection is called **load balancing**. Doing the selection before the normal machinery is called the **fast path**. Those four terms are the title of this capstone. The rest of this document is about building them.

### 2.2 The four core terms

#### eBPF (extended Berkeley Packet Filter)

**What it is.** A small virtual machine built into the Linux kernel. You write a program in a restricted subset of C, compile it with `clang`, and ask the kernel to load it. Before the kernel will run it, a component called the **verifier** checks that the program cannot crash the kernel, cannot read or write memory it should not, and cannot loop forever. If the program passes, the kernel attaches it to a **hook** — a named point in the kernel where programs of that type are allowed to run — and the program executes every time that hook fires.

The program is **sandboxed**: it can only call a fixed set of **helper functions** that the kernel provides, and it can only touch memory the verifier has proven safe.

**Why it matters.** Historically, changing what the kernel does to a packet meant writing a kernel module, which runs with full privilege and can crash the whole machine. eBPF is the safe way to extend kernel behaviour without that risk. This is why the verifier exists and why the program cannot simply do whatever it wants.

**Where it appears in this project.** Everything under `bpf/` — the telemetry program and the load-balancer program are both eBPF programs.

**Taught in.** Session 5 (eBPF fundamentals) and Session 6 (XDP and TC).

#### In-kernel

**What it is.** Code that runs in kernel mode with kernel privilege, as opposed to user mode. Two consequences matter for this project:

1. **No syscall is needed to reach the data.** The program sees the packet where the packet already is. A user-space program would have to be woken, have the packet copied out of the kernel, make a decision, and have that decision copied back in. That round trip is what the fast path avoids.
2. **The program shares the kernel's failure domain.** A bug that crashes the kernel crashes the whole machine. This is precisely why the verifier exists: to make sure a program that runs in-kernel cannot do that.

**Where it appears in this project.** All of `bpf/` runs in-kernel. The collector under `src/collector/` runs in user space and reads data the kernel exposes.

**Taught in.** Session 1 (kernel vs user mode, syscall cost) and Session 5.

#### Telemetry

**What it is.** The automatic collection of measurements from a running system: how many bytes moved, how many packets arrived, from which address, in which direction, over what time window. Telemetry is **continuous** — it runs all the time, not when you attach a debugger — and it is designed to be **cheap** — it must not itself become the bottleneck.

Telemetry is not the same as **logging** (discrete events with context, usually for later reading) or **debugging** (inspecting a specific run interactively). Telemetry answers the question "what is the system doing right now" for every second it is running, without human intervention.

**In-kernel telemetry** means the measurement happens inside the kernel, at the point where the event occurs, rather than being reconstructed later by a user-space agent that polls counters or reads log files. The advantages are granularity (per packet, not per second), coverage (you see events that never reach user space), and lower overhead (no copy per event). The challenges are that eBPF programs have a small instruction budget, no floating point, and no direct way to talk to user space — so measured data must be written into a **BPF map** (see §2.3) and read out by a user-space process.

**Where it appears in this project.** Objective A1. The eBPF program under `bpf/telemetry.bpf.c` counts; the collector under `src/collector/` reads the counts and exposes them as Prometheus metrics or a gRPC stream.

**Taught in.** Session 5 (maps), Session 7 (telemetry and observability).

#### Load balancing

**What it is.** The practice of spreading incoming work across multiple servers so that no single server is overloaded and so that the service survives the failure of any one server. The component that makes the choice is the **load balancer**. The servers it chooses between are called **backends**.

A load balancer can work at **layer 4** — deciding using only IP addresses and port numbers, without looking inside the payload — or at **layer 7** — deciding using HTTP paths, headers, or cookies. This project is layer 4: you will distribute TCP or UDP flows, not HTTP requests.

**Where it appears in this project.** Objective A2. The XDP program under `bpf/xdp_lb.bpf.c` chooses a backend for each new flow.

**Taught in.** Session 1 (transport layer, ports) and Session 6 (XDP).

#### Fast path

**What it is.** The shortest possible route through a system for the common case. In a kernel network stack, the **fast path** is the code that runs on every packet with minimal branching and minimal work; the **slow path** is the code that runs only for exceptional cases — new connections, errors, unusual packet types, logging. Keeping the common case on the fast path is what allows a system to handle high traffic.

**Fast-path load balancing** means making the load-balancing decision *on the fast path* — before the packet is wrapped in the kernel's normal per-packet data structure, before the firewall layer, before the socket layer, before any copy to user space. If the decision can be made that early, it costs a fraction of what a user-space proxy costs, and the money you spend is CPU cycles rather than syscalls.

**Where it appears in this project.** Objective A2 (the XDP program is on the fast path) and Objective A3 (the evaluation measures how much faster it is than a slow-path baseline).

**Taught in.** Session 2 (the Linux network stack, where the fast and slow paths are) and Session 6 (XDP as the earliest hook).

### 2.3 Supporting terms

These terms appear throughout the document. They are defined here so that you never have to guess.

| Term                        | Plain definition                                                                                                                             | Taught in |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| **Kernel**                  | The core of the operating system; the code with the highest privilege that manages hardware and enforces isolation                           | Session 1 |
| **User space**              | The part of the system where ordinary programs run, with restricted privilege                                                                | Session 1 |
| **Syscall**                 | The instruction a user-space program executes to ask the kernel to do something on its behalf; each one costs roughly 100–300 ns             | Session 1 |
| **Packet**                  | A small chunk of data sent over a network; carries a header saying where it is going and a payload of actual data                            | Session 1 |
| **Header**                  | Metadata at the start of a packet: source address, destination address, ports, protocol, and so on                                           | Session 1 |
| **Interface**               | A named connection point between the kernel and a physical or virtual network — e.g. `eth0`, `lo`, or a `veth` pair                          | Session 1 |
| **XDP** (eXpress Data Path) | The earliest eBPF hook in the kernel; runs inside the network driver before the packet becomes a kernel object                               | Session 6 |
| **TC** (Traffic Control)    | A later eBPF hook; runs after XDP, with access to a richer representation of the packet                                                      | Session 6 |
| **Hook**                    | A named point in the kernel where eBPF programs of a given type are allowed to attach                                                        | Session 5 |
| **Verifier**                | The kernel component that proves an eBPF program is safe before it is allowed to load                                                        | Session 5 |
| **Helper function**         | A function the kernel exposes to eBPF programs; the only way an eBPF program may interact with the outside world                             | Session 5 |
| **BPF map**                 | A key/value data structure that lives in the kernel and can be read and written by both eBPF programs and user space                         | Session 5 |
| **Backend**                 | One of the servers to which the load balancer sends traffic                                                                                  | Session 6 |
| **Flow**                    | A sequence of packets that belong together, identified by their source and destination IP addresses and ports (often called the **5-tuple**) | Session 1 |
| **Flow affinity**           | The rule that all packets of a flow must go to the same backend — otherwise TCP breaks, because its packets would take different paths       | Session 6 |
| **Health check**            | The periodic test that decides whether a backend is still able to serve traffic                                                              | Session 8 |
| **Baseline**                | The existing, standard solution you compare your prototype against                                                                           | Session 9 |
| **Throughput**              | How much data or how many requests the system moves per second                                                                               | Session 9 |
| **Latency**                 | How long one request takes; **p99** means "99% of requests finish faster than this number"                                                   | Session 9 |
| **Packet loss**             | The fraction of packets that never reach their destination                                                                                   | Session 9 |
| **Network namespace**       | An isolated copy of the kernel's network state, used to build small test networks on one machine                                             | Session 3 |
| **veth pair**               | A virtual cable connecting two network namespaces                                                                                            | Session 3 |

### 2.4 How the terms fit together

A student who understands the vocabulary above should be able to read the following sentence and know exactly what it means:

> An **eBPF** program attached to the **XDP** hook makes a **fast-path load-balancing** decision by selecting a **backend** for each **flow** and writing the result to a **BPF map**, while a second **eBPF** program attached to **TC** performs **in-kernel telemetry** by counting bytes per **interface**, which a user-space collector reads from a **map** and exposes as **Prometheus** metrics for **latency** and **throughput** comparison against a **baseline**.

If any word in that sentence is still opaque, go back to §2.2 or §2.3 before continuing.

### 2.5 Reading guide

- Every time you meet a **bold** term in Sections 3–10, it is defined in §2.2 or §2.3.
- The **Taught in** column tells you which lecture session will make the term concrete. Section 2 gives you enough to read the contract; the session gives you enough to write the code.
- At the **defence** (Week 16), you will be asked to explain the four core terms in your own words, with a concrete example from your own repository. Preparing that explanation from Week 1 is easier than preparing it in Week 15.

### 2.6 Self-check: can you explain the project?

Answer these six questions in your notebook before Week 2. If you cannot answer one, re-read the relevant subsection.

1. In one sentence, what is eBPF, and why is it safer than a kernel module?
2. What is the difference between a program running "in-kernel" and a program running "in user space"? Name one advantage and one risk of each.
3. What is telemetry? Give one thing telemetry tells you that a debugger does not.
4. What is a load balancer? What is a backend?
5. What is the fast path, and why does moving a decision onto the fast path make it cheaper?
6. Put the four core terms together: describe, in two or three sentences and without using the word "eBPF", what this capstone asks you to build and measure.

If your answer to question 6 makes sense to a friend who has not taken the course, you are ready to start.

---

## 3. What You Are Building

You will build a working **eBPF-based telemetry and fast-path load-balancing prototype** on Linux, then evaluate it rigorously against a baseline. The prototype has two halves that share a common eBPF code base.

### 3.1 The telemetry half

A set of eBPF programs attached to kernel hooks that produce, at sub-millisecond resolution (i.e. faster than once per millisecond, finer than a monitoring tool could sample from user space):

- **Per-interface counters**: bytes and packets in each direction on a named interface.
- **Per-IP accounting**: bytes and packets grouped by source and destination IPv4 address, with optional `/24` aggregation (i.e. grouped by subnet rather than by individual host).
- **A live export path**: counters consumed by a user-space collector and exposed either as a Prometheus endpoint (`/metrics`) or as a gRPC stream.

The telemetry must remain accurate under concurrent traffic on multiple interfaces and must not measurably degrade throughput on the observed interface.

### 3.2 The fast-path load-balancing half

An **XDP** program attached to a network interface that:

- Parses the Ethernet, IP, and TCP or UDP headers of each incoming packet.
- Selects one backend from a set of at least **two** backends, using a documented flow-affinity strategy (for example, a consistent hash over the 5-tuple).
- Rewrites the destination fields (and, for return traffic, the source fields) as required, and forwards the packet using the XDP return code `XDP_TX` or `XDP_REDIRECT`.
- Consults a **health map** and removes a backend from selection when it is marked unhealthy; reinstates it when it recovers.

The load balancer must preserve flow affinity for TCP flows (every packet of one flow reaches the same backend) and must handle at least one backend failure during a live benchmark without dropping the flows that were not assigned to the failed backend.

### 3.3 The evaluation half

A reproducible benchmark that compares the prototype against at least one baseline:

- **Baseline options** (choose at least one): an `iptables` DNAT rule set, or a user-space proxy such as HAProxy or nginx in TCP mode.
- **Traffic profiles** (all three are required):
  - Small packets (~64 B payload), high packet rate.
  - Large packets (~1400 B payload), bandwidth-bound.
  - Mixed realistic profile (a documented distribution).
- **Metrics** (all are required):
  - Throughput (Gbps or requests per second).
  - Latency (p50, p95, p99).
  - CPU utilisation on the host (total and per core).
  - Packet loss at the backend.
  - Syscall count in the datapath (to show the boundary-crossing cost the fast path avoids).

Every number reported in the evaluation must be reproducible from a script committed to the repository, on a documented host configuration, with at least three runs per measurement and the raw data preserved under `results/`.

---

## 4. Why This Is a Capstone for This Course

The capstone exercises the whole course:

- **Operating systems**: you touch the kernel/user boundary through eBPF; you reason about the verifier as a protection mechanism; you work with BPF maps and per-CPU data structures; you measure the cost of the syscall boundary in the collector.
- **Networking management**: you classify traffic, make forwarding decisions in the data plane, expose telemetry in a standard format, and evaluate convergence and failure behaviour.
- **Distributed systems**: the prototype is itself a small distributed system — a kernel-side collection plane, a user-space export plane, and a set of backends.
- **Professional practice**: you release a public, documented, CI-green repository with architecture decision records (ADRs) for every non-trivial decision.

Each lecture session maps to a concrete need of this capstone:

| Session                              | What it gives you for this capstone                                |
| ------------------------------------ | ------------------------------------------------------------------ |
| 1. Foundations                       | OS roles, syscall cost, layers, headers, routing                   |
| 2. Linux network stack               | `sk_buff` lifecycle, Netfilter, qdisc, NAPI — where XDP and TC sit |
| 3. Isolation and namespaces          | veth pairs and network namespaces for reproducible tests           |
| 4. SDN and OpenFlow (shared lecture) | What a control plane is — the contrast with the kernel data plane  |
| 5. eBPF fundamentals                 | Verifier, program types, maps, helpers                             |
| 6. XDP and TC                        | Return codes, header parsing, hook performance                     |
| 7. Telemetry                         | Export formats, sampling vs event-driven collection                |
| 8. Feedback loops                    | Backend health, hysteresis, policy enforcement                     |
| 9. Reproducibility                   | Environment pinning, benchmark methodology, fork/PR workflow       |
| 10. Capstone integration             | Scoping, risk register, evaluation plan, peer critique             |

You cannot pass the Week 8 milestone without Sessions 2 and 5–6; you cannot pass the evaluation milestone without Sessions 7 and 9.

---

## 5. Objectives (What Must Be True at Release)

The repository is **not complete** until all three objectives are satisfied. Every term used here is defined in Section 2.

### Objective A1 — Telemetry

> Produce per-interface and per-IP byte and packet accounting at sub-millisecond resolution and export it through a stable interface.

**Acceptance criteria**

- At least one eBPF program counts bytes and packets per interface and per source/destination IPv4 address.
- Counters are read from user space by a collector that does not busy-loop the CPU.
- Counters are exposed through a documented interface — either a Prometheus `/metrics` endpoint or a gRPC stream.
- Accuracy is demonstrated: for a controlled 10-second flow of known size, reported bytes match expected bytes within 1%.
- A short README section explains how to run the collector and query the metrics.

### Objective A2 — Fast-path load balancing

> Distribute traffic across at least two backends using XDP, preserving flow affinity, with health-aware selection.

**Acceptance criteria**

- An XDP program parses the Ethernet, IPv4, and TCP or UDP headers without relying on a fixed packet offset. In plain terms: it locates the IP header by reading the Ethernet `EtherType` field, and it locates the transport header by reading the IP `protocol` field, rather than assuming headers always start at the same byte.
- The program selects a backend from a BPF map and forwards the packet via `XDP_TX` or `XDP_REDIRECT`.
- A documented flow-affinity strategy is implemented and described in an ADR.
- A health map is consulted on every selection: marking a backend unhealthy prevents new flows from being assigned to it, and in-flight flows assigned to it either fail over (if configured) or are dropped according to a documented policy.
- A test in `tests/` demonstrates the health transition and its observable effect.

### Objective A3 — Evaluation

> Compare the prototype rigorously against at least one baseline across three traffic profiles, with reproducible data.

**Acceptance criteria**

- A baseline is fully configured and measured: either `iptables` DNAT or a user-space proxy (HAProxy or nginx in TCP mode).
- Three traffic profiles are measured (small-packet, large-packet, mixed), with at least three runs each.
- Reported metrics: throughput, latency p50/p95/p99, CPU utilisation, packet loss, syscall count.
- Raw data is committed under `results/` in a documented format (CSV or JSON), alongside the scripts that produced it.
- An evaluation report (`docs/evaluation.md`) explains the methodology, presents the results, and states where the prototype is slower than the baseline and why.

All three objectives are **mandatory**. A repository that satisfies two of three is not a valid release.

---

## 6. Repository Structure

You will create the repository by cloning the **`ebpf-capstone` template**. The template already contains the structure below; do not rename or relocate directories.

```text
ebpf-capstone/
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md
│   ├── ISSUE_TEMPLATE/
│   └── workflows/
│       ├── lint.yml
│       ├── build.yml
│       └── test.yml
├── src/                  # user-space programs
│   ├── collector/        # telemetry collector
│   └── lb/               # load-balancer user-space control
├── bpf/                  # eBPF programs and headers
│   ├── telemetry.bpf.c
│   ├── xdp_lb.bpf.c
│   └── common.h          # shared map/struct definitions
├── tests/                # integration tests
│   ├── telemetry_accuracy.md
│   ├── lb_affinity.md
│   └── health_transition.md
├── infrastructure/       # environment pinning
│   ├── Dockerfile        # pinned toolchain image
│   ├── kernel.md         # supported kernel versions
│   └── run.sh            # one-shot environment setup
├── scripts/              # benchmarks and experiment harnesses
│   ├── bench_small.sh
│   ├── bench_large.sh
│   ├── bench_mixed.sh
│   └── collect_results.sh
├── results/              # raw benchmark data (committed)
│   ├── README.md         # format and provenance
│   └── <run-id>/
│       ├── config.json
│       ├── raw.csv
│       └── summary.json
└── docs/
    ├── architecture.md
    ├── evaluation.md
    ├── scaling-limits.md
    └── adr/
        ├── ADR-0001-map-design.md
        ├── ADR-0002-affinity-strategy.md
        ├── ADR-0003-health-model.md
        └── ADR-0004-hook-placement.md
```

The four ADRs listed are the **minimum**. Every non-trivial decision — including ones you later reversed — is recorded as a new ADR. An **ADR** (architecture decision record) is a short document that states a decision, the alternatives considered, and why the chosen option was chosen; Session 9 explains the format.

---

## 7. Definition of Done for a Pull Request

A pull request can be merged only when **all** of the following are true:

- [ ] The PR description states the **objective** it advances (A1, A2, or A3) and the **issue** it closes.
- [ ] The branch name follows the convention `<type>/ebpf/<slug>` — e.g. `feat/ebpf/xdp-backend-selection`, `fix/ebpf/map-key-endianness`, `docs/ebpf/adr-0002`.
- [ ] CI is green: lint, build, and tests all pass.
- [ ] Every new file or function has a short comment explaining **why**, not what.
- [ ] Every non-trivial design decision has a corresponding ADR, or the PR explains why no ADR is needed.
- [ ] If the PR changes behaviour, at least one test verifies the new behaviour.
- [ ] The PR has at least **one approving review** from a peer, and all comments are resolved.
- [ ] The author (not the reviewer) performs the squash-merge.

A PR that writes excellent code but skips the Definition of Done is not a completed contribution. This is enforced by branch protection on `main`.

---

## 8. Release Criteria — What "Released on GitHub" Means

Your repository is released when it has a `v1.0.0` tag, and **all six** of the following are true at the tagged commit:

1. **Tag with release notes.** `v1.0.0` exists, and the release notes list what the prototype does, what it does not do, and the environment it was verified on.
2. **README a stranger can follow.** From clone to running demo, no steps missing and no undocumented prerequisites. A peer who has never seen the repository can follow it.
3. **CONTRIBUTING and CODE_OF_CONDUCT.** Both present, and branch protection on `main` requires a PR and one approving review.
4. **CI green on `main`.** Lint, build, and tests run on every PR and pass on the tagged commit.
5. **ADR folder.** At least four ADRs (map design, affinity strategy, health model, hook placement), plus one ADR for every other major decision made during the term.
6. **Scaling limits.** `docs/scaling-limits.md` honestly states where the prototype breaks: the packet rate at which it becomes CPU-bound, the number of flows at which map pressure appears, kernel-version constraints, and single-host limitations.

A repository that is functional but fails any of the six is **not** a released repository for grading purposes.

---

## 9. Milestone Schedule

| Week   | Milestone                    | What Must Be in the Repository                                                                                                                                  | Objectives |
| ------ | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| **1**  | Track selection and first PR | Fork, branch `docs/ebpf/adr-0001-map-design`, first version of `docs/adr/ADR-0001-map-design.md`, README skeleton                                               | —          |
| **4**  | Foundation                   | Pinned environment (`infrastructure/`), telemetry eBPF program loading and counting on one interface, collector reading the map, Prometheus or gRPC endpoint up | A1         |
| **8**  | Core mechanism               | XDP program parsing headers and forwarding to two backends, health map functional, one integration test per behaviour                                           | A2         |
| **12** | Evaluation                   | Baseline configured, three traffic profiles measured, `results/` populated with raw data, first draft of `docs/evaluation.md`                                   | A3         |
| **15** | Scale and polish             | Multi-host or multi-interface benchmark, ADRs complete, `docs/scaling-limits.md` written, CI fully green                                                        | A1, A2, A3 |
| **16** | Release                      | `v1.0.0` tagged, release notes written, demo recorded, defence prepared                                                                                         | A1, A2, A3 |

A milestone that is delivered **late** but honest is worth more than a milestone delivered on time by removing the test. The schedule rewards scope discipline, not shortcuts.

---

## 10. Technical Guidance

### 10.1 Environment pinning (Week 4, not Week 15)

Pin the toolchain from day one. You need:

- A documented kernel version (recommend ≥ 5.15; ≥ 6.1 preferred for map types and verifier features).
- `clang` and `llvm` matching the kernel's expectations (typically `clang-14` or newer).
- `libbpf` and `bpftool` installed from the same pinned source.
- A `Dockerfile` or VM image in `infrastructure/` that reproduces this exactly.

The most common cause of "it worked yesterday" in eBPF projects is a toolchain mismatch. Pinning is not optional.

### 10.2 Hook placement

You will likely attach at least two hooks:

- **XDP** for the load balancer, because it runs before the rest of the kernel stack and is therefore the true fast path.
- **TC** or a **tracepoint** for the telemetry, depending on what you measure. XDP runs before the socket layer, so it sees some traffic but not all; TC sees packets later in their journey through the kernel.

Document the placement in **ADR-0004-hook-placement**. State why each program is on the hook you chose, and what alternative you rejected.

### 10.3 Map design

Document your map types in **ADR-0001-map-design**. A typical starting point:

| Map           | Type                                                      | Key             | Value                    | Why this type                       |
| ------------- | --------------------------------------------------------- | --------------- | ------------------------ | ----------------------------------- |
| Backend table | `BPF_MAP_TYPE_ARRAY`                                      | backend index   | backend descriptor       | fixed size, fastest lookup          |
| Flow affinity | `BPF_MAP_TYPE_HASH`                                       | 5-tuple         | backend index            | variable size, LRU needed           |
| Health state  | `BPF_MAP_TYPE_ARRAY`                                      | backend index   | healthy flag + timestamp | fixed size, updated from user space |
| Counters      | `BPF_MAP_TYPE_PERCPU_HASH` or `BPF_MAP_TYPE_PERCPU_ARRAY` | interface or IP | `{bytes, packets}`       | avoids cross-CPU contention         |

Every choice must appear in the ADR. Any map that you later changed must be recorded with the reason.

### 10.4 Flow affinity

Document your affinity strategy in **ADR-0002-affinity-strategy**. Hash the 5-tuple with a fixed seed and map the hash to a backend index. State how you handle:

- Backend removal (does the flow get remapped or dropped?).
- Backend reinstatement (does existing flow state get invalidated?).
- Hash collisions (how do you detect them, and how do you handle them?).

### 10.5 Health model

Document the health model in **ADR-0003-health-model**. State who updates the health map (user space or kernel), how often, and what the transition is:


```text
healthy → unhealthy (trigger: <specific condition>)
unhealthy → healthy (trigger: <specific condition>)
```

Explain why you chose those triggers, and what happens to flows in progress during a transition.

### 10.6 Benchmark methodology

The evaluation must be reproducible. Every measurement must be:

- **Pinned**: use `taskset` or `cpuset` to fix benchmark processes to known cores.
- **Warmed up**: discard the first run of every measurement.
- **Repeated**: at least three runs per data point.
- **Recorded**: raw data committed under `results/<run-id>/`, with a `config.json` that records kernel version, hardware, and toolchain versions.

Session 9 covers this in detail. The rule from that session applies here: a number you cannot reproduce is a number you do not have.

### 10.7 Safety

eBPF programs are verified before loading, but a mistake during development can still disrupt a host:

- **Test on a disposable VM, or in a network namespace with veth pairs**, never on your primary network interface while you are connected remotely.
- If a program drops all packets on your main interface, you may lose SSH access. Use a virtual interface for the XDP attach during development.
- Never load a program you have not read end to end. The verifier is a safety mechanism, not a correctness guarantee.

---

## 11. Branch Naming Convention

All branches follow the three-segment format:

```text
<type>/ebpf/<slug>
```


| Type    | Meaning                     | Example                             |
| ------- | --------------------------- | ----------------------------------- |
| `feat`  | New functionality           | `feat/ebpf/xdp-backend-selection`   |
| `fix`   | Bug fix                     | `fix/ebpf/map-key-endianness`       |
| `docs`  | Documentation only          | `docs/ebpf/adr-0004-hook-placement` |
| `test`  | Tests only                  | `test/ebpf/health-transition`       |
| `chore` | Tooling, CI, infrastructure | `chore/ebpf/pin-clang-version`      |
| `adr`   | An ADR on its own branch    | `adr/ebpf/map-design`               |

`main` is protected: no direct pushes, PR required, CI required, one approving review required.

---

## 12. Assessment

### 12.1 Weighting

| Component                                                     | Weight | Evidence                                                      |
| ------------------------------------------------------------- | ------ | ------------------------------------------------------------- |
| Lab contributions (merged PRs meeting the Definition of Done) | 25%    | PR history on GitHub                                          |
| Milestones A1, A2, A3                                         | 30%    | Demo at each milestone plus integration tests                 |
| Release quality                                               | 15%    | `v1.0.0` on GitHub with all six release criteria met          |
| Final defence                                                 | 30%    | Architecture walkthrough plus Q&A on the code, ADRs, and data |

### 12.2 Rubric (summarised)

| Criterion                                                                      | Weight | What distinguishes a high mark                                                                                                               |
| ------------------------------------------------------------------------------ | ------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| eBPF correctness and safety (verifier compliance, map handling, memory access) | 25%    | Programs parse headers robustly, maps are sized and typed for the workload, no verifier workarounds that hide bugs                           |
| Evaluation rigour                                                              | 25%    | Baseline is fair, profiles are documented, three runs per point, raw data present, methodology stated, honest about slowdowns                |
| System design and documentation                                                | 20%    | ADRs are specific rather than restating the code, architecture document explains every hook and map choice, scaling-limits section is honest |
| Reproducibility                                                                | 15%    | A stranger can build and run from the README and pinned Dockerfile without intervention                                                      |
| Engineering polish and stretch                                                 | 15%    | Bonus features, clean commit history, tests that test the behaviour they claim                                                               |

### 12.3 Stretch goals (optional, worth mentioning at the defence)

- IPv6 support in both telemetry and load balancer.
- TCP-aware state tracking in a BPF map (flow timeout and rebalancing).
- A Grafana dashboard consuming the exported metrics.
- Comparison of XDP-native vs XDP-generic vs TC hook placement.
- eBPF-based per-flow latency histograms.

Stretch goals **do not replace** any of the three objectives. They add marks; they do not substitute.

---

## 13. Toolchain Reference

| Tool                            | Purpose                           | Typical install                     |
| ------------------------------- | --------------------------------- | ----------------------------------- |
| `clang` / `llvm`                | Compile eBPF C                    | distro package or LLVM release      |
| `libbpf`                        | Load and interact with eBPF       | distro package or built from source |
| `bpftool`                       | Inspect programs, maps, BTF       | distro package                      |
| `bpftrace`                      | Ad-hoc tracing during development | distro package                      |
| `perf`                          | CPU and syscall profiling         | distro package                      |
| `ip` + network namespaces       | Isolated test topology            | built in                            |
| Mininet (optional)              | Larger topology for evaluation    | `apt install mininet`               |
| `iperf3`                        | Throughput benchmark              | distro package                      |
| `pktgen` (optional)             | High-rate packet generation       | kernel module                       |
| Prometheus + Grafana (optional) | Metrics visualisation             | Docker or distro package            |

Pin versions in `infrastructure/Dockerfile` or `infrastructure/kernel.md`. A version not pinned there is not a supported version.

---

## 14. Risks and Mitigations

| Risk                                                                | Mitigation                                                                                            |
| ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Toolchain mismatch between developers                               | Pin everything in `infrastructure/Dockerfile` from Week 1                                             |
| Verifier rejections on complex parsing                              | Build the parser incrementally; validate each version with `bpftool prog load` before adding features |
| XDP drops all packets during development and you lose SSH           | Attach XDP to a veth pair inside a network namespace, never to your primary interface                 |
| Benchmark noise on shared hardware                                  | Pin CPU affinity, discard the first run, run at least three times, document the hardware              |
| Flow affinity breaks during a live demonstration of backend removal | Design the health transition in Week 8, not Week 15                                                   |
| Complexity creep past three objectives                              | Stop adding features at Week 12; the release needs the evaluation, not more code                      |

---

## 15. Support and Peer Review

- **Weekly lab sessions**: bring your branch and one blocked question. Bring a notebook.
- **Peer review**: every PR requires one approving review. Reviewers check the Definition of Done, not just the code.
- **Office hours**: by appointment. Ask specific questions ("my XDP program returns `XDP_ABORTED` for packets from this interface") rather than general ones ("eBPF doesn't work").
- **Issues**: use the repository issue tracker with labels `A1`, `A2`, `A3`, `blocked`, `documentation`, `experiment`. An issue is a record, not a chat.

---

## 16. Submission

The submission is the repository's `v1.0.0` tag. There is no separate upload. The instructor will:

1. Clone the tagged commit.
2. Follow the README from a clean environment, using your `infrastructure/Dockerfile` if present.
3. Run the tests in CI, or reproduce them locally.
4. Run at least one benchmark from `scripts/` against the committed configuration.
5. Review the ADRs and the evaluation report.
6. Conduct the defence.

If any of steps 2–4 fails, the release is **not** accepted and you will be asked to re-tag after fixing. Plan Week 15 to include a full dry run of this procedure.

---

## 17. Indicative References

Beginner-friendly first, technical second.

- **Linux kernel eBPF documentation** — `Documentation/bpf/` in the kernel source tree. Start with `README.rst`.
- **`bpf(2)` and `bpf-helpers(7)` man pages** — the reference for every helper function and map type.
- **`libbpf` repository examples** — skeleton generation, map loading, ring-buffer consumption.
- **BPF verifier design notes** — kernel source under `kernel/bpf/verifier.c`, and the surrounding documentation.
- **XDP documentation** — `Documentation/networking/filter.rst` and the XDP section of `Documentation/networking/`.
- **Katran (Meta/Facebook)** — production XDP load balancing; read the design overview before the code.
- **Cilium datapath documentation** — map and hook design patterns from a large production deployment.
- Papers cited in the bibliography for Sessions 5–7.

The list is **indicative**, not exhaustive. If you find a source that resolves a design question, cite it in the relevant ADR.

---

## 18. Final Checklist Before Tagging `v1.0.0`

Copy this into your final PR description and tick every item.

- [ ] `README.md` walks a stranger from clone to running demo, with no undocumented prerequisites.
- [ ] `CONTRIBUTING.md` states the branch convention, the Definition of Done, and the peer-review rule.
- [ ] `CODE_OF_CONDUCT.md` is present and mentions AI disclosure.
- [ ] `main` is protected; the last commit on `main` is the tagged commit.
- [ ] CI is green on `main`: lint, build, tests.
- [ ] `v1.0.0` tag exists with release notes.
- [ ] At least four ADRs in `docs/adr/`, covering map design, affinity, health, and hook placement.
- [ ] `docs/architecture.md` explains the overall design and links to the ADRs.
- [ ] `docs/evaluation.md` reports the three traffic profiles against the baseline, with methodology.
- [ ] `docs/scaling-limits.md` honestly states where the system breaks.
- [ ] `results/` contains raw data from at least the final benchmark run, with `config.json` recording the environment.
- [ ] `infrastructure/` pins the environment; building from it reproduces the tests.
- [ ] Every merged PR satisfies the Definition of Done in the PR template.
- [ ] The repository is **public** and the `v1.0.0` release is visible on GitHub.
- [ ] You can explain the four core terms (eBPF, in-kernel telemetry, fast-path load balancing, flow affinity) in your own words, using examples from your own repository.

An item that is missing is an item that will lose marks. The checklist is not aspirational.

---

## 19. A Note on Honesty

The evaluation report is the most important document in this repository. It is where you state **what your prototype does not do**, **where it is slower than the baseline**, and **what you would change if you had another term**. A report that claims everything works and nothing is slow will lose marks. A report that honestly explains why the fast path beats the baseline on small packets but loses on large packets, with data, will earn them.

The same applies to `docs/scaling-limits.md`. A prototype that admits "above 2 Mpps the per-CPU map is the bottleneck; here is the measurement" is worth more than a prototype that says "it scales".

This is the difference between a course deliverable and an engineer's artefact. The rubric rewards the latter.

---
