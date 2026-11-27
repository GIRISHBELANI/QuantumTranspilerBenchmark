
# QASMTrans Metrics

## 1. Overview

**Transpiler:** QASMTrans  
**Repository:** `QASMTrans/qasmtrans`  
**Python package:** `qasmtrans`  
**Python environment:** `transpiler-qasmtrans`  
**Python version tested:** 3.11.17

QASMTrans is a quantum circuit transpilation tool with a Python interface backed by a compiled C++ implementation. Its transpilation pipeline performs gate decomposition, routing and mapping, and backend-specific gate decomposition.

The Python interface exposes transpilation options and results, including output QASM, logs, layout information, and measurement mapping. It does not expose the internal C++ circuit or its native metric accessors.

### Python import setup

The package was tested using the repository's Python source directory:

```bash
conda activate transpiler-qasmtrans
cd /home/cdac/Desktop/Transpilers/QASMTrans/qasmtrans
export PYTHONPATH="$PWD/python:$PYTHONPATH"
```

The local repository contains a CPython 3.11 x86_64 extension module. The available wheel examined during discovery targeted CPython 3.8 on aarch64 and was not suitable for the tested environment.

## 2. Python API Inventory

The public Python package exports:

- `transpile_qasm`
- `TranspileOptions`
- `TranspileResult`

### `transpile_qasm`

```python
transpile_qasm(
    qasm_source: str,
    options: TranspileOptions
) -> TranspileResult
```

The input can be a QASM source string or a file path. A valid backend configuration is required through `options.backend_config`; otherwise, the C++ implementation raises an error indicating that `backend_config` is required.

### `TranspileOptions`

Runtime-inspected attributes and defaults:

| Option | Default |
|---|---|
| `allow_parameterized_merge` | `True` |
| `backend_config` | `""` |
| `disable_mapomatic` | `True` |
| `full_fidelity` | `False` |
| `initial_layout` | `[]` |
| `limited_qubits` | `False` |
| `mapomatic_limit` | `1000` |
| `mode` | `"ibmq"` |
| `optimize_1q` | `False` |
| `output_path` | `""` |
| `pulse_output_path` | `""` |
| `pulse_template_path` | `""` |
| `routing_mode` | `""` |
| `verbose` | `0` |

### `TranspileResult`

Runtime-inspected attributes:

| Attribute | Description |
|---|---|
| `initial_layout_used` | Initial layout used by the transpilation pipeline |
| `log` | Transpilation log |
| `logical_to_physical` | Logical-to-physical qubit mapping |
| `measurement_mapping` | Measurement mapping returned by the implementation |
| `output_qasm` | Transpiled QASM output |
| `output_qasm_path` | Output QASM file path |
| `pulse_doc` | Optional pulse document |
| `pulse_path` | Pulse output path |
| `pulse_schedule` | Pulse schedule representation |

The Python binding exposes these result fields but does not expose the internal `Circuit` or `Gate` objects.

## 3. Native C++ Circuit API

Primary source files inspected:

- `include/IR/circuit.hpp`
- `include/IR/gate.hpp`
- `src/python_binding.cpp`
- `include/dump_qasm.hpp`
- `include/circuit_passes/transpiler.hpp`
- `include/circuit_passes/routing_mapping.hpp`
- `include/circuit_passes/mapomatic.hpp`

### Circuit accessors

The C++ `QASMTrans::Circuit` class provides:

| API | Description | Metric relevance |
|---|---|---|
| `num_qubits()` | Returns the circuit qubit count | Native qubit count |
| `num_gates()` | Returns the size of the internal gate vector | Native operation count |
| `get_gates()` | Returns the gate vector | Enables gate-level analysis |
| `gate_list()` | Provides access to the gate list | Enables gate-level analysis |
| `get_cregs()` | Returns classical register definitions | Supports classical-bit derivation |
| `set_gates()` | Replaces the internal gate vector | Relevant to transpilation stages |
| `get_routing_swap_count()` | Returns the stored routing SWAP count | Native routing metric |
| `get_critical_path()` | Returns critical-path gate indices | Critical-path analysis |
| `get_critical_path_latency()` | Returns critical-path latency | Latency metric, not circuit depth |

`num_gates()` counts entries in the current internal gate vector. Its value therefore depends on the transpilation stage and the operations represented in that vector.

### Gate representation

The C++ `Gate` class contains fields including:

- `op_name`
- `qubit`
- `ctrl`
- `extra`
- `n_qubits`
- `theta`, `phi`, `lam`, `gamma`
- `repetition`
- logical gate metadata

The `OP` enumeration and associated operation names cover single-qubit gates, controlled gates, interactions, multi-qubit gates, measurement, reset, and other operations.

The `n_qubits` field can support arity-based gate classification, but its reliability must be considered when gates are created directly in the transpilation pipeline.

### Gate arity

The standard `Circuit` convenience methods explicitly assign expected arities:

| Gate category | Expected arity |
|---|---:|
| Standard single-qubit gates | 1 |
| Controlled and two-qubit interaction gates | 2 |
| CCX, CSWAP, RCCX | 3 |
| Measurement (`M`) | 1 |
| Reset | 1 |
| All-qubit measurement (`MA`) | Special all-qubit operation |

**Important source-level caveat:** The `Gate` constructor accepts `extra` before `n_qubits`:

```cpp
Gate(
    enum OP _op_name,
    IdxType _qubit,
    IdxType _ctrl = -1,
    IdxType _extra = -1,
    IdxType _n_qubits = 1,
    ...
);
```

Therefore, direct gate construction must be checked carefully. A call such as:

```cpp
Gate(OP::CZ, g.qubit, g.ctrl, 2);
```

sets `extra` to `2`; it does not set `n_qubits` to `2`. The arity defaults to `1`.

Consequently, `Gate::n_qubits` should not be treated as universally reliable for all gates generated by the pipeline without auditing their construction paths. For consistent benchmarking, derive arity from the gate type and actual operands where possible, or parse the final output QASM.

### Controlled-S constructor defect

The inspected `Circuit::CS()` method constructs a controlled-S gate but does not append it to the gate vector:

```cpp
void CS(IdxType ctrl, IdxType qubit)
{
    Gate G(OP::CS, qubit, ctrl, -1, 2);
}
```

Unlike the neighboring `CH()` and `CSDG()` methods, it does not call:

```cpp
gates->push_back(G);
```

Thus, calling this convenience method does not add a CS operation to the circuit. This is a source-level implementation defect and should be considered when validating circuits containing controlled-S gates.

## 4. Metric Availability and Classification

| Metric | API / Method | Classification |
|---|---|---|
| Qubit count | `Circuit::num_qubits()` | Native API |
| Classical bit count | Sum of `creg.width` from `Circuit::get_cregs()` | Derived |
| Total operation count | `Circuit::num_gates()` | Native API |
| 1-qubit gate count | Gate arity/type analysis using `Gate::n_qubits` and gate operands | Derived |
| 2-qubit gate count | Gate arity/type analysis using `Gate::n_qubits` and gate operands | Derived |
| Gate count by type | `Gate::op_name`, `OP`, and operation-name definitions | Derived |
| Circuit depth | No ordinary circuit-depth accessor identified | Not verified |
| Measurement count | Measurement statements are not materialized in the tested Python transpilation path | Not supported in tested path |
| SWAP count | `Circuit::get_routing_swap_count()` | Native API |
| T-count | Count `T` and `TDG` operations in a selected gate representation | Derived |
| T-depth | No T-layer depth accessor identified | Not verified |
| Clifford count | Requires a defined Clifford classification and gate-level analysis | Derived, not validated |
| Estimated fidelity | Mapomatic mapping-candidate fidelity estimates | Native estimate, limited scope |

**Python exposure limitation:** The native C++ accessors listed above are not exposed through the current `TranspileResult` Python interface. Their classification describes the C++ implementation, not direct availability to the Python benchmarking adapter.

## 5. Measurement and Classical-Bit Handling

The QASM parser recognizes measurement statements and records their information during parsing. However, inspection of `qasm_parser::generate_circuit()` found an empty measurement-handling branch:

```cpp
if (gate.name == MEASURE)
{
}
```

The measurement statements are therefore not inserted into the internal `Circuit::gates` vector in the inspected path.

The classical register definitions retain register widths and measurement-related qubit-index storage. However, the measurement mappings remained undefined in runtime tests.

### Runtime validation

Two measurement tests were executed:

| Test | Input | Observed output |
|---|---|---|
| Measurement-only | H followed by measurement of one qubit | Output contained decomposed H gates but no measurement statement |
| Measurement after CX | H, CX, followed by measurement of two qubits | Output contained decomposed H and CX gates but no measurement statements |

The returned `measurement_mapping` contained `-1` values for the tested measurements.

These values represent undefined mappings in this implementation path. They must not be interpreted as zero measurements or valid physical-qubit mappings.

### Implications

- Classical-bit count can be derived from parsed classical-register widths in C++.
- Classical-bit count is not exposed through the Python result.
- Measurement count cannot be reliably calculated from the tested transpiled output.
- Measurement preservation is not supported in the tested Python transpilation path.
- Measurement mapping values of `-1` indicate unresolved mappings.

## 6. Routing and SWAP Metrics

The transpilation pipeline performs routing and mapping in its routing stage.

In `include/circuit_passes/transpiler.hpp`, the implementation iterates over the routed gate list and counts:

- SWAP operations
- Two-qubit operations
- CX operations

It stores the routing SWAP count using:

```cpp
circuit->set_routing_swap_count(swap_count);
```

The routing implementation in `include/circuit_passes/routing_mapping.hpp` also stores its routing result through:

