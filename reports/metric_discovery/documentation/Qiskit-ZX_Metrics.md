
# Qiskit-ZX Transpiler Metrics Documentation

## 1. Overview

| Property | Details |
|---|---|
| Transpiler | Qiskit-ZX Transpiler |
| Distribution | `qiskit-zx-transpiler` |
| Version | `0.0.1` |
| Python version | `3.11.17` |
| Qiskit version | `2.5.2` |
| PyZX version | `0.10.7` |
| Python module | `zxpass` |
| Main pass | `zxpass.zxpass.ZXPass` |
| Plugin | `zxpass.plugin.ZXPlugin` |
| Implementation | Qiskit transpiler pass using PyZX and ZX-calculus |
| Environment | `transpiler-qiskit-zx` |

Qiskit-ZX provides a Qiskit transpiler optimization pass based on ZX-calculus.

It converts supported Qiskit circuit operations into PyZX circuit representations, performs ZX-calculus-based optimization, and reconstructs the optimized circuit as a Qiskit DAG.

The benchmarking framework should collect metrics from the resulting Qiskit circuit rather than treating Qiskit-ZX as an independent circuit-metrics provider.

---

## 2. Installation and Environment

Conda environment:

```bash
conda activate transpiler-qiskit-zx
```

Installed distributions:

```text
qiskit-zx-transpiler  0.0.1
qiskit                2.5.2
pyzx                  0.10.7
```

The distribution exposes the Python module `zxpass`.

The following imports were validated:

```python
import pyzx as zx
from zxpass.zxpass import ZXPass
from qiskit.transpiler import PassManager
```

The following module names were not found:

```text
qiskit_zx
qiskitzx
zx
```

Note that PyZX is imported as `pyzx`, not `zx`.

---

## 3. Public Transpiler API

### 3.1 ZXPass

Class:

```python
zxpass.zxpass.ZXPass
```

Inheritance:

```python
ZXPass(TransformationPass)
```

Constructor:

```python
ZXPass(optimize=None)
```

The optional `optimize` argument accepts a custom optimization function.

When omitted, the pass uses the internal `_optimize` implementation.

### 3.2 PassManager integration

```python
from qiskit.transpiler import PassManager
from zxpass.zxpass import ZXPass

pass_manager = PassManager([ZXPass()])
optimized_circuit = pass_manager.run(circuit)
```

The package also provides a Qiskit transpiler plugin:

```python
from zxpass.plugin import ZXPlugin

plugin = ZXPlugin()
pass_manager = plugin.pass_manager()
```

The plugin returns a pass manager containing `ZXPass`.

### 3.3 Main pass methods

| Method | Purpose |
|---|---|
| `__init__(optimize=None)` | Initializes the pass and selects the optimization function |
| `run(dag)` | Converts, optimizes, and reconstructs the Qiskit DAG |
| `name()` | Returns the pass name |
| `_dag_to_circuits_and_nodes(dag)` | Converts supported DAG operations into PyZX circuits while retaining unsupported nodes |
| `_recover_dag(...)` | Reconstructs a Qiskit DAG from optimized PyZX circuits and preserved nodes |
| `_optimize(c)` | Handles unitary and hybrid circuit optimization |
| `_optimize_unitary(c)` | Performs ZX-calculus optimization on a unitary PyZX circuit |
| `_is_unitary_gate(gate)` | Identifies non-unitary PyZX operations |
| `compute_output_permutation(g)` | Extracts output-to-input qubit permutation information |

Methods beginning with an underscore are internal implementation methods, not public metric APIs.

---

## 4. Internal Optimization Workflow

### 4.1 Conversion from Qiskit DAG to PyZX

The pass converts supported Qiskit operations using an internal `qiskit_gate_table`.

The mapping associates:

- Qiskit/OpenQASM operation names.
- Corresponding PyZX gate classes.
- Qiskit instruction classes.
- Expected qubit counts.
- Expected parameter counts.
- Adjoint information where applicable.

Supported operations include several single-qubit, controlled, parameterized, and multi-qubit gates.

Examples include:

- X, Y, Z, H
- S, Sdg, T, Tdg
- SX and SXdg
- RX, RY, RZ
- CX, CY, CZ
- SWAP
- Controlled rotations
- RXX and RZZ
- CCX, CSWAP, and CCZ

The actual supported set is defined by the installed version's `qiskit_gate_table`.

### 4.2 Handling of unsupported operations

Operations that cannot be converted into the PyZX representation remain as Qiskit DAG nodes.

The pass flushes the current PyZX circuit segment before retaining an unsupported operation.

