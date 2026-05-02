# Core Concepts & Glossary

> Back to [[M-COP WIKI]] | See also: [[Architecture]] | [[API-Reference]]

This page translates every domain-specific term in MCOP Framework 2.0 into plain English. The framework deliberately uses vivid ecological metaphors, cognitive-science coinages, and cryptography terms — all defined here.

> **Non-breaking posture:** where code aliases exist, both the original and the plain-English alias resolve to the same export.

---

## Framework & Branding

### MCOP
- **Canonical expansion (since 2026-04-26):** Meta-Cognitive Optimization Protocol
- **Plain English:** An AI cognitive optimization system
- **Historical variants:** "Multi-Cognitive Optimization Protocol", "Meta-Cognitive Operating Protocol" — same project, older names
- **Tags:** `prompt`, `sha256`, `virtual-memory`, `stigmergic-optimization`, `prompt-engineering`

### KullAILABS
- **Plain English:** The organization / author behind the MCOP Framework project

### Triad / Core Triad
- **Plain English:** The three main processing kernels of MCOP — NOVA-NEO Encoder, Stigmergy v5, and Holographic Etch — that always operate together in sequence

---

## The Three Kernels

### NOVA-NEO Encoder
- **TypeScript class:** `NovaNeoEncoder`
- **Plain-English alias:** `ContextTensorEncoder`
- **What it does:** Converts any text input into a fixed-size numerical vector (tensor) that is always identical for the same input, with a built-in clarity/uncertainty score (entropy estimate)
- **Key config:** `dimensions` (default: 64), `normalize` (default: true)
- **Why "NOVA-NEO":** NOVA = new/luminous; NEO = new/next-gen — evokes cutting-edge deterministic hashing

### Stigmergy v5
- **TypeScript class:** `StigmergyV5`
- **Plain-English alias:** `SharedTraceMemoryV5`
- **What it does:** A shared memory database that stores past (input, output) pairs as "pheromone traces" and retrieves the most similar past case using cosine similarity
- **Biological origin:** Stigmergy is the scientific term for indirect coordination through environmental modification (e.g. ants leaving pheromone trails for other ants to follow)
- **Key config:** `resonanceThreshold` (default: 0.4)

### Holographic Etch
- **TypeScript class:** `HolographicEtch`
- **Plain-English alias:** `ChangeAuditLogger`
- **What it does:** An append-only log that records every small confidence update as a "micro-etch" and exposes a replayable, cryptographically-verified audit trail
- **Why "Holographic":** Like a hologram, every etch record encodes information about the whole system state change
- **Key config:** `confidenceFloor` (default: 0)

---

## Memory & Trace Concepts

### Pheromone Trace
- **TypeScript type:** `PheromoneTrace`
- **Plain-English alias:** `MemoryTraceRecord`
- **What it is:** One stored record in the Stigmergy shared memory — links an input vector to an output (synthesis) vector, plus metadata and a cryptographic hash
- **Analogy:** A single ant's pheromone deposit that other ants can follow

### Cognitive Trace
- **What it is:** Another term for a pheromone trace; emphasizes the cognitive (AI reasoning) rather than biological angle

### Synthesis Vector
- **What it is:** The output vector stored in a pheromone trace — represents the system's "synthesized response" to a given context tensor

### Resonance / Resonance Score
- **What it is:** The cosine similarity score between a query context tensor and the stored pheromone traces; higher = more similar
- **Used in:** `stigmergy.getResonance(context)` returns the best-matching score
- **Threshold:** Only traces above `resonanceThreshold` are returned

### Context Tensor
- **What it is:** The numerical vector output of the NOVA-NEO Encoder — a fixed-dimension floating-point array representing the encoded input
- **Properties:** Deterministic (same input → same tensor), optionally L2-normalized

---

## Cryptography & Audit Concepts

### Merkle Chain / Merkle-proof Hash
- **What it is:** A cryptographic structure where each record includes a hash of itself and the previous record — making tampering detectable
- **Used in:** Both Stigmergy v5 (trace hashes) and Holographic Etch (etch record hashes)
- **Why it matters:** Enables tamper-evidence and distributed verification without a central authority

