# BQSKit — Metric Discovery

## 1. Project Information

- Package: `bqskit`
- Version: `0.3.0`
- Python version: `3.12.15`
- Main class: `bqskit.Circuit`
- Source: `bqskit/ir/circuit.py`

## 2. Native Circuit Metrics

The following properties and methods were verified from the BQSKit Circuit implementation.

| Metric | API | Classification | Description |
|---|---|---|---|
| Total operation count | `circuit.num_operations` | Native | Total operations stored in the circuit's gate information. |
| Circuit depth | `circuit.depth` | Native | Critical-path length calculated from operation dependencies. |
| Qubit count | `circuit.num_qudits` | Native | Number of qudits. For qubit circuits, this is the qubit count. |
| Cycle count | `circuit.num_cycles` | Native | Number of cycles in the internal circuit representation. |
| Gate set | `circuit.gate_set` | Native | Set of distinct gates present in the circuit. |
| Gate-specific count | `circuit.count(gate)` | Native | Counts occurrences of a specified gate. |
| Active qudits | `circuit.active_qudits` | Native | Qudits involved in at least one operation. |
| Parallelism | `circuit.parallelism` | Native | Weighted operation count divided by circuit depth. |

## 3. Gate Statistics

BQSKit provides:

- `circuit.gate_set`
- `circuit.count(gate)`
- `gate.num_qudits`

These APIs can be combined to obtain gate statistics.

For example, iterate through the gate set and use `circuit.count(gate)` to obtain the count for each distinct gate.

Gate arity can be obtained through `gate.num_qudits`:

- 1-qudit gates: single-qubit gates for qubit circuits.
- 2-qudit gates: two-qubit gates for qubit circuits.
- Higher arities: multi-qubit gates.

This provides a way to derive gate-type, 1Q, and 2Q statistics from BQSKit's native circuit representation.

## 4. Circuit Depth and Cycles

### Circuit depth

API: `circuit.depth`

BQSKit defines depth as the length of the critical path in the circuit.

Its implementation tracks the depth of each qudit and updates the depth according to the operations acting on those qudits.

### Cycle count

API: `circuit.num_cycles`

This returns the number of cycles in BQSKit's internal circuit representation.

**Important:** Cycle count and circuit depth are different properties and should be recorded separately.

## 5. Measurement and Classical-Bit Support

The inspected BQSKit 0.3.0 QASM2 parser contains a measurement visitor that logs:

`Ignoring unsupported qasm feature: measure.`

Consequently:

- Measurement instructions are ignored by this QASM2 import path.
- Measurement count cannot reliably be extracted after such instructions have been discarded.
- No classical-bit or classical-register representation was identified in the inspected Circuit API.

Classification:

| Metric | Finding |
|---|---|
| Measurement count | Not supported in the inspected circuit representation / QASM2 import path |
| Classical-bit count | No API identified |
| Measurement preservation during QASM2 import | Unsupported; measurement is ignored |

Do not report ignored measurements as zero measurements. The original input may contain measurement instructions that are discarded during parsing.

## 6. Other Common Metrics

| Metric | Availability | Method |
|---|---|---|
| Total operation count | Native | `circuit.num_operations` |
| Gate count by type | Native | `circuit.count(gate)` |
| 1-qubit gate count | Native-derived | Count gates with `gate.num_qudits == 1` |
| 2-qubit gate count | Native-derived | Count gates with `gate.num_qudits == 2` |
| Circuit depth | Native | `circuit.depth` |
| Qubit count | Native | `circuit.num_qudits` |
| Classical-bit count | Not identified | No API identified |
| Measurement count | Not supported in inspected representation | QASM2 parser ignores measurement |
| SWAP count | Native-derived | Count the SWAP gate using `circuit.count(gate)` |
| T-count | External calculation | Count T/Tdg gates if present |
| T-depth | External calculation | Calculate from the operation dependency structure |
| Clifford count | External calculation | Classify operations using a consistent Clifford definition |
| Estimated fidelity | No native API identified | Framework would need an independent model and calibration |

BQSKit does not expose a QuTub-style fault-tolerant resource estimation API in the inspected Circuit interface.

## 7. Additional BQSKit Metrics

### Parallelism

API: `circuit.parallelism`

BQSKit calculates:

`weighted_num_operations / circuit.depth`

The weighted operation count uses the number of qudits acted on by each gate multiplied by its occurrence count.

This is a BQSKit-specific metric and should be kept separate from ordinary gate count and depth.

### Active qudits

API: `circuit.active_qudits`

Returns the indices of qudits involved in at least one operation.

## 8. Metric Classification Summary

| Metric | Classification |
|---|---|
| Total operation count | Native API |
| Gate count by type | Native API |
| 1Q / 2Q gate counts | Native-derived |
| Circuit depth | Native API |
| Qubit count | Native API |
| Cycle count | Native API |
| Gate set | Native API |
| Active qudits | Native API |
| Parallelism | Native API |
| Measurement count | Not supported in inspected representation |
| Classical-bit count | No API identified |
| SWAP count | Native-derived |
| T-count | External calculation |
| T-depth | External calculation |
| Clifford count | External calculation |
| Estimated fidelity | No native API identified |

## 9. Benchmarking Recommendations

1. Use `num_operations` for total operation count.
2. Use `depth` for circuit depth.
3. Record `num_cycles` separately from depth.
4. Use `gate_set` and `count(gate)` for gate statistics.
5. Use `gate.num_qudits` to classify gate arity.
6. Record parallelism as a BQSKit-specific metric.
7. Check whether input measurements are discarded during QASM2 import.
8. Do not compare measurement metrics if the input measurements were not preserved.
9. Preserve native metrics separately from framework-calculated metrics.

