# Cirq Metrics Discovery

## 1. Environment

| Property | Value |
|---|---|
| Framework | Cirq |
| Version | 1.7.0 |
| Python | 3.11 |
| Environment | `transpiler-cirq` |

## 2. Native Circuit APIs

| Metric | API | Description |
|---|---|---|
| Circuit depth | `len(circuit)` | Number of moments in the circuit |
| Moments | `circuit.moments` | Circuit moments |
| Qubit count | `len(circuit.all_qubits())` | Number of distinct qubits used |
| Operations | `circuit.all_operations()` | Iterator over all circuit operations |
| Measurement presence | `circuit.has_measurements()` | Checks whether measurements exist |
| Measurement keys | `circuit.all_measurement_key_names()` | Returns distinct measurement key names |
| Gate-type search | `circuit.findall_operations_with_gate_type(gate_type)` | Finds operations belonging to a specified gate class |
| Operation qubit count | `cirq.num_qubits(operation)` | Number of qubits acted on by an operation |

## 3. Metrics Derived from Native APIs

| Metric | Extraction method | Classification |
|---|---|---|
| Total operation count | `len(list(circuit.all_operations()))` | Derived |
| 1-qubit operation count | Count non-measurement operations for which `cirq.num_qubits(op) == 1` | Derived |
| 2-qubit operation count | Count non-measurement operations for which `cirq.num_qubits(op) == 2` | Derived |
| Multi-qubit operation count | Count non-measurement operations for which `cirq.num_qubits(op) > 2` | Derived |
| Gate-type counts | Count `type(op.gate).__name__` over operations | Derived |
| Measurement operation count | Count operations for which `cirq.is_measurement(op)` is true | Derived |
| Measured qubit count | Sum `cirq.num_qubits(op)` for measurement operations | Derived |
| SWAP count | Count operations equal to `cirq.SWAP` on their target qubits | Derived |
| T-count | Count exact T and T-dagger operations | Derived |
| Clifford operation count | Count unitary operations for which `cirq.has_stabilizer_effect(op)` is true | Derived |
| Reset count | Count operations whose gate is an instance of `cirq.ResetChannel` | Derived |

## 4. Important Metric Definitions and Caveats

### Circuit depth

`len(circuit)` returns the number of moments. It is the moment-based circuit depth, not a separately computed critical-path metric.

### Operation counts

`circuit.all_operations()` includes measurement and reset operations. For consistent gate-count comparisons, report measurement and reset counts separately and exclude them from ordinary 1Q/2Q/multi-qubit gate counts.

### Gate-type counts

Cirq uses parameterized gate classes. Examples observed:

- H: `HPowGate`
- CNOT: `CXPowGate`
- T, T-dagger, S, Z: `ZPowGate`
- SWAP: `SwapPowGate`
- Measurement: `MeasurementGate`
- Reset: `ResetChannel`

Consequently, gate class names alone cannot distinguish T, T-dagger, S, and Z.

### T-count

The test confirmed:

- `cirq.T(q)` compares equal to the T operation.
- `(cirq.T**-1)(q)` compares equal to the T-dagger operation.
- An arbitrary Rz rotation with the same exponent as T does not compare equal to T.

Count exact T and T-dagger operations separately or report their sum as T-count. Do not classify arbitrary rotations as T gates merely from their exponent.

### Clifford count

`cirq.has_stabilizer_effect(op)` identifies operations with stabilizer effect. However, reset channels also return true.

For a unitary Clifford operation count, apply both conditions:

- `cirq.has_unitary(op)`
- `cirq.has_stabilizer_effect(op)`

This is an operation count based on Cirq's stabilizer-effect classification, not a decomposition into a canonical elementary Clifford gate set.

### Measurements and classical bits

Cirq provides measurement operations and measurement keys. The number of measurement keys is not necessarily the number of classical bits.

For cross-framework comparison, report:
- Measurement operation count
- Number of measured qubits
- Number of distinct measurement keys

Do not claim a native classical-bit count based only on measurement keys.

### Reset

Cirq 1.7.0 does not expose `cirq.is_reset()` in the inspected API. Reset operations can be identified using:

`isinstance(op.gate, cirq.ResetChannel)`

Reset is non-unitary and should not be included in the unitary Clifford count.

## 5. Test Circuit Verification

Test circuit:

- H(q0)
- CNOT(q0, q1)
- T(q1)
- SWAP(q0, q1)
- Measurement(q0, q1)

Observed results:

| Metric | Result |
|---|---:|
| Circuit depth (moments) | 5 |
| Qubit count | 2 |
| Total operations | 5 |
| 1-qubit operations | 2 |
| 2-qubit operations | 2 |
| Multi-qubit operations | 0 |
| Measurement operations | 1 |
| Measured qubits | 2 |
| Distinct measurement keys | 1 |
| SWAP count | 1 |
| T-count | 1 |

Gate classes observed:

| Gate | Cirq gate class | Count |
|---|---|---:|
| H | `HPowGate` | 1 |
| CNOT | `CXPowGate` | 1 |
| T | `ZPowGate` | 1 |
| SWAP | `SwapPowGate` | 1 |
| Measurement | `MeasurementGate` | 1 |

## 6. Metrics Not Identified as Dedicated Native Circuit Metrics

The following are not exposed as dedicated metric properties by the inspected `cirq.Circuit` API:

- T-count
- Clifford count
- SWAP count
- Separate 1Q/2Q gate counts
- Classical-bit count

These can be derived where described above, except that a framework-independent classical-bit count requires an explicit measurement-output convention.

## 7. Benchmark Integration Recommendation

Use Cirq's circuit APIs for native structural information and derive the remaining metrics from `all_operations()`.

Recommended common metrics:
- Qubit count
- Total operation count
- 1Q, 2Q, and multi-qubit operation counts
- Moment-based depth
- Gate-type counts
- Measurement operation count
- Measured qubit count
- SWAP count
- T-count
- Unitary Clifford operation count
- Reset count

Keep measurement keys separate from classical-bit count. Record the depth definition and the Clifford-counting convention in benchmark output so comparisons with other transpilers remain meaningful.