```cpp
circuit->set_routing_swap_count(swap_num);
```

The accessor is:

```cpp
Circuit::get_routing_swap_count()
```

This is a native C++ routing metric. It is not exposed through the current Python binding.

**Important distinction:** The routing SWAP count is not necessarily the number of SWAP gates remaining in the final backend-lowered output. Routing may introduce SWAPs that are subsequently decomposed into backend-native gates. Therefore, report routing SWAP count separately from final-output SWAP count.

## 7. Circuit Depth and Critical-Path Latency

No ordinary circuit-depth API was identified in the inspected `Circuit` interface.

The class provides:

```cpp
get_critical_path()
get_critical_path_latency()
```

The critical-path accessor returns gate indices, while the latency accessor returns a time value. The implementation uses critical-path latency in mapomatic-related analysis.

Critical-path latency is not equivalent to circuit depth:

- Circuit depth is generally a count of sequential gate layers under a specified parallelism model.
- Critical-path latency is a duration derived from gate timing and scheduling assumptions.

Do not use `get_critical_path_latency()` as a substitute for ordinary circuit depth.

For cross-transpiler benchmarking, calculate depth consistently from the final transpiled QASM using a common external parser or metric implementation.

## 8. T-Count, T-Depth, and Clifford Count

### T-count

The internal gate representation includes `T` and `TDG` operation types. T-count can therefore be derived by counting those operations in a selected gate vector.

The result depends on the representation stage:

- Logical input representation
- Decomposed representation
- Routed representation
- Final backend-basis representation

The benchmarking framework must select and document one stage consistently.

### T-depth

No native T-depth accessor or T-layer computation was identified in the inspected source.

T-depth should be marked as not verified for QASMTrans unless implemented externally using a clearly defined decomposition and scheduling policy.

### Clifford count

No native Clifford counter was identified.

A Clifford count could be derived through an explicit gate-classification policy, but the policy must specify how to handle:

- Controlled Clifford gates
- Multi-qubit Clifford operations
- Rotations with Clifford-equivalent parameter values
- Composite and custom gates
- Non-unitary operations

No validated native Clifford-count implementation was found.

## 9. Fidelity Estimation

The inspected `mapomatic.hpp` implementation performs calibration-aware mapping candidate scoring.

It uses gate-error information and decoherence-related penalties. The score is converted into a fidelity-like value through a transformation equivalent to:

```cpp
score_to_fidelity = exp(-score);
```

The implementation reports best/worst candidate fidelity information for mapping optimization.

This is not a general-purpose final-circuit fidelity API exposed through `TranspileResult`.

The inspected `optimize_1q.hpp` code also calculates a local product of gate-survival terms and returns an error cost (`1 - fidelity`). This is an optimization-related quantity, not a general final-circuit fidelity result.

**Classification:** Native estimate, limited to internal mapping/optimization workflows. Do not report it as experimental fidelity or as a directly comparable final-circuit fidelity metric.

## 10. Runtime Validation Summary

A test circuit containing H, CX, T, SWAP, and measurements was transpiled using the supplied backend configuration.

The returned output QASM contained backend-basis gates including:

- `rz`
- `sx`
- `cx`

The runtime log reported routing statistics, including a routing-stage SWAP count. The final output QASM contained the decomposed gates rather than the original SWAP operation.

The runtime tests also confirmed that measurement statements were absent from the output QASM and that measurement mappings were unresolved (`-1`).

The test demonstrates that QASMTrans performs gate decomposition and routing, but the returned Python result does not expose the internal native circuit metrics.

## 11. Recommendations for the Benchmarking Framework

For the current Python integration:

1. Use `TranspileResult.output_qasm` as the source for common final-circuit metrics.
2. Parse the final QASM with a common external parser to calculate qubit count, operation count, gate counts by arity/type, depth, SWAP count, and T-count where the output representation supports them.
3. Keep native routing SWAP count separate from final-output SWAP count.
4. Mark measurement count unavailable for the tested Python path; do not interpret missing measurements as zero.
5. Do not treat critical-path latency as circuit depth.
6. Do not treat mapomatic candidate fidelity as final-circuit fidelity.
7. If native C++ metrics are needed, extend the Python binding to expose the required accessors and gate data.
8. Audit direct `Gate` construction and arity assignments before relying on `Gate::n_qubits` for universal 1-qubit and 2-qubit classification.
9. Record the circuit stage associated with every metric.

## 12. Final Assessment

QASMTrans provides useful native C++ circuit and routing information, but its current Python interface exposes only transpilation results, logs, mappings, and output QASM.

For the existing benchmarking application, the most practical approach is to derive common circuit metrics from the final output QASM and treat native C++ routing statistics as additional metrics only if the Python binding is extended.

Measurement preservation is a significant limitation in the tested path. Circuit depth, T-depth, and a general final-circuit fidelity metric were not found as native APIs.
