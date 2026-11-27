
# staq Transpiler Metrics Documentation

## 1. Overview

This document describes the circuit metrics available through the Python bindings of **staq**, the OpenQASM compiler and optimizer developed by SoftwareQ.

The objective is to identify:
- Metrics directly exposed by staq.
- Metrics that must be derived by the benchmarking framework.
- Metrics that are not exposed or have not been verified.
- The procedure for collecting circuit metrics before and after compilation.

The investigation uses the `pystaq` Python extension and its `Program.get_resources()` method.

---

## 2. Environment and Installation

### Python Environment

| Property | Value |
|---|---|
| Conda environment | `transpiler-staq` |
| Python version | 3.11.17 |
| Python binding | `pystaq` |
| Binding type | Compiled pybind11 extension |
| Module location | `/home/cdac/anaconda3/envs/transpiler-staq/lib/python3.11/site-packages/pystaq.cpython-311-x86_64-linux-gnu.so` |

### Import Verification

```python
import pystaq

print(pystaq.__file__)
```

The `staq` module and a Python distribution named `staq` were not found. The installed Python interface is provided by the compiled `pystaq` extension.

---

## 3. Available Python API

### 3.1 Module-Level Functions

The following public members were identified:

| API | Description |
|---|---|
| `parse_file()` | Parse an OpenQASM program from a file |
| `parse_str()` | Parse an OpenQASM program from a string |
| `compile()` | Compile and optimize an OpenQASM program |
| `desugar()` | Expand gates applied to registers |
| `simplify()` | Apply basic circuit simplifications |
| `inline()` | Inline OpenQASM source code |
| `rotation_fold()` | Reduce small-angle rotation gates |
| `cnot_resynth()` | Re-synthesize CNOT-dihedral subcircuits |
| `qasm_synth()` | Replace RX/RY/RZ gates with grid-synthesis approximations |
| `grid_synth()` | Approximate Z-rotation angles |
| `synthesize_oracles()` | Synthesize oracles declared by Verilog files |
| `map()` | Map a circuit to a physical device |
| `lattice_surgery()` | Compile OpenQASM 2.0 into lattice-surgery instructions |

### 3.2 Program Class

The `Program` class exposes the following public methods:

| Method | Description |
|---|---|
| `get_resources()` | Return circuit resource statistics |
| `to_cirq()` | Return the Cirq representation |
| `to_ionq()` | Return the IonQ representation |
| `to_json()` | Return the JSON representation |
| `to_projectq()` | Return the ProjectQ representation |
| `to_qsharp()` | Return the Q# representation |
| `to_quil()` | Return the Quil representation |

No separate public properties for gate count, circuit depth, T-depth, or qubit count were identified.

### 3.3 Resource Statistics API

The primary metrics interface is:

```python
Program.get_resources(
    box_gates=False,
    unbox_qelib=False,
    no_merge_dagger=False
) -> str
```

Description:

Returns a string containing circuit resource statistics.

Example:

```text
Resources used:
  depth: 3
  measurement: 2
  cx: 1
  h: 1
  cbits: 2
  qubits: 2
```

The returned string contains:
- Circuit depth.
- Qubit count.
- Classical bit count, when present.
- Individual gate-type counts.
- Measurement count, when present.
- Other resource entries such as barriers.

**Important:** The return value is a string, not a structured dictionary. The benchmarking framework must parse and normalize the output.

---

## 4. Metric Classification

### 4.1 Classification Legend

| Classification | Meaning |
|---|---|
| Native API | Directly exposed by the transpiler API |
| Native estimate | Estimated internally by the transpiler |
| External | Obtained using an external library or tool |
| Derived | Calculated by the benchmarking framework from available information |
| Not verified | No reliable implementation or API evidence established |
| Not supported | The inspected API does not expose the required information |

### 4.2 Metrics Matrix

| Metric | Classification | staq API / Implementation |
|---|---|---|
| Qubit count | Native API | `get_resources()` → `qubits` |
| Classical bit count | Native API | `get_resources()` → `cbits` |
| Total gate count | Derived | Sum recognized gate-type counts, excluding measurements and barriers |
| 1-qubit gate count | Derived | Sum counts of recognized single-qubit gates |
| 2-qubit gate count | Derived | Sum counts of recognized two-qubit gates |
| Gate count by type | Native API | Individual gate entries in resource report |
| Circuit depth | Native API | `get_resources()` → `depth` |
| Measurement count | Native API | `get_resources()` → `measurement` |
| SWAP count | Native API | `get_resources()` → `swap` |
| T-count | Native API | `get_resources()` → `t`; combines T and TDG by default |
| Separate T / TDG counts | Native API | `get_resources(no_merge_dagger=True)` |
| T-depth | Not supported | No native T-depth property or report entry identified |
| Clifford count | Derived | Requires a defined gate basis and gate classification |
| Estimated fidelity | Not verified | No circuit-level fidelity estimate identified |

---

## 5. Detailed Metric Analysis

### 5.1 Qubit Count

**Classification: Native API**

The resource report directly provides the number of qubits.

Example:

```text
Resources used:
  depth: 2
  t: 1
  h: 1
  qubits: 1
```

The `qubits` entry represents the circuit's quantum register size.

### 5.2 Classical Bit Count

**Classification: Native API**

The resource report includes the number of classical bits when classical registers are declared.

Example:

```text
Resources used:
  depth: 3
  measurement: 2
  cx: 1
  h: 1
  cbits: 2
  qubits: 2
```

The `cbits` entry represents the classical register size.

### 5.3 Total Gate Count

**Classification: Derived**

staq does not expose a separate total-gate-count entry in the resource report.

The benchmarking framework can calculate the total gate count by summing the individual gate-type counts.

For example:

```text
Resources used:
  depth: 3
  x: 1
  cx: 1
  h: 1
  qubits: 2
```

Total gate count:

```text
1 + 1 + 1 = 3
```

Measurements and barriers should be excluded from the quantum gate count.

The framework should maintain separate counters for:
- Quantum gates.
- Measurements.
- Barriers.
- Other non-unitary or structural operations.

### 5.4 Single-Qubit Gate Count

**Classification: Derived**

staq reports individual gate counts but does not provide a dedicated single-qubit gate count.

The benchmarking framework must classify each reported gate according to its qubit arity.

Examples of single-qubit gates include:

- `h`
- `x`
- `y`
- `z`
- `s`
- `sdg`
- `t`
- `tdg`
- `rx`
- `ry`
- `rz`

The count can be calculated as:

```text
single_qubit_gate_count =
    sum(count of all recognized one-qubit gate types)
```

The gate classification must account for the selected representation. For example, `u1`, `u2`, and `u3` are single-qubit gates in an unboxed report.

### 5.5 Two-Qubit Gate Count

**Classification: Derived**

The resource report exposes individual two-qubit gate counts.

Examples include:

- `cx`
- `CX`
- `cz`
- `swap`

The count can be calculated as:

```text
two_qubit_gate_count =
    sum(count of all recognized two-qubit gate types)
```

Multi-qubit gates such as `ccx` must not be included in the two-qubit gate count.

### 5.6 Gate Count by Type

**Classification: Native API**

staq provides individual gate-type counts through `get_resources()`.

Example:

```text
Resources used:
  depth: 3
  x: 1
  cx: 1
  h: 1
  qubits: 2
```

This indicates:

| Gate | Count |
|---|---:|
| X | 1 |
| CX | 1 |
| H | 1 |

The resource report can also contain:
- `swap`
- `ccx`
- `t`
- `tdg`
- `measurement`
- `barrier`
- Parameterized gates such as `u1(0.785398)`

The benchmarking framework should normalize gate names while retaining the original gate representation for traceability.

### 5.7 Circuit Depth

**Classification: Native API**

Circuit depth is directly exposed through the `depth` entry.

Example:

```text
Resources used:
  depth: 1
  x: 1
  h: 1
  qubits: 2
```

A parallel-gate test confirmed that two independent single-qubit gates can have a depth of one.

A sequential-gate test confirmed that gates acting sequentially on the same qubit increase the reported depth.

A barrier test returned:

```text
Resources used:
  depth: 1
  x: 1
  barrier: 1
  h: 1
  qubits: 2
```

The barrier was reported separately and did not increase the depth in this test.

### 5.8 Measurement Count

**Classification: Native API**

Measurements are directly reported using the `measurement` entry.

Example:

```text
Resources used:
  depth: 1
  measurement: 2
  cbits: 2
  qubits: 2
```

Measurement count must be kept separate from the quantum gate count.

### 5.9 SWAP Count

**Classification: Native API**

SWAP gates are preserved and reported as a separate gate type in the default resource report.

Test:

```qasm
OPENQASM 2.0;
include "qelib1.inc";
qreg q[2];
swap q[0],q[1];
```

Output:

```text
Resources used:
  depth: 1
  swap: 1
  qubits: 2
```

This confirms that the default resource report preserves the logical SWAP operation rather than automatically reporting it as three CNOT gates.

### 5.10 T-Count

**Classification: Native API**

staq reports T-count through the `t` resource entry.

A test circuit containing one T gate and one TDG gate returned:

```text
Resources used:
  depth: 2
  t: 2
  qubits: 1
```

This establishes that the default report combines T and TDG counts.

The `no_merge_dagger=True` option preserves their separate representation.

Example:

```python
prog.get_resources(no_merge_dagger=True)
```

Observed output for a test circuit:

```text
Resources used:
  depth: 4
  tdg: 1
  cx: 2
  t: 4
  qubits: 3
```

Therefore:

```text
Combined T-count = T count + TDG count
                 = 4 + 1
                 = 5
```

For consistent benchmarking, use the default combined T-count or explicitly sum the separate T and TDG entries.

### 5.11 T-Depth

**Classification: Not supported**

No native T-depth metric or dedicated T-depth property was identified in the inspected Python API.

The resource report provides total circuit depth, not T-depth.

T-depth would require dependency-aware analysis of the circuit, counting sequential layers containing T or TDG operations.

The framework should not substitute total circuit depth for T-depth.

### 5.12 Clifford Count

**Classification: Derived**

staq does not expose a dedicated Clifford-count metric.

The framework can derive Clifford counts by classifying individual gate types under a defined gate basis.

For a fixed gate set, common Clifford gates include:

- H
- X
- Y
- Z
- S
- SDG
- CX
- CZ
- SWAP

T and TDG are non-Clifford.

Multi-qubit gates such as CCX must be classified according to the chosen Clifford/non-Clifford definition rather than counted automatically as Clifford gates.

Parameterized rotations require angle-aware classification. For example, an arbitrary RZ rotation is not necessarily Clifford.

Therefore, a reliable Clifford count requires gate normalization and parameter-aware classification.

### 5.13 Estimated Fidelity

**Classification: Not verified**

The `Device` class exposes:

```python
add_edge(
    control: int,
    target: int,
    directed: bool = False,
    fidelity: float = 0.9999999999999998
)
```

and:

```python
set_fidelity(
    arg0: int,
    arg1: float
)
```

These methods configure device connectivity and fidelity information.

However, their existence does not establish that staq exposes a circuit-level estimated fidelity metric.

No verified circuit-fidelity estimation method or resource-report entry was identified.

Therefore, estimated fidelity should remain unverified and should not be reported as a native staq metric.

---

## 6. Resource Report Options

The `get_resources()` method provides three optional parameters:

```python
get_resources(
    box_gates=False,
    unbox_qelib=False,
    no_merge_dagger=False
)
```

### 6.1 Default Configuration

```python
prog.get_resources()
```

The default report provides logical gate counts.

Example:

```text
Resources used:
  depth: 2
  t: 1
  h: 1
  qubits: 1
```

This should be the primary representation for logical gate metrics.

### 6.2 Unbox Qelib

```python
prog.get_resources(unbox_qelib=True)
```

This option expands Qelib gates into lower-level gate representations.

Example:

Default:

```text
Resources used:
  depth: 2
  t: 1
  h: 1
  qubits: 1
```

Unboxed:

```text
Resources used:
  u1(0.785398): 1
  u2(0,3.14159): 1
  depth: 2
  qubits: 1
```

This changes the gate representation and therefore affects gate counts by type.

For benchmarking:
- Use the default report for logical gate metrics.
- Use the unboxed report when decomposed gate statistics are required.
- Do not combine counts from both reports.

### 6.3 Preserve Separate T and TDG Counts

```python
prog.get_resources(no_merge_dagger=True)
```

This option prevents T and TDG from being merged into a single resource entry.

Example:

```text
Resources used:
  depth: 4
  tdg: 1
  cx: 2
  t: 4
  qubits: 3
```

Use this option when separate T and TDG counts are required.

### 6.4 Box Gates

```python
prog.get_resources(box_gates=True)
```

No difference was observed in the tested circuit compared with the default report.

Its effect on other circuit constructs was not established.

---

## 7. Compilation and Metric Collection

### 7.1 Compilation API

The main compilation function is:

```python
pystaq.compile(
    prog,
    optimization_level,
    no_correction=False,
    no_fixpoint=False,
    clear_decls=False,
    inline_stdlib=False,
    ancilla_name='anc'
)
```

The function modifies the `Program` in place and returns `None`.

### 7.2 Recommended Metric Collection Workflow

```python
import pystaq

# Parse OpenQASM
prog = pystaq.parse_file("input.qasm")

# Collect input metrics
input_resources = prog.get_resources()

# Compile the program
pystaq.compile(prog, optimization_level=2)

# Collect output metrics
output_resources = prog.get_resources()
```

The input and output reports should be stored separately.

### 7.3 Optimization-Level Validation

A representative circuit was tested at optimization levels 0, 1, 2, and 3.

Input circuit:

```qasm
OPENQASM 2.0;
include "qelib1.inc";
qreg q[3];
creg c[3];

h q[0];
h q[1];
cx q[0],q[1];
t q[0];
tdg q[1];
swap q[1],q[2];
ccx q[0],q[1],q[2];

measure q[0] -> c[0];
measure q[1] -> c[1];
measure q[2] -> c[2];
```

Observed metrics:

| Metric | Input | Level 0 | Level 1 | Level 2 | Level 3 |
|---|---:|---:|---:|---:|---:|
| Qubits | 3 | 3 | 3 | 3 | 3 |
| Classical bits | 3 | 3 | 3 | 3 | 3 |
| Depth | 6 | 6 | 6 | 16 | 20 |
| H | 2 | 2 | 2 | 4 | 4 |
| CX | 1 | 1 | 1 | 7 | 9 |
| T (T + TDG) | 2 | 2 | 2 | 7 | 7 |
| SWAP | 1 | 1 | 1 | 1 | 1 |
| CCX | 1 | 1 | 1 | 0 | 0 |
| Measurement | 3 | 3 | 3 | 3 | 3 |

### 7.4 Observations

- Optimization levels 0 and 1 produced no changes in the resource report for the tested circuit.
- Optimization levels 2 and 3 decomposed the CCX operation.
- The CCX count decreased from 1 to 0.
- The CX count increased from 1 to 7 and 9, respectively.
- The T-count increased from 2 to 7.
- Circuit depth increased from 6 to 16 and 20.
- Qubit count, classical bit count, SWAP count, and measurement count remained unchanged.

These results demonstrate that compilation does not necessarily reduce every circuit metric. Gate decomposition can increase gate count and depth while changing the gate basis.

The results apply to the tested circuit and environment; they should not be generalized to all optimization workloads.

---

## 8. Runtime Validation

The following test cases were executed to validate the resource-report behavior.

