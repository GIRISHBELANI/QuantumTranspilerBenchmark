
# Qiskit Metrics Documentation

## 1. Environment Details

| Property | Value |
|---|---|
| Transpiler | Qiskit |
| Python Version | 3.11.17 |
| Qiskit Version | 2.7.0.dev0+5a994f8 |
| Installation Type | Local source checkout |
| Source Location | `/home/cdac/Desktop/Transpilers/Qiskit_Transpiler/qiskit/qiskit/__init__.py` |
| Conda Environment | `transpiler-qiskit` |

**Note:** The inspected Qiskit version is a development build. API behavior and metric availability should be revalidated if the Qiskit version changes.

---

## 2. Overview

Qiskit provides several native circuit inspection APIs that can be used to obtain circuit resource metrics.

The primary APIs inspected were:

- `QuantumCircuit.num_qubits`
- `QuantumCircuit.num_clbits`
- `QuantumCircuit.size()`
- `QuantumCircuit.depth()`
- `QuantumCircuit.count_ops()`
- `QuantumCircuit.num_nonlocal_gates()`
- `QuantumCircuit.data`
- `QuantumCircuit.num_parameters`
- `QuantumCircuit.parameters`
- `QuantumCircuit.find_bit()`

Some metrics, such as T-count, SWAP count, measurement count, and gate-arity breakdown, can be calculated by inspecting the circuit instructions.

T-depth requires a dependency-aware calculation. Filtering the circuit to retain only T and Tdg instructions and then calling `depth()` does not produce a reliable T-depth.

---

## 3. Native Circuit APIs

### 3.1 Number of Qubits

**Classification:** Native API

**API:**

```python
qc.num_qubits
```

Returns the number of quantum bits in the circuit.

Example:

```python
from qiskit import QuantumCircuit

qc = QuantumCircuit(3)
qc.h(0)
qc.cx(0, 1)

print(qc.num_qubits)
```

Output:

```text
3
```

This property reports the circuit's allocated quantum-bit count, including qubits that may not participate in any operation.

### 3.2 Number of Classical Bits

**Classification:** Native API

**API:**

```python
qc.num_clbits
```

Returns the number of classical bits allocated in the circuit.

Example:

```python
qc = QuantumCircuit(2, 2)

qc.h(0)
qc.measure([0, 1], [0, 1])

print(qc.num_clbits)
```

Output:

```text
2
```

This is the number of allocated classical bits, not the number of measurement instructions.

### 3.3 Total Operation Count

**Classification:** Native API

**API:**

```python
qc.size()
```

Returns the number of circuit instructions, excluding directives by default.

Example:

```python
qc = QuantumCircuit(2)

qc.h(0)
qc.cx(0, 1)
qc.t(1)

print(qc.size())
```

Output:

```text
3
```

Important observations:

- Ordinary gates contribute to the count.
- Measurement instructions contribute to the count.
- Reset instructions contribute to the count.
- Directives such as barriers are excluded by default.
- Control-flow containers are counted as outer circuit instructions.

**Important:** `size()` is an instruction count, not necessarily a unitary gate count.

For consistent benchmarking, distinguish between:

1. Total circuit instructions.
2. Unitary gate count.
3. Measurement and reset instruction counts.
4. Directive and control-flow instruction counts.

### 3.4 Circuit Depth

**Classification:** Native API

**API:**

```python
qc.depth()
```

Returns the critical-path depth of the circuit.

Example:

```python
qc = QuantumCircuit(3)

qc.h(0)
qc.h(1)
qc.cx(0, 2)
qc.t(2)

print(qc.depth())
```

The two Hadamard gates can execute in parallel because they operate on separate qubits.

Important observations:

- Independent operations can occupy the same circuit layer.
- Operations sharing qubits introduce dependencies.
- Directives such as barriers are excluded by default.
- Measurement and reset instructions can contribute to depth.
- Control-flow operations require special consideration.

A custom filter can change the instructions considered during depth calculation:

```python
qc.depth(lambda inst: True)
```

This includes directives that are excluded by the default filter.

