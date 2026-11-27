
# TKET Metrics Documentation

## 1. Overview

This document describes the circuit metrics available through TKET (pytket), based on API inspection and runtime validation using pytket 2.18.5.

The purpose is to identify:

- Metrics directly exposed by TKET's circuit and resource APIs.
- Metrics that can be derived from TKET's operation representation.
- Metrics that require additional processing by the benchmarking framework.
- Metrics that are not currently verified or available through the inspected APIs.
- How optimization passes affect the metrics of a circuit.

### Tested Environment

| Property | Value |
|---|---|
| Transpiler | TKET |
| Python package | pytket |
| pytket version | 2.18.5 |
| Python version | 3.12.15 |
| Python environment | `transpiler-tket` |
| Main circuit class | `pytket.circuit.Circuit` |
| Operation class | `pytket.circuit.Op` |

---

## 2. Metric Classification

The following classifications are used throughout this document.

| Classification | Meaning |
|---|---|
| Native API | The metric is directly exposed by TKET through a circuit or resource API. |
| Derived | The metric must be calculated using information exposed by TKET. |
| Not supported | The inspected API does not expose the metric or sufficient information to calculate it reliably. |
| Not verified | The metric has not been established through API inspection and runtime testing. |

---

## 3. Circuit Initialization and Basic API

TKET circuits are represented using the `Circuit` class.

```python
from pytket import Circuit
from pytket.circuit import OpType

circuit = Circuit(3)
```

A circuit can also be initialized with both quantum and classical bits.

```python
circuit = Circuit(3, 2)
```

The following APIs were inspected and validated:

| API | Description |
|---|---|
| `circuit.n_qubits` | Returns the number of qubits. |
| `circuit.n_bits` | Returns the number of classical bits. |
| `circuit.n_gates` | Returns the total number of operations counted by the circuit API. |
| `circuit.n_1qb_gates()` | Returns the number of one-qubit gates. |
| `circuit.n_2qb_gates()` | Returns the number of two-qubit gates. |
| `circuit.n_nqb_gates(size)` | Returns the number of operations acting on exactly the specified number of qubits. |
| `circuit.depth()` | Returns the circuit depth. |
| `circuit.depth_2q()` | Returns the two-qubit-operation depth. |
| `circuit.depth_by_type(op_type)` | Returns the depth of operations of a specified type. |
| `circuit.get_commands()` | Returns the circuit commands. |
| `circuit.get_resources()` | Returns resource information for the circuit. |
| `circuit.n_gates_of_type(op_type)` | Returns the count of operations of a specified type. |
| `circuit.commands_of_type(op_type)` | Returns commands of a specified operation type. |

**Important:** `n_1qb_gates`, `n_2qb_gates`, and `n_nqb_gates` are methods and must be called with parentheses and, for the last method, a required size argument.

---

## 4. Qubit Count

**Classification: Native API**

TKET directly exposes the number of qubits through:

```python
qubit_count = circuit.n_qubits
```

Example:

```python
from pytket import Circuit

circuit = Circuit(3)

print("Qubit count:", circuit.n_qubits)
```

Expected result:

```text
Qubit count: 3
```

The qubit count is available directly from the circuit object.

---

## 5. Classical Bit Count

**Classification: Native API**

TKET exposes the number of classical bits through:

```python
classical_bit_count = circuit.n_bits
```

Example:

```python
from pytket import Circuit

circuit = Circuit(2, 2)

print("Classical bit count:", circuit.n_bits)
```

Expected result:

```text
Classical bit count: 2
```

Classical bits should be created explicitly when constructing measurement circuits.

For example:

```python
from pytket import Circuit

circuit = Circuit(2, 2)

circuit.H(0)
circuit.CX(0, 1)

circuit.Measure(0, 0)
circuit.Measure(1, 1)

print("Qubits:", circuit.n_qubits)
print("Classical bits:", circuit.n_bits)
```

---

## 6. Total Operation Count

**Classification: Native API**

TKET exposes the total operation count through:

```python
total_operations = circuit.n_gates
```

Example:

