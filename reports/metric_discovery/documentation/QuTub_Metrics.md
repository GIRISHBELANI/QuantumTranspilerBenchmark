# QuTub Transpiler — Metric Discovery

## 1. Project Information

- Project: QuTub Transpiler
- Repository: `QuTub-Transpiler/QuTub-Transpiler`
- Rust crate: `sirraya-qutub-transpiler`
- Crate version: `0.1.1`
- Dependency: `sirraya-qutub 0.1.13`

## 2. Native Metrics

These metrics are exposed by QuTub's own APIs.

| Metric | API / Field | Source | Description |
|---|---|---|---|
| Gate count by type | `Circuit::gate_counts()` | `src/ir.rs` | Returns a map of gate names to their counts in the source-level circuit. |
| Single-qubit gate count | `NativeCircuit::gate_counts()` | `src/native.rs` | Returns the single-qubit unitary gate count. |
| Two-qubit gate count | `NativeCircuit::gate_counts()` | `src/native.rs` | Returns the two-qubit unitary gate count. |
| Backend single-qubit gate count | `BackendCircuit::gate_counts()` | `src/backend.rs` | Counts single-qubit gates after backend lowering. |
| Backend two-qubit gate count | `BackendCircuit::gate_counts()` | `src/backend.rs` | Counts two-qubit gates after backend lowering. |

### Counting notes

- The native and backend gate-count APIs exclude measurements.
- The native gate counter treats `Rz` and `Ry` as single-qubit gates and `Rzz` as a two-qubit gate.
- The backend gate counter recognizes `Rz` and `Rot` as single-qubit gates, and `Cx`, `Cz`, and `Rzz` as two-qubit gates.
- Conditional operations are recursively handled by the relevant counting methods.
- Source-level gate counts and post-lowering gate counts represent different circuit stages. They should not be treated as interchangeable.

## 3. Fault-Tolerant Resource Estimates

QuTub provides resource estimation through:

- `estimate_circuit_resources(circuit)`
- `estimate_circuit_resources_with_epsilon(circuit, epsilon)`

The returned `ResourceBudget` contains:

| Metric | Field | Description |
|---|---|---|
| T-count | `t_count` | Estimated T-gate cost, including costs associated with rotation synthesis. |
| T-depth | `t_depth` | Conservative upper-bound estimate of sequential T-consuming layers. |
| Clifford count | `clifford_count` | Estimated count of Clifford operations and free Clifford components. |
| Measurement count | `measurement_count` | Number of measurements counted by the resource estimator. |
| Exact rotation count | `exact_rotation_count` | Number of rotations retained as exact rotations. |
| Approximated rotations | `approximated_rotations` | Number of rotations approximated during resource estimation. |

### Important interpretation

- The resource estimator performs decomposition and optimization before estimating resources.
- T-count is a fault-tolerant resource estimate, not necessarily the literal number of T gates in the original circuit.
- T-depth is a conservative estimate. It must not be reported as ordinary circuit depth.
- The default rotation-synthesis precision is `1e-10`.
- These metrics are QuTub-specific resource estimates. Their definitions and assumptions must be checked before comparing them with similarly named metrics from another transpiler.

## 4. Routing Metrics

API:

`restoration_swap_count(routed) -> (usize, usize)`

Source: `src/route.rs`

The function returns two values:

1. Routing SWAP count.
2. Restoration SWAP count.

Restoration SWAPs are inserted after the last real gate to restore the original qubit mapping.

This is a routing-specific metric. Do not assume that QuTub exposes a separate public `routing_swap_count()` function.

## 5. Estimated Fidelity

APIs:

- `estimate_circuit_fidelity(...)`
- `estimate_backend_circuit_fidelity(...)`

Source: `src/fidelity.rs`

The estimate uses single-qubit and two-qubit error probabilities from a supplied calibration.

Conceptually:

`(1 - single_qubit_error_probability)^single_count`
`* (1 - two_qubit_error_probability)^two_count`

Interpretation:

- This is a model-based estimated circuit survival probability.
- It is not experimentally measured fidelity.
- The result depends on the calibration data supplied.
- Measurement operations do not affect this estimate.

## 6. Common Metrics to Calculate Externally

The following metrics should be calculated by the benchmarking framework from the transpiled output, using consistent definitions across transpilers.

| Metric | Method |
|---|---|
| Total operation count | Count all operations in the transpiled output. |
| Circuit depth | Calculate circuit depth using a consistent dependency-layering algorithm. |
| Total SWAP count | Count SWAP operations in the transpiled output. |
| Qubit count | Read the output circuit's number of qubits. |
| Classical bit count | Read the output circuit's number of classical bits. |
| Measurement count | Count measurement operations in the output circuit. |

### Circuit depth finding

The source search identified `t_depth` in `src/resource_estimate.rs`, but did not identify a public ordinary circuit-depth API in `src/*.rs`.

Therefore:

- Use QuTub's `t_depth` only as a fault-tolerant resource estimate.
- Calculate ordinary circuit depth externally from the transpiled output.
- Do not use T-depth as a substitute for circuit depth.

## 7. Metric Classification Summary

| Metric | Classification |
|---|---|
| Gate count by type | Native API |
| Native 1Q / 2Q counts | Native API |
| Backend 1Q / 2Q counts | Native API |
| T-count | Native resource estimate |
| T-depth | Native resource estimate |
| Clifford count | Native resource estimate |
| Measurement count in resource budget | Native resource estimate |
| Exact rotation count | Native resource estimate |
| Approximated rotations | Native resource estimate |
| Routing SWAP count | Native routing API |
| Restoration SWAP count | Native routing API |
| Estimated fidelity | Native calibration-based estimate |
| Total operation count | External calculation |
| Ordinary circuit depth | External calculation |
| Total SWAP count | External calculation |

## 8. Benchmarking Recommendation

For fair cross-transpiler benchmarking:

1. Preserve QuTub's native metrics as additional tool-specific results.
2. Calculate common circuit metrics independently from the transpiled output.
3. Record whether a metric is native, externally calculated, or estimated.
4. Record the circuit stage at which each metric was obtained.
5. Do not compare metrics with different definitions without documenting the difference.

