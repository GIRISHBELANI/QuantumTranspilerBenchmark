
# qBraid Metrics Discovery

## 1. Overview

**Framework:** qBraid  
**Package version:** `0.13.1.dev0` (reported by package metadata; `qbraid.__version__` returned `0.13.1.dev`)  
**Python version:** `3.11.17`  
**Conda environment:** `transpiler-qbraid`  
**Primary dependency inspected:** PyQASM `1.3.0`

qBraid provides a platform-agnostic quantum program framework with program wrappers, program-type detection, conversion graphs, and transpilation utilities.

The investigation focused on identifying circuit metrics exposed by qBraid and determining which metrics can be derived from its OpenQASM representations.

The primary validated path uses the qBraid OpenQASM 2/3 program wrappers backed by PyQASM.

An important distinction is that qBraid's `transpile()` operation performs program-format conversion through registered conversion paths. The tested conversion did not perform circuit optimization.

### Investigation scope

The following areas were inspected:

- qBraid public transpiler API.
- Default conversion graph and registered conversion edges.
- OpenQASM 2, OpenQASM 3, and IonQ program wrappers.
- `GateModelProgram` base class.
- PyQASM circuit properties and depth implementation.
- PyQASM unrolling and AST visitor implementation.
- Runtime metric extraction using representative OpenQASM circuits.
- Before-and-after metric comparison for a qBraid conversion.

---

## 2. qBraid Transpiler API

The public API inspected under `qbraid.transpiler` includes:

| API | Description |
|---|---|
| `Conversion` | Defines a conversion between registered program types. |
| `ConversionGraph` | Stores registered program types and conversion edges. |
| `ConversionScheme` | Provides conversion scheme functionality. |
| `translate()` | Applies a sequence of program conversions. |
| `transpile()` | Finds and applies a conversion path to a target program type. |

### 2.1 `transpile()` behavior

The inspected implementation of `transpile()` follows this general process:

1. Identifies the input program's registered type.
2. Determines a conversion path to the requested target.
3. Searches for available conversion paths, subject to path-attempt and path-depth settings.
4. Deep-copies the input program.
5. Applies the selected conversion functions sequentially.
6. Returns the converted program.

The function does not independently invoke a general circuit optimization pass.

The `translate()` function chains calls to `transpile()`.

**Benchmarking implication:** qBraid should not automatically be treated as a circuit optimizer. A particular conversion may transform or simplify a circuit, but that behavior must be established by inspecting the underlying conversion function and comparing the resulting circuit.

---

## 3. Default Conversion Graph

The default conversion graph was inspected using:

```python
from qbraid.transpiler import ConversionGraph

graph = ConversionGraph()

print(graph.nodes())
print(graph.edges())
```

### 3.1 Registered nodes

The following program types were registered:

```text
openqasm3
ionq
qasm3
qasm2
qubo
qasm2_kirin
gst
```

### 3.2 Registered conversion edges

| Source | Target | Native | Weight |
|---|---|---|---:|
| `openqasm3` | `ionq` | True | 0.25 |
| `openqasm3` | `qasm3` | True | 0.25 |
| `qasm3` | `ionq` | True | 0.25 |
| `qasm3` | `openqasm3` | True | 0.25 |

There are four registered conversion edges.

The presence of a node in the graph does not necessarily mean that it has an incoming or outgoing conversion path.

### 3.3 Conversion implementation

Each registered edge uses a `Conversion.convert()` wrapper.

The inspected implementation:

1. Identifies the input program's package alias.
2. Verifies that the input type matches the expected source type.
3. Raises `ValueError` if the input type does not match.
4. Calls the edge's underlying `conversion_func`.

All four inspected edges have:

- `native=True`
- `weight=0.25`

The `native` flag describes the registered conversion. It does not indicate that qBraid has a native circuit-metric implementation.

The graph weight is conversion metadata and must not be interpreted as circuit fidelity, optimization quality, or execution performance.

### 3.4 Conversion validation

The following conversion path was tested:

```python
from qbraid.transpiler import transpile

ast_program = transpile(source, "openqasm3")
qasm3_program = transpile(ast_program, "qasm3")
```

The input was supplied as an OpenQASM 3 source string.

The conversion produced an OpenQASM 3 AST and subsequently a QASM3 string.

The tested circuit's operation structure and extracted metrics remained unchanged.

**Conclusion:** the tested conversion is a representation conversion, not an optimization pass.

---

## 4. Program Wrapper APIs

The following qBraid program wrappers were inspected:

- `OpenQasm2Program`
- `OpenQasm3Program`
- `IonQProgram`

### 4.1 OpenQASM 2 wrapper

Module:

```text
qbraid.programs.gate_model.qasm2
```

Relevant properties:

| Property | Implementation | Description |
|---|---|---|
| `num_qubits` | `self._module.num_qubits` | Number of qubits |
| `num_clbits` | `self._module.num_clbits` | Number of classical bits |
| `depth` | `self._module.depth(decompose_native_gates=False)` | Circuit critical-path depth |
| `qubits` | `self._module._qubit_registers` | Qubit register information |
| `unitary()` | PyQASM-backed implementation | Calculates circuit unitary |
| `serialize()` | `pyqasm.dumps(self.module)` | Serializes as QASM2 |

The wrapper delegates qubit count, classical-bit count, and depth to PyQASM.

### 4.2 OpenQASM 3 wrapper

Module:

```text
qbraid.programs.gate_model.qasm3
```

Relevant properties:

| Property | Implementation | Description |
|---|---|---|
| `num_qubits` | `self._module.num_qubits` | Number of qubits |
| `num_clbits` | `self._module.num_clbits` | Number of classical bits |
| `depth` | `self._module.depth(decompose_native_gates=False)` | Unrolled circuit critical-path depth |
| `qubits` | `self._module._qubit_registers` | Qubit register information |
| `unitary()` | PyQASM-backed implementation | Calculates circuit unitary |
| `serialize()` | `pyqasm.dumps(self.module)` | Serializes as QASM3 |

The OpenQASM 3 wrapper explicitly documents its depth property as the depth of the unrolled circuit.

### 4.3 IonQ wrapper

Module:

```text
qbraid.programs.gate_model.ionq
```

Relevant properties:

| Property | Implementation | Description |
|---|---|---|
| `num_qubits` | `len(self.qubits)` | Number of qubits |
| `num_clbits` | Returns `0` | Representation-specific classical-bit count |
| `depth` | Raises `NotImplementedError` | Not implemented |
| `qubits` | `list(range(self.program["qubits"]))` | Integer qubit identifiers |
| `unitary()` | Available | Calculates circuit unitary |
| `serialize()` | JSON serialization | Serializes IonQ program |

**Important limitation:** IonQ's `num_clbits = 0` is specific to the IonQ representation. It must not be generalized to OpenQASM programs or interpreted as proof that every quantum program has no classical bits.

Similarly, the unavailable IonQ depth property does not mean that qBraid cannot report depth for other program types.

### 4.4 Wrapper API comparison

| Metric/API | OpenQASM 2 | OpenQASM 3 | IonQ |
|---|---|---|---|
| Qubit count | Available | Available | Available |
| Classical-bit count | Available | Available | Returns 0 |
| Depth | Available | Available | Not implemented |
| Qubit information | Register dictionary | Register dictionary | Integer list |
| Unitary calculation | Available | Available | Available |
| Serialization | QASM2 | QASM3 | IonQ JSON |

The detailed metric validation in this document applies primarily to the OpenQASM 2/3 path.

Other qBraid wrappers may have different capabilities. Optional SDK dependencies were absent from the inspected environment, so the capabilities of those wrappers were not exhaustively validated.

---

## 5. PyQASM Metric Implementation

qBraid's OpenQASM 2/3 wrappers delegate several properties to PyQASM.

The inspected PyQASM module classes include:

- `Qasm2Module`
- `Qasm3Module`

### 5.1 Native module properties

The following properties and methods were identified:

| API | Description |
|---|---|
| `num_qubits` | Number of qubits |
| `num_clbits` | Number of classical bits |
| `depth()` | Circuit depth |
| `has_measurements()` | Checks for measurements |
| `unroll()` | Unrolls the program |
| `unrolled_ast` | Returns the unrolled OpenQASM AST |
| `validate()` | Validates the module |

The qBraid wrappers expose `num_qubits`, `num_clbits`, and `depth` through their own properties.

### 5.2 Depth implementation

The PyQASM method has the following signature:

```python
depth(decompose_native_gates=True)
```

Its implementation:

1. Copies the module.
2. Resets qubit and classical-bit depth tracking.
3. Sets the native-gate decomposition option.
4. Unrolls the program.
5. Calculates the maximum tracked depth across qubits and classical bits.

The qBraid OpenQASM wrappers call:

```python
self._module.depth(decompose_native_gates=False)
```

Therefore, the wrapper's reported depth corresponds to:

```python
module.depth(decompose_native_gates=False)
```

### 5.3 Depth interpretation

Two depth measurements are available through PyQASM:

| Setting | Interpretation |
|---|---|
| `depth(False)` | Depth with native-gate decomposition disabled |
| `depth(True)` | Depth after native-gate decomposition |

These measurements can differ substantially for gates that decompose into multiple operations.

For example, a CSWAP gate was tested:

| Measurement | Result |
|---|---:|
| `depth(False)` | 1 |
| `depth(True)` | 13 |
| Unrolled AST gate count | 17 |

For two sequential CSWAP gates:

| Measurement | Result |
|---|---:|
| `depth(False)` | 2 |
| `depth(True)` | 26 |
| Unrolled AST gate count | 34 |

The wrapper's ordinary depth property uses the first measurement.

**Important:** Neither measurement is T-depth. T-depth requires tracking the scheduling of T and Tdg gates across parallel circuit layers.

---

## 6. Unrolled AST and Gate Extraction

PyQASM provides an unrolled OpenQASM AST through:

```python
module.unroll()
ast = module.unrolled_ast
```

The unrolled AST contains different statement types, including:

- `QuantumGate`
- `QuantumMeasurementStatement`
- `QuantumReset`
- `QuantumBarrier`
- `BranchingStatement`
- `ForInLoop`
- `WhileLoop`
- Declaration and include statements

Declarations and include statements must not be counted as circuit operations.

### 6.1 Gate extraction

For unrolled gate statements:

```python
stmt.name.name
```

provides the normalized gate name.

The gate's operand list can be inspected using:

```python
len(stmt.qubits)
```

The operand count can be used to derive gate arity.

Suggested classification:

| Operand count | Classification |
|---:|---|
| 1 | Single-qubit gate |
| 2 | Two-qubit gate |
| 3 or more | Multi-qubit gate |

Controls are included in the normalized operand list in the tested cases.

This is important for controlled gates such as CX and CCX.

### 6.2 Gate broadcasting

Register-wide operations are expanded into individual gate nodes.

For example:

```qasm
qubit[2] q;
h q;
```

produces two H gate nodes, each acting on one qubit.

Therefore, gate counts derived from the unrolled AST represent individual gate applications rather than source-level gate statements.

### 6.3 Custom gates

Custom gate definitions are recursively expanded into their constituent operations in the tested path.

Example:

```qasm
gate mygate a {
    h a;
    t a;
}

mygate q;
```

The resulting unrolled AST contains:

- One H gate
- One T gate

The custom gate invocation is not retained as a single gate node in this tested case.

### 6.4 Controlled gates

Controlled operations are normalized during unrolling.

For example:

```qasm
ctrl @ x q[0], q[1];
```

was represented as a CX gate with two operands.

Similarly:

```qasm
ctrl(2) @ x q[0], q[1], q[2];
```

was represented as a CCX gate with three operands.

### 6.5 Negative controls

Negative controls can introduce additional X operations during unrolling.

For example:

```qasm
negctrl @ x q[0], q[1];
```

was expanded into:

- X
- CX
- X

Therefore, derived gate counts must be based on the unrolled AST rather than only the original source statements.

### 6.6 Multi-qubit decomposition

A CSWAP operation was expanded into a sequence containing CX, H, T, and Tdg gates.

The tested decomposition produced 17 gate nodes.

Consequently:

- An explicit SWAP count is not the same as a count of all SWAP-equivalent operations.
- A CSWAP does not remain a single three-qubit gate after decomposition.
- T-count can increase when multi-qubit operations are decomposed.

The decomposition setting must be recorded alongside derived metrics.

---

## 7. Measurement, Reset, and Barrier Handling

### 7.1 Measurements

PyQASM represents measurements using:

```python
QuantumMeasurementStatement
```

Register-wide measurements are expanded into individual measurement statements.

Example:

```qasm
qubit[3] q;
bit[3] c;

c = measure q;
```

The unrolled AST contains three measurement statements.

Therefore, measurement count can be derived by counting `QuantumMeasurementStatement` nodes.

The number of measurement statements should not be confused with the number of classical bits or measured qubits in every possible circuit representation.

### 7.2 Reset operations

Reset operations are represented separately using:

```python
QuantumReset
```

Register-wide reset operations are expanded into individual reset statements.

Reset operations should be tracked separately and excluded from unitary gate counts.

### 7.3 Barriers

Barriers are represented using:

```python
QuantumBarrier
```

Barriers are not quantum gates and should be excluded from gate counts.

The barrier's depth-tracking behavior is separate from ordinary gate counting.

---

## 8. Control Flow and Structural Counting

PyQASM supports control-flow statements such as:

- `BranchingStatement`
- `ForInLoop`
- `WhileLoop`

These statements require special treatment when extracting metrics.

### 8.1 Conditional branches

A conditional statement can contain gates and measurements in nested branches.

A recursive AST traversal is required to find gate and measurement statements inside nested branches.

In the tested conditional examples:

- Both branches were represented in the AST.
- A structural count included gates from both branches.
- The measurement statement was counted separately.

This count represents the static AST structure, not the number of gates executed at runtime.

Only one conditional branch may execute during a particular program execution.

### 8.2 Bounded loops

The tested bounded `for` loops were expanded into individual operations.

For example, a loop with three iterations containing an H gate produced three H gate nodes.

A loop containing H and CX operations over three iterations produced:

- Three H gates
- Three CX gates

### 8.3 Control-flow limitations

The following distinctions must be maintained:

| Scenario | Treatment |
|---|---|
| Ordinary gates | Count unrolled gate nodes |
| Nested conditionals | Recursively traverse branches |
| Conditional structural count | Count gates in both branches |
| Tested bounded loops | Count expanded operations |
| While loops and more complex control flow | Not fully validated |

For reproducible benchmarking, document whether metrics are based on static AST structure or actual runtime execution.

The recommended approach is to use static structural counts for the common metric layer and explicitly label them as such.

---

## 9. Runtime Validation

The following representative OpenQASM 3 circuit was used:

```qasm
OPENQASM 3.0;
include "stdgates.inc";

qubit[2] q;
bit[2] c;

h q[0];
cx q[0],q[1];
t q[1];
swap q[0],q[1];

c = measure q;
reset q[1];
```

### 9.1 Initial runtime results

| Metric | Result |
|---|---:|
| Qubits | 2 |
| Classical bits | 2 |
| Depth without decomposition | 5 |
| Depth with decomposition | 5 |
| Measurement presence | True |

The unrolled AST contained the expected H, CX, T, SWAP, measurement, and reset statement types.

### 9.2 Additional test cases

| Test case | Main observation |
|---|---|
| Register-wide H | Expanded into one H node per qubit |
| Custom gate | Expanded into its constituent gates |
| Controlled X | Normalized into CX |
| Register measurement | Expanded into individual measurement statements |
| CCX | Retained as a three-operand CCX in the tested case |
| Negative control | Introduced additional X gates |
| CSWAP | Decomposed into 17 gate nodes |
| Explicit SWAP | Retained as an explicit SWAP node |
| Nested conditional | Required recursive AST traversal |
| Bounded loop | Expanded into individual gate nodes |

### 9.3 qBraid conversion validation

The following input circuit was used to validate the qBraid conversion path:

```qasm
OPENQASM 3.0;
include "stdgates.inc";

qubit[3] q;

h q[0];
cx q[0], q[1];
cswap q[0], q[1], q[2];
t q[2];
```

The circuit was inspected before and after conversion from an OpenQASM 3 AST to a QASM3 string.

| Metric | Before conversion | After conversion |
|---|---:|---:|
| Qubits | 3 | 3 |
| Classical bits | 0 | 0 |
| Depth without decomposition | 4 | 4 |
| Depth with decomposition | 16 | 16 |
| Unrolled gate count | 20 | 20 |
| Measurement count | 0 | 0 |

Gate breakdown in both cases:

```python
{
    'h': 3,
    'cx': 9,
    'tdg': 3,
    't': 5
}
```

The operation structure and extracted metrics were identical.

**Conclusion:** the tested qBraid conversion preserved the circuit representation and did not optimize the circuit.

---

## 10. Metric Availability and Classification

The following table summarizes metric availability for the validated OpenQASM 2/3 and PyQASM path.

| Metric | Classification | Extraction method / API | Notes |
|---|---|---|---|
| Qubit count | Native API | `program.num_qubits` | Delegates to PyQASM |
| Classical-bit count | Native API | `program.num_clbits` | Delegates to PyQASM |
| Total operation count | Derived | Recursive count of unrolled `QuantumGate` nodes | Static structural gate count |
| 1-qubit gate count | Derived | Count gates with one effective operand | Based on unrolled AST |
| 2-qubit gate count | Derived | Count gates with two effective operands | Based on unrolled AST |
| Gate count by type | Derived | Group by `stmt.name.name` | Based on normalized unrolled gate names |
| Circuit depth | Native API | `program.depth` | PyQASM `depth(False)` |
| Measurement count | Derived | Count `QuantumMeasurementStatement` nodes | Register measurements are expanded |
| SWAP count | Derived | Count explicit `swap` gate nodes | Decomposed CSWAP is not counted as explicit SWAP |
| T-count | Derived | Count `t` and `tdg` gate nodes | Depends on decomposition setting |
| T-depth | Not verified | No validated API identified | Ordinary circuit depth is not T-depth |
| Clifford count | Not verified | No validated API identified | Requires a consistent gate-classification policy |
| Estimated fidelity | Not verified | No validated API identified | Unitary calculation is not fidelity estimation |

### 10.1 Multi-qubit gates

Do not force gates with three or more operands into the two-qubit category.

For example:

- CCX is a three-qubit gate.
- CSWAP is a three-qubit gate before decomposition.

The common metric layer should preserve multi-qubit gate counts or an arity histogram.

### 10.2 Reset and barrier handling

Reset and barrier statements must be handled separately from unitary gate counts.

They should not be silently included in the total gate count.

### 10.3 Metric extraction policy

For consistent benchmarking:

1. Preserve the original source circuit.
2. Record the conversion or transpilation output.
3. Unroll the resulting OpenQASM program.
4. Extract structural metrics from the unrolled AST.
5. Record the decomposition setting.
6. Keep native wrapper metrics separate from derived AST metrics.
7. Preserve the distinction between static structural counts and runtime execution counts.

---

