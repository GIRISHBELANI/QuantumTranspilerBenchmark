# Blind Transpiler — Metric Discovery

## 1. Project Information

- Package: `blind-transpiler`
- Version: `1.0.0`
- Python module: `blind_transpiler`
- Main API: `BQC`
- Environment: `transpiler-blind`

## 2. Native Protocol-Specific Metrics

The blind transpiler exposes protocol-related metadata and key-size estimation.

| Metric | API / Field | Classification | Description |
|---|---|---|---|
| Key size estimate | `BQC.estimate_keysize()` | Native | Estimates the key size for the selected protocol and circuit. |
| Client gate count | `n_client_gates` | Native metadata | Number of client-side gates. |
| Server gate count | `n_server_gates` | Native metadata | Number of server-side gates. |
| Secure gate count | `n_secure_gates` | Native metadata | Number of secure gates. |
| Communication rounds | `n_communication_rounds` | Native metadata | Protocol communication-round count. |
| Bandwidth | `bandwidth` | Native metadata | Protocol bandwidth metric. |
| Qubit count | `n_qubits` | Native metadata | Qubit count reported by the protocol output. |
| Classical bit count | `n_cbits` | Native metadata | Classical-bit count reported by the protocol output. |

These are protocol-specific metrics. Client, server, and secure gate counts must not be interpreted as ordinary total gate counts or 1Q/2Q gate counts.

## 3. Reconstructed Circuit Metrics

The API `BQCInstruction.to_circuit()` reconstructs a Qiskit circuit.

The benchmarking framework can use this circuit to calculate common structural metrics.

| Metric | Qiskit API | Classification |
|---|---|---|
| Total operation count | `circuit.size()` | Qiskit-derived |
| Gate count by type | `circuit.count_ops()` | Qiskit-derived |
| Circuit depth | `circuit.depth()` | Qiskit-derived |
| Qubit count | `circuit.num_qubits` | Qiskit-derived |
| Classical bit count | `circuit.num_clbits` | Qiskit-derived |

These metrics are obtained from the reconstructed circuit, not from native blind-transpiler metric functions.

Additional metrics such as 1Q/2Q gate counts, SWAP count, T-count, T-depth, and Clifford count can be calculated externally where the reconstructed circuit representation supports a consistent definition.

## 4. Runtime Observations

For the tested two-qubit H + CX input circuit, the reconstructed outputs were:

| Protocol | Key size | Instructions | Qubits | Gates | Depth |
|---|---:|---:|---:|---:|---:|
| QHE | 6 | 14 | 3 | 10 | 7 |
| FDQC | 6 | 20 | 13 | 13 | 10 |
| SSDQC | 12 | 166 | 6 | 153 | 126 |
| UBQC | 2500 | 534 | 6 | 294 | 152 |

These are observations from the tested circuit and configuration, not fixed characteristics of the protocols.

## 5. Metric Classification Summary

| Metric | Classification |
|---|---|
| Key size estimate | Native |
| Client gate count | Native protocol metadata |
| Server gate count | Native protocol metadata |
| Secure gate count | Native protocol metadata |
| Communication rounds | Native protocol metadata |
| Bandwidth | Native protocol metadata |
| Qubit count | Native metadata / reconstructed circuit |
| Classical bit count | Native metadata / reconstructed circuit |
| Total operation count | Qiskit-derived |
| Gate count by type | Qiskit-derived |
| Circuit depth | Qiskit-derived |
| 1Q / 2Q gate counts | External calculation |
| SWAP count | External calculation |
| T-count | External calculation |
| T-depth | External calculation |
| Clifford count | External calculation |
| Estimated fidelity | No native API identified |

## 6. Benchmarking Recommendation

1. Preserve protocol-specific metadata separately from circuit metrics.
2. Use `BQCInstruction.to_circuit()` for common circuit-metric extraction.
3. Label reconstructed-circuit metrics as Qiskit-derived.
4. Do not treat protocol instruction count as ordinary circuit gate count.
5. Record protocol, key size, and configuration alongside benchmark results.
6. Do not compare protocol-specific metadata directly with structural metrics from other transpilers.

