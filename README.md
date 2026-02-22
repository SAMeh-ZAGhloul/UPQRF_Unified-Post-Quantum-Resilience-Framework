# Unified Post-Quantum Resilience Framework (UPQRF)

## Executive Summary

The **Unified Post-Quantum Resilience Framework (UPQRF)** represents a shift from static, binary threat models toward a continuous, multi-factor architectural discipline. It is designed to move organizations beyond "quantum-aware" to "quantum-resilient" by synthesizing five foundational standards into a single operational lifecycle.

---

## Framework Overview and Strategic Foundation

The UPQRF synthesizes five foundational standards into a single operational lifecycle:

| Standard | Purpose |
|----------|---------|
| **PAREK** | Provides the overarching six-phase lifecycle and procedural skeleton |
| **NIST IR 8547** | Supplies the core regulatory guardrails and cryptographic standards |
| **QUASAR** | Serves as the blueprint for technical architecture and modular "crypto-agility" |
| **CARAF** | Introduces the economic and operational focus on the "cost-of-change" |
| **PQFIF** | Integrates the automated rigor required for high-stakes financial environments |

The primary goal of the UPQRF is to manage the transition to quantum-safe standards (PQC) through a structured, six-phase lifecycle that treats quantum risk as a systemic transformation rather than a siloed IT upgrade.

---

## Phase 1: Governance & Strategic Preparation

This phase establishes the leadership and policy foundation required for long-term cryptographic transition.

### Key Components:

1. **Ownership**: Appointment of a Post-Quantum Steering Committee is mandatory. This body must comprise stakeholders from:
   - Cybersecurity (CISO)
   - Legal (General Counsel)
   - Risk Management (CRO)

2. **Resource Planning**: Development of multi-year budgets specifically allocated for:
   - **Hardware Refreshes**: Upgrading High-Security Modules (HSMs) and Public Key Infrastructure (PKI) to support larger PQC key sizes
   - **Upskilling**: Training developers on PQC library integration (e.g., liboqs) and implementing crypto-agile coding patterns

3. **Policy Alignment**: Formalizing organizational standards to meet global mandates:
   - NSM-10 (US National Security)
   - DORA (EU Financial Resilience)
   - NIS2 (EU Infrastructure Security)

4. **Maturity Benchmarking**: Use of the **IBM Quantum-Safe Readiness Index (QSRI)** to establish a macro-level baseline:
   - **Discovery**: Current cryptographic visibility
   - **Observability**: Ability to monitor cryptographic usage in real-time
   - **Transformation**: The execution of the migration roadmap

---

## Phase 2: Comprehensive Visibility & Inventory

Effective risk management is impossible without a granular understanding of the existing cryptographic landscape. This phase focuses on mapping "crypto under the hood."

### Key Activities:

1. **Automated Discovery**: Utilization of specialized tools:
   - **CryptoScan**: Static analysis of source code and binaries
   - **TLS Analyzer**: Active network traffic analysis
   - Purpose: Identify vulnerable classical algorithms like RSA, ECC, and Diffie-Hellman (DH)

2. **Cryptographic Bill of Materials (CBOM)**: Generation of a machine-readable inventory tracking:
   - **Primitives**: The specific algorithms in use
   - **Key Lengths**: The bit-strength of the keys
   - **Library Dependencies**: Third-party libraries and supply-chain components

3. **Migration Readiness Score**: Using the CryptoScan tool to generate an instant percentage-based score (0–100%) quantifying how prepared a codebase is for transition

---

## Phase 3: Multi-Factor Risk Assessment (QARS)

The core of the UPQRF is the **Quantum-Adjusted Risk Score (QARS)**, a continuous numerical index ranging from **0.0 to 1.0**. A score of 1.0 represents a total breach of resilience (imminent risk), while 0.0 represents a fully migrated, quantum-safe state.

### The Temporal Foundation (Mosca's XYZ Theorem)

QARS is anchored in the mathematical inequality: **X + Y > Z**

- **X (Shelf-life)**: Duration for which data must remain confidential
- **Y (Migration time)**: Time required to transition the system to PQC
- **Z (Threat horizon)**: Estimated time until a Cryptographically Relevant Quantum Computer (CRQC) emerges

### QARS Variable Components:

| Variable | Description |
|----------|-------------|
| **Timeline Analysis (T)** | Derived from the Mosca inequality |
| **Sensitivity Risk (S)** | Assets weighted based on regulatory criticality (GDPR, HIPAA) and geopolitical value. Uses **Fuzzy Analytic Hierarchy Process (F-AHP)** for weighting |
| **Exposure Risk (E)** | Focuses on "operational harvestability" — data susceptible to **"Harvest Now, Decrypt Later" (HNDL)** attacks |

### Ancillary Risk Models

The **CARAF** framework is integrated to calculate the "cost-of-change," estimating the financial and operational burden of replacing primitives for specific asset classes.

---

## Phase 4: Technical Roadmap & Performance Optimization

This phase translates risk scores into an actionable architectural design, focusing on modularity and performance.

### Key Elements:

1. **Tiered Prioritization**: Assets grouped into three migration bands:
   - **High Risk**: Immediate Action
   - **Medium Risk**: BAU Updates
   - **Low Risk**: Routine Refresh

2. **Architectural Models (QUASAR/CARAF Synergy)**:
   - Implementation of the **QUASAR** readiness matrix to decouple cryptographic functions from applications
   - This architectural decoupling enables "crypto-agility"

3. **Hybrid Implementation**:
   - Utilizes **KEM (Key Encapsulation Mechanism)** hybrids
   - Primary implementation: Combining **RSA** with **ML-KEM (FIPS 203)** for key exchange

4. **Specialized Metrics (QERS)**: For IoT and IIoT environments:
   - **Quantum Encryption Resilience Score (QERS)** tracks four technical metrics:
     - Latency
     - Energy consumption
     - CPU load
     - Packet loss

---

## Phase 5: Execution Tracking & Validation

Transitioning to production requires validating that new PQC primitives do not degrade system integrity or performance.

### Key Activities:

1. **Controlled Pilots**: Trials in non-production environments to benchmark:
   - Impact of larger PQC keys
   - Impact of larger signatures on network packets
   - Computational overhead

2. **Performance Tuning**: Optimization for high-throughput environments:
   - Financial exchanges
   - 5G testbeds

3. **Interoperability Testing**: Validation that new primitives remain compatible with:
   - Legacy infrastructure
   - Critical cross-border transaction flows

---

## Phase 6: Continuous Governance & Evolution

Quantum resilience is a dynamic capability rather than a static destination.

### Key Components:

1. **Automation**: Deployment of **Quantigence**, a multi-agent AI framework that automates real-time risk calculations by monitoring external threat intelligence

2. **Lifecycle Management**:
   - **Dynamic CBOMs** are treated as living documents
   - Updated with every software release or certificate rotation
   - Tracks **"crypto-fragility"** — the dynamic state of an algorithm's susceptibility to new threats

3. **Reporting**: Generation of automated compliance reports for regulators (SEC, CISA) documenting the percentage of inventory successfully transitioned to NIST-approved standards

---

## Summary of Specialized Framework Metrics

| Framework/Metric Name | Primary Focus/Perspective | Key Differentiator |
|----------------------|---------------------------|-------------------|
| **CARAF** | Organizational and Technical Agility | Defines risk mathematically as a function of Timeline and Cost: $Risk = Timeline \times Cost$ |
| **SQOUT** | Threat-Centric Kill Chain | Uses a hierarchical taxonomy of attacks to map an adversary's progress through a sequential quantum kill chain |
| **FS-ISAC** | Financial Sector Alignment | Focuses specifically on cryptographic inventory and migration criticality within the global financial industry |
| **QERS** | IoT/IIoT Technical Performance | Integrates hardware-level performance metrics (latency, energy, CPU) into a normalized unified score |

---

## Sample UI

The framework includes a sample dashboard UI for visualizing quantum resilience metrics:

![UPQRF Dashboard](./upqrf_dashboard1.png)
![UPQRF Dashboard](./upqrf_dashboard2.png)
![UPQRF Dashboard](./upqrf_dashboard3.png)

---

## Additional Resources

- [Unified Post-Quantum Resilience Framework (UPQRF).docx](./Unified%20Post-Quantum%20Resilience%20Framework%20(UPQRF).docx)
- [Unified Post-Quantum Resilience Framework (UPQRF).pdf](./Unified%20Post-Quantum%20Resilience%20Framework%20(UPQRF).pdf)

---

## License

This framework is provided for educational and implementation purposes. Organizations should consult with quantum security experts and legal counsel before implementing any cryptographic transitions.

---

*Last Updated: February 2026*
