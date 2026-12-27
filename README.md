# Reproducible FPGA Fault Injection Framework

> **All published results are simulated data.** No FPGA was tested. The figures are not safety evidence, and no ISO 26262, DO-254 or IEC 61508 compliance is claimed.

Results page: https://geometricfoundation.github.io/fpga-fi-dashboard/

The framework asks one question: when bits flip in an interrupt controller, how often does it fail without anyone noticing? Version 3 replaces the preset detection rates of earlier versions with outcomes computed by a bit-accurate simulator.

## Results

Share of silent failures, exhaustive campaigns, seed 42, 256 cycles:

| Protection | Storage bits | One bit flipped | Two adjacent bits flipped |
|---|---|---|---|
| None | 51 | 48.70% | 57.18% |
| Parity per register | 63 | 0% | 32.49% |
| TMR | 153 | 0% | 0% |
| Lockstep | 102 | 0% | 0% |

These rates hold for this model, this workload and register faults only. Configuration memory upsets are not modelled.

## The three repositories

- [fpga-fi-docker](https://github.com/GeometricFoundation/fpga-fi-docker): simulator, Verilog version, tests and receipts
- [fpga-fi-correlation](https://github.com/GeometricFoundation/fpga-fi-correlation): compares injection results with beam test data
- this one: results page, [specification](Specification.md) of the Execution Admissibility Boundary, an [example receipt](docs/evidence.example.json) and the [full results](docs/summary.json)

## Next steps

Not done yet: injection on a real FPGA, configuration memory faults, an open-source PLIC as target instead of the model written for this project.

## Related work

- [Open-source fault injection for Xilinx 7-series and UltraScale+ (DATE 2023)](https://past.date-conference.com/proceedings-archive/2023/DATA/793.pdf)
- [FIJI, netlist-based fault injection](https://link.springer.com/10.1186/s13639-019-0088-7)
- [DA-FIS (PeerJ, 2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12453707)
- [TMR RISC-V processors on FPGA](https://par.nsf.gov/servlets/purl/10442786)

Contact: Massimo Medesani, Geometric Foundation