**Control-flow limitation:** Qiskit's depth documentation warns that depth is not well-defined for circuits containing control-flow operations. Therefore, control-flow circuits should be identified and handled separately in benchmarking.

### 3.5 Gate Count by Type

**Classification:** Native API

**API:**

```python
qc.count_ops()
```

Returns an ordered dictionary containing operation names and their counts.

Example:

```python
qc = QuantumCircuit(2)

qc.h(0)
qc.cx(0, 1)
qc.t(1)
qc.measure_all()

print(qc.count_ops())
```

Example output:

```python
{
    'h': 1,
    'cx': 1,
    't': 1,
    'barrier': 1,
    'measure': 2
}
```

Important observations:

- The returned dictionary represents operation types.
- Directives such as barriers can appear in the result.
- Measurement and reset operations can appear in the result.
- Control-flow containers can appear as operation types.
- The result should not be interpreted directly as a unitary gate breakdown.

For a unitary gate breakdown, filter the circuit instructions separately.

### 3.6 Number of Nonlocal Gates

**Classification:** Native API

**API:**

```python
qc.num_nonlocal_gates()
```

Returns the number of gates involving two or more qubits.

Important distinction:

- A nonlocal gate is not necessarily a two-qubit gate.
- Three-qubit gates such as CCX and CSWAP are also nonlocal.
- Therefore, this API must not be used as a direct replacement for a two-qubit gate count.

Example:

```python
qc = QuantumCircuit(3)

qc.cx(0, 1)
qc.ccx(0, 1, 2)

print(qc.num_nonlocal_gates())
```

Both operations are nonlocal, but they have different arities.

### 3.7 Circuit Instruction Data

**Classification:** Native API

**API:**

```python
qc.data
```

Provides access to the circuit's instruction sequence.

Each instruction is represented by a `CircuitInstruction`.

Relevant attributes include:

| Attribute | Description |
|---|---|
| `inst.operation` | Operation object |
| `inst.name` | Operation name |
| `inst.qubits` | Qubits involved in the instruction |
| `inst.clbits` | Classical bits involved in the instruction |
| `inst.operation.name` | Operation name |
| `inst.operation.is_directive` | Whether the operation is a directive |
| `inst.operation.is_control_flow` | Whether the operation is a control-flow operation |
| `inst.operation.is_parameterized` | Whether the operation contains parameters |

The instruction data can be used to derive metrics not directly exposed through a dedicated circuit property.

---

## 4. Derived Metrics

### 4.1 One-Qubit and Two-Qubit Gate Counts

**Classification:** Derived

Qiskit does not provide a dedicated API that directly returns a complete one-qubit and two-qubit gate-count breakdown.

These metrics can be derived by inspecting the instruction operands.

For ordinary unitary gate circuits:

```python
one_qubit_count = 0
two_qubit_count = 0
multi_qubit_count = 0

for inst in qc.data:
    op = inst.operation

    if op.is_directive:
        continue

    if op.is_control_flow:
        continue

    if op.name in ("measure", "reset"):
        continue

    arity = len(inst.qubits)

    if arity == 1:
        one_qubit_count += 1
    elif arity == 2:
        two_qubit_count += 1
    elif arity > 2:
        multi_qubit_count += 1

print("1Q gates:", one_qubit_count)
print("2Q gates:", two_qubit_count)
print("3+Q gates:", multi_qubit_count)
```

Important considerations:

- Measurement instructions are not unitary gates.
- Reset instructions are not unitary gates.
- Barriers and other directives are not unitary gates.
- Control-flow containers should not be counted as ordinary gates.
- Three-qubit gates must not be included in the two-qubit count.

For example:

| Operation | Arity | Classification |
|---|---:|---|
| H | 1 | One-qubit |
| X | 1 | One-qubit |
| T | 1 | One-qubit |
| CX | 2 | Two-qubit |
| CZ | 2 | Two-qubit |
| SWAP | 2 | Two-qubit |
| CCX | 3 | Three-qubit |
| CSWAP | 3 | Three-qubit |

This classification is based on the number of qubit operands in the instruction.

### 4.2 Measurement Count

**Classification:** Derived

Measurement count can be obtained by inspecting the operation names.

