# Execution Admissibility Boundary (EAB): specification v3

> **All published results are simulated data.** No FPGA was tested. The figures are not safety evidence, and no ISO 26262, DO-254 or IEC 61508 compliance is claimed.

## 1. Purpose

A fault injection result is useful to a reviewer only if they can tell which design, configuration and tool version produced it, and can obtain it again. The EAB is a set of checks a result must pass before it is accepted for review.

| Term | Question it answers |
|---|---|
| Reproducibility | Does running the campaign again give the same result? |
| Admissibility | Does this result belong to these exact sources and this configuration, unchanged since? |

Neither term says that the model is correct, that the fault model is realistic, or that a safety goal is met.

## 2. Acceptance checks

| # | Check | Status in v3 |
|---|---|---|
| 1 | SHA-256 of the simulator sources is recorded | implemented |
| 2 | Configuration, seed and workload digest are recorded | implemented |
| 3 | Running the campaign again gives an identical result | implemented (`verify`) |
| 4 | The receipt matches the result | implemented (`verify`) |
| 5 | The receipt is signed with a known key | implemented, optional |
| 6 | Bitstream and vendor tool digests are recorded | not implemented: no bitstream is produced |
| 7 | The campaign ran on an identified device | not implemented: no hardware is used |

## 3. Receipt format

An [in-toto Statement v1](https://github.com/in-toto/attestation) with the `https://in-toto.io/attestation/test-result/v0.1` predicate. Subjects are the simulator sources; the configuration entries are digests of the campaign configuration and result. A signed receipt is wrapped in a DSSE envelope with an Ed25519 signature. A signature shows who holds the key, not that the content is right. See [docs/evidence.example.json](docs/evidence.example.json) for an unsigned receipt.

## 4. Fault campaign

- **Target:** the registers of a PLIC-style interrupt controller with 8 sources and 1 target. Priority, enable, threshold and claim/complete behaviour follow the [RISC-V PLIC specification](https://docs.riscv.org/reference/plic/plic-op-parms.html); the register interface is simplified and it is not a compliant PLIC.
- **Fault models:** one flipped bit (`sbu`), or two adjacent flipped bits (`mbu2`), at a clock edge.
- **Fault space:** every bit in every cycle after the 10 configuration cycles. Campaigns are exhaustive or use a seeded sample without replacement.
- **Reference:** a fault-free run with the same inputs.

| Outcome | Meaning |
|---|---|
| Masked | outputs correct, no alarm, state recovered |
| Latent | outputs correct, no alarm, state still wrong at the end |
| Detected, no failure | alarm, outputs correct |
| Detected failure | alarm no later than the first wrong output |
| Silent failure | wrong output with no earlier or simultaneous alarm |

## 5. Statistics and verdict

Sampled campaigns report a Wilson interval with finite population correction. The sample size follows [Leveugle et al. (DATE 2009)](https://monkemanx.github.io/paper-summary/statistical_fault_injection_quantify_confidence/). The verdict is `PASSED` when the upper limit of the silent failure interval is at or below the configured threshold (1% by default). The threshold is an example, not a value from a standard.

## 6. Model and RTL agreement

The controller exists twice: in Python and in Verilog. The same faults are run on both and every outcome must match. Agreement shows that the two descriptions behave alike for those faults; a mistake present in both would not be found.

## 7. Relation to standards

ISO 26262:2018, DO-254 and IEC 61508 are context for the method. This project has not been assessed against any of them. A third edition of ISO 26262 is [in preparation](https://www.ul.com/sis/blog/what-to-expect-with-version-3-of-iso-26262).