## 11. Limitations and Unverified Areas

The following limitations were identified:

1. **SDK wrapper coverage:** Optional SDK dependencies such as Qiskit, Cirq, Braket, PennyLane, PyQuil, pytket, CUDA-Q, and others were not installed in the inspected environment. Their concrete wrapper implementations were therefore not exhaustively validated.

2. **IonQ depth:** `IonQProgram.depth` explicitly raises `NotImplementedError`.

3. **IonQ classical bits:** The IonQ wrapper returns zero classical bits. This is representation-specific.

4. **T-depth:** No validated native T-depth implementation was identified.

5. **Clifford count:** No validated native Clifford-count implementation was identified.

6. **Estimated fidelity:** No fidelity-estimation API was identified. The availability of `unitary()` does not establish fidelity estimation.

7. **Control flow:** Bounded loops and nested conditional structures were tested, but more complex control flow, particularly while-loop behavior, was not fully validated.

8. **Depth semantics:** The qBraid wrapper uses PyQASM's `depth(False)`. The decomposed depth can differ and must be recorded separately when used.

9. **Conversion behavior:** The tested QASM3 conversion preserved the circuit. Other registered conversions may have different behavior and should be inspected independently.

10. **Conversion graph scope:** Registered graph nodes do not necessarily have conversion paths. Only the four listed edges were observed in the inspected default graph.

---

## 12. Recommendations for Benchmark Integration

For the Quantum Transpiler Benchmark application, the following approach is recommended.

### 12.1 Adapter design

Use the qBraid OpenQASM wrapper for native properties and PyQASM's unrolled AST for derived metrics.

Suggested extraction flow:

```text
Input OpenQASM program
        |
        v
qBraid OpenQASM wrapper
        |
        +--> Native qubit count
        |
        +--> Native classical-bit count
        |
        +--> Native circuit depth
        |
        v
PyQASM unrolling
        |
        v
Unrolled OpenQASM AST
        |
        +--> Total gate count
        |
        +--> 1-qubit gate count
        |
        +--> 2-qubit gate count
        |
        +--> Gate count by type
        |
        +--> Measurement count
        |
        +--> SWAP count
        |
        +--> T-count
        |
        v
Normalized metric record
```

### 12.2 Preserve metric provenance

Every extracted metric should retain its source and classification.

For example:

| Metric | Source | Classification |
|---|---|---|
| Qubit count | qBraid wrapper / PyQASM | Native API |
| Circuit depth | qBraid wrapper / PyQASM | Native API |
| Gate count | PyQASM unrolled AST | Derived |
| Measurement count | PyQASM unrolled AST | Derived |
| T-count | PyQASM unrolled AST | Derived |

### 12.3 Record decomposition settings

At minimum, preserve:

```python
{
    "depth_native_decomposition_disabled": module.depth(
        decompose_native_gates=False
    ),
    "depth_native_decomposition_enabled": module.depth(
        decompose_native_gates=True
    )
}
```

Use clear field names so that the two depth values cannot be confused.

### 12.4 Keep conversion separate from optimization

The qBraid adapter should not report an optimization improvement merely because a program was converted to another supported representation.

Before-and-after circuit metrics should be compared to determine whether the underlying conversion actually changed the circuit.

---

## 13. Final Assessment

qBraid provides useful circuit metric access through its OpenQASM 2/3 wrappers, with PyQASM serving as the underlying implementation for qubit count, classical-bit count, depth, unrolling, and AST representation.

Additional gate-level metrics can be derived reliably from the unrolled AST for the tested circuit constructs.

However, qBraid's general transpilation interface is primarily a program conversion mechanism in the inspected implementation. It should not be assumed to perform circuit optimization.

**Overall assessment:** qBraid is suitable as an OpenQASM program representation and metric-extraction adapter for the tested path. Its metrics should be classified as native wrapper properties or PyQASM-derived values, with explicit documentation of decomposition settings and control-flow counting semantics.