```python
measurement_count = sum(
    1 for inst in qc.data
    if inst.operation.name == "measure"
)

print("Measurement count:", measurement_count)
```

A measurement instruction is counted separately from unitary gates.

For example, measuring two qubits individually produces two measurement instructions.

**Important:** Measurement count is not equivalent to the number of classical bits. One circuit can contain multiple measurement instructions that target classical bits.

### 4.3 Reset Count

**Classification:** Derived

Reset instructions can be counted separately:

```python
reset_count = sum(
    1 for inst in qc.data
    if inst.operation.name == "reset"
)

print("Reset count:", reset_count)
```

Reset operations should not be included in the unitary gate count.

### 4.4 Barrier Count

**Classification:** Derived

Barrier instructions can be counted separately:

```python
barrier_count = sum(
    1 for inst in qc.data
    if inst.operation.name == "barrier"
)

print("Barrier count:", barrier_count)
```

Important distinction:

- `qc.size()` excludes directives by default.
- `qc.depth()` excludes directives by default.
- `qc.count_ops()` can include barriers.

Therefore, these APIs do not necessarily report the same instruction population.

### 4.5 SWAP Count

**Classification:** Derived

Explicit SWAP instructions can be counted using their operation name.

```python
swap_count = sum(
    1 for inst in qc.data
    if inst.operation.name == "swap"
)

print("SWAP count:", swap_count)
```

Important considerations:

- Explicit SWAP gates are counted.
- CSWAP is a separate three-qubit operation.
- A transpiler may decompose SWAP into other gates.
- The resulting SWAP count depends on the circuit representation being inspected.

For example, a circuit before transpilation may contain one SWAP, while the transpiled circuit may contain only CX and single-qubit gates.

The benchmarking application should therefore record whether metrics are calculated before or after transpilation.

### 4.6 T-Count

**Classification:** Derived

T-count is the number of explicit T and Tdg instructions.

```python
t_count = sum(
    1 for inst in qc.data
    if inst.operation.name in ("t", "tdg")
)

print("T-count:", t_count)
```

Mathematically:

\[
T\text{-count}=N_T+N_{T^\dagger}
\]

where:

- \(N_T\) is the number of T gates.
- \(N_{T^\dagger}\) is the number of Tdg gates.

Important considerations:

- Both T and Tdg contribute one to T-count.
- Arbitrary rotation gates are not automatically counted as T gates.
- The count is based on the current circuit representation.
- If a transpiler decomposes or synthesizes operations, the resulting T-count may change.

This metric represents explicit T/Tdg instructions, not a synthesized T-count estimate.

---

## 5. T-Depth

**Classification:** Derived

### 5.1 Why Native Depth Filtering Is Insufficient

A tempting approach is:

```python
t_depth = qc.depth(
    lambda inst: inst.operation.name in ("t", "tdg")
)
```

However, this does not reliably calculate T-depth.

Filtering out non-T operations can remove dependencies between T gates.

Consider:

```text
T(q0) -> H(q0) -> T(q0)
```

The two T gates are dependent because they act on the same qubit, with an H gate between them.

The correct T-depth is 2.

A filtered circuit containing only the two T gates may not preserve all dependencies in more complicated circuits, especially when dependencies are mediated through multi-qubit gates.

### 5.2 Dependency-Aware T-Depth Calculation

A dependency-aware calculation can be performed by maintaining a T-depth level for each qubit.

For each instruction:

1. Find the maximum current T-depth level among its operand qubits.
2. If the instruction is T or Tdg, increment that level.
3. Propagate the resulting level to all operand qubits.
4. For other unitary gates, propagate the existing level without incrementing it.

Implementation:

```python
def calculate_t_depth(qc):
    """
    Calculate T-depth for circuits containing unitary gate operations.

    T and Tdg contribute one to T-depth.
    Other unitary gates contribute zero but preserve dependencies.

    Control-flow and non-unitary operations are not supported
    by this implementation.
    """

    qubit_levels = {
        qubit: 0 for qubit in qc.qubits
    }

    for inst in qc.data:
        op = inst.operation
        name = op.name

        if op.is_directive:
            continue

        if op.is_control_flow:
            raise ValueError(
                "T-depth calculation does not support control-flow operations."
            )

        if name in ("measure", "reset"):
            raise ValueError(
                "T-depth calculation does not support measurement or reset."
            )

        qubits = inst.qubits

        if not qubits:
            continue

        current_level = max(
            qubit_levels[qubit]
            for qubit in qubits
        )

        if name in ("t", "tdg"):
            new_level = current_level + 1
        else:
            new_level = current_level

        for qubit in qubits:
            qubit_levels[qubit] = new_level

    return max(
        qubit_levels.values(),
        default=0
    )
```

### 5.3 Validation Results

The implementation was tested against ten circuit cases.

| Test Case | Calculated T-Depth | Expected T-Depth | Result |
|---|---:|---:|---|
| parallel_t | 1 | 1 | PASS |
| sequential_t | 2 | 2 | PASS |
| t_h_t_same_qubit | 2 | 2 | PASS |
| parallel_t_tdg | 1 | 1 | PASS |
| interleaved_t_gates | 1 | 1 | PASS |
| t_cx_t | 2 | 2 | PASS |
| parallel_then_cx_then_t | 2 | 2 | PASS |
| three_linked_t_gates | 3 | 3 | PASS |
| no_t_gates | 0 | 0 | PASS |
| unrelated_interleaving | 2 | 2 | PASS |

**Validation summary:** 10 out of 10 test cases passed.

### 5.4 Important Limitations

This implementation has been validated for the tested unitary gate circuits.

It does not currently support:

- Control-flow operations such as `if_else`, `for_loop`, and `while_loop`.
- Measurement operations.
- Reset operations.

Directives are excluded from the calculation.

The implementation should be treated as a derived metric, not a native Qiskit T-depth API.

---

## 6. Clifford Count

**Classification:** Derived, partially validated

Qiskit provides the `Clifford` representation, which can be used to test whether an operation can be represented as a Clifford operation.

Import:

```python
from qiskit.quantum_info import Clifford
```

Example:

```python
from qiskit.circuit.library import HGate
from qiskit.quantum_info import Clifford

clifford = Clifford(HGate())

print(clifford)
```

The operation conversion can be used to classify supported unitary operations.

### 6.1 Tested Clifford Operations

The following operations successfully converted to a Clifford representation in the inspected environment:

| Operation | Result |
|---|---|
| I | Clifford |
| H | Clifford |
| X | Clifford |
| Y | Clifford |
| Z | Clifford |
| S | Clifford |
| Sdg | Clifford |
| SX | Clifford |
| SXdg | Clifford |
| CX | Clifford |
| CZ | Clifford |
| SWAP | Clifford |
| RX(pi/2) | Clifford |
| RY(pi/2) | Clifford |
| RZ(pi/2) | Clifford |
| P(pi/2) | Clifford |
| iSWAP | Clifford |
| RXX(pi/2) | Clifford |

### 6.2 Tested Non-Clifford or Unsupported Cases

The following operations failed conversion in the tests:

| Operation | Observed Result |
|---|---|
| T | Conversion failed |
| Tdg | Conversion failed |
| CCX | Conversion failed |
| CSWAP | Conversion failed |
| CCZ | Conversion failed |
| RX(pi/4) | Conversion failed |
| P(pi/4) | Conversion failed |
| CH | Conversion failed |
| CS | Conversion failed |
| CRZ(pi/2) | Conversion failed |
| CRZ(pi/4) | Conversion failed |
| Parameterized RX(theta) | Conversion failed |
| Parameterized RZ(theta) | Conversion failed |
| Measure | Conversion failed |
| Reset | Conversion failed |

A conversion failure must not automatically be interpreted as proof that an operation is non-Clifford.

It may also indicate that the operation is unsupported by the conversion path or that the operation is non-unitary or parameterized.

### 6.3 Recommended Classification Strategy

Use three possible classification states:

| Classification | Meaning |
|---|---|
| CLIFFORD | Conversion to `Clifford` succeeds for the operation |
| NON_CLIFFORD | The operation is known to be non-Clifford |
| UNKNOWN | Conversion fails, but non-Clifford status has not been established |

