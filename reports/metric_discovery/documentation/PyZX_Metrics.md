
# PyZX – Circuit Metrics Documentation

## 1. Package Information

| Property | Details |
|---|---|
| Transpiler | PyZX |
| Version | 0.10.7 |
| Python environment | `transpiler-pyzx` |
| Import module | `pyzx` |
| Package location | `/home/cdac/Desktop/Transpilers/PyZX/pyzx/pyzx/` |

PyZX is a Python library for quantum circuit optimization and ZX-calculus-based circuit rewriting. It provides native circuit-level methods and statistics for analyzing quantum circuits.

---

## 2. Native API Inventory

The following APIs and attributes were inspected and tested.

| API / Attribute | Description |
|---|---|
| `Circuit.qubits` | Returns the number of qubits in the circuit. |
| `Circuit.bits` | Returns the number of classical bits in the circuit. |
| `Circuit.gates` | Stores the original circuit gate sequence. |
| `Circuit.depth()` | Calculates circuit depth using the gate dependencies implemented by PyZX. |
| `Circuit.tcount()` | Calculates the T-count by summing the T-count contribution of individual gates. |
| `Circuit.twoqubitcount()` | Converts the circuit into basic gates and counts CNOT and CZ gates. |
| `Circuit.stats_dict(depth=True)` | Returns a dictionary containing circuit statistics, including gate counts and expanded circuit depth. |
| `Circuit.stats()` | Returns a human-readable circuit statistics summary. |
| `Circuit.to_basic_gates()` | Returns a new circuit with gates decomposed into basic gate representations. |
| `Circuit.add_gate()` | Adds a gate to the circuit. |

### 2.1 Statistics Dictionary

`Circuit.stats_dict(depth=True)` returns the following fields:

| Field | Description |
|---|---|
| `name` | Circuit name. |
| `qubits` | Number of qubits. |
| `gates` | Total number of entries in the original gate list. |
| `tcount` | T-count calculated from individual gate contributions. |
| `clifford` | Count of gates recognized as Clifford by the statistics implementation. |
| `twoqubit` | Count of original CZ, XCX and CNOT gates. |
| `cnot` | Count of original CNOT gates. |
| `had` | Count of Hadamard gates. |
| `measurement` | Count of measurement gate instances. |
| `other` | Count of gates not covered by the explicitly handled categories. |
| `depth` | Circuit depth after basic-gate expansion. |
| `depth_cz` | Circuit depth after additionally replacing CZ gates with H–CNOT–H. |

**Important:** The default argument for `depth` is `False`. Therefore, `stats_dict()` without `depth=True` initializes both `depth` and `depth_cz` to zero rather than calculating them.

---

## 3. Metric Implementation Details

### 3.1 Qubit Count

**API:** `Circuit.qubits`

Returns the number of qubits in the circuit.

```python
qubit_count = circuit.qubits
```

**Classification:** Native API

### 3.2 Classical Bit Count

**API:** `Circuit.bits`

Returns the number of classical bits allocated in the circuit.

```python
classical_bit_count = circuit.bits
```

PyZX also represents measurement destinations through the `Measurement` gate's `result_bit` or `result_symbol` attributes.

**Classification:** Native API

### 3.3 Total Operation Count

**API:** `len(circuit.gates)` or `stats_dict()['gates']`

The statistics implementation iterates over the original gate list and increments the total count for every gate entry.

```python
total_operations = len(circuit.gates)
```

Alternatively:

```python
total_operations = circuit.stats_dict()['gates']
```

This count includes measurement operations.

**Classification:** Native API

### 3.4 One-Qubit Gate Count

PyZX does not expose a dedicated one-qubit gate-count method in the inspected API.

The count can be derived by inspecting the original gate list and determining the number of qubits operated on by each gate.

**Classification:** Derived

### 3.5 Two-Qubit Gate Count

**API:** `Circuit.twoqubitcount()`

```python
two_qubit_count = circuit.twoqubitcount()
```

The implementation first calls `to_basic_gates()` and then counts gates whose names are `CNOT` or `CZ`.

Consequently, a SWAP gate is decomposed into three CNOT gates and contributes three to this metric.

**Important distinction:**

- `stats_dict()['twoqubit']` counts original CZ, XCX and CNOT gate instances.
- `twoqubitcount()` counts CNOT and CZ gates after basic-gate decomposition.

These two values can differ.

**Classification:** Native API

### 3.6 Gate Count by Type

**API:** `Circuit.gates` and `Circuit.stats_dict()`

The original gate sequence can be inspected to obtain gate counts by type.

```python
from collections import Counter

gate_counts = Counter(g.name for g in circuit.gates)
```

The statistics dictionary also provides selected gate categories, including:

- CNOT
- Hadamard
- Two-qubit gates
- Measurement
- Other gates

However, `stats_dict()` does not provide a complete breakdown for every gate type.

**Classification:** Native API

### 3.7 Circuit Depth

**API:** `Circuit.depth()`

```python
circuit_depth = circuit.depth()
```