```python
from pytket import Circuit

circuit = Circuit(2)

circuit.H(0)
circuit.CX(0, 1)
circuit.T(0)

print("Total operations:", circuit.n_gates)
```

Expected result:

```text
Total operations: 3
```

The count includes operations represented in the circuit, rather than only conventional unitary gates.

Measurements and barriers can therefore contribute to operation-related metrics.

For consistent benchmarking, distinguish between:

- Total operation count.
- Unitary gate count.
- Measurement count.
- Barrier count.
- Other non-unitary or control-flow operations.

Do not assume that `n_gates` is equivalent to a framework-specific count that excludes measurements and barriers.

---

## 7. One-Qubit Gate Count

**Classification: Native API**

TKET provides:

```python
one_qubit_gate_count = circuit.n_1qb_gates()
```

Example:

```python
from pytket import Circuit

circuit = Circuit(2)

circuit.H(0)
circuit.X(1)
circuit.CX(0, 1)

print("One-qubit gates:", circuit.n_1qb_gates())
```

Expected result:

```text
One-qubit gates: 2
```

The API directly provides the number of one-qubit operations.

---

## 8. Two-Qubit Gate Count

**Classification: Native API**

TKET provides:

```python
two_qubit_gate_count = circuit.n_2qb_gates()
```

Example:

```python
from pytket import Circuit

circuit = Circuit(3)

circuit.CX(0, 1)
circuit.SWAP(1, 2)
circuit.CCX(0, 1, 2)

print("Two-qubit gates:", circuit.n_2qb_gates())
```

Expected result:

```text
Two-qubit gates: 2
```

The tested result counts CX and SWAP as two-qubit operations. CCX is a three-qubit operation and is not included.

---

## 9. Multi-Qubit Gate Count

**Classification: Native API**

TKET provides:

```python
three_qubit_gate_count = circuit.n_nqb_gates(3)
```

The method accepts the number of qubits as a required argument and counts operations acting on exactly that number of qubits.

Example:

```python
from pytket import Circuit

circuit = Circuit(3)

circuit.CX(0, 1)
circuit.CCX(0, 1, 2)
circuit.SWAP(0, 2)

print("Three-qubit gates:", circuit.n_nqb_gates(3))
```

Expected result:

```text
Three-qubit gates: 1
```

Calling `n_nqb_gates()` without an argument raises a `TypeError`.

---

## 10. Gate Count by Type

**Classification: Native API**

TKET exposes operation counts by type through multiple APIs.

### 10.1 Using n_gates_of_type()

```python
from pytket import Circuit
from pytket.circuit import OpType

circuit = Circuit(2)

circuit.H(0)
circuit.T(0)
circuit.Tdg(1)
circuit.CX(0, 1)

print("H:", circuit.n_gates_of_type(OpType.H))
print("T:", circuit.n_gates_of_type(OpType.T))
print("Tdg:", circuit.n_gates_of_type(OpType.Tdg))
print("CX:", circuit.n_gates_of_type(OpType.CX))
```

### 10.2 Using get_op_type_count()

The resource API provides operation counts as a dictionary:

```python
resources = circuit.get_resources()

op_type_counts = resources.get_op_type_count()

for op_type, bounds in op_type_counts.items():
    print(
        op_type,
        "minimum:", bounds.get_min(),
        "maximum:", bounds.get_max()
    )
```

The dictionary maps each `OpType` to a `ResourceBounds` object.

The `ResourceBounds` API exposes:

| Method | Description |
|---|---|
| `get_min()` | Returns the minimum resource bound. |
| `get_max()` | Returns the maximum resource bound. |

For ordinary gate-only circuits tested in this environment, minimum and maximum bounds were equal.

However, the benchmarking framework should preserve both values because TKET represents resource values as bounds, and they may differ for circuits containing operations such as opaque boxes.

### Important API distinction

The following call is incorrect:

```python
resources.get_op_type_count(OpType.T)
```

The correct method returns the complete dictionary:

```python
resources.get_op_type_count()
```

Individual entries can then be accessed:

```python
t_bounds = resources.get_op_type_count()[OpType.T]

print("T minimum:", t_bounds.get_min())
print("T maximum:", t_bounds.get_max())
```

---

## 11. Circuit Depth

**Classification: Native API**

TKET provides circuit depth through:

```python
depth = circuit.depth()
```

Example:

```python
from pytket import Circuit

circuit = Circuit(2)

circuit.H(0)
circuit.X(1)
circuit.CX(0, 1)

print("Circuit depth:", circuit.depth())
```

The tested parallel single-qubit gates on separate qubits were assigned depth 1.

### Barrier behavior

A runtime test was performed using:

```python
circuit = Circuit(2)

circuit.H(0)
circuit.add_barrier([0, 1])
circuit.X(1)
```

The results were:

```text
circuit.depth(): 2
ResourceData gate_depth: 3
```

This establishes an important distinction:

- `Circuit.depth()` excludes barrier vertices.
- `ResourceData.get_gate_depth()` includes the barrier in the tested resource-depth result.

For benchmarking, use `circuit.depth()` as the primary circuit-depth metric if the intended convention excludes barriers.

If resource depth is also reported, identify it separately and document its barrier treatment.

---

## 12. Two-Qubit Gate Depth

**Classification: Native API**

TKET exposes two-qubit-operation depth through:

```python
two_qubit_depth = circuit.depth_2q()
```

The resource API also exposes:

```python
resources = circuit.get_resources()

two_qubit_bounds = resources.get_two_qubit_gate_depth()

print("Minimum:", two_qubit_bounds.get_min())
print("Maximum:", two_qubit_bounds.get_max())
```

The tested CX, CCX, and SWAP circuit produced:

```text
depth_2q: 2
two_qubit_gate_depth: 2
```

The three-qubit CCX operation contributes to the full circuit depth but is not counted as a two-qubit operation.

Use `depth_2q()` for the two-qubit-operation depth metric. Do not interpret it as total circuit depth.

---

## 13. Operation-Type Depth

**Classification: Native API**

TKET provides operation-type depth through:

```python
circuit.depth_by_type(OpType.T)
```

It also supports a set of operation types:

```python
circuit.depth_by_type({OpType.T, OpType.Tdg})
```

This is useful for calculating combined T/TDG depth.

### 13.1 Individual T-depth

```python
t_depth = circuit.depth_by_type(OpType.T)
```

### 13.2 Individual TDG depth

```python
tdg_depth = circuit.depth_by_type(OpType.Tdg)
```

### 13.3 Combined T and TDG depth

```python
combined_t_depth = circuit.depth_by_type(
    {OpType.T, OpType.Tdg}
)
```

### Runtime validation

The following cases were tested:

| Test case | T count | TDG count | T depth | TDG depth | Combined T/TDG depth |
|---|---:|---:|---:|---:|---:|
| Sequential H-T-T | 2 | 0 | 2 | 0 | 2 |
| Parallel T gates on separate qubits | 2 | 0 | 1 | 0 | 1 |
| Sequential T-TDG on same qubit | 1 | 1 | 1 | 1 | 2 |
| Parallel T and TDG operations | 1 | 1 | Not applicable to combined result | Not applicable to combined result | 1 |

The combined depth must be calculated using the set-based API.

Do not add the individual T and TDG depths to obtain the combined depth because operations of different types may execute in parallel.

### ResourceData alternative

TKET also exposes per-operation-type depth:

```python
resources = circuit.get_resources()

op_type_depths = resources.get_op_type_depth()

for op_type, bounds in op_type_depths.items():
    print(
        op_type,
        bounds.get_min(),
        bounds.get_max()
    )
```

This returns a dictionary of operation types and their resource-depth bounds.

---

## 14. Measurement Count

**Classification: Native API**

Measurement count can be obtained through:

```python
measurement_count = circuit.n_gates_of_type(OpType.Measure)
```

It can also be obtained through:

```python
resources = circuit.get_resources()

measurement_bounds = resources.get_op_type_count()[OpType.Measure]

print("Measurements:", measurement_bounds.get_min())
```

Runtime validation used a two-qubit circuit with two classical bits:

```python
from pytket import Circuit
from pytket.circuit import OpType

circuit = Circuit(2, 2)

circuit.H(0)
circuit.CX(0, 1)

circuit.Measure(0, 0)
circuit.Measure(1, 1)

print("Measurement count:",
      circuit.n_gates_of_type(OpType.Measure))
```

Expected result:

```text
Measurement count: 2
```

### Important distinction

The operation-level API reports:

```text
Measure | is_gate: True | is_clifford: False
```

Therefore, `Op.is_gate()` must not be used as a filter for unitary operations.

Measurements must be excluded explicitly when calculating unitary-gate metrics or Clifford counts.

---

## 15. SWAP Count

**Classification: Native API**

TKET provides SWAP count through:

```python
swap_count = circuit.n_gates_of_type(OpType.SWAP)
```

Alternatively:

```python
resources = circuit.get_resources()

swap_bounds = resources.get_op_type_count()[OpType.SWAP]

print("SWAP count:", swap_bounds.get_min())
```

Runtime validation confirmed that a circuit containing one SWAP operation returns:

```text
SWAP count: 1
```

SWAP count should be measured from the actual circuit representation.

An optimization pass may decompose SWAP into other operations, resulting in a SWAP count of zero in the transformed circuit.

---

## 16. T-Count

**Classification: Native API**

TKET represents T and Tdg as separate operation types.

### T-count

```python
t_count = circuit.n_gates_of_type(OpType.T)
```

### TDG count

```python
tdg_count = circuit.n_gates_of_type(OpType.Tdg)
```

### Combined T and TDG count

```python
combined_t_count = (
    circuit.n_gates_of_type(OpType.T)
    + circuit.n_gates_of_type(OpType.Tdg)
)
```

Example:

```python
from pytket import Circuit
from pytket.circuit import OpType

circuit = Circuit(1)

circuit.T(0)
circuit.Tdg(0)

print("T count:", circuit.n_gates_of_type(OpType.T))
print("TDG count:", circuit.n_gates_of_type(OpType.Tdg))
print(
    "Combined T count:",
    circuit.n_gates_of_type(OpType.T)
    + circuit.n_gates_of_type(OpType.Tdg)
)
```

Expected result:

```text
T count: 1
TDG count: 1
Combined T count: 2
```

Do not assume that TKET combines T and Tdg counts into a single metric. They are independently represented.

---

## 17. Clifford Count

**Classification: Native API (operation-level classification)**

TKET exposes Clifford classification through the `Op` class.

Two methods were inspected:

```python
op.is_clifford()
op.is_clifford_type()
```

### 17.1 is_clifford()

Documentation:

```text
is_clifford(self) -> bool

Test whether the operation is in the Clifford group.
A return value of true guarantees that the operation is Clifford.
However, the converse is not the case as some Clifford operations
may not be detected as such.
```

This method checks the actual operation and supports parameter-aware classification.

### 17.2 is_clifford_type()

Documentation:

```text
is_clifford_type(self) -> bool

Check if the operation is one of the Clifford OpTypes.
```

This checks the operation type rather than the full parameterized operation.

For example, TK1 is not classified as a Clifford type even when its parameters represent a Clifford operation.

Therefore, use `is_clifford()` as the primary method for Clifford counting.

### 17.3 Runtime validation

The following fixed gates were tested:

| Gate | is_clifford() |
|---|---|
| H | True |
| S | True |
| Sdg | True |
| X | True |
| Y | True |
| Z | True |
| V | True |
| Vdg | True |
| CX | True |
| CY | True |
| CZ | True |
| SWAP | True |
| T | False |
| Tdg | False |

Parameterized TK1 tests:

| TK1 parameters | Test case | is_clifford() |
|---|---|---|
| `(0, 0, 0)` | Identity | True |
| `(0.5, 0, 0)` | H-equivalent | True |
| `(0, 0, 1)` | Z-equivalent | True |
| `(0, 0, 0.25)` | T-equivalent | False |
| `(0.13, 0.27, 0.39)` | General rotation | False |

### 17.4 Clifford-count implementation

A validated implementation is:

```python
from pytket.circuit import OpType

NON_UNITARY_TYPES = {
    OpType.Measure,
    OpType.Reset,
    OpType.Barrier,
}

def calculate_clifford_count(circuit):
    clifford_count = 0
    non_clifford_count = 0
    excluded_non_unitary_count = 0

    for command in circuit.get_commands():
        op = command.op

        if op.type in NON_UNITARY_TYPES:
            excluded_non_unitary_count += 1
            continue

        if op.is_clifford():
            clifford_count += 1
        else:
            non_clifford_count += 1

    return {
        "clifford_count": clifford_count,
        "non_clifford_count": non_clifford_count,
        "excluded_non_unitary_count": excluded_non_unitary_count,
    }
```

### 17.5 Aggregate runtime validation

Test circuit:

```python
from pytket import Circuit

circuit = Circuit(3, 1)

circuit.H(0)
circuit.S(0)
circuit.T(1)
circuit.Tdg(1)
circuit.CX(0, 1)
circuit.CZ(1, 2)
circuit.SWAP(0, 2)
circuit.Measure(0, 0)
```

Validated result:

```text
{
    'clifford_count': 5,
    'non_clifford_count': 2,
    'excluded_non_unitary_count': 1
}

VALIDATION: PASS
```

### 17.6 Limitations

TKET explicitly documents `is_clifford()` as conservative.

A `True` result guarantees that an operation is Clifford. A `False` result does not necessarily prove that the operation is non-Clifford because some Clifford operations may not be detected.

The benchmark should document this limitation.

Also, the non-unitary exclusion set above covers the tested operation types. If additional non-unitary operations or control-flow operations are accepted by the framework, their treatment must be validated and added explicitly.

---

## 18. ResourceData API

**Classification: Native API**

TKET provides a consolidated resource-information interface:

```python
resources = circuit.get_resources()
```

The returned object exposes:

| Method | Return type | Description |
|---|---|---|
| `get_gate_depth()` | `ResourceBounds` | Overall resource gate-depth bounds. |
| `get_two_qubit_gate_depth()` | `ResourceBounds` | Two-qubit gate-depth bounds. |
| `get_op_type_count()` | Dictionary | Operation-count bounds by operation type. |
| `get_op_type_depth()` | Dictionary | Operation-type depth bounds. |

### 18.1 ResourceBounds

The `ResourceBounds` class exposes:

```python
bounds.get_min()
bounds.get_max()
```

Example:

```python
resources = circuit.get_resources()

gate_depth_bounds = resources.get_gate_depth()

print("Minimum gate depth:", gate_depth_bounds.get_min())
print("Maximum gate depth:", gate_depth_bounds.get_max())
```

### 18.2 Operation count bounds

```python
op_type_counts = resources.get_op_type_count()

for op_type, bounds in op_type_counts.items():
    print(
        op_type,
        "minimum:", bounds.get_min(),
        "maximum:", bounds.get_max()
    )
```

### 18.3 Operation depth bounds

```python
op_type_depths = resources.get_op_type_depth()

for op_type, bounds in op_type_depths.items():
    print(
        op_type,
        "minimum depth:", bounds.get_min(),
        "maximum depth:", bounds.get_max()
    )
```

### 18.4 Important API usage

The following methods do not accept an individual operation type:

```python
resources.get_op_type_count()
resources.get_op_type_depth()
```

Both methods return dictionaries.

The individual `OpType` must be used to access an entry from the returned dictionary.

---

## 19. Optimization Passes and Metric Changes

TKET provides optimization and decomposition passes that can significantly change circuit metrics.

Three passes were inspected and tested:

- `FullPeepholeOptimise`
- `SynthesiseTket`
- `DecomposeBoxes`

### 19.1 FullPeepholeOptimise

API:

```python
from pytket.passes import FullPeepholeOptimise

optimization_pass = FullPeepholeOptimise()
```

The pass performs peephole optimization and can resynthesize two- and three-qubit gate sequences.

Tested behavior:

| Metric | Before | After |
|---|---:|---:|
| Qubits | 3 | 3 |
| Total gates | 7 | 15 |
| 1-qubit gates | 4 | 8 |
| 2-qubit gates | 2 | 7 |
| 3-qubit gates | 1 | 0 |
| Circuit depth | 5 | 13 |
| Two-qubit depth | 2 | 7 |
| T count | 1 | 0 |
| TDG count | 1 | 0 |
| Combined T/TDG depth | 1 | 0 |
| SWAP count | 1 | 0 |
| CCX count | 1 | 0 |

The output contained TK1 and CX operations.

The pass returned:

```text
Pass apply result: True
```

This test demonstrates that optimization does not necessarily reduce every metric. The pass transformed the tested gate representation and increased the total gate count and depth.

### 19.2 SynthesiseTket

API:

```python
from pytket.passes import SynthesiseTket

optimization_pass = SynthesiseTket()
```

The pass optimizes and converts operations into a representation based on CX, TK1, and phase operations.

Tested behavior:

| Metric | Before | After |
|---|---:|---:|
| Qubits | 3 | 3 |
| Total gates | 7 | 18 |
| 1-qubit gates | 4 | 8 |
| 2-qubit gates | 2 | 10 |
| 3-qubit gates | 1 | 0 |
| Circuit depth | 5 | 16 |
| Two-qubit depth | 2 | 10 |
| T count | 1 | 0 |
| TDG count | 1 | 0 |
| Combined T/TDG depth | 1 | 0 |
| SWAP count | 1 | 0 |
| CCX count | 1 | 0 |

The output contained TK1 and CX operations.

The pass returned:

```text
Pass apply result: True
```

### 19.3 DecomposeBoxes

API:

```python
from pytket.passes import DecomposeBoxes

optimization_pass = DecomposeBoxes()
```

The pass is intended to decompose supported box operations.

In the tested circuit, no relevant box operation was present.

Result:

```text
Pass apply result: False
```

The circuit metrics remained unchanged.

| Metric | Before | After |
|---|---:|---:|
| Qubits | 3 | 3 |
| Total gates | 7 | 7 |
| 1-qubit gates | 4 | 4 |
| 2-qubit gates | 2 | 2 |
| 3-qubit gates | 1 | 1 |
| Circuit depth | 5 | 5 |
| Two-qubit depth | 2 | 2 |
| T count | 1 | 1 |
| TDG count | 1 | 1 |
| SWAP count | 1 | 1 |
| CCX count | 1 | 1 |

The `False` result indicates that the pass did not modify the tested circuit. It does not establish that the pass is unsupported.

### 19.4 Optimization metric collection recommendation

For every transpilation or optimization pass, collect metrics from both the input and output circuits.

Recommended metrics:

- Qubit count.
- Classical bit count.
- Total operation count.
- One-qubit gate count.
- Two-qubit gate count.
- Multi-qubit gate count.
- Gate count by type.
- Circuit depth.
- Two-qubit depth.
- Measurement count.
- SWAP count.
- T-count.
- TDG count.
- Combined T/TDG depth.
- Clifford count.

Do not assume that a successful optimization pass always reduces gate count or circuit depth.

---

## 20. Estimated Fidelity

**Classification: Not verified**

The inspected TKET circuit and resource APIs provide structural and resource metrics.

The tests did not establish a native circuit-level estimated fidelity metric.

Fidelity estimation generally requires additional information, such as:

- Target backend.
- Native gate set.
- Qubit connectivity.
- Gate error rates.
- Readout error rates.
- Noise model.
- Circuit-to-device mapping.

Therefore, estimated fidelity should not be reported as a native TKET metric based on the APIs inspected here.

If fidelity is required, it should be calculated by a separate backend-aware evaluation component.

---

## 21. Consolidated TKET Metrics Matrix

| Metric | Classification | TKET API / Calculation | Validation Status |
|---|---|---|---|
| Qubit count | Native API | `circuit.n_qubits` | Verified |
| Classical bit count | Native API | `circuit.n_bits` | Verified |
| Total operation count | Native API | `circuit.n_gates` | Verified |
| 1-qubit gate count | Native API | `circuit.n_1qb_gates()` | Verified |
| 2-qubit gate count | Native API | `circuit.n_2qb_gates()` | Verified |
| Multi-qubit gate count | Native API | `circuit.n_nqb_gates(size)` | Verified |
| Gate count by type | Native API | `n_gates_of_type()` / `get_op_type_count()` | Verified |
| Circuit depth | Native API | `circuit.depth()` | Verified |
| Two-qubit gate depth | Native API | `circuit.depth_2q()` | Verified |
| Operation-type depth | Native API | `circuit.depth_by_type()` | Verified |
| Measurement count | Native API | `n_gates_of_type(OpType.Measure)` | Verified |
| SWAP count | Native API | `n_gates_of_type(OpType.SWAP)` | Verified |
| T-count | Native API | `n_gates_of_type(OpType.T)` | Verified |
| TDG count | Native API | `n_gates_of_type(OpType.Tdg)` | Verified |
| Combined T/TDG count | Native API | Sum of T and TDG counts | Verified |
| Combined T/TDG depth | Native API | `depth_by_type({OpType.T, OpType.Tdg})` | Verified |
| Clifford count | Native API | `command.op.is_clifford()` with non-unitary exclusion | Verified with documented limitation |
| Resource gate-depth bounds | Native API | `get_gate_depth()` | Verified |
| Resource two-qubit-depth bounds | Native API | `get_two_qubit_gate_depth()` | Verified |
| Operation-type count bounds | Native API | `get_op_type_count()` | Verified |
| Operation-type depth bounds | Native API | `get_op_type_depth()` | Verified |
| Estimated fidelity | Not verified | No validated circuit-level API | Not verified |

---

## 22. Important Implementation Considerations

### 22.1 Recalculate metrics after transformations

Optimization passes can change operation types, gate counts, and depth.

Always calculate metrics from the actual output circuit.

### 22.2 Preserve separate T and TDG metrics

TKET exposes T and Tdg as distinct operation types.

Maintain separate counts and calculate combined T-count and combined T-depth explicitly when required.

### 22.3 Handle resource bounds correctly

`ResourceBounds` exposes minimum and maximum values.

Do not assume all resource bounds will always be equal.

### 22.4 Distinguish total operation count from unitary gate count

Measurements and barriers are represented as operations.

Do not use `Op.is_gate()` alone to determine whether an operation is unitary.

### 22.5 Handle Clifford classification conservatively

Use `Op.is_clifford()` rather than `Op.is_clifford_type()` for operation-level classification.

Exclude non-unitary operations before counting Clifford and non-Clifford gates.

Document the conservative nature of TKET's Clifford detection.

### 22.6 Preserve operation types and parameters

TK1 is a parameterized operation.

Its Clifford classification depends on its parameters. Do not classify all TK1 operations as Clifford or non-Clifford based only on their operation type.

---

## 23. Conclusion

TKET provides a comprehensive set of native circuit metrics through its `Circuit`, `Op`, and `ResourceData` APIs.

The most useful native interfaces for the benchmarking framework are:

```python
circuit.n_qubits
circuit.n_bits
circuit.n_gates
circuit.n_1qb_gates()
circuit.n_2qb_gates()
circuit.n_nqb_gates(size)
circuit.depth()
circuit.depth_2q()
circuit.depth_by_type(op_type)
circuit.n_gates_of_type(op_type)
circuit.get_resources()
```

The `ResourceData` interface additionally provides operation-type counts, operation-type depths, overall gate-depth bounds, and two-qubit gate-depth bounds.

Clifford classification is available through `Op.is_clifford()`, including parameter-aware classification for TK1 operations, subject to the documented conservative-detection limitation.

Estimated fidelity remains unverified and should be handled by a separate backend-aware evaluation component.

Overall, TKET provides strong native support for the structural and resource metrics required by the quantum transpiler benchmarking framework.