Example implementation:

```python
from qiskit.quantum_info import Clifford

KNOWN_NON_CLIFFORD = {
    "t",
    "tdg",
    "ccx",
    "cswap",
    "ccz",
}

def classify_clifford_operation(inst):
    op = inst.operation
    name = op.name

    if op.is_directive:
        return "EXCLUDED"

    if op.is_control_flow:
        return "UNKNOWN"

    if name in ("measure", "reset"):
        return "EXCLUDED"

    if op.is_parameterized:
        return "UNKNOWN"

    try:
        Clifford(op)
        return "CLIFFORD"

    except Exception:
        if name in KNOWN_NON_CLIFFORD:
            return "NON_CLIFFORD"

        return "UNKNOWN"
```

This is a conservative classification strategy based on the tested operations. The known non-Clifford list is not an exhaustive list of all possible non-Clifford operations.

### 6.4 Counting Clifford Operations

A count can be derived by applying the classifier:

```python
clifford_count = 0
non_clifford_count = 0
unknown_count = 0

for inst in qc.data:
    result = classify_clifford_operation(inst)

    if result == "CLIFFORD":
        clifford_count += 1

    elif result == "NON_CLIFFORD":
        non_clifford_count += 1

    elif result == "UNKNOWN":
        unknown_count += 1

print("Clifford count:", clifford_count)
print("Non-Clifford count:", non_clifford_count)
print("Unknown count:", unknown_count)
```

**Important:** If `unknown_count` is nonzero, `clifford_count` should not be presented as a complete Clifford count for the circuit. It is the count of operations positively classified as Clifford.

Directives, measurements, and resets are excluded from the Clifford gate count.

---

## 7. Fidelity Estimation

**Classification:** Not verified

No dedicated circuit fidelity estimation API was identified in the inspected Qiskit circuit API and runtime tests.

The following inspected APIs provide circuit structure and resource information, but they do not directly provide an estimated circuit fidelity:

- `QuantumCircuit.size()`
- `QuantumCircuit.depth()`
- `QuantumCircuit.count_ops()`
- `QuantumCircuit.num_nonlocal_gates()`

Therefore:

**Estimated fidelity: Not verified**

This does not establish that fidelity estimation is impossible using other Qiskit modules, backend calibration data, noise models, or external tools. It means that a suitable native fidelity estimation API was not identified in the inspected path.

---

## 8. Control-Flow Handling

Qiskit circuits can contain control-flow operations such as:

- `if_else`
- `for_loop`
- `while_loop`
- `switch_case`

These operations require separate treatment.

The outer control-flow instruction appears in the circuit instruction sequence and can contribute to `size()` and `count_ops()`.

However, the operations inside its blocks are not necessarily represented as ordinary top-level instructions in `qc.data`.

For example, an `if_else` instruction can contain a block with H, T, or CX operations.

There are two different counting approaches:

1. **Outer instruction count:** Count the control-flow container as one instruction.
2. **Recursive structural count:** Inspect the blocks and count the instructions inside them.

Recursive structural counting represents the operations contained in the circuit structure. It does not necessarily represent the number of operations executed at runtime because execution depends on the control-flow condition.

For benchmarking, these values should be reported separately.

The current T-depth implementation does not support control-flow circuits.

---

## 9. Important Metric Interpretation Notes