This allows optimization of supported operations around unsupported operations without requiring the unsupported instruction to be converted.

### 4.3 Unitary optimization

The default `_optimize_unitary` workflow is:

1. Convert the PyZX circuit to a ZX graph.
2. Apply `zx.simplify.full_reduce()`.
3. Extract a PyZX circuit using `zx.extract.extract_circuit(..., up_to_perm=True)`.
4. Calculate the output qubit permutation.
5. Apply `basic_optimization()` with `do_swaps=False`.
6. Convert the output permutation into SWAP gates and prepend them.
7. Compare optimized and original PyZX gate-object counts.
8. Return the optimized circuit only if its gate count is strictly smaller.

Otherwise, the original circuit is retained.

The comparison is based on the number of PyZX gate objects, not a hardware-weighted cost function.

### 4.4 Hybrid circuit optimization

The default `_optimize` implementation handles non-unitary operations by splitting a circuit into unitary segments.

The following operations are explicitly treated as non-unitary boundaries:

- Measurement
- Reset
- Conditional gates

The optimizer:

1. Accumulates consecutive unitary gates.
2. Optimizes each unitary segment independently.
3. Flushes the segment when a non-unitary operation is encountered.
4. Preserves the non-unitary operation.
5. Continues with the next unitary segment.

This is a segment-based optimization approach, not a full hybrid-circuit ZX optimization.

### 4.5 Optimization safeguard

The default optimizer avoids increasing the number of gate objects.

The implementation also checks the reconstructed DAG's recursive size against the original DAG's recursive size. If the default optimizer produces a larger result, the original DAG is returned.

The custom optimizer path should not automatically be assumed to have identical safeguards.

---

## 5. Metric Availability and Classification

### Classification terminology

- **Native API:** Directly available through an API of the circuit representation used for measurement.
- **Derived:** Calculated by the benchmarking framework from circuit instructions or structural information.
- **Not verified:** No reliable implementation or runtime evidence has been established.
- **Not supported:** The inspected implementation does not provide the required functionality in the tested path.

Important distinction:

Qiskit-ZX does not expose a separate comprehensive circuit-metrics API. Most output metrics are obtained through Qiskit's `QuantumCircuit` APIs or derived from its instructions.

| Metric | Classification | Source / Calculation | Status |
|---|---|---|---|
| Qubit count | Native API | Qiskit `num_qubits` | Available |
| Classical-bit count | Native API | Qiskit `num_clbits` | Available |
| Total operation count | Native API | Qiskit `size()` | Available |
| 1-qubit gate count | Derived | Count output instructions with one qubit, excluding non-unitary operations and directives | Available |
| 2-qubit gate count | Derived | Count output instructions with two qubits, excluding non-unitary operations and directives | Available |
| 3+ qubit gate count | Derived | Count output instructions with three or more qubits | Available |
| Gate count by type | Native API | Qiskit `count_ops()` | Available |
| Circuit depth | Native API | Qiskit `depth()` | Available |
| Measurement count | Derived | Count output `measure` instructions | Available |
| Reset count | Derived | Count output `reset` instructions | Available |
| SWAP count | Derived | Count explicit output `swap` instructions | Available |
| T-count | Derived | Count output `t` and `tdg` instructions | Available |
| T-depth | Derived | Dependency-aware longest-path calculation with T/Tdg weight 1 and other supported unitary operations weight 0 | Requires validated implementation |
| Clifford count | Derived | Classify output operations using Qiskit Clifford conversion and known gate classifications | Requires validated implementation |
| Estimated fidelity | Not verified | No Qiskit-ZX fidelity-estimation API identified | Not verified |
| Output permutation | Internal API | `compute_output_permutation(g)` | Source inspected; restoration path not independently runtime-validated |

---

## 6. Metric Calculation Details

### 6.1 Qubit count

Classification: Native API

```python
num_qubits = optimized_circuit.num_qubits
```

This reports the number of qubits in the resulting Qiskit circuit.

### 6.2 Classical-bit count

Classification: Native API

```python
num_clbits = optimized_circuit.num_clbits
```

This reports the number of classical bits in the resulting Qiskit circuit.

### 6.3 Total operation count

Classification: Native API

```python
total_operations = optimized_circuit.size()
```

Qiskit's default `size()` behavior excludes directives such as barriers, while measurement and reset operations are included.

Control-flow containers are counted as top-level instructions. Their nested block operations are not automatically equivalent to the top-level count.

For static structural analysis of control-flow bodies, recursively inspect the blocks separately.

### 6.4 Single-qubit and two-qubit gate counts

Classification: Derived

The counts must be calculated from output instructions.

A recommended policy is:

- Count unitary gate instructions.
- Exclude measurement.
- Exclude reset.
- Exclude barriers and other directives.
- Exclude control-flow containers from ordinary gate-arity counts.
- Report three-or-more-qubit gates separately.

Example:

```python
from collections import Counter

arity_counts = Counter()

for instruction in optimized_circuit.data:
    operation = instruction.operation

    if operation.is_directive:
        continue

    if operation.is_control_flow:
        continue

    if operation.name in ("measure", "reset"):
        continue

    arity_counts[len(instruction.qubits)] += 1

one_qubit_count = arity_counts[1]
two_qubit_count = arity_counts[2]
three_or_more_qubit_count = sum(
    count
    for arity, count in arity_counts.items()
    if arity >= 3
)
```

This is a derived metric, not a native Qiskit-ZX metric.

### 6.5 Gate count by type

Classification: Native API (Qiskit output)

```python
gate_counts = optimized_circuit.count_ops()
```

Example:

```python
{
    "h": 2,
    "cx": 1,
    "t": 1
}
```

`count_ops()` reports instruction names and can include non-gate instructions such as measurement, reset, barriers, and control-flow operations.

The benchmark should preserve the raw instruction breakdown and calculate unitary gate-only counts separately.

### 6.6 Circuit depth

Classification: Native API (Qiskit output)

```python
depth = optimized_circuit.depth()
```

Qiskit calculates the circuit's critical-path depth.

The default depth calculation excludes directives such as barriers.

Control-flow depth requires special care because Qiskit's documentation warns that ordinary circuit depth is not well-defined for control-flow operations.

For consistent benchmarking, record the native Qiskit depth and flag circuits containing control flow.

### 6.7 Measurement count

Classification: Derived

```python
measurement_count = sum(
    instruction.operation.name == "measure"
    for instruction in optimized_circuit.data
)
```

Measurements are preserved in the tested hybrid-circuit path.

For control-flow circuits, nested measurement operations require recursive inspection if a structural total is desired.

### 6.8 Reset count

Classification: Derived

```python
reset_count = sum(
    instruction.operation.name == "reset"
    for instruction in optimized_circuit.data
)
```

Reset operations are preserved in the tested hybrid-circuit path.

### 6.9 SWAP count

Classification: Derived

```python
swap_count = sum(
    instruction.operation.name == "swap"
    for instruction in optimized_circuit.data
)
```

Count explicit SWAP instructions in the resulting circuit.

Do not count CSWAP as an ordinary SWAP.

The optimizer may:

- Preserve an existing SWAP.
- Convert three CX gates into one SWAP.
- Eliminate two consecutive SWAP gates.
- Introduce SWAP gates to restore an extracted output permutation.

The final output circuit is therefore the correct source for the post-optimization SWAP count.

### 6.10 T-count

Classification: Derived

```python
t_count = sum(
    instruction.operation.name in ("t", "tdg")
    for instruction in optimized_circuit.data
)
```

The metric counts explicit T and Tdg instructions in the resulting Qiskit circuit.

It does not count arbitrary rotations as T gates.

Important observation:

An input T gate may be represented differently after optimization. In one runtime test, a T gate was represented as an RZ instruction in the output circuit.

Therefore, pre-optimization T-count and post-optimization T-count must be calculated independently.

### 6.11 T-depth

Classification: Derived

Qiskit-ZX does not expose a dedicated T-depth metric.

A dependency-aware calculation can be applied to supported unitary circuits using Qiskit's instruction sequence.

The calculation must preserve dependencies through intervening non-T operations. Simply filtering the circuit to T and Tdg instructions before calculating depth can produce incorrect results.

A validated dependency-aware implementation is available from the Qiskit metrics investigation.

For Qiskit-ZX, apply that implementation to the resulting circuit and document the following limitations:

- Control-flow operations require recursive or path-aware treatment.
- Measurement and reset require an explicit policy.
- Directives must not be counted as T gates.
- T-depth is a derived benchmark metric, not a Qiskit-ZX native API.

### 6.12 Clifford count

Classification: Derived

Clifford count can be calculated by classifying output operations using Qiskit's `Clifford` representation.

However, conversion failure alone must not be treated as proof that an operation is non-Clifford.

Use three classification states:

- CLIFFORD: Conversion succeeds.
- NON_CLIFFORD: The operation is known and confirmed to be non-Clifford.
- UNKNOWN: The operation could not be classified reliably.

Directives, measurements, resets, and control-flow containers should not be counted as ordinary unitary Clifford gates.

If unknown operations occur, report the number of confirmed Clifford gates and the number of unclassified operations separately.

---

## 7. Runtime Validation

All tests were executed using:

```text
Python 3.11.17
Qiskit 2.5.2
PyZX 0.10.7
qiskit-zx-transpiler 0.0.1
```

### 7.1 Basic cancellation

| Test | Before | After | Result |
|---|---|---|---|
| H-H cancellation | 2 H | 0 gates | Equivalent |
| CX-CX cancellation | 2 CX | 0 gates | Equivalent |
| T-Tdg cancellation | 1 T + 1 Tdg | 0 gates | Equivalent |

All three tests passed unitary equivalence.

### 7.2 Gate preservation

| Test | Before | After | Result |
|---|---|---|---|
| SWAP | 1 SWAP | 1 SWAP | Equivalent |
| CCX | 1 CCX | 1 CCX | Equivalent |

The optimizer retained these compact multi-qubit gate representations because no smaller gate-object representation was obtained.

### 7.3 Mixed unitary circuit

Input operations:

```text
H, CX, T, CX, Tdg, H
```

Before:

```text
Size: 6
Depth: 5

Operations:
{
    "h": 2,
    "cx": 2,
    "t": 1,
    "tdg": 1
}
```

After:

```text
Size: 6
Depth: 5

Operations:
{
    "h": 2,
    "cx": 2,
    "t": 1,
    "tdg": 1
}
```

The instruction order changed, but unitary equivalence passed.

This demonstrates that an optimized result need not have a smaller size or depth.

### 7.4 Measurement and reset handling

Input:

```text
H, measure, X, reset, H
```

Before:

```text
Size: 5
Depth: 3

Operations:
{
    "h": 2,
    "measure": 1,
    "x": 1,
    "reset": 1
}
```

After:

```text
Size: 5
Depth: 3

Operations:
{
    "h": 2,
    "x": 1,
    "reset": 1,
    "measure": 1
}
```

All tested non-unitary operations remained present.

The measurement was moved later in the instruction sequence. This test confirms preservation of the operation, but does not establish equivalence of arbitrary dynamic-circuit behavior for every possible circuit.

### 7.5 Unsupported gate handling

An RYY operation was used between two H operations.

Before:

```text
Operations:
{
    "h": 2,
    "ryy": 1
}
```

After:

```text
Operations:
{
    "h": 2,
    "ryy": 1
}
```

The unsupported operation remained in the output circuit.

Unitary equivalence passed.

### 7.6 Conditional-gate handling

Five conditional cases were inspected.

| Test | Conditional body | Before | After |
|---|---|---|---|
| Supported conditional X | X | Preserved | Preserved |
| Supported conditional T | T | Preserved | Preserved |
| Multi-gate conditional | X, H | Preserved | Preserved |
| Non-empty else branch | X / H | Preserved | Preserved |
| Individual Clbit condition | X | Preserved | Preserved |

All five retained the top-level `if_else` operation and the same nested block operations.

Although the source implementation supports conversion of a restricted conditional structure into a PyZX `ConditionalGate`, these runtime tests did not demonstrate optimization within conditional bodies.

Do not claim general conditional-body optimization based only on the source conversion logic.

### 7.7 CX-to-SWAP transformation

Three CX gates implementing a SWAP were transformed into one SWAP.

Before:

```text
Operations:
{
    "cx": 3
}

Size: 3
Depth: 3
```

After:

```text
Operations:
{
    "swap": 1
}

Size: 1
Depth: 1
```

Unitary equivalence passed.

### 7.8 Consecutive SWAP cancellation

Before:

```text
Operations:
{
    "swap": 2
}

Size: 2
Depth: 2
```

After:

```text
Operations: {}

Size: 0
Depth: 0
```

Unitary equivalence passed.

### 7.9 SWAP-equivalent sequence followed by CX

Before:

```text
Operations:
{
    "cx": 4
}

Size: 4
Depth: 4
```

After:

```text
Operations:
{
    "cx": 2
}

Size: 2
Depth: 2
```

Unitary equivalence passed.

### 7.10 SWAP pattern with surrounding gates

Before:

```text
Operations:
{
    "cx": 3,
    "h": 1,
    "t": 1
}

Size: 5
Depth: 4
```

After:

```text
Operations:
{
    "swap": 1,
    "h": 1,
    "rz": 1
}

Size: 3
Depth: 2
```

Unitary equivalence passed.

This test demonstrates that the output gate basis can differ from the input gate basis.

### 7.11 Two consecutive CX-based SWAPs

Before:

```text
Operations:
{
    "cx": 6
}

Size: 6
Depth: 6
```

After:

```text
Operations: {}

Size: 0
Depth: 0
```

Unitary equivalence passed.

---

## 8. Output-Permutation Handling

The source implementation uses:

```python
compute_output_permutation(g)
```

The helper calculates the mapping between output and input qubit indices after ZX extraction.

The optimizer then converts the permutation into SWAP gates and prepends those gates to the optimized PyZX circuit.

This is intended to preserve the logical output-qubit ordering when extraction is performed with:

```python
zx.extract.extract_circuit(g, up_to_perm=True)
```

The source implementation was inspected.

However, the runtime tests did not independently demonstrate a nontrivial output permutation requiring restoration.

Therefore:

- Source-level implementation: Verified.
- Independent runtime validation of a nontrivial permutation-restoration case: Not verified.

Do not claim that this specific restoration path passed runtime validation.

---

## 9. Benchmarking Recommendations

### 9.1 Collect metrics before and after optimization

The benchmarking framework should collect the same metrics from both circuits.

Recommended metrics:

```text
num_qubits
num_clbits
total_operations
one_qubit_gate_count
two_qubit_gate_count
three_or_more_qubit_gate_count
gate_counts_by_type
circuit_depth
measurement_count
reset_count
swap_count
t_count
t_depth
clifford_count
```

Fidelity estimation should remain unavailable unless a separate validated fidelity model is implemented.

### 9.2 Use the resulting Qiskit circuit

The benchmark should use the output of:

```python
optimized_circuit = PassManager([ZXPass()]).run(input_circuit)
```

The resulting Qiskit circuit is the authoritative representation for post-optimization metric collection.

### 9.3 Do not assume all metrics improve

The runtime tests show that:

- Gate count can decrease substantially.
- Circuit depth can decrease.
- Gate types can change.
- T gates can become rotation gates.
- Unsupported gates can remain unchanged.
- Some circuits can retain their original size and depth.
- Measurement and reset operations can remain present.

Therefore, the benchmarking framework must calculate every metric independently rather than infer improvements from the total gate-count reduction.

### 9.4 Keep gate arity separate

Do not classify all multi-qubit operations as two-qubit gates.

For example:

- CX: two-qubit gate.
- SWAP: two-qubit gate.
- CCX: three-qubit gate.
- CSWAP: three-qubit gate.
- CCZ: three-qubit gate.

Report three-or-more-qubit gates separately.

---

## 10. Limitations and Cautions

1. Qiskit-ZX does not provide an independent comprehensive circuit-metrics API.
2. Most metrics are collected through Qiskit APIs or derived from the output circuit.
3. The default optimizer uses gate-object count as its acceptance criterion, not a hardware-weighted cost.
4. A smaller gate count does not necessarily imply a better hardware implementation.
5. Circuit depth is obtained from Qiskit and has control-flow limitations.
6. T-count must be calculated from the output circuit because gate representations can change.
7. T-depth requires a dependency-aware calculation.
8. Clifford count requires reliable operation classification.
9. Measurement and reset preservation was validated on the tested hybrid circuit, not every possible dynamic circuit.
10. Conditional structures remained unchanged in all tested runtime cases.
11. Output-permutation restoration was inspected in source but not independently validated using a nontrivial runtime case.
12. No Qiskit-ZX fidelity-estimation API was identified.
13. Custom optimization functions may not follow all safeguards of the default optimizer.

---

## 11. Final Metric Classification Summary

| Metric | Classification |
|---|---|
| Qubit count | Native API |
| Classical-bit count | Native API |
| Total operation count | Native API |
| 1-qubit gate count | Derived |
| 2-qubit gate count | Derived |
| 3+ qubit gate count | Derived |
| Gate count by type | Native API |
| Circuit depth | Native API |
| Measurement count | Derived |
| Reset count | Derived |
| SWAP count | Derived |
| T-count | Derived |
| T-depth | Derived |
| Clifford count | Derived |
| Estimated fidelity | Not verified |
| Output permutation | Internal API; runtime restoration not independently verified |

**Overall conclusion:**

Qiskit-ZX is a Qiskit transpiler optimization pass based on ZX-calculus and PyZX. It can perform gate cancellation, gate-basis transformations, SWAP simplification, and circuit-depth reduction while retaining unsupported and tested non-unitary operations.

For benchmarking purposes, Qiskit-ZX should be evaluated by collecting metrics from the input and resulting Qiskit circuits. Its optimization behavior and resulting circuit metrics are more informative than treating it as a standalone metrics provider.