### Merkle Root
- **What it is:** The top-level hash of a Merkle chain, summarizing the entire lineage — included in every `ProvenanceMetadata` bundle

### ProvenanceMetadata
- **What it is:** The output bundle from any complete MCOP pipeline run, containing:
  - `merkleRoot` — chain integrity hash
  - `entropyScore` — encoder uncertainty estimate
  - `resonanceScore` — Stigmergy similarity score
  - `etchHash` — Holographic Etch record hash
  - `provenance` — full lineage (timestamps, component versions, input hash)

### Entropy / Entropy Score
- **What it is:** A measure of uncertainty or information content in the encoded input — higher entropy = less predictable/certain input
- **Produced by:** The NOVA-NEO Encoder alongside the context tensor

### Rank-1 Micro-etch
- **What it is:** A memory-efficient parameter update that modifies only the "rank-1" component of a confidence matrix — i.e. the smallest possible meaningful change
- **Why "micro-etch":** Like etching a tiny mark on a surface — small, precise, and permanent

### Confidence Delta
- **What it is:** The change in confidence score recorded by a Holographic Etch update — how much the system's certainty changed after processing a context

### Confidence Floor
- **Config key:** `confidenceFloor`
- **What it is:** The minimum allowed confidence delta — prevents negative or zero-confidence updates from being recorded

---

## Coordination & Agent Concepts

### Stigmergic Coordination
- **What it is:** A coordination mechanism where agents influence each other indirectly by modifying a shared environment (traces), rather than communicating directly
- **Analogy:** Ants don't talk to each other — they follow and add to pheromone trails
- **In MCOP:** AI agents share `PheromoneTrace` records in the Stigmergy v5 memory substrate

### Dialectical Synthesis Loop
- **What it is:** The human-in-the-loop cycle where the system's outputs are reviewed, audited, overridden, or replayed by a human operator — the framework is designed to embrace rather than resist this intervention

### Human-in-the-Loop
- **What it is:** The design principle that MCOP always exposes audit trails, override points, and replay capabilities for human operators to inspect and correct the system

---

## Adapter & Integration Concepts

### Universal Adapter Protocol (UAP)
- **Version:** v2.1
- **What it is:** An SDK-agnostic contract (`IMCOPAdapter`) that allows the MCOP core triad to be wired to any external platform without modifying core code
- **Supported platforms:** Magnific (image AI), Higgsfield (video AI), Utopai, generic REST/MCP/HTTP

### IMCOPAdapter
- **What it is:** The TypeScript interface that all adapter implementations must satisfy — requires `encoder`, `stigmergy`, and `holographicEtch` constructor fields

### MagnificMCOPAdapter
- **What it does:** Wraps the MCOP triad to drive Magnific's AI image upscaling/enhancement API

### HiggsfieldMCOPAdapter
- **What it does:** Wraps the MCOP triad to drive Higgsfield's AI cinematic video generation API

---

## Technical Terms (In-scope Definitions)

| Term | Plain English |
|------|---------------|
| Cosine similarity | A way to measure how similar two vectors are, regardless of their length; values range from -1 (opposite) to 1 (identical) |
| Merkle tree | A tree of cryptographic hashes where each node summarizes its children; changes anywhere are detectable from the root |
| Tensor | A multi-dimensional numerical array; in MCOP, context tensors are 1D arrays (vectors) of floats |
| SHA-256 | A cryptographic hash function producing a 256-bit digest; used for Merkle chain links in MCOP |
| L2 normalization | Scaling a vector so its length (Euclidean norm) equals 1; makes cosine similarity more meaningful |
| Rank-1 matrix | A matrix expressible as the outer product of two vectors; rank-1 updates are computationally cheap |
| ESM/CJS | JavaScript module formats: ECMAScript Modules and CommonJS; `packages/core` ships both |

---

*Source: [`PLAIN_ENGLISH_GLOSSARY.md`](https://github.com/Kuonirad/MCOP-Framework-2.0/blob/main/PLAIN_ENGLISH_GLOSSARY.md) in the repository. Goal: 100% term coverage.*