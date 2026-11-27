
# Quartz Metrics Documentation

## 1. Overview

Quartz is a quantum circuit optimization framework that represents quantum circuits as directed acyclic graphs (DAGs). Its Python interface exposes graph-level information through `PyGraph`, gate metadata through `PyGate` and `PyNode`, and native circuit metrics such as gate count, CX count, T-count, and circuit depth.

Quartz also provides graph connectivity information through `PyGraph.all_edges()`. This allows additional metrics, including SWAP count, gate-type counts, and T-depth, to be derived from the graph representation.

This document records the metrics investigated for the Quartz implementation in the Quantum Transpiler Benchmark project.

## 2. Environment and Setup

| Property | Value |
|---|---|
| Repository | `quartz` |
| Repository path | `/home/cdac/Desktop/Transpilers/quartz` |
| Python environment | `transpiler-quartz` |
| Python version | 3.11.17 |
| Quartz version | 0.1.0 |
| Python module | `quartz` |
| Module location | `python/quartz/__init__.py` |

### Runtime dependencies

The tested environment uses:

- PyTorch 2.1.1+cpu
- DGL 1.1.3
- NumPy 1.26.4

Quartz requires DGL and PyTorch for importing its Cython core module.

### Runtime environment variables

The following environment configuration was required to run the tested Quartz installation:

```bash
export LD_LIBRARY_PATH="$CONDA_PREFIX/lib:/usr/local/lib:/lib/x86_64-linux-gnu"
export LD_PRELOAD="/lib/x86_64-linux-gnu/libgomp.so.1"
export DGLBACKEND=pytorch
```

Quartz runtime tests must be executed from:

```bash
cd /home/cdac/Desktop/Transpilers/quartz/python
```

The working directory matters because Quartz uses relative paths to locate source and utility files.

### Runtime warning

The following warning appeared during import:

```text
UserWarning: enum class GateType not importable from CCore.
You are probably using a cpdef enum declared in a .pxd file
that does not have a .py or .pyx file.
```

The warning did not prevent the tested graph and metric operations from executing.

## 3. Quartz Python API

The following classes and methods were inspected.

### 3.1 PyGraph

`PyGraph` represents a quantum circuit as a graph.

Relevant API:

| API | Description |
|---|---|
| `PyGraph.from_qasm_str()` | Construct a graph from an OpenQASM string |
| `PyGraph.from_qasm()` | Construct a graph from a QASM file |
| `graph.gate_count` | Total gate count |
| `graph.cx_count` | CX gate count |
| `graph.t_count` | T and TDG gate count |
| `graph.depth` | Circuit depth |
| `graph.num_nodes` | Number of operation nodes |
| `graph.num_edges` | Number of graph edges |
| `graph.all_nodes()` | Return graph operation nodes |
| `graph.all_nodes_with_id()` | Return operation nodes with their IDs |
| `graph.all_edges()` | Return graph dependency edges |
| `graph.get_node_from_id()` | Retrieve a graph node by ID |
| `graph.to_qasm_str()` | Convert the graph to OpenQASM |
| `graph.to_dgl_graph()` | Convert the graph to a DGL graph |

Important: `gate_count`, `cx_count`, `t_count`, `depth`, `num_nodes`, and `num_edges` are properties, not methods.

### 3.2 PyNode

`PyNode` represents an operation node in the graph.

Relevant properties:

| Property | Description |
|---|---|
| `node.gate` | Gate object associated with the node |
| `node.gate_tp` | Numeric gate-type identifier |
| `node.guid` | Node GUID |
| `node.node_guid` | Node GUID |

### 3.3 PyGate

`PyGate` exposes gate metadata.

Relevant properties:

| Property | Description |
|---|---|
| `gate.tp` | Numeric gate-type identifier |
| `gate.num_qubits` | Gate arity |
| `gate.num_parameters` | Number of gate parameters |

Relevant methods:

- `is_quantum_gate()`
- `is_parameter_gate()`
- `is_parametrized_gate()`
- `is_toffoli_gate()`
- `is_commutative()`

The inspected Python interface does not expose actual parameter values through `PyGate` or `PyNode`.

### 3.4 PyDAG

`PyDAG` exposes:

| Property | Description |
|---|---|
| `dag.num_qubits` | Number of qubits in the DAG |
| `dag.num_gates` | Number of gates in the DAG |

The constructor accepts a keyword-only qubit count:

```python
dag = quartz.PyDAG(num_qubits=3)
```

The constructor test confirmed that the requested qubit count is returned correctly.

However, this constructor creates an empty DAG. It does not establish a way to retrieve the qubit count of a populated `PyGraph`.

## 4. Metric Classification

The following classifications are used:

- **Native API:** Directly exposed by Quartz.
- **Derived:** Calculated using Quartz graph or gate metadata.
- **Not supported:** The required information is discarded or unavailable in the inspected representation.
- **Not verified:** No reliable implementation was established during the investigation.

### 4.1 Metric Summary

| Metric | Classification | Quartz API / Implementation |
|---|---|---|
| Qubit count | Native API (PyDAG only) | `PyDAG.num_qubits` |
| Classical bit count | Not supported | Classical register information is ignored by the parser |
| Total operation count | Native API | `PyGraph.gate_count` |
| 1-qubit gate count | Derived | Count nodes with `node.gate.num_qubits == 1` |
| 2-qubit gate count | Derived | Count nodes with `node.gate.num_qubits == 2` |
| Gate count by type | Derived | Count `node.gate_tp` |
| Circuit depth | Native API | `PyGraph.depth` |
| Measurement count | Not supported | Measurement statements are ignored by the parser |
| SWAP count | Derived | Count nodes whose gate type is SWAP |
| T-count | Native API | `PyGraph.t_count` |
| T-depth | Derived | Longest dependency path counting T and TDG operations |
| Clifford count | Derived — limited scope | Count fixed Clifford gates from a defined gate subset |
| Estimated fidelity | Not verified | No fidelity or error-estimation API found |

## 5. Metric Implementation Details

### 5.1 Qubit Count

**Classification:** Native API (PyDAG only)

Quartz exposes:

```python
dag.num_qubits
```

The constructor was tested with 1, 2, 3, and 5 qubits.

| Requested qubits | Reported qubits |
|---:|---:|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 5 | 5 |

All tests passed.

However, `PyGraph` does not expose a verified `num_qubits` property.

Important distinction:

- `PyDAG.num_qubits` reports the qubit count of a DAG.
- `PyGraph.num_nodes` reports the number of operation nodes.
- `PyGraph.num_nodes` must not be used as a substitute for qubit count.

For a populated circuit, the input QASM can be inspected separately to determine the declared qubit count.

### 5.2 Classical Bit Count

**Classification:** Not supported

The Quartz QASM parser explicitly ignores classical register declarations.

The inspected parser implementation contains:

```cpp
} else if (command == "creg") {
    continue;
}
```

Therefore, classical register information is not retained in the Quartz graph representation.

The classical bit count should be obtained from the original input QASM using an external parser if this metric is required.

### 5.3 Total Operation Count

**Classification:** Native API

Quartz exposes:

```python
graph.gate_count
```

The Cython implementation delegates to the underlying C++ graph:

```cython
@property
def gate_count(self):
    return deref(self.graph).gate_count()
```

Validation:

For the test circuit containing H, CX, T, and TDG:

```text
Gate count: 4
```

The reported value matched the expected operation count.

### 5.4 One-Qubit Gate Count

**Classification:** Derived

Quartz exposes the gate arity through:

```python
node.gate.num_qubits
```

The one-qubit gate count can be calculated by iterating over graph nodes:

```python
one_qubit_count = sum(
    1
    for node in graph.all_nodes()
    if node.gate.num_qubits == 1
)
```

Validation result:

```text
One-qubit gates: 3
```

The test circuit contained H, T, and TDG as one-qubit operations.

### 5.5 Two-Qubit Gate Count

**Classification:** Derived

The two-qubit gate count can be calculated as:

```python
two_qubit_count = sum(
    1
    for node in graph.all_nodes()
    if node.gate.num_qubits == 2
)
```

Validation result:

```text
Two-qubit gates: 1
```

The test circuit contained one CX operation.

This approach uses the gate arity metadata exposed by Quartz.

### 5.6 Gate Count by Type

**Classification:** Derived

Quartz exposes numeric gate-type identifiers through:

```python
node.gate_tp
```

The gate-type count can be calculated using `collections.Counter`:

```python
from collections import Counter

gate_type_counts = Counter(
    node.gate_tp
    for node in graph.all_nodes()
)
```

For the test circuit:

```text
Gate type IDs: {0: 1, 6: 1, 15: 1, 16: 1}
```

The corresponding gate types were:

| Gate | Gate type ID | Count |
|---|---:|---:|
| H | 0 | 1 |
| CX | 6 | 1 |
| T | 15 | 1 |
| TDG | 16 | 1 |

The gate-type IDs can be mapped to gate names using Quartz's gate-type lookup functionality.

### 5.7 Circuit Depth

**Classification:** Native API

Quartz exposes:

```python
graph.depth
```

The Cython implementation delegates to the underlying C++ graph:

```cython
@property
def depth(self) -> int:
    return deref(self.graph).circuit_depth()
```

Validation for the H, CX, T, TDG circuit:

```text
Depth: 3
```

Additional tests confirmed that independent gates can occupy the same layer, while dependent gates increase the circuit depth.

### 5.8 Measurement Count

**Classification:** Not supported

The inspected Quartz parser explicitly ignores measurement operations:

```cpp
} else if (command == "measure") {
    continue;
}
```

Consequently, measurements are not represented as ordinary operation nodes in the resulting graph.

Measurement count should be extracted from the original input QASM using an external parser.

It must not be calculated from `graph.gate_count` or `graph.all_nodes()`.

### 5.9 SWAP Count

**Classification:** Derived

Quartz does not expose a dedicated SWAP-count property in the inspected `PyGraph` API.

However, SWAP operations are represented as graph nodes.

The SWAP gate type identifier was verified:

```text
swap type_id = 18
```

The count can be calculated as:

```python
swap_type = quartz.get_gate_type_from_str("swap")

swap_count = sum(
    1
    for node in graph.all_nodes()
    if node.gate_tp == swap_type
)
```

Validation:

| Test circuit | Expected SWAP count | Derived count |
|---|---:|---:|
| Single SWAP | 1 | 1 |
| Two SWAP operations | 2 | 2 |
| Circuit without SWAP | 0 | 0 |

The metric counts explicit SWAP operations in the Quartz graph. It does not count equivalent SWAP operations that might be represented using other gates.

### 5.10 T-Count

**Classification:** Native API

Quartz exposes:

```python
graph.t_count
```

The Cython implementation is:

```cython
@property
def t_count(self):
    return (
        deref(self.graph).specific_gate_count(GateType.t)
        + deref(self.graph).specific_gate_count(GateType.tdg)
    )
```

Therefore, Quartz's T-count includes both:

- T gates
- TDG gates

Validation:

| Test circuit | Expected T-count | Reported T-count |
|---|---:|---:|
| Two parallel T gates | 2 | 2 |
| Sequential T and TDG | 2 | 2 |
| Interleaved T and TDG | 2 | 2 |
| Circuit with no T/TDG | 0 | 0 |

This metric is directly available from Quartz and does not require an external calculation.

### 5.11 T-Depth

**Classification:** Derived

Quartz does not expose a dedicated T-depth property.

However, the graph exposes operation dependencies through:

```python
graph.all_edges()
```

Each edge is represented as:

```python
(
    source_node_id,
    destination_node_id,
    source_qubit_index,
    destination_qubit_index
)
```

The graph can be used to determine dependencies between operations.

T-depth is calculated as the maximum number of T or TDG operations encountered along a dependency path.

The calculation must account for:

- Independent T gates that can execute in parallel.
- Sequential T gates acting on the same dependency path.
- Intervening operations that connect otherwise separate T operations.
- Multiple T gates in the same dependency layer.

Validation results:

| Test circuit | T-count | Expected T-depth | Derived T-depth |
|---|---:|---:|---:|
| Two parallel T gates | 2 | 1 | 1 |
| Sequential T and TDG | 2 | 2 | 2 |
| Interleaved T and TDG | 2 | 2 | 2 |
| T gates connected through CX | 2 | 2 | 2 |
| Two parallel T layers | 4 | 1 | 1 |
| Circuit without T/TDG | 0 | 0 | 0 |

Important implementation note:

The T-depth calculation is a graph-derived metric, not a Quartz-native property.

The implementation should be validated against additional circuits, particularly circuits with multiple qubits, branching dependencies, and multiple independent T-gate chains.

### 5.12 Clifford Count

**Classification:** Derived — limited scope

Quartz does not expose a dedicated Clifford-count property.

The inspected gate definitions establish the following fixed-gate subset:

| Gate | Clifford classification |
|---|---|
| H | Clifford |
| X | Clifford |
| Y | Clifford |
| Z | Clifford |
| S | Clifford |
| SDG | Clifford |
| CX | Clifford |
| CZ | Clifford |
| SWAP | Clifford |
| T | Non-Clifford |
| TDG | Non-Clifford |
| CCX | Non-Clifford |
| CCZ | Non-Clifford |

A restricted Clifford count can be calculated by counting nodes belonging to an explicitly defined Clifford gate set.

However, parameterized gates require special treatment.

Examples:

- `RZ(pi/2)` is Clifford.
- `RZ(pi/4)` is non-Clifford.
- `RX(pi)` is Clifford up to global phase.
- Arbitrary RX, RY, and RZ rotations are not necessarily Clifford.

The inspected Python API exposes:

```python
node.gate.num_parameters
node.gate.num_qubits
node.gate_tp
```

However, it does not expose actual parameter values through `PyGate` or `PyNode`.

Consequently, parameterized gates cannot be reliably classified using the exposed graph metadata alone.

The benchmark should either:

1. Calculate Clifford count for a documented fixed-gate subset and clearly identify the restricted scope; or
2. Mark the general Clifford count as unavailable.

Do not report a restricted fixed-gate count as a complete Clifford count for arbitrary circuits.

### 5.13 Estimated Fidelity

**Classification:** Not verified

The following source directories were searched for fidelity and error-estimation functionality:

```text
python/quartz
src/quartz
```

Search terms included:

```text
fidelity
infidelity
error_rate
error_probability
gate_error
noise_model
depolarizing
error_model
```

No matching fidelity or error-estimation implementation was found in the inspected source.

The inspected `PyGraph` and `QuartzContext` APIs also expose no fidelity or noise-estimation property.

Therefore:

- Quartz-native estimated fidelity is not available based on this investigation.
- Fidelity should not be inferred from gate count or circuit depth.
- An independent noise model would be required to calculate an estimated fidelity.

## 6. Graph Representation and Dependency Information

Quartz represents a circuit using graph nodes and directed dependency edges.

### 6.1 Graph Nodes

Retrieve operation nodes using:

```python
nodes = graph.all_nodes()
```

Each node exposes:

```python
node.gate_tp
node.gate.num_qubits
node.gate.num_parameters
```

These properties support derived gate statistics.

### 6.2 Graph Edges

Retrieve graph dependencies using:

```python
edges = graph.all_edges()
```

The returned edge format is:

```python
(source_node_id, destination_node_id, source_qubit_index, destination_qubit_index)
```

For example:

```text
Edges: [(0, 1, 0, 0)]
```

This represents a dependency from operation node 0 to operation node 1.

Graph dependencies are useful for deriving metrics such as T-depth.

### 6.3 Number of Nodes and Edges

Quartz exposes:

```python
graph.num_nodes
graph.num_edges
```

These are graph-structure metrics.

`num_nodes` represents the number of operation nodes, not the number of qubits.

`num_edges` represents the number of graph dependency edges.

Neither should be substituted for circuit qubit count or gate count without understanding the graph representation.

## 7. Validation Summary

The following tests were performed during the Quartz investigation.

| Test | Expected result | Observed result | Status |
|---|---|---|---|
| PyDAG qubit count: 1 | 1 | 1 | PASS |
| PyDAG qubit count: 2 | 2 | 2 | PASS |
| PyDAG qubit count: 3 | 3 | 3 | PASS |
| PyDAG qubit count: 5 | 5 | 5 | PASS |
| H gate arity | 1 | 1 | PASS |
| CX gate arity | 2 | 2 | PASS |
| CCX gate arity | 3 | 3 | PASS |
| Test circuit gate count | 4 | 4 | PASS |
| Test circuit depth | 3 | 3 | PASS |
| Test circuit CX count | 1 | 1 | PASS |
| Test circuit T-count | 2 | 2 | PASS |
| One-qubit gate count | 3 | 3 | PASS |
| Two-qubit gate count | 1 | 1 | PASS |
| Parallel T-depth | 1 | 1 | PASS |
| Sequential T-depth | 2 | 2 | PASS |
| Interleaved T-depth | 2 | 2 | PASS |
| SWAP count: one SWAP | 1 | 1 | PASS |
| SWAP count: two SWAPs | 2 | 2 | PASS |
| Measurement retention | Not retained | Ignored by parser | CONFIRMED LIMITATION |
| Classical register retention | Not retained | Ignored by parser | CONFIRMED LIMITATION |
| Parameter value access | Required for parameter-aware Clifford count | Not exposed by inspected Python API | CONFIRMED LIMITATION |
| Fidelity/error API | Required for native estimate | Not found | NOT VERIFIED |

## 8. Implementation Recommendations

For the Quantum Transpiler Benchmark application:

### Native metrics

Use the following Quartz properties directly:

```python
graph.gate_count
graph.cx_count
graph.t_count
graph.depth
```

### Derived metrics

Use graph-node metadata:

```python
nodes = graph.all_nodes()

one_qubit_count = sum(
    node.gate.num_qubits == 1
    for node in nodes
)

two_qubit_count = sum(
    node.gate.num_qubits == 2
    for node in nodes
)
```

Gate-type counts:

```python
from collections import Counter

gate_type_counts = Counter(
    node.gate_tp
    for node in nodes
)
```

SWAP count:

```python
swap_type = quartz.get_gate_type_from_str("swap")

swap_count = sum(
    node.gate_tp == swap_type
    for node in nodes
)
```

T-depth should be calculated using the dependency graph and a validated longest-path implementation.

### Metrics requiring external parsing

Use the original input QASM to obtain:

- Qubit count for populated circuits, unless a reliable graph-level accessor is identified.
- Classical bit count.
- Measurement count.

### Metrics not suitable for direct reporting

Do not report the following as Quartz-native metrics:

- T-depth
- SWAP count
- Clifford count
- Estimated fidelity

T-depth, SWAP count, and restricted Clifford count can be derived under the documented conditions. Estimated fidelity remains unavailable based on the inspected implementation.

## 9. Final Assessment

Quartz provides useful native circuit metrics and a graph representation that supports additional metric derivation.

Its main strengths for benchmarking are:

- Native gate count.
- Native CX count.
- Native T-count, including TDG.
- Native circuit depth.
- Gate arity metadata.
- Gate-type identifiers.
- Graph dependency information.

Its limitations for the current benchmark include:

- No verified populated-graph qubit-count accessor.
- No retained classical register or measurement information.
- No exposed parameter values through the inspected Python node/gate interface.
- No native T-depth or SWAP-count property.
- No general parameter-aware Clifford count through the inspected API.
- No verified fidelity or error-estimation API.

Quartz can therefore be integrated into the benchmark using a combination of native metrics, graph-derived metrics, and external input-QASM parsing.

The metric classification must be preserved in the benchmark results so that native and derived values are not presented as equivalent measurements.