| Metric | API / Method | Classification | Important Consideration |
|---|---|---|---|
| Qubit count | `qc.num_qubits` | Native API | Allocated qubits |
| Classical-bit count | `qc.num_clbits` | Native API | Allocated classical bits |
| Total operation count | `qc.size()` | Native API | Excludes directives by default; includes measurement and reset |
| Circuit depth | `qc.depth()` | Native API | Excludes directives by default; control-flow caveat |
| Gate count by type | `qc.count_ops()` | Native API | Can include barriers and non-gate instructions |
| Nonlocal gate count | `qc.num_nonlocal_gates()` | Native API | Includes gates with two or more qubits |
| 1Q gate count | Instruction inspection | Derived | Excludes non-unitary operations and directives |
| 2Q gate count | Instruction inspection | Derived | Does not include three-qubit gates |
| 3+Q gate count | Instruction inspection | Derived | Report separately |
| Measurement count | Instruction inspection | Derived | Counts measurement instructions |
| Reset count | Instruction inspection | Derived | Counts reset instructions |
| Barrier count | Instruction inspection | Derived | Counts explicit barriers |
| SWAP count | Instruction inspection | Derived | Counts explicit SWAP instructions |
| T-count | Instruction inspection | Derived | Counts T and Tdg |
| T-depth | Dependency-aware calculation | Derived | Validated on 10 unitary test cases |
| Clifford count | `Clifford(op)` classification | Derived | Partially validated; unknown operations must be tracked |
| Estimated fidelity | Not identified | Not verified | No suitable API identified in inspected path |

---

## 10. Recommendations for the Benchmarking Application

### 10.1 Record Circuit Representation

Metrics should be calculated on the circuit representation being benchmarked.

For example:

- Original input circuit.
- Transpiled output circuit.
- Backend-native or target-basis circuit.

The same logical circuit can have different gate counts and depths after transpilation.

### 10.2 Separate Unitary Gates and Non-Unitary Instructions

Do not combine all entries returned by `count_ops()` into a single gate count.

Keep separate fields for:

- Unitary gate count.
- Measurement count.
- Reset count.
- Barrier/directive count.
- Control-flow instruction count.

### 10.3 Preserve Gate Arity

Do not classify all nonlocal gates as two-qubit gates.

Keep separate metrics for:

- One-qubit gates.
- Two-qubit gates.
- Three-or-more-qubit gates.

This is important for operations such as CCX and CSWAP.

### 10.4 Distinguish Native and Derived Metrics

The benchmarking output should retain the source of each metric.

For example:

```json
{
    "qubit_count": {
        "value": 3,
        "source": "native_api",
        "api": "QuantumCircuit.num_qubits"
    },
    "t_count": {
        "value": 2,
        "source": "derived",
        "method": "count_t_and_tdg_instructions"
    },
    "t_depth": {
        "value": 2,
        "source": "derived",
        "method": "dependency_aware_t_depth"
    }
}
```

The exact JSON schema can be adapted to the benchmarking application's existing result format.

### 10.5 Handle Unsupported Metrics Explicitly

Use explicit status values rather than silently recording zero.

Recommended statuses:

- `available`
- `partially_available`
- `not_verified`
- `not_supported`
- `error`

For example, fidelity should not be recorded as zero merely because an estimation API was not identified.

---

## 11. Final Metric Classification

| Metric | Classification | Confidence |
|---|---|---|
| Qubit count | Native API | Verified |
| Classical-bit count | Native API | Verified |
| Total operation count | Native API | Verified |
| 1Q gate count | Derived | Verified |
| 2Q gate count | Derived | Verified |
| 3+Q gate count | Derived | Verified |
| Gate count by type | Native API | Verified |
| Circuit depth | Native API | Verified |
| Measurement count | Derived | Verified |
| Reset count | Derived | Verified |
| Barrier count | Derived | Verified |
| SWAP count | Derived | Verified |
| T-count | Derived | Verified |
| T-depth | Derived | Validated on 10 test cases |
| Clifford count | Derived | Partially validated |
| Estimated fidelity | Not verified | API not identified |

### Conclusion

Qiskit provides native APIs for the fundamental circuit metrics, including qubit count, classical-bit count, operation count, circuit depth, and operation-type breakdown.

Additional metrics such as one-qubit and two-qubit gate counts, measurement count, SWAP count, T-count, and T-depth can be derived by inspecting the circuit instruction sequence.

T-depth requires a dependency-aware calculation. The proposed implementation passed all ten validation cases, but its current scope is limited to unitary gate circuits.

Clifford counting is partially validated using Qiskit's `Clifford` representation. A three-state classification strategy is recommended to avoid incorrectly treating every conversion failure as a non-Clifford operation.

No suitable native fidelity estimation API was identified during this inspection.

Overall, Qiskit provides a strong set of native and derivable circuit metrics for integration into the quantum transpiler benchmarking application.