| Test case | Expected behavior | Observed result |
|---|---|---|
| Single-qubit circuit | Report qubits and gate counts | PASS |
| Two-qubit circuit | Report CX and single-qubit gates | PASS |
| Parallel gates | Report parallel circuit depth | PASS |
| Sequential gates | Report increased depth | PASS |
| Measurement circuit | Report measurement and classical bits | PASS |
| T and TDG circuit | Report combined T-count | PASS |
| SWAP circuit | Report SWAP count | PASS |
| CCX circuit | Report CCX count | PASS |
| Measurement-only circuit | Report measurement count | PASS |
| Barrier circuit | Report barrier separately | PASS |
| Unboxed Qelib report | Expand gate representation | PASS |
| Separate T/TDG report | Preserve separate T and TDG entries | PASS |
| Compilation levels 0–3 | Collect resources before and after compilation | PASS |

---

## 9. Benchmarking Framework Integration

### 9.1 Recommended Collection Strategy

For each benchmark circuit:

1. Parse the input OpenQASM using `pystaq.parse_file()` or `pystaq.parse_str()`.
2. Collect the original resource report using `Program.get_resources()`.
3. Parse the resource report into a normalized dictionary.
4. Compile the program using the selected optimization level.
5. Collect the output resource report.
6. Normalize the output gate counts.
7. Calculate derived metrics.
8. Store input and output metrics separately.

### 9.2 Resource Report Parsing

Since `get_resources()` returns a string, the framework should parse the report line by line.

Example input:

```text
Resources used:
  depth: 3
  measurement: 2
  cx: 1
  h: 1
  cbits: 2
  qubits: 2
```

Possible normalized representation:

```python
{
    "depth": 3,
    "measurement": 2,
    "cx": 1,
    "h": 1,
    "cbits": 2,
    "qubits": 2
}
```

This representation is illustrative; the framework must implement the parsing logic.

### 9.3 Parsing Considerations

The parser should:

- Handle whitespace and line breaks.
- Recognize integer resource counts.
- Recognize parameterized gate names such as `u1(0.785398)`.
- Preserve the original gate name.
- Normalize gate names where appropriate.
- Separate circuit metrics from gate counts.
- Exclude measurements and barriers from quantum gate totals.
- Handle `t` and `tdg` separately when `no_merge_dagger=True`.
- Avoid double-counting unboxed and default reports.

### 9.4 Derived Metrics

The framework can calculate:

```text
Total gate count =
    sum of recognized quantum gate counts

1-qubit gate count =
    sum of recognized one-qubit gate counts

2-qubit gate count =
    sum of recognized two-qubit gate counts
```

Multi-qubit gates such as CCX must be classified separately.

T-depth and Clifford count require additional circuit-level analysis and must not be inferred from total depth or simple gate-name counts.

---

## 10. Limitations and Considerations

1. **String-based metrics:** Resource statistics are returned as a string rather than a structured object.
2. **No native T-depth:** The inspected API does not expose T-depth.
3. **No native Clifford count:** Clifford classification must be implemented externally.
4. **No verified circuit fidelity:** Device fidelity configuration does not establish a circuit-level fidelity estimate.
5. **Gate representation changes:** `unbox_qelib=True` changes the gate basis and reported counts.
6. **T/TDG merging:** The default resource report combines T and TDG counts.
7. **Compilation can increase metrics:** Higher optimization levels may decompose gates and increase circuit depth or gate counts.
8. **Barrier handling:** Barriers appear in the resource report and should be treated separately from quantum gates.
9. **Gate arity classification:** The framework must maintain a gate-name-to-arity mapping for derived one-qubit and two-qubit counts.
10. **Unverified constructs:** The observed results do not establish behavior for every OpenQASM construct or all staq compilation options.

---

## 11. Final Assessment

staq provides a useful native resource-reporting interface through `Program.get_resources()`.

The API directly exposes several important circuit metrics:

- Qubit count.
- Classical bit count.
- Circuit depth.
- Gate counts by type.
- Measurement count.
- SWAP count.
- T-count.

The framework can derive total gate count, one-qubit gate count, two-qubit gate count, and Clifford count from the reported gate statistics, subject to a clearly defined gate classification.

T-depth and estimated circuit fidelity were not established as supported metrics through the inspected Python API.

**Overall assessment:** staq is suitable for integration into the quantum transpiler benchmarking framework. Its native resource report provides a practical basis for collecting input and output circuit statistics, while the benchmarking framework must implement string parsing and derived metric calculations.