The implementation calculates depth by tracking the execution level of each qubit.

It explicitly handles:

- ZPhase
- XPhase
- HAD
- CZ
- CNOT
- SWAP
- CCZ
- Toffoli

For single-qubit operations, the corresponding qubit depth is incremented. For multi-qubit operations, the maximum depth of the involved qubits is incremented and assigned to the participating qubits.

**Important:** The inspected implementation does not explicitly handle Measurement or arbitrary other gate types in its depth calculation. Therefore, its depth should be interpreted with this limitation.

**Classification:** Native API

### 3.8 Measurement Count

**API:** `stats_dict()['measurement']`

```python
measurement_count = circuit.stats_dict()['measurement']
```

The statistics implementation identifies measurement operations using the `Measurement` gate class.

The measurement count represents the number of measurement gate instances, not the number of classical bits.

**Classification:** Native API

### 3.9 SWAP Count

No dedicated SWAP-count method was identified in the inspected API.

SWAP operations can be counted by inspecting the original gate list.

```python
swap_count = sum(
    1 for gate in circuit.gates
    if gate.name == 'SWAP'
)
```

PyZX implements SWAP decomposition into three CNOT gates:

```python
def to_basic_gates(self):
    c1 = CNOT(self.control, self.target)
    c2 = CNOT(self.target, self.control)
    return [c1, c2, c1]
```

Therefore, SWAP count should be derived from the original circuit before decomposition.

**Classification:** Derived

### 3.10 T-Count

**API:** `Circuit.tcount()`

```python
t_count = circuit.tcount()
```

The implementation calculates the sum of the T-count contributions of individual gates.

The inspected gate implementations show:

- `ZPhase.tcount()` returns 1 when the phase denominator is greater than 2.
- `XPhase.tcount()` returns 1 when the phase denominator is greater than 2.
- `HAD.tcount()` returns 0.
- `SWAP.tcount()` returns 0.
- `Measurement.tcount()` returns 0.
- The base `Gate.tcount()` returns 0.

Thus, PyZX's T-count is based on phase-gate contributions rather than simply counting gates named `T` or `Tdg`.

**Classification:** Native API

### 3.11 T-Depth

No dedicated T-depth API was identified in the inspected PyZX circuit implementation.

The `depth()` and `depth_cz` fields represent circuit depth and alternative decomposition depth, respectively. Neither should be interpreted as T-depth.

**Classification:** Not verified

### 3.12 Clifford Count

**API:** `stats_dict()['clifford']`

```python
clifford_count = circuit.stats_dict()['clifford']
```

The inspected implementation counts the following categories:

- ZPhase and XPhase gates whose phase denominator is less than or equal to 2.
- HAD gates.
- CZ, XCX and CNOT gates.

This is a restricted classification implemented by `stats_dict()`. It should not be interpreted as a complete Clifford decomposition count for every possible Clifford-equivalent gate.

**Classification:** Native API (restricted implementation)

### 3.13 Estimated Fidelity

No native estimated-fidelity API was identified in the inspected PyZX circuit methods and statistics implementation.

**Classification:** Not verified

---

## 4. Runtime Verification

Runtime tests were conducted using PyZX 0.10.7.

### 4.1 Test Case 1: H–CNOT–T Circuit

A two-qubit circuit was constructed using:

```python
import pyzx as zx

c = zx.Circuit(2)
c.add_gate("HAD", 0)
c.add_gate("CNOT", 0, 1)
c.add_gate("T", 1)
```

**Runtime output:**

| Metric | Observed Value |
|---|---:|
| Qubits | 2 |
| Classical bits | 0 |
| Total gates | 3 |
| Circuit depth | 3 |
| T-count | 1 |
| Two-qubit count | 1 |
| Clifford count | 2 |
| CNOT count | 1 |
| Hadamard count | 1 |
| Measurement count | 0 |
| Other gates | 0 |

Statistics dictionary:

```python
{
    'name': '',
    'qubits': 2,
    'gates': 3,
    'tcount': 1,
    'clifford': 2,
    'twoqubit': 1,
    'cnot': 1,
    'had': 1,
    'measurement': 0,
    'other': 0,
    'depth': 3,
    'depth_cz': 3
}
```

### 4.2 Test Case 2: H–CNOT–T–SWAP–Measurement Circuit

A circuit with two qubits and two classical bits was constructed:

```python
import pyzx as zx

c = zx.Circuit(2, bit_amount=2)

c.add_gate("HAD", 0)
c.add_gate("CNOT", 0, 1)
c.add_gate("T", 1)
c.add_gate("SWAP", 0, 1)
c.add_gate("Measurement", 0, 0)
```

**Runtime output:**

| Metric | Original Circuit |
|---|---:|
| Qubits | 2 |
| Classical bits | 2 |
| Total gates | 5 |
| Circuit depth | 4 |
| T-count | 1 |
| Two-qubit count | 4 |

Statistics dictionary:

```python
{
    'name': '',
    'qubits': 2,
    'gates': 5,
    'tcount': 1,
    'clifford': 3,
    'twoqubit': 2,
    'cnot': 1,
    'had': 1,
    'measurement': 1,
    'other': 0,
    'depth': 6,
    'depth_cz': 6
}
```

### 4.3 Original Circuit vs. Basic-Gate Expansion

The second test circuit was also converted using:

```python
basic = c.to_basic_gates()
```

The SWAP gate was decomposed into three CNOT gates.

| Metric | Original Circuit | Basic-Gate Expansion |
|---|---:|---:|
| Qubits | 2 | 2 |
| Classical bits | 2 | 2 |
| Gate count | 5 | 7 |
| Depth | 4 | 6 |
| T-count | 1 | 1 |
| Two-qubit count | 4 | 4 |

**Observation:**

The original circuit contains five gate entries. After decomposition, it contains seven gate entries because the SWAP operation is replaced by three CNOT gates.

The original circuit depth is 4, while the decomposed circuit depth is 6.

Additionally, `stats_dict(depth=True)` reports a depth of 6 because its implementation calculates depth after converting the circuit into basic gates.

Therefore, original circuit depth and decomposed circuit depth must be treated as separate measurements.

---

## 5. CNOT Tracker API

PyZX also provides a specialized `CNOT_tracker` with the following inspected methods:

| API | Description |
|---|---|
| `CNOT_tracker.from_circuit()` | Constructs a tracker from a circuit. |
| `count_cnots()` | Counts CNOT gates. |
| `cnot_depth()` | Calculates CNOT-network depth. |
| `depth()` | Returns tracker circuit depth. |
| `gather_metrics()` | Returns available tracker metrics. |
| `get_metric_names()` | Returns the available tracker metric names. |

Runtime verification for a circuit containing non-CNOT gates produced warnings:

```text
Warning: CNOT tracker can only be used for circuits with only CNOT gates!
```

For the tested circuit, `gather_metrics()` returned:

```python
{'n_cnots': 1, 'depth': 1}
```

**Limitation:** The CNOT tracker is intended for CNOT-only circuits. Its metrics must not be used as general full-circuit metrics.

---

## 6. Final Metric Classification

| Benchmark Metric | PyZX Support | Classification |
|---|---|---|
| Qubit count | `Circuit.qubits` | Native API |
| Classical bit count | `Circuit.bits` | Native API |
| Total operation count | `len(circuit.gates)` / `stats_dict()` | Native API |
| 1-qubit gate count | Derived by inspecting gate arity | Derived |
| 2-qubit gate count | `Circuit.twoqubitcount()` | Native API |
| Gate count by type | `Circuit.gates` / `stats_dict()` | Native API |
| Circuit depth | `Circuit.depth()` | Native API |
| Measurement count | `stats_dict()['measurement']` | Native API |
| SWAP count | Inspect original gate list | Derived |
| T-count | `Circuit.tcount()` | Native API |
| T-depth | No API identified | Not verified |
| Clifford count | `stats_dict()['clifford']` | Native API (restricted) |
| Estimated fidelity | No API identified | Not verified |

---

## 7. Limitations and Benchmarking Recommendations

1. **Original and decomposed metrics:** Preserve original circuit metrics separately from metrics calculated after `to_basic_gates()`.

2. **Depth calculation:** `Circuit.depth()` and `stats_dict(depth=True)['depth']` can produce different values because the latter expands the circuit before calculating depth.

3. **Two-qubit count:** Use `Circuit.twoqubitcount()` when the intended metric is the number of CNOT and CZ gates after basic-gate decomposition. Retain `stats_dict()['twoqubit']` separately if original gate categories are needed.

4. **SWAP count:** Derive SWAP count from the original gate list before decomposition, because SWAP is converted into three CNOT gates.

5. **Clifford count:** Treat `stats_dict()['clifford']` as PyZX's restricted native classification, not a universal Clifford count.

6. **Measurement and classical bits:** Keep measurement operation count and classical bit count as separate metrics.

7. **T-count:** Use `Circuit.tcount()` and document its phase-denominator-based implementation. Do not assume it is simply the number of literal T and Tdg gates.

8. **T-depth and estimated fidelity:** These metrics were not verified through the inspected native APIs. They should be marked as unavailable or not verified rather than assigned zero.

9. **CNOT tracker:** Use its metrics only for CNOT-only circuits, not for general quantum circuit benchmarking.

---

## 8. Conclusion

PyZX 0.10.7 provides native APIs for qubit count, classical bit count, circuit depth, T-count and two-qubit gate count. Its statistics dictionary provides additional gate classifications, including Hadamard, CNOT, measurement and restricted Clifford counts.

Some benchmarking metrics, such as one-qubit gate count and SWAP count, can be derived by inspecting the original gate sequence. T-depth and estimated fidelity were not verified in the inspected API.

For consistent cross-transpiler benchmarking, original circuit metrics and basic-gate-expanded metrics should be recorded separately, with clear documentation of each metric's calculation method.
