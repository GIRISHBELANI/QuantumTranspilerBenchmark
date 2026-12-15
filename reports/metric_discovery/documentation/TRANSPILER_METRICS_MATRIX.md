
# Transpiler Metrics Discovery Matrix

## 1. Purpose

This document tracks which circuit metrics are directly exposed by each transpiler and which metrics must be calculated by the benchmarking framework.

## Classification Legend

| Classification | Meaning |
|---|---|
| Native API | Metric is directly exposed through the transpiler's API. |
| Native estimate | Metric is estimated by the transpiler's internal implementation. |
| External | Metric requires an external framework or tool. |
| Derived | Metric is calculated from circuit data or other available metrics. |
| Not verified | No supporting API or implementation has been verified. |
| Not supported | The transpiler does not support the metric in the inspected workflow. |
| Harness-measured | Metric measured externally by the benchmarking framework or experiment harness. |

## 2. Transpiler Inventory

| # | Transpiler | Discovery Status |
|---:|---|---|
| 1 | QuTub | Completed |
| 2 | blind | Completed |
| 3 | BQSKit | Completed |
| 4 | Cirq | Completed |
| 5 | Classiq | Completed (source inspection; runtime validation blocked) |
| 6 | PyZX | Completed |
| 7 | QASMTrans | Completed |
| 8 | qBraid | Completed (OpenQASM 2/3 and PyQASM path validated) |
| 9 | Qiskit  | In progress (core circuit and scheduling metrics validated) |
| 10 | Qiskit-ZX | Completed (source inspection and runtime validation) |
| 11 | QMAP | Completed (API inspection and runtime validation) |
| 12 | Quartz | Completed (source inspection and runtime validation) |
| 13 | staq | Completed (API inspection and runtime validation) |
| 14 | TKET | Completed (API inspection and runtime validation) |
| 15 | Tweedledum | Completed (API inspection and runtime validation) |


## 3. Metric Availability Matrix

The following matrix records findings from source-code inspection, API discovery, and runtime tests for completed transpilers. Other transpiler columns remain pending.


| **Metric** | **QuTub** | **blind** | **BQSKit** | **Cirq** | **Classiq** | **PyZX** | **QASMTrans** | **qBraid** | **Qiskit** | **Qiskit-ZX** | **QMAP** | **Quartz** | **staq** | **TKET** | **Tweedledum** |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Qubit count | Native API | Native API | Native API | Native API | Native API | Native API | Native API* | Native API | Native API | Derived (Qiskit output) | Native API | Native API (PyDAG only) | Native API | Native API | Native API |
| Classical bit count | Native API | Native API | Not supported (inspected QASM2 import path) | Not supported (no classical-bit register API) | Not verified | Native API | Derived* | Native API | Native API | Derived (Qiskit output) | Not verified | Not supported | Native API | Native API | Native API |
| Total operation count | Derived | External (reconstructed Qiskit circuit) | Native API | Derived | Derived | Native API | Native API* | Derived | Native API | Derived (Qiskit output) | Native API | Native API | Derived | Native API | Native API (instruction count) |
| 1-qubit gate count | Native API | External (reconstructed Qiskit circuit) | Derived | Derived | Derived | Derived | Derived* | Derived | Derived | Derived (Qiskit output) | Native API | Derived | Derived | Native API | Derived |
| 2-qubit gate count | Native API | External (reconstructed Qiskit circuit) | Derived | Derived | Derived | Native API | Derived* | Derived | Derived | Derived (Qiskit output) | Native API (CNOT count) | Derived | Derived | Native API | Derived |
| Gate count by type | Native API | External (reconstructed Qiskit circuit) | Derived | Derived | Native API | Native API | Derived* | Derived | Native API | Derived (Qiskit output) | External (returned Qiskit circuit) | Derived | Native API | Native API | Derived |
| Circuit depth | Not verified (ordinary depth) | External (reconstructed Qiskit circuit) | Native API | Native API | Native API | Native API | External | Native API | Native API | Derived (Qiskit output) | Derived (returned Qiskit circuit) | Native API | Native API | Native API (excludes barriers) | Native API |
| Measurement count | Native estimate | Not verified | Not supported (inspected QASM2 import path) | Derived | Not verified | Native API | Not supported (tested Python path) | Derived | Derived | Derived (Qiskit output) | External (returned Qiskit circuit) | Not supported | Native API | Native API | Derived |
| SWAP count | Native API (routing/restoration API) | Not verified | Derived | Derived | Not verified | Derived | Native API* (routing count) / External (final output) | Derived | Derived | Derived (Qiskit output) | Native API | Derived | Native API | Native API | Derived |
| T-count | Native estimate | Not verified | Derived | Derived | Not verified | Native API | Derived* | Derived | Derived | Derived (Qiskit output) | Not verified | Native API | Native API | Native API | Derived |
| T-depth | Native estimate | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Derived (dependency-aware; 10 tests passed) | Not verified | Not verified | Derived | Not verified | Native API | Derived (ASAP/ALAP layers) |
| Clifford count | Native estimate | Not verified | Derived | Derived | Not verified | Native API (restricted classification) | Not verified | Not verified | Derived (partially validated) | Not verified | Not verified | Derived (restricted fixed-gate subset) | Derived (restricted classification) | Native API (conservative operation-level classification) | Derived (restricted fixed-gate subset) |
| Estimated fidelity | Native estimate | Not verified | Not verified | Not verified | Not verified | Not verified | Native estimate* (mapping optimization only) | Not verified | Not verified | Not verified | Native estimate (calibration-dependent) | Not verified | Not verified | Not verified | Not verified |
| Operation start times | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Native API | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified |
| Estimated scheduled duration | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Native estimate | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified |
| Explicit delay instruction count | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Derived | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified |
| Per-qubit scheduled duration | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Native API | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified |
| Per-qubit start and stop times | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Native API | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified |
| Per-qubit busy time | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Derived | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified |
| Per-qubit idle time | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Derived | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified |
| Scheduling wall time | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified | Harness-measured | Not verified | Not verified | Not verified | Not verified | Not verified | Not verified |

\* QASMTrans native C++ functionality is not exposed through the current Python binding. See the QASMTrans-specific section for limitations.

### Classification Notes

- **Native API:** Directly exposed by the transpiler's API or data model.
- **Native estimate:** Provided by the transpiler's own resource estimation functionality.
- **Derived:** Calculated using information exposed by the transpiler's API.
- **External:** Obtained using an external framework or circuit representation.
- **Not verified:** No confirmed API or implementation has been established.
- **Not supported:** The inspected circuit representation does not expose or preserve the metric.

**Important qualifications:**

1. **QuTub:** Circuit width and classical bit count are available through circuit fields. Ordinary circuit depth was not identified; T-depth is available through resource estimation. Gate counts are available at circuit, native-circuit, and backend-circuit levels. Routing and restoration SWAP counts are available through the routing API.
2. **blind:** `n_qubits` and `n_cbits` are protocol fields. Ordinary gate counts and depth are obtained from the reconstructed Qiskit circuit, not native blind-transpiler resource metrics. Protocol-specific counts such as client, server, and secure gates are not equivalent to ordinary circuit gate counts.
3. **BQSKit:** `num_qudits`, `num_operations`, and `depth` are native APIs. Gate-specific counts can be derived using `gate_set` and `count()`. The inspected QASM2 import path ignores measurement operations, so measurement and classical-bit information cannot be reliably recovered through that path.
4. **Cirq:** Qubit count, moment-based depth, and measurement detection are available through native APIs or circuit operations. Operation counts, gate-arity counts, SWAP count, T-count, and Clifford count can be derived by inspecting operations. Measurement keys are not equivalent to classical bits.
5. **Classiq:** Logical and hardware-transpiled metric APIs expose width, depth, and operation counts by type. Total operation count and gate-arity-specific counts can potentially be derived from `count_ops`. Runtime validation remains blocked because synthesis returned an HTTP 403 authorization failure. The source-level API findings are documented, but runtime behavior has not been confirmed.
6. **PyZX:** `Circuit.qubits`, `Circuit.bits`, `Circuit.depth()`, `Circuit.tcount()`, and `Circuit.twoqubitcount()` expose native metrics. `stats_dict(depth=True)` provides additional statistics, including operation count, measurement count, and a restricted Clifford count. One-qubit counts and SWAP counts can be derived by inspecting the original gate list. PyZX's `tcount()` is phase-based and should not be interpreted as a simple count of gates named T. `twoqubitcount()` expands the circuit to basic gates, so a SWAP contributes three CNOT gates. `stats_dict()` has different counting semantics for its `gates`, `twoqubit`, and `clifford` fields; these should not be assumed to be interchangeable with expanded-circuit counts.
7. **QASMTrans:** The C++ `Circuit` class exposes qubit count, operation count, and routing SWAP count, but these accessors are not exposed through the current Python binding. Classical-bit count can be derived from classical-register widths in C++. Gate counts and T-count require gate-level analysis. The current Python workflow returns transpiled QASM, so common metrics such as depth and final-output gate counts should be calculated externally. Measurement statements are recognized by the parser but are not materialized in the tested transpilation path. The returned measurement mappings were undefined (`-1`). Mapomatic fidelity values are mapping-candidate estimates, not general final-circuit fidelity. The `Gate::n_qubits` field requires caution because some direct gate-construction paths may leave its default arity unchanged.
8. **qBraid:** OpenQASM 2/3 wrappers expose qubit count, classical-bit count, and circuit depth through PyQASM-backed properties. Total operation count, gate-arity counts, gate counts by type, measurement count, SWAP count, and T-count are derived from the unrolled PyQASM AST. The wrapper's depth property uses `depth(decompose_native_gates=False)`. Decomposed depth is separately available through PyQASM but is not T-depth. Conditional branches require recursive AST traversal; structural counts include gates from both branches and therefore do not necessarily represent runtime-executed gate counts. The tested qBraid QASM3 conversion preserved circuit operations rather than optimizing them. IonQ has different wrapper capabilities: its depth property raises `NotImplementedError`, and its classical-bit count is representation-specific.
9. **Qiskit:** Native APIs expose qubit count, classical-bit count, operation size, circuit depth, and operation-type counts. Gate-arity counts, measurement count, SWAP count, and T-count can be derived from circuit instructions. T-depth is derived using a dependency-aware calculation that preserves dependencies through non-T gates; the implementation passed ten unit tests. Clifford counting is partially validated using `Clifford(op)` and requires an `UNKNOWN` classification for operations that cannot be conclusively classified. Default `size()` and `depth()` exclude directives, while `count_ops()` can include them. Measurement and reset instructions contribute to size and depth. Control-flow operations require separate handling.
10. **Qiskit-ZX:** Qiskit-ZX is a Qiskit transpiler optimization pass implemented using PyZX. It does not expose an independent circuit-metrics API. Metrics are obtained from the output Qiskit circuit: Qiskit APIs provide width, size, depth, and operation-type counts, while gate-arity counts, measurement count, SWAP count, T-count, T-depth, and Clifford count are calculated from the output circuit. Its optimization implementation processes supported unitary segments using PyZX and preserves non-unitary operations and unsupported operations as boundaries. The default optimizer uses `full_reduce`, circuit extraction, output-permutation handling, and `basic_optimization`. The optimizer accepts a transformed segment only when it has fewer PyZX gate objects than the original segment. Runtime tests confirmed cancellation of equivalent gate sequences, conversion of three-CX SWAP patterns into explicit SWAP gates, preservation of tested Toffoli and unsupported operations, and preservation of tested measurement, reset, and conditional structures. No fidelity estimation API was identified.
11. **QMAP:** MQT QMAP exposes circuit information through `MappingResults.input_` and `MappingResults.output`, including qubit count, total gate count, single-qubit gate count, CNOT count, SWAP count, direction-reversal count, and fidelity information. Mapping time and timeout status are available through `MappingResults.time` and `MappingResults.timeout`. The heuristic search also exposes expanded/generated node counts, time per node, and branching-factor statistics. Output circuit depth, gate counts by type, and measurement count can be obtained from the returned Qiskit `QuantumCircuit`, but these are external Qiskit measurements rather than QMAP-native metrics. QMAP's internal output gate count decomposes each SWAP into three CNOT gates, whereas the returned Qiskit circuit can retain explicit SWAP instructions. The output `CircuitInfo.layers` value was zero in the tested mapped circuits and must not be treated as output circuit depth. Calibration-dependent fidelity was validated using synthetic `GenericBackendV2` properties; it is an estimate, not experimentally measured hardware fidelity. The exact mathematical interpretation of `total_log_fidelity` remains unverified.
12. **Quartz:** `PyGraph.gate_count`, `PyGraph.depth`, and `PyGraph.t_count` are native properties. `PyGraph.t_count` counts both T and TDG gates. `PyGraph` does not expose a verified qubit-count property; `PyDAG.num_qubits` is available, but this was validated only for the PyDAG representation and must not be assumed to describe a populated `PyGraph`. Classical-register declarations and measurement statements are ignored by the inspected QASM parser. One-qubit and two-qubit counts, gate counts by type, and SWAP count can be derived by inspecting graph nodes and their gate metadata. T-depth is derived from graph dependencies. Clifford counting is limited to a fixed set of recognized Clifford gates because parameter values are not exposed through the inspected PyGate/PyNode API. No fidelity or noise-estimation API was identified.
13. **staq:** The `pystaq.Program.get_resources()` API returns a textual resource report containing qubit count, classical-bit count, circuit depth, gate counts by type, measurement count, SWAP count, and T-count. Total operation count and gate-arity counts are derived by parsing and classifying the reported gate entries. The default report combines T and TDG counts under `t`; `no_merge_dagger=True` exposes them separately. `unbox_qelib=True` changes the gate representation to decomposed QELIB gate entries and should be treated as a separate metric view. Compilation modifies the `Program` in place, allowing input and output reports to be collected from the same program. Runtime tests confirmed that optimization levels 2 and 3 decomposed CCX operations and changed gate counts and depth. T-depth is not exposed by the inspected API. Clifford count is derived and requires a documented gate classification. Device fidelity configuration exists, but no circuit-level estimated-fidelity API was verified.
14. **TKET:** The `pytket.Circuit` API exposes qubit count, classical-bit count, total operation count, one-qubit and two-qubit gate counts, multi-qubit gate counts, circuit depth, two-qubit depth, operation-type counts, measurement count, SWAP count, and T-count. `depth_by_type()` provides operation-type depth and supports a set of operation types, allowing combined T/TDG depth to be obtained directly. `get_resources()` returns `ResourceData`, which exposes gate-depth bounds, two-qubit gate-depth bounds, operation-type count bounds, and operation-type depth bounds. Clifford classification is available through `command.op.is_clifford()`, but the method is conservative: a `True` result guarantees Clifford membership, while a `False` result does not necessarily prove non-Clifford membership. Non-unitary operations must be excluded explicitly; `Op.is_gate()` returns `True` for Measure in the tested version. `Circuit.depth()` excludes barriers, while `ResourceData.get_gate_depth()` included the tested barrier. Optimization passes can change gate counts and depth, so metrics must be recalculated from the output circuit. No circuit-level estimated-fidelity API was verified.
15. **Tweedledum:** `Circuit.num_qubits()`, `num_cbits()`, `num_ancillae()`, `num_wires()`, and `len(circuit)` provide native dimensions and instruction count. `passes.compute_depth()`, `compute_asap_layers()`, and `compute_alap_layers()` provide native depth and scheduling information. Gate counts by type, gate-arity counts, measurement count, barrier count, SWAP count, and T-count are derived by iterating over instructions and inspecting `Instruction.kind()` and `Instruction.num_qubits()`. T-depth is derived from the distinct ASAP or ALAP layers occupied by `std.t` and `std.tdg` instructions; it is a layer-based value for the current representation, not a globally optimized Clifford+T T-depth. Clifford counting is restricted to the tested fixed-gate set; parameterized rotations and generic `py_op` instructions require separate handling. `Instruction.num_controls()` exists, but controlled-gate behavior was not validated. `Circuit.from_qasm_string()` and `from_qasm_file()` are exposed but rejected the tested Python `str` and `bytes` arguments with binding `TypeError`s. `passes.count_operators()` also failed Python return-value conversion. Critical-path analysis is exposed, but mapping `InstRef` UIDs back to instruction metadata was not completed. No circuit-level fidelity API was verified.


## 4. QuTub-Specific Metrics

| Metric | API / Field | Classification |
|---|---|---|
| Gate count by type | `Circuit::gate_counts()` | Native API |
| Native 1Q / 2Q counts | `NativeCircuit::gate_counts()` | Native API |
| Backend 1Q / 2Q counts | `BackendCircuit::gate_counts()` | Native API |
| T-count | `ResourceBudget.t_count` | Native estimate |
| T-depth | `ResourceBudget.t_depth` | Native estimate |
| Clifford count | `ResourceBudget.clifford_count` | Native estimate |
| Measurement count | `ResourceBudget.measurement_count` | Native estimate |
| Exact rotation count | `ResourceBudget.exact_rotation_count` | Native estimate |
| Approximated rotations | `ResourceBudget.approximated_rotations` | Native estimate |
| Routing and restoration SWAP counts | `restoration_swap_count()` | Native routing API |
| Estimated fidelity | `estimate_circuit_fidelity()` and backend variant | Native estimate |

Detailed findings: [QuTub_Metrics.md](QuTub_Metrics.md)

## 5. Cross-Transpiler Comparison Rules

1. Use the same input circuits for all transpilers.
2. Calculate common metrics from the final transpiled output using consistent definitions.
3. Preserve native metrics separately from framework-calculated metrics.
4. Record the circuit stage associated with every metric.
5. Distinguish ordinary circuit depth from T-depth.
6. Distinguish estimated fidelity from experimentally measured fidelity.
7. Record unavailable metrics as `N/A` rather than assuming zero.
8. Document metric definitions before comparing results across tools.
9. Clearly distinguish original-circuit counts from counts after decomposition or basis-gate expansion.
10. Record whether measurements, resets, barriers, and directives are included or excluded from operation counts.
11. Preserve gate counts for three-or-more-qubit operations separately; do not force multi-qubit gates into the two-qubit category.
12. Record the decomposition configuration used for each metric, particularly when decomposition changes gate counts or depth.
13. Distinguish static structural counts from runtime-executed operation counts when circuits contain conditional branches or loops.
14. Preserve metric provenance, including whether a metric comes from a native API, a native estimate, an external framework, or a derived calculation.
15. For optimization passes that return a circuit in another framework's representation, identify the representation used for metric extraction. Do not classify the receiving framework's APIs as native APIs of the optimization pass.
16. Record optimization-pass configuration and whether the pass accepted or rejected a transformation. A pass may leave a circuit unchanged when no beneficial transformation is found.



## 6. BQSKit-Specific Metrics

| Metric | API | Classification |
|---|---|---|
| Cycle count | `circuit.num_cycles` | Native API |
| Gate set | `circuit.gate_set` | Native API |
| Active qudits | `circuit.active_qudits` | Native API |
| Parallelism | `circuit.parallelism` | Native API |
| Number of operations | `circuit.num_operations` | Native API |
| Circuit depth | `circuit.depth` | Native API |
| Gate-specific count | `circuit.count(operation_or_gate)` | Native API |

Detailed findings: [BQSKit_Metrics.md](BQSKit_Metrics.md)

## 7. Cirq-Specific Metrics

| Metric | API / Method | Classification |
|---|---|---|
| Moment-based circuit depth | `len(circuit)` | Native API |
| Qubit count | `circuit.all_qubits()` | Native API |
| Total operations | `circuit.all_operations()` | Derived |
| Measurement presence | `circuit.has_measurements()` | Native API |
| Measurement keys | `circuit.all_measurement_key_names()` | Native API |
| Gate-type search | `circuit.findall_operations_with_gate_type()` | Native API |
| 1Q / 2Q / multi-qubit counts | `cirq.num_qubits(op)` over operations | Derived |
| Measurement operation count | `cirq.is_measurement(op)` | Derived |
| Measured qubit count | `cirq.num_qubits(op)` for measurement operations | Derived |
| SWAP count | Operation comparison with `cirq.SWAP` | Derived |
| T-count | Exact T and T† operation comparison | Derived |
| Clifford operation count | `cirq.has_unitary()` and `cirq.has_stabilizer_effect()` | Derived |
| Reset count | `isinstance(op.gate, cirq.ResetChannel)` | Derived |

Detailed findings: [Cirq_Metrics.md](Cirq_Metrics.md)

## 8. Classiq-Specific Metrics

| Metric | API / Field | Classification |
|---|---|---|
| Logical width | `classiq.get_circuit_metrics(quantum_program).width` | Native API |
| Logical depth | `classiq.get_circuit_metrics(quantum_program).depth` | Native API |
| Logical operation counts | `classiq.get_circuit_metrics(quantum_program).count_ops` | Native API |
| Transpiled width | `classiq.get_transpiled_circuit_metrics(quantum_program).width` | Native API |
| Transpiled depth | `classiq.get_transpiled_circuit_metrics(quantum_program).depth` | Native API |
| Transpiled operation counts | `classiq.get_transpiled_circuit_metrics(quantum_program).count_ops` | Native API |
| Total operation count | Sum of numeric values in `count_ops` | Derived |
| 1Q / 2Q gate counts | Derive from operation names and gate arity in `count_ops`, where identifiable | Derived |

**Validation qualification:** Source-level APIs were inspected in Classiq 1.37.0. Runtime synthesis validation could not be completed because the service returned HTTP 403 (authorization failure). Do not treat unverified measurement, SWAP, T-count, T-depth, Clifford-count, classical-bit-count, or fidelity metrics as zero or unsupported.

Detailed findings: [Classiq_Metrics.md](Classiq_Metrics.md)

## 9. PyZX-Specific Metrics

| Metric | API / Method | Classification |
|---|---|---|
| Qubit count | `circuit.qubits` | Native API |
| Classical bit count | `circuit.bits` | Native API |
| Original gate count | `len(circuit.gates)` | Native API |
| Circuit depth | `circuit.depth()` | Native API |
| T-count | `circuit.tcount()` | Native API |
| Two-qubit count | `circuit.twoqubitcount()` | Native API |
| Circuit statistics | `circuit.stats_dict(depth=True)` | Native API |
| Human-readable statistics | `circuit.stats()` | Native API |
| Gate count by type | `Counter(g.name for g in circuit.gates)` | Derived |
| 1-qubit gate count | Inspect original gate arity | Derived |
| SWAP count | Inspect original gate list for SWAP gates | Derived |
| Basic-gate decomposition | `circuit.to_basic_gates()` | Native API |
| Expanded gate count | `len(circuit.to_basic_gates().gates)` | Derived |
| Expanded circuit depth | `circuit.to_basic_gates().depth()` | Derived |
| CNOT count (CNOT-only representation) | `CNOT_tracker.count_cnots()` | Native API |
| CNOT depth (CNOT-only representation) | `CNOT_tracker.cnot_depth()` | Native API |
| T-depth | No verified API | Not verified |
| Estimated fidelity | No verified API | Not verified |

**PyZX metric interpretation notes:**

1. `circuit.qubits` and `circuit.bits` report the circuit's quantum and classical bit counts.
2. `len(circuit.gates)` counts the original gate-list entries, including measurement operations.
3. `circuit.depth()` reports depth for the original gate representation. Its implementation explicitly handles selected gate types; validate unusual or unsupported gate types before relying on the result.
4. `circuit.tcount()` uses the phase denominator of phase gates. It is a synthesis-oriented T-count and is not simply the number of gates whose name is `T`.
5. `circuit.twoqubitcount()` converts the circuit to basic gates and counts CNOT and CZ gates. A SWAP is expanded into three CNOT gates.
6. `stats_dict(depth=True)` calculates depth after basic-gate expansion. Its `gates` field counts original gate-list entries, while its `twoqubit` field counts selected original gate types (CZ, XCX, and CNOT). These statistics therefore do not necessarily match expanded-circuit counts.
7. The `clifford` field in `stats_dict()` uses PyZX's recognized Clifford gate categories. Treat it as PyZX's restricted classification rather than a general decomposition-based Clifford count.
8. `CNOT_tracker` metrics apply to CNOT-only representations and must not be used as full-circuit metrics without an appropriate conversion.

Detailed findings: [PyZX_Metrics.md](PyZX_Metrics.md)

## 10. QASMTrans-Specific Metrics

| Metric | API / Method | Classification |
|---|---|---|
| Qubit count | `Circuit::num_qubits()` | Native API* |
| Classical bit count | Sum of `creg.width` from `Circuit::get_cregs()` | Derived* |
| Total operation count | `Circuit::num_gates()` | Native API* |
| 1-qubit gate count | Gate arity/type analysis | Derived* |
| 2-qubit gate count | Gate arity/type analysis | Derived* |
| Gate count by type | `Gate::op_name` / `OP` | Derived* |
| Circuit depth | No ordinary depth API found; calculate from final QASM | External |
| Measurement count | Measurement statements dropped in tested Python path | Not supported |
| SWAP count | `Circuit::get_routing_swap_count()` | Native API* |
| T-count | Count `T` and `TDG` in selected gate representation | Derived* |
| T-depth | No native T-depth API found | Not verified |
| Clifford count | No validated Clifford classification | Not verified |
| Estimated fidelity | Mapomatic mapping-candidate fidelity estimate | Native estimate* |

\* Native C++ functionality is not exposed through the current Python binding.

### QASMTrans-specific notes

1. The Python package exposes `transpile_qasm`, `TranspileOptions`, and `TranspileResult`. The result exposes output QASM, logs, mappings, and paths, but not the internal circuit or native metric accessors.
2. `Circuit::num_gates()` counts entries in the current internal gate vector. Metric values can vary by transpilation stage.
3. `Gate::n_qubits` is not universally reliable without auditing direct gate construction. The constructor accepts `extra` before `n_qubits`; some direct calls may leave arity at its default value.
4. `Circuit::CS()` constructs a controlled-S gate but does not append it to the gate vector.
5. Measurement statements are recognized by the parser but are not materialized in the tested internal circuit path. Runtime output QASM omitted measurements, and measurement mappings were unresolved (`-1`).
6. Classical-bit count can be derived from parsed classical-register widths in C++, but it is not exposed through the Python result.
7. `Circuit::get_routing_swap_count()` is a routing-stage metric. It is distinct from the SWAP count in the final backend-lowered output.
8. `get_critical_path_latency()` is a time value and must not be treated as ordinary circuit depth.
9. Mapomatic fidelity values are mapping-candidate estimates, not general final-circuit fidelity.
10. For the current Python integration, calculate common final-circuit metrics from `TranspileResult.output_qasm` using a common external parser. Do not interpret missing measurements as zero.

Detailed findings: [QASMTrans_Metrics.md](QASMTrans_Metrics.md)

## 11. qBraid-Specific Metrics


### 11.1 Environment Details

| Property | Value |
|---|---|
| Python Version | 3.11.17 |
| qBraid Version | 0.13.1.dev0 (distribution metadata) |
| PyQASM Version | 1.3.0 |
| Conda Environment | `transpiler-qbraid` |

### 11.2 qBraid APIs and Metric Sources

| Metric | API / Method | Classification |
|---|---|---|
| Qubit count | `GateModelProgram.num_qubits` / `OpenQasm2Program.num_qubits` / `OpenQasm3Program.num_qubits` | Native API |
| Classical bit count | `GateModelProgram.num_clbits` / OpenQASM wrapper properties | Native API |
| Circuit depth | `GateModelProgram.depth` / PyQASM `depth()` | Native API |
| Total operation count | Recursively count unrolled `QuantumGate` AST nodes | Derived |
| 1-qubit gate count | Count unrolled gate nodes with one effective operand | Derived |
| 2-qubit gate count | Count unrolled gate nodes with two effective operands | Derived |
| 3+ qubit gate count | Count unrolled gate nodes with three or more effective operands | Derived |
| Gate count by type | Group unrolled `QuantumGate` nodes by normalized gate name | Derived |
| Measurement count | Count unrolled `QuantumMeasurementStatement` nodes | Derived |
| SWAP count | Count explicit `swap` nodes in the unrolled AST | Derived |
| T-count | Count `t` and `tdg` nodes in the unrolled AST | Derived |
| T-depth | No verified API | Not verified |
| Clifford count | No verified API | Not verified |
| Estimated fidelity | No verified API | Not verified |


### qBraid-specific notes

1. **PyQASM-backed wrapper properties:** The OpenQASM 2/3 wrappers expose `num_qubits`, `num_clbits`, and `depth`. These properties delegate to the underlying PyQASM module.
2. **Depth semantics:** The wrapper's `depth` property calls `self._module.depth(decompose_native_gates=False)`. This is the wrapper's reported unrolled-program critical-path depth with native-gate decomposition disabled.
3. **Decomposed depth:** PyQASM also supports `depth(decompose_native_gates=True)`. This can produce a different result when gates are decomposed. It is not T-depth.
4. **Unrolled AST:** `module.unroll()` and `module.unrolled_ast` provide the representation used for deriving gate and measurement counts.
5. **Gate counting:** Count `QuantumGate` nodes recursively. Use `stmt.name.name` for the normalized gate name and the operand list for gate arity.
6. **Multi-qubit gates:** Keep gates with three or more operands separate from one-qubit and two-qubit counts. Do not force CCX or other multi-qubit gates into the two-qubit category.
7. **Gate broadcasting:** Register-wide operations are expanded into individual gate nodes. Derived counts therefore represent individual gate applications, not just source-level statements.
8. **Custom gates:** Custom gate definitions were expanded into their constituent operations in the tested path.
9. **Controlled gates:** Controlled operations were normalized during unrolling. For example, controlled X was represented as CX, and two controls on X were represented as CCX in the tested cases.
10. **Negative controls:** Negative controls can introduce additional X operations during unrolling. Derived counts must use the unrolled AST rather than only the original source statements.
11. **CSWAP decomposition:** CSWAP was decomposed into CX, H, T, and Tdg operations in the tested path. Consequently, an explicit SWAP count does not count CSWAP as a SWAP, and T-count can increase after decomposition.
12. **Measurement count:** Register-wide measurements are expanded into individual `QuantumMeasurementStatement` nodes. Count these nodes recursively.
13. **Reset and barriers:** `QuantumReset` and `QuantumBarrier` are separate AST statement types. They should be tracked separately and excluded from unitary gate counts.
14. **Conditional branches:** Recursive AST traversal is required to inspect nested branches. Structural counts include gates from both branches, even though only one branch may execute at runtime.
15. **Bounded loops:** Tested bounded `for` loops were expanded into individual gate nodes. More complex loop behavior, particularly while loops, was not fully validated.
16. **Conversion behavior:** The tested conversion from an OpenQASM 3 AST to a QASM3 string preserved the circuit's operation structure and extracted metrics. The inspected `transpile()` implementation selects and applies registered conversion functions; it does not independently invoke a general optimization pass.
17. **Conversion graph:** The inspected default graph contained seven nodes and four registered edges:
    - `openqasm3 -> ionq`
    - `openqasm3 -> qasm3`
    - `qasm3 -> ionq`
    - `qasm3 -> openqasm3`
18. **Conversion metadata:** All four inspected edges had `native=True` and weight `0.25`. The `native` flag describes the registered conversion, not a native circuit-metric implementation. The weight is graph metadata, not a fidelity or optimization score.
19. **IonQ wrapper:** `IonQProgram.depth` raises `NotImplementedError`. Its `num_clbits` property returns zero for the IonQ representation. These findings must not be generalized to OpenQASM wrappers.
20. **Other SDK wrappers:** Optional SDK dependencies were absent from the inspected environment. The metric capabilities of all other concrete qBraid SDK wrappers were not exhaustively validated.

### qBraid depth validation

A CSWAP test demonstrated that the decomposition option materially changes the reported depth:

| Measurement | Result |
|---|---:|
| `depth(False)` | 1 |
| `depth(True)` | 13 |
| Unrolled AST gate count | 17 |

For two sequential CSWAP operations:

| Measurement | Result |
|---|---:|
| `depth(False)` | 2 |
| `depth(True)` | 26 |
| Unrolled AST gate count | 34 |

These values demonstrate why the decomposition configuration must be recorded alongside depth and gate-count metrics.

### qBraid conversion validation

The following circuit was inspected before and after conversion from an OpenQASM 3 AST to a QASM3 string:

```qasm
OPENQASM 3.0;
include "stdgates.inc";

qubit[3] q;

h q[0];
cx q[0], q[1];
cswap q[0], q[1], q[2];
t q[2];
```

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

The tested conversion preserved the circuit operations and extracted metrics.

**Integration recommendation:** Use qBraid's OpenQASM wrapper for native properties and PyQASM's unrolled AST for derived metrics. Record decomposition settings, distinguish static structural counts from runtime-executed counts, and do not interpret format conversion as circuit optimization.

Detailed findings: [qBraid_Metrics.md](qBraid_Metrics.md)



## 12. Qiskit-Specific Metrics

### 12.1 Environment Details

| Property | Value |
|---|---|
| Python Version | 3.11.17 |
| Qiskit Version | 2.7.0.dev0+5a994f8 |
| Conda Environment | `transpiler-qiskit` |
| Installation Type | Local source checkout |
| Source Location | `/home/cdac/Desktop/Transpilers/Qiskit_Transpiler/qiskit/qiskit/__init__.py` |

### 12.2 Native APIs

| Metric | API / Method | Classification |
|---|---|---|
| Qubit count | `qc.num_qubits` | Native API |
| Classical bit count | `qc.num_clbits` | Native API |
| Total operation count | `qc.size()` | Native API |
| Circuit depth | `qc.depth()` | Native API |
| Gate count by type | `qc.count_ops()` | Native API |
| Nonlocal gate count | `qc.num_nonlocal_gates()` | Native API |
| Circuit instruction access | `qc.data` | Native API |
| Parameter count | `qc.num_parameters` | Native API |
| Parameter collection | `qc.parameters` | Native API |
| Bit index lookup | `qc.find_bit(bit)` | Native API |

### 12.3 Derived Metrics

| Metric | API / Method | Classification |
|---|---|---|
| 1-qubit gate count | Inspect `qc.data` and count unitary instructions with one qubit operand | Derived |
| 2-qubit gate count | Inspect `qc.data` and count unitary instructions with two qubit operands | Derived |
| 3+ qubit gate count | Inspect `qc.data` and count unitary instructions with three or more qubit operands | Derived |
| Measurement count | Count instructions with operation name `measure` | Derived |
| Reset count | Count instructions with operation name `reset` | Derived |
| Barrier count | Count instructions with operation name `barrier` | Derived |
| SWAP count | Count explicit instructions with operation name `swap` | Derived |
| T-count | Count instructions named `t` and `tdg` | Derived |
| T-depth | Dependency-aware calculation over circuit instructions | Derived |
| Clifford count | Classify supported unitary operations using `Clifford(op)` | Derived |
| Estimated fidelity | No verified API identified | Not verified |

### 12.4 Important Qiskit Interpretation Notes

1. `qc.num_qubits` and `qc.num_clbits` report allocated quantum and classical bits.
2. `qc.size()` counts circuit instructions and excludes directives by default. Measurement and reset instructions contribute to the size.
3. `qc.depth()` calculates critical-path depth and excludes directives by default. Measurement and reset instructions can contribute to depth.
4. Qiskit's depth documentation warns that depth is not well-defined for circuits containing control-flow operations.
5. `qc.count_ops()` returns operation-type counts and can include directives such as barriers, measurement instructions, reset instructions, and control-flow containers.
6. `qc.num_nonlocal_gates()` counts gates involving two or more qubits. It is not equivalent to a two-qubit gate count because it includes three-or-more-qubit gates.
7. Gate-arity metrics should exclude directives, measurements, resets, and control-flow containers from ordinary unitary gate counts.
8. CCX and CSWAP are three-qubit operations and must not be included in the two-qubit gate count.
9. Explicit SWAP count is representation-dependent. A transpilation or decomposition pass may replace SWAP gates with other operations.
10. T-count is derived by counting explicit T and Tdg instructions. Arbitrary rotations are not automatically included.
11. Filtering a circuit to retain only T/Tdg instructions and calling `depth()` does not reliably calculate T-depth because it can remove dependencies mediated by non-T gates.
12. The dependency-aware T-depth calculation preserves dependencies through intervening unitary operations and increments the depth only for T/Tdg instructions. It passed ten validation cases.
13. The current T-depth implementation is validated for the tested unitary gate circuits. Control-flow, measurement, and reset operations are outside its validated scope. Directives are excluded.
14. Clifford classification uses `qiskit.quantum_info.Clifford`. Successful conversion identifies supported Clifford operations. Conversion failure alone does not prove that an operation is non-Clifford.
15. Use three Clifford classification outcomes: `CLIFFORD`, `NON_CLIFFORD`, and `UNKNOWN`. Exclude directives, measurements, and resets from the Clifford gate count.
16. If unknown operations remain, report the positively identified Clifford count as partial rather than presenting it as a complete circuit Clifford count.
17. Control-flow containers are counted as outer instructions. Counting instructions inside their blocks requires recursive traversal and represents structural counts, not necessarily runtime execution counts.
18. No suitable native fidelity estimation API was identified in the inspected Qiskit API and runtime tests.

### 12.5 T-Depth Validation

The dependency-aware T-depth implementation was tested against ten circuit cases.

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

### 12.6 Clifford Classification Validation

The following operations successfully converted to a Clifford representation in the inspected environment:

- I, H, X, Y, Z
- S, Sdg
- SX, SXdg
- CX, CZ, SWAP
- RX(pi/2), RY(pi/2), RZ(pi/2), P(pi/2)
- iSWAP
- RXX(pi/2)

The following tested operations failed conversion:

- T, Tdg
- CCX, CSWAP, CCZ
- RX(pi/4), P(pi/4)
- CH, CS, CRZ(pi/2), CRZ(pi/4)
- Parameterized RX(theta), RZ(theta)
- Measure and Reset

A failed conversion must be treated cautiously. It may indicate a non-Clifford operation, unsupported representation, parameterization, or non-unitary operation.

Barriers are directives and must not be counted as Clifford gates, even though conversion of a barrier operation succeeded in one test.

### Stage Plugin Discovery

The installed Qiskit build exposes the following stage plugins through
`list_stage_plugins()`.

| Stage | Available plugins |
|---|---|
| Init | default |
| Layout | default, dense, sabre, trivial |
| Routing | basic, default, lookahead, none, sabre |
| Translation | default, synthesis, translator |
| Optimization | default |
| Scheduling | alap, asap, default |

Unitary synthesis plugins discovered through
`unitary_synthesis_plugin_names()`:

- aqc
- clifford
- default
- gridsynth
- sk

The unitary synthesis plugin discovery API is available from:

`qiskit.transpiler.passes.synthesis`

These results describe the installed plugin inventory, not a guarantee
that every plugin supports every target basis or circuit.


### 12.7 Scheduling and Delay-Padding Metrics

This experiment investigated Qiskit's ASAP and ALAP scheduling analysis passes, scheduling property sets, operation start times, circuit-duration estimation, explicit delay insertion, and per-qubit timing APIs.

The experiment used a three-qubit synthetic target with the following configuration:

| Property | Value |
|---|---:|
| Number of qubits | 3 |
| Target time resolution (`dt`) | 1 ns |
| Single-qubit gate duration | 35 ns |
| CX gate duration | 280 ns |
| Single-qubit gate error | 0.001 |
| CX gate error | 0.01 |
| Delay instruction support | All three qubits |

The target is synthetic and is used only for API discovery and scheduling experiments. Its durations and error values must not be interpreted as real hardware calibration data.

#### 12.7.1 Scheduling Analysis Passes

Qiskit exposes two scheduling analysis passes:

| Pass | Classification | Description |
|---|---|---|
| `ASAPScheduleAnalysis` | Native API | Calculates operation start times as early as possible while satisfying scheduling dependencies and duration constraints. |
| `ALAPScheduleAnalysis` | Native API | Calculates operation start times as late as possible while preserving the overall schedule duration and dependencies. |

Both passes were successfully executed using:

```python
from qiskit.transpiler import PassManager
from qiskit.transpiler.passes.scheduling import (
    ASAPScheduleAnalysis,
    ALAPScheduleAnalysis,
)

asap_pm = PassManager([
    ASAPScheduleAnalysis(target=target)
])

alap_pm = PassManager([
    ALAPScheduleAnalysis(target=target)
])

asap_scheduled = asap_pm.run(circuit.copy())
alap_scheduled = alap_pm.run(circuit.copy())
```

These are analysis passes. They calculate scheduling information but do not insert explicit `Delay` instructions into the circuit.

#### 12.7.2 Scheduling Property Set and NodeDurations

Both scheduling passes populate the following property-set fields:

| Property | Classification | Description |
|---|---|---|
| `original_qubit_indices` | Native API | Tracks original qubit indices. |
| `num_input_qubits` | Native API | Records the number of input qubits. |
| `time_unit` | Native API | Records the scheduling time unit. |
| `node_start_time` | Native API | Stores operation-node scheduling information. |

The following API was inspected:

```python
node_start_time = property_set["node_start_time"]
```

Its runtime type was:

```python
qiskit._accelerate.scheduling.NodeDurations
```

The inspected object exposes the following methods:

| API | Classification | Description |
|---|---|---|
| `NodeDurations.keys()` | Native API | Returns the operation-node keys. |
| `NodeDurations.values()` | Native API | Returns the associated values. |
| `NodeDurations.items()` | Native API | Returns operation-node/value pairs. |
| `NodeDurations.copy()` | Native API | Returns a copy of the mapping. |
| `NodeDurations.clear()` | Native API | Clears the mapping. |
| `NodeDurations.pop(node)` | Native API | Removes and returns the value associated with a node. |
| `len(NodeDurations)` | Native API | Returns the number of mapping entries. |
| Iteration and indexing | Native API | Supports iteration and indexed lookup. |

The inspected object did not expose a `get()` method.

**Important interpretation:** Although the `NodeDurations` class documentation describes a mapping between DAG operation nodes and durations, the values observed in `property_set["node_start_time"]` were operation start times in this experiment. This property must therefore be documented according to its observed scheduling-pass semantics.

The mapping contained 13 entries for the 13 input operations. Its keys were `DAGOpNode` objects, and its values matched the operation start times returned by `QuantumCircuit.op_start_times`.

These two interfaces expose the same underlying scheduling information and must not be counted as independent metrics.

#### 12.7.3 Operation Start Times

The following native API was successfully inspected:

```python
scheduled_circuit.op_start_times
```

**Classification: Native API**

It returns operation start times in circuit instruction order.

The API was confirmed on the circuits produced by both scheduling analysis passes and on the circuits after delay padding.

The measured start times were:

| Operation | Gate | Qubits | ASAP Start (dt) | ALAP Start (dt) |
|---:|---|---|---:|---:|
| 0 | H | Q0 | 0 | 0 |
| 1 | X | Q1 | 0 | 0 |
| 2 | CX | Q0, Q1 | 35 | 35 |
| 3 | S | Q0 | 315 | 595 |
| 4 | T | Q1 | 315 | 315 |
| 5 | H | Q2 | 0 | 315 |
| 6 | CX | Q1, Q2 | 350 | 350 |
| 7 | CX | Q0, Q1 | 630 | 630 |
| 8 | CX | Q1, Q0 | 910 | 910 |
| 9 | CX | Q0, Q1 | 1190 | 1190 |
| 10 | Z | Q1 | 1470 | 1715 |
| 11 | TDG | Q2 | 630 | 1435 |
| 12 | CX | Q2, Q0 | 1470 | 1470 |

All values are in `dt`, where 1 dt = 1 ns.

#### 12.7.4 Estimated Circuit Duration

The following API was successfully validated:

```python
scheduled_circuit.estimate_duration(
    target=target,
    unit="s"
)
```

**Classification: Native API**

It estimates the circuit duration using the supplied target and requested time unit.

| Metric | ASAP | ALAP |
|---|---:|---:|
| Estimated duration (seconds) | 1.75e-6 | 1.75e-6 |
| Estimated duration (microseconds) | 1.75 | 1.75 |
| Estimated duration (dt) | 1750 | 1750 |

Both scheduling methods produced the same overall circuit duration of 1.75 microseconds.

The deprecated `QuantumCircuit.duration` and `QuantumCircuit.unit` attributes were not used as metric sources.

#### 12.7.5 Derived Per-Qubit Busy and Idle Time

Per-qubit busy and idle times were calculated using operation start times and the corresponding instruction durations obtained from the target.

The following definitions were used:

- **First operation start:** Earliest start time of an operation involving the qubit.
- **Last operation stop:** Latest completion time of an operation involving the qubit.
- **Active span:** Last operation stop minus first operation start.
- **Busy time:** Sum of durations of operations involving the qubit. A two-qubit operation contributes its duration to both participating qubits.
- **Idle time:** Active span minus busy time.

**Classification: Derived**

Measured results:

| Qubit | ASAP Active Span (dt) | ASAP Busy (dt) | ASAP Idle (dt) | ALAP Active Span (dt) | ALAP Busy (dt) | ALAP Idle (dt) |
|---|---:|---:|---:|---:|---:|---:|
| Q0 | 1750 | 1470 | 280 | 1750 | 1470 | 280 |
| Q1 | 1505 | 1505 | 0 | 1750 | 1505 | 245 |
| Q2 | 1750 | 630 | 1120 | 1435 | 630 | 805 |

All values are in `dt`.

These are framework-derived metrics, not direct outputs of the ASAP or ALAP analysis passes.

Busy times must not be summed across qubits to calculate circuit duration because multi-qubit gate durations are counted for each participating qubit.

#### 12.7.6 Delay-Padding Transformation

Qiskit provides the following transformation pass:

```python
from qiskit.transpiler.passes.scheduling import PadDelay
```

**Classification: Native API**

Constructor inspected:

```python
PadDelay(
    fill_very_end=True,
    target=target,
    durations=None
)
```

`PadDelay` inserts explicit `Delay` instructions into idle periods of an already scheduled circuit.

The target must support the `delay` instruction on the qubits where padding is required. Delay support was added to the synthetic target for all three qubits in this experiment.

The pass was executed using:

```python
asap_pm = PassManager([
    ASAPScheduleAnalysis(target=target),
    PadDelay(
        fill_very_end=True,
        target=target
    )
])

alap_pm = PassManager([
    ALAPScheduleAnalysis(target=target),
    PadDelay(
        fill_very_end=True,
        target=target
    )
])

asap_padded = asap_pm.run(circuit.copy())
alap_padded = alap_pm.run(circuit.copy())
```

The `durations` argument is a legacy alternative to supplying a target. When both are supplied, the target takes precedence.

The pass inserts delay instructions to represent idle intervals and can fill the final idle interval using `fill_very_end=True`.

**Important implementation observation:** `PadDelay` copies and clears the existing `node_start_time` property mapping because the transformation creates a new DAG with different node identities. Therefore, the pre-padding node mapping must not be assumed to remain valid after padding.

#### 12.7.7 Delay Instruction Metrics

The following APIs were used to inspect the padded circuits:

```python
padded_circuit.count_ops()
padded_circuit.data
```

**Classification: Native API**

The delay instruction count was obtained from `count_ops()` using the `delay` operation name. Individual delay durations and qubit operands were inspected through circuit instructions.

Measured results:

| Metric | ASAP + PadDelay | ALAP + PadDelay |
|---|---:|---:|
| Original operation count | 13 | 13 |
| Inserted delay instructions | 4 | 4 |
| Final circuit size | 17 | 17 |
| Final circuit depth | 9 | 9 |
| Estimated duration | 1.75 µs | 1.75 µs |

Inserted delay instructions:

| Qubit | ASAP Delay (dt) | ALAP Delay (dt) |
|---|---:|---:|
| Q0 | 280 | 280 |
| Q1 | 245 | 245 |
| Q2 | 315 + 805 | 315 + 805 |

The delays were inserted at different positions depending on the scheduling method.

The delay count alone does not describe total idle time. The framework should record both the number of delay instructions and their durations.

#### 12.7.8 Per-Qubit Timing APIs After Padding

The following native `QuantumCircuit` methods were successfully validated on the padded scheduled circuits:

| API | Classification | Description |
|---|---|---|
| `QuantumCircuit.qubit_duration(*qubits)` | Native API | Returns the scheduled duration associated with the selected qubits. |
| `QuantumCircuit.qubit_start_time(*qubits)` | Native API | Returns the scheduled start time of the selected qubits. |
| `QuantumCircuit.qubit_stop_time(*qubits)` | Native API | Returns the scheduled stop time of the selected qubits. |

The inspected signatures were:

```python
qubit_duration(*qubits: Qubit | int)
qubit_start_time(*qubits: Qubit | int)
qubit_stop_time(*qubits: Qubit | int)
```

Measured results:

**ASAP + PadDelay**

| Qubit | `qubit_duration()` (dt) | `qubit_start_time()` (dt) | `qubit_stop_time()` (dt) |
|---|---:|---:|---:|
| Q0 | 1750 | 0 | 1750 |
| Q1 | 1505 | 0 | 1505 |
| Q2 | 1750 | 0 | 1750 |

**ALAP + PadDelay**

| Qubit | `qubit_duration()` (dt) | `qubit_start_time()` (dt) | `qubit_stop_time()` (dt) |
|---|---:|---:|---:|
| Q0 | 1750 | 0 | 1750 |
| Q1 | 1750 | 0 | 1750 |
| Q2 | 1435 | 315 | 1750 |

These methods were not successfully usable after the analysis-only scheduling pass. They were validated after applying `PadDelay`, which produces an explicitly padded scheduled circuit.

`qubit_duration()` represents the scheduled interval, including idle periods within that interval. It must not be interpreted as busy time.

#### 12.7.9 Scheduling Wall-Time Measurement

Scheduling and padding wall time was measured using Python's timing utilities.

**Classification: Harness-measured**

Example:

```python
import time

start_time = time.perf_counter()

scheduled_circuit = PassManager([
    ASAPScheduleAnalysis(target=target),
    PadDelay(fill_very_end=True, target=target)
]).run(circuit.copy())

elapsed_time = time.perf_counter() - start_time
```

The measured single-run results were:

| Configuration | Wall Time (seconds) |
|---|---:|
| ASAP + PadDelay | 0.00275852 |
| ALAP + PadDelay | 0.00229548 |

These are individual execution measurements, not statistically reliable performance comparisons. Repeated runs with warm-up, consistent system conditions, and summary statistics are required before drawing performance conclusions.

#### 12.7.10 Scheduling Metric Inventory

| Metric | API / Calculation | Classification | Validation Status |
|---|---|---|---|
| ASAP scheduling | `ASAPScheduleAnalysis` | Native API | Confirmed |
| ALAP scheduling | `ALAPScheduleAnalysis` | Native API | Confirmed |
| Scheduling property set | `PassManager.property_set` | Native API | Confirmed |
| Operation-node start-time mapping | `property_set["node_start_time"]` | Native API | Confirmed |
| NodeDurations keys | `NodeDurations.keys()` | Native API | Confirmed |
| NodeDurations values | `NodeDurations.values()` | Native API | Confirmed |
| NodeDurations items | `NodeDurations.items()` | Native API | Confirmed |
| Operation start times | `QuantumCircuit.op_start_times` | Native API | Confirmed |
| Estimated circuit duration | `QuantumCircuit.estimate_duration()` | Native API | Confirmed |
| Delay instruction count | `QuantumCircuit.count_ops()` | Native API | Confirmed |
| Per-qubit duration | `QuantumCircuit.qubit_duration()` | Native API | Confirmed after padding |
| Per-qubit start time | `QuantumCircuit.qubit_start_time()` | Native API | Confirmed after padding |
| Per-qubit stop time | `QuantumCircuit.qubit_stop_time()` | Native API | Confirmed after padding |
| Per-qubit busy time | Sum of target instruction durations | Derived | Confirmed |
| Per-qubit active span | Last stop time minus first start time | Derived | Confirmed |
| Per-qubit idle time | Active span minus busy time | Derived | Confirmed |
| Delay duration | Inspect `Delay` instructions in `qc.data` | Native API / Derived | Confirmed |
| Scheduling wall time | `time.perf_counter()` | Harness-measured | Confirmed |

#### 12.7.11 Overall Assessment

Qiskit provides native scheduling analysis through `ASAPScheduleAnalysis` and `ALAPScheduleAnalysis`. Both passes expose operation start-time information through the scheduling property set and `QuantumCircuit.op_start_times`.

The `PadDelay` transformation converts idle periods into explicit delay instructions. Once padding is applied, the resulting circuit provides usable per-qubit timing APIs through `qubit_duration()`, `qubit_start_time()`, and `qubit_stop_time()`.

The experiment confirmed that ASAP and ALAP can produce different operation placements while preserving the same overall circuit duration. Delay padding increases the circuit size and depth in the tested example but does not change its estimated makespan.

The benchmarking framework can therefore collect native scheduling information, explicit delay counts and durations, and per-qubit timing metrics. Busy time and idle time should remain classified as derived metrics, while scheduling execution time should be recorded separately as a harness-measured metric.

Detailed findings: [Qiskit_Metrics.md](Qiskit_Metrics.md)


## 13. Qiskit-ZX-Specific Metrics

### 13.1 Environment Details

| Property | Value |
|---|---|
| Python Version | 3.11.17 |
| Qiskit Version | 2.5.2 |
| PyZX Version | 0.10.7 |
| Qiskit-ZX Distribution | `qiskit-zx-transpiler` 0.0.1 |
| Conda Environment | `transpiler-qiskit-zx` |
| Python Package | `zxpass` |
| Plugin Entry Point | `qiskit.transpiler.optimization:zxpass` |
| Main Pass | `zxpass.zxpass.ZXPass` |

### 13.2 Architecture and Metric Source

Qiskit-ZX is a Qiskit transpiler optimization pass implemented using PyZX. It does not define an independent circuit data model or expose a separate circuit-metrics API.

The pass accepts a Qiskit `DAGCircuit`, converts supported operations into PyZX circuit segments, optimizes those segments, and reconstructs a Qiskit DAG.

The resulting circuit is therefore measured using Qiskit's circuit representation.

| Metric | API / Method | Classification |
|---|---|---|
| Qubit count | Output `QuantumCircuit.num_qubits` | External |
| Classical bit count | Output `QuantumCircuit.num_clbits` | External |
| Total operation count | Output `QuantumCircuit.size()` | External |
| 1-qubit gate count | Inspect output Qiskit circuit instructions and gate arity | Derived |
| 2-qubit gate count | Inspect output Qiskit circuit instructions and gate arity | Derived |
| 3+ qubit gate count | Inspect output Qiskit circuit instructions and gate arity | Derived |
| Gate count by type | Output `QuantumCircuit.count_ops()` | External |
| Circuit depth | Output `QuantumCircuit.depth()` | External |
| Measurement count | Count output instructions named `measure` | Derived |
| Reset count | Count output instructions named `reset` | Derived |
| SWAP count | Count explicit output instructions named `swap` | Derived |
| T-count | Count output instructions named `t` and `tdg` | Derived |
| T-depth | Dependency-aware calculation over output circuit instructions | Derived |
| Clifford count | Classify supported output operations using `Clifford(op)` | Derived |
| Estimated fidelity | No verified API identified | Not verified |

**Classification interpretation:**

- `External` means the metric is obtained from the Qiskit circuit returned by the Qiskit-ZX pass. It is not a native Qiskit-ZX metric.
- `Derived` means the metric is calculated by inspecting the output circuit's instructions.
- T-depth and Clifford count can use the same framework-side calculation strategies documented for Qiskit. Their use with Qiskit-ZX output should retain the same validation and unsupported-operation qualifications.
- The PyZX circuit metrics are internal to the optimization implementation. They are not exposed as Qiskit-ZX output metrics through the inspected public pass interface.

### 13.3 Optimization Implementation

The inspected implementation uses the following components:

| Component | Implementation | Purpose |
|---|---|---|
| Qiskit-to-PyZX conversion | `_dag_to_circuits_and_nodes()` | Converts supported Qiskit operations into PyZX circuits and preserves unsupported DAG nodes |
| PyZX optimization | `_optimize()` | Selects unitary or hybrid-circuit optimization |
| Unitary optimization | `_optimize_unitary()` | Applies ZX-calculus simplification and circuit extraction |
| Output permutation | `compute_output_permutation()` | Determines the output-to-input qubit permutation after extraction |
| Permutation conversion | `_permutation_to_swaps()` | Converts the output permutation into SWAP operations |
| PyZX-to-Qiskit conversion | `_recover_dag()` | Reconstructs the optimized Qiskit DAG |
| Optimization pass | `ZXPass.run()` | Executes conversion, optimization, and reconstruction |

### 13.4 Unitary Optimization Behavior

The default unitary optimization procedure performs the following operations:

1. Converts the PyZX circuit into a ZX graph using `c.to_graph()`.
2. Applies `zx.simplify.full_reduce(g)`.
3. Extracts a circuit using `zx.extract.extract_circuit(g, up_to_perm=True)`.
4. Computes the output qubit permutation using `compute_output_permutation(g)`.
5. Converts the extracted circuit to basic gates using `optimized.to_basic_gates()`.
6. Applies `basic_optimization(optimized, do_swaps=False)`.
7. Converts the output permutation into explicit SWAP gates and prepends them to the optimized circuit.
8. Compares the number of PyZX gate objects in the optimized circuit with the original circuit.
9. Returns the optimized circuit only when its gate-object count is strictly smaller. Otherwise, it returns the original circuit.

The comparison is based on PyZX gate-object count, not a weighted hardware-cost metric or a two-qubit-gate-first optimization objective.

The implementation comments identify a possible future improvement: comparing two-qubit gate count first and total gate count as a tiebreaker. That alternative was not implemented in the inspected source.

### 13.5 Hybrid and Non-Unitary Circuit Handling

The default `_optimize()` function distinguishes fully unitary circuits from circuits containing non-unitary operations.

For a fully unitary circuit:

- The complete PyZX circuit is passed to `_optimize_unitary()`.

For a hybrid circuit:

1. The optimizer accumulates consecutive unitary gates into a segment.
2. It optimizes the accumulated segment when a non-unitary operation is encountered.
3. It appends the non-unitary operation to the result.
4. It continues collecting the next unitary segment.
5. It optimizes the final accumulated segment.

The inspected `_is_unitary_gate()` implementation identifies measurement, reset, and conditional gates as non-unitary boundaries:

```python
def _is_unitary_gate(gate):
    return not isinstance(
        gate,
        (PyzxMeasurement, PyzxReset, ConditionalGate)
    )
```

Unsupported Qiskit operations are preserved as DAG nodes during conversion. They act as boundaries between PyZX optimization segments.

### 13.6 Conditional Operation Handling

The inspected implementation supports only a restricted conditional-gate pattern.

A conditional operation can be converted into a PyZX `ConditionalGate` when the following conditions are satisfied:

- The condition is a `ClassicalRegister`.
- The conditional operation has no non-empty else block.
- The condition body contains exactly one operation.
- The inner operation is included in `_conditional_inner_gates` and `qiskit_gate_table`.
- The inner operation has exactly one quantum argument.

Other conditional structures are preserved as Qiskit DAG nodes rather than converted into PyZX conditional gates.

Runtime tests confirmed the following behavior:

| Test Case | Observed Behavior |
|---|---|
| Conditional X | Preserved |
| Conditional T | Preserved |
| Multi-gate conditional body containing X and H | Preserved |
| Conditional with a non-empty else branch | Preserved |
| Conditional using an individual Clbit condition | Preserved |

For the supported conditional X and T cases, the outer `if_else` operation and its nested block operation remained unchanged after the pass.

The tested unsupported conditional structures also remained unchanged.

### 13.7 Runtime Optimization Validation

The following tests were performed using the Qiskit-ZX pass.

#### Basic cancellation tests

| Test Case | Before | After | Result |
|---|---|---|---|
| H-H cancellation | H, H | Empty circuit | Unitary equivalence passed |
| CX-CX cancellation | CX, CX | Empty circuit | Unitary equivalence passed |
| T-Tdg cancellation | T, Tdg | Empty circuit | Unitary equivalence passed |

These tests confirm that the pass can remove adjacent inverse operations when the resulting circuit has fewer gate objects.

#### Gate preservation and multi-qubit handling

| Test Case | Before | After | Result |
|---|---|---|---|
| Explicit SWAP | SWAP | SWAP | Preserved; unitary equivalence passed |
| CCX / Toffoli | CCX | CCX | Preserved; unitary equivalence passed |
| Mixed unitary circuit | H, CX, T, CX, Tdg, H | H, CX, H, T, CX, Tdg | Same size and depth; unitary equivalence passed |

The mixed-circuit test demonstrated that the pass can change instruction ordering without necessarily reducing the total operation count or circuit depth.

#### Measurement and reset handling

The following operations were tested together:

- H gates
- Measurement
- X gate
- Reset
- Another H gate

Before and after the pass:

| Metric | Before | After |
|---|---:|---:|
| Qubits | 2 | 2 |
| Classical bits | 1 | 1 |
| Size | 5 | 5 |
| Depth | 3 | 3 |
| Measurement count | 1 | 1 |
| Reset count | 1 | 1 |

The output retained the tested measurement and reset operations. The operation ordering changed, but the tested circuit size and depth remained unchanged.

#### Unsupported operation handling

An RYY operation was tested between two H gates.

| Metric | Before | After |
|---|---|---|
| Operation sequence | H, RYY, H | H, RYY, H |
| Size | 3 | 3 |
| Depth | 3 | 3 |

The unsupported RYY operation remained in the Qiskit DAG and was not converted into a PyZX gate in the inspected path. The surrounding unitary segments were not changed in this test.

### 13.8 SWAP Optimization Validation

The following tests specifically examined SWAP-related optimization behavior.

| Test Case | Before | After | Size Before | Size After | Result |
|---|---|---|---:|---:|---|
| Three-CX SWAP | 3 CX | 1 SWAP | 3 | 1 | Unitary equivalence passed |
| Two consecutive SWAPs | 2 SWAP | Empty circuit | 2 | 0 | Unitary equivalence passed |
| Three-CX SWAP followed by CX | 4 CX | 2 CX | 4 | 2 | Unitary equivalence passed |
| SWAP pattern with surrounding gates | 3 CX, H, T | SWAP, H, RZ | 5 | 3 | Unitary equivalence passed |
| Two consecutive CX-based SWAPs | 6 CX | Empty circuit | 6 | 0 | Unitary equivalence passed |

These results demonstrate that the pass can:

- Recognize a three-CX pattern equivalent to a SWAP.
- Replace the three-CX sequence with one explicit SWAP.
- Cancel consecutive SWAP operations.
- Simplify combinations of SWAP patterns and surrounding gates.
- Remove consecutive CX-based SWAP patterns when the resulting operation is equivalent to the identity.

The output permutation handling in `_optimize_unitary()` is important because extraction uses `up_to_perm=True`. The implementation explicitly converts the resulting permutation into SWAP operations before comparing the optimized and original gate-object counts.

The tests establish the observed behavior for the supplied circuits; they do not establish that every input SWAP is preserved or that every possible SWAP pattern will be optimized.

### 13.9 Metric Interpretation Notes

1. Qiskit-ZX is an optimization pass, not a standalone circuit representation. Its metrics should be extracted from the Qiskit circuit before and after the pass.
2. Qubit and classical-bit counts are obtained from the output `QuantumCircuit` properties. These are Qiskit APIs, not Qiskit-ZX-native metric APIs.
3. Total operation count and circuit depth should be obtained from the output Qiskit circuit using `size()` and `depth()`.
4. Gate counts by type should be obtained using `count_ops()`. This reports the output circuit's instruction-type breakdown.
5. One-qubit, two-qubit, and three-or-more-qubit gate counts should be derived by inspecting output circuit instructions and their quantum operands.
6. Measurement and reset instructions should be tracked separately from unitary gate counts. Runtime tests confirmed preservation of the tested measurement and reset operations.
7. Explicit SWAP count is representation-dependent. A three-CX sequence may become one SWAP, while two consecutive SWAP gates may disappear entirely.
8. T-count should be calculated from the output circuit. The mixed-circuit and SWAP-pattern tests demonstrated that an explicit T operation can be represented differently after optimization; for example, a tested output contained RZ instead of T.
9. T-count based on explicit `t` and `tdg` instruction names is not a basis-independent measure of non-Clifford resource cost. Record the output gate basis and decomposition configuration.
10. T-depth should be calculated using a dependency-aware method over the output circuit. Filtering only T/Tdg instructions and calculating their ordinary depth can lose dependencies through intervening operations.
11. Clifford count should use a documented classification method and retain an `UNKNOWN` category for operations that cannot be conclusively classified.
12. Control-flow containers should be treated separately from their nested operations. Recursive structural counts do not necessarily represent runtime-executed operation counts.
13. The tested supported and unsupported conditional structures were preserved. Do not assume that all conditional circuits are converted into PyZX conditional gates.
14. Unsupported operations remain in the Qiskit DAG and can divide the circuit into separately optimized unitary segments.
15. The default optimizer uses a strict gate-object-count reduction condition. A transformation that produces an equal number of gate objects is rejected, even if it changes the gate composition.
16. The optimization comparison is not a direct comparison of hardware cost, fidelity, or execution time. A reduced gate-object count does not automatically imply a reduction in every resource metric.
17. No Qiskit-ZX fidelity estimation API was identified in the inspected source or runtime tests.
18. PyZX's internal `Circuit.depth()`, `tcount()`, and `twoqubitcount()` APIs are available to the implementation, but they are not exposed as independent Qiskit-ZX metrics through the inspected pass interface.

**Integration recommendation:** Treat Qiskit-ZX as a Qiskit optimization pass. Record the input and output Qiskit circuits, extract common metrics from both using the same metric implementation, and report the difference. Preserve the output instruction basis and pass configuration because optimization can change gate representation, explicit SWAP count, T-count, operation count, and depth.

Detailed findings: [Qiskit-ZX_Metrics.md](Qiskit-ZX_Metrics.md)



## 14. QMAP-Specific Metrics

### 14.1 Environment Details

| Property | Value |
|---|---|
| Python Version | 3.12.15 |
| MQT QMAP Version | 3.11.0 |
| Qiskit Version | 2.5.2 |
| Conda Environment | `transpiler-qmap` |
| Main Python Namespace | `mqt.qmap` |
| Qiskit Plugin Namespace | `mqt.qmap.plugins.qiskit` |

### 14.2 Architecture and Metric Source

MQT QMAP is a quantum circuit mapping and routing tool. It maps logical circuits onto a specified hardware architecture, considering connectivity and, when calibration information is available, hardware properties.

The inspected Qiskit integration provides the following mapping interface:

```python
from qiskit import QuantumCircuit
from mqt.qmap.plugins.qiskit.sc import compile_
from mqt.qmap.sc import Arch

mapped_circuit, results = compile_(
    qc,
    arch=Arch.IBMQ_Bogota
)
```

The `compile_()` function returns:

- A mapped Qiskit `QuantumCircuit`.
- A QMAP `MappingResults` object containing mapping results, circuit information, configuration, and performance statistics.

QMAP's native metrics should be extracted from `MappingResults`. Metrics calculated from the returned Qiskit circuit must be classified as external or derived rather than QMAP-native.

### 14.3 Native Metrics

| Metric | API / Field | Classification |
|---|---|---|
| Input qubit count | `results.input_.qubits` | Native API |
| Input gate count | `results.input_.gates` | Native API |
| Input single-qubit gate count | `results.input_.single_qubit_gates` | Native API |
| Input CNOT count | `results.input_.cnots` | Native API |
| Input circuit layers | `results.input_.layers` | Native API |
| Output qubit count | `results.output.qubits` | Native API |
| Output gate count | `results.output.gates` | Native API |
| Output single-qubit gate count | `results.output.single_qubit_gates` | Native API |
| Output CNOT count | `results.output.cnots` | Native API |
| SWAP count | `results.output.swaps` | Native API |
| Direction reversal count | `results.output.direction_reverse` | Native API |
| Additional gate count | `results.json()["statistics"]["additional_gates"]` | Native API |
| Mapping time | `results.time` | Native API |
| Timeout status | `results.timeout` | Native API |
| Total fidelity | `results.output.total_fidelity` | Native estimate |
| Total log fidelity | `results.output.total_log_fidelity` | Native API (interpretation not verified) |
| Expanded heuristic search nodes | `results.heuristic_benchmark.expanded_nodes` | Native API |
| Generated heuristic search nodes | `results.heuristic_benchmark.generated_nodes` | Native API |
| Heuristic time per node | `results.heuristic_benchmark.time_per_node` | Native API |
| Average branching factor | `results.heuristic_benchmark.average_branching_factor` | Native API |
| Effective branching factor | `results.heuristic_benchmark.effective_branching_factor` | Native API |

### 14.4 External and Derived Metrics

| Metric | API / Method | Classification |
|---|---|---|
| Output circuit depth | `mapped_circuit.depth()` | Derived |
| Output gate count by type | `mapped_circuit.count_ops()` | External |
| Output measurement count | Count instructions named `measure` in the returned Qiskit circuit | External |
| Output classical bit count | `mapped_circuit.num_clbits` | External |
| Output 3+ qubit gate count | Inspect returned Qiskit circuit instruction arity | Derived |
| Output T-count | Count `t` and `tdg` instructions in the returned Qiskit circuit | Derived |
| Output Clifford count | Classify supported returned Qiskit circuit operations | Derived |
| Output T-depth | Dependency-aware calculation over returned circuit instructions | Derived |

The derived and external metrics above are available through the returned Qiskit representation, but they were not all independently validated in the QMAP runtime tests. They should not be reported as QMAP-native metrics.

### 14.5 Mapping Configuration

The inspected QMAP API exposes configuration enums for architecture mapping.

| Configuration | API | Available Values |
|---|---|---|
| Architecture | `Arch` | IBM QX4, IBM QX5, IBMQ Yorktown, London, Bogota, Casablanca, Tokyo, Rigetti Agave, Rigetti Aspen |
| Initial layout | `InitialLayout` | `identity`, `static`, `dynamic` |
| Mapping method | `Method` | `exact`, `heuristic` |
| Heuristic | `Heuristic` | `gate_count_max_distance`, `gate_count_sum_distance`, `gate_count_sum_distance_minus_shared_swaps`, `gate_count_max_distance_or_sum_distance_minus_shared_swaps`, `fidelity_best_location` |

The default configuration observed in the tested workflow used:

- Dynamic initial layout.
- Heuristic mapping method.
- `gate_count_max_distance` heuristic.

Configuration must be recorded alongside mapping results because the selected initial layout and heuristic can influence routing overhead and final circuit structure.

### 14.6 Calibration and Hardware-Aware Metrics

QMAP supports hardware architecture and calibration information.

The inspected API includes:

| Function / API | Purpose | Classification |
|---|---|---|
| `load_architecture(arch)` | Load a predefined hardware architecture | Native API |
| `load_calibration(architecture, calibration)` | Load calibration information | Native API |
| `import_backend(backend)` | Import architecture and properties from a Qiskit BackendV2 | Native API |
| `import_target(target)` | Import hardware properties from a Qiskit Target | Native API |
| `Architecture.Properties` | Store qubit and gate calibration properties | Native API |

The inspected architecture properties include:

- Qubit frequencies.
- Readout error rates.
- Single-qubit error rates.
- Two-qubit error rates.
- T1 relaxation times.
- T2 coherence times.

The `total_fidelity` field provides a calibration-dependent mapping fidelity estimate.

**Validation qualification:** Calibration import and fidelity calculation were tested using a synthetic five-qubit `GenericBackendV2` backend with generated noise information. The resulting fidelity was non-unit, confirming that the imported synthetic calibration properties influenced the reported result. This does not establish the accuracy of the estimate against real hardware.

### 14.7 Runtime Validation

The following tests were performed.

#### Basic Mapping Test

A three-qubit input circuit containing two CNOT gates, one H gate, and one T gate was mapped onto `IBMQ_Bogota`.

| Metric | Observed Result |
|---|---:|
| Input qubits | 3 |
| Input gates | 4 |
| Output QMAP qubits | 5 |
| Output QMAP gates | 4 |
| Output single-qubit gates | 2 |
| Output CNOT gates | 2 |
| SWAP count | 0 |
| Direction reversal count | 0 |
| Mapping time | 2.4705e-05 s |
| Timeout | False |
| Total fidelity | 1.0 |

The architecture's five-qubit capacity was reflected in the output `CircuitInfo.qubits` value. This should not automatically be interpreted as the number of logical qubits in the original input circuit.

#### Dynamic Layout Test

A five-qubit circuit containing three CNOT gates, one H gate, and one T gate was mapped using the dynamic initial-layout strategy.

| Metric | Observed Result |
|---|---:|
| Input qubits | 5 |
| Input gates | 5 |
| Output gates | 5 |
| Output single-qubit gates | 2 |
| Output CNOT gates | 3 |
| SWAP count | 0 |
| Direction reversal count | 0 |
| Mapping time | 2.5996e-05 s |
| Timeout | False |
| Total fidelity | 1.0 |

The dynamic layout remapped the logical qubits to physical locations such that all tested CNOT interactions were adjacent. No routing SWAP gates were required.

#### Identity Layout and Routing Test

The same five-qubit circuit was mapped using the identity initial layout.

| Metric | Observed Result |
|---|---:|
| Input gates | 5 |
| Output QMAP gates | 17 |
| Output single-qubit gates | 2 |
| Output CNOT gates | 15 |
| SWAP count | 4 |
| Additional gates | 12 |
| Direction reversal count | 0 |
| Mapping time | 5.0781e-05 s |
| Timeout | False |

The four routing SWAP operations were decomposed into twelve additional CNOT gates in QMAP's internal output representation.

The returned Qiskit circuit retained explicit SWAP instructions. Consequently, its `size()` and operation-type counts do not necessarily match QMAP's internal gate count.

#### Synthetic Calibration and Directed Coupling Test

A synthetic five-qubit `GenericBackendV2` backend was constructed with directed linear connectivity:

```python
[(0, 1), (1, 2), (2, 3), (3, 4)]
```

Synthetic gate and readout error information was enabled.

The test circuit contained four CNOT gates, three of which required direction reversal on the directed coupling map.

| Metric | Observed Result |
|---|---:|
| Output H gates | 13 |
| Output CNOT gates | 4 |
| Output T gates | 1 |
| Output total gates | 18 |
| Output Qiskit circuit size | 18 |
| Output Qiskit circuit depth | 12 |
| SWAP count | 0 |
| Direction reversal count | 3 |
| Additional gates | 12 |
| Total fidelity | 0.9906060577075028 |
| Total log fidelity | 0.013616651587302556 |
| Mapping time | 2.9217e-05 s |
| Timeout | False |

Each direction-reversed CNOT introduced four H gates. Three reversals therefore produced twelve additional H gates.

The test confirmed that QMAP's direction-reversal count and calibration-dependent fidelity are populated in the inspected workflow.

### 14.8 Heuristic Search Statistics

QMAP exposes heuristic search statistics through `results.heuristic_benchmark`.

| Metric | API / Field | Classification |
|---|---|---|
| Expanded nodes | `expanded_nodes` | Native API |
| Generated nodes | `generated_nodes` | Native API |
| Time per node | `time_per_node` | Native API |
| Average branching factor | `average_branching_factor` | Native API |
| Effective branching factor | `effective_branching_factor` | Native API |

The API also exposes layer-based heuristic statistics through `results.layer_heuristic_benchmark`.

These include:

- Expanded nodes.
- Generated nodes.
- Expanded nodes after the first solution.
- Expanded nodes after the optimal solution.
- Solution nodes.
- Solution nodes after the optimal solution.
- Solution depth.
- Time per node.
- Average branching factor.
- Effective branching factor.
- Early termination status.

These statistics describe the mapping search process. They should be kept separate from ordinary circuit metrics such as gate count and circuit depth.

### 14.9 JSON Results Structure

The `MappingResults` object provides a JSON representation through:

```python
results.json()
```

The inspected structure contains:

```python
{
    "circuit": ...,
    "config": ...,
    "mapped_circuit": ...,
    "statistics": {
        "additional_gates": ...,
        "arch": ...,
        "benchmark": ...,
        "layers": ...,
        "mapping_time": ...,
        "swaps": ...,
        "timeout": ...,
        "total_fidelity": ...,
        "total_log_fidelity": ...
    }
}
```

The `direction_reverse` value was available directly through:

```python
results.output.direction_reverse
```

It was not included in the inspected JSON statistics summary.

### 14.10 Important Metric Interpretation Notes

1. QMAP's native circuit information is available through `results.input_` and `results.output`.
2. `results.input_.qubits` and `results.output.qubits` represent the qubit counts reported by QMAP's circuit information. The output count can reflect the hardware architecture width rather than only the logical input width.
3. `results.output.gates` is QMAP's internal output gate count. It must not be assumed to equal the returned Qiskit circuit's `size()`.
4. QMAP internally decomposes each SWAP into three CNOT gates for its output gate statistics. The returned Qiskit circuit may retain explicit SWAP instructions.
5. `results.output.cnots` represents the internal CNOT count. It should not be interpreted as a generic count of all two-qubit operations without checking the representation.
6. `results.output.swaps` is the native routing SWAP count.
7. `results.output.direction_reverse` counts direction reversals required by the directed coupling architecture. It is distinct from the SWAP count.
8. `additional_gates` is available through the JSON statistics dictionary. It represents the additional gate overhead reported by QMAP.
9. `mapped_circuit.depth()` provides the output circuit depth using Qiskit's circuit representation. It is a derived metric, not a QMAP-native depth API.
10. `results.output.layers` was zero in the tested mapped outputs despite nonzero Qiskit circuit depth. Do not use this field as output circuit depth without further validation.
11. The JSON `statistics.layers` field was observed to report the input layer count in the tested workflow. Do not assume it represents mapped output depth.
12. The returned Qiskit circuit can be used to calculate gate counts by type, measurement count, classical-bit count, and other framework-side metrics. These must be labelled as external or derived.
13. The inspected QMAP output circuit added measurements by default in the tested basic mapping workflow. The `add_measurements_to_mapped_circuit` option can affect the returned representation.
14. Total fidelity is calibration-dependent. Without calibration information, the observed fidelity may be 1.0 and should not be interpreted as experimentally measured fidelity.
15. Synthetic calibration validation confirms that QMAP can use imported hardware properties, but it does not validate the accuracy of its fidelity estimate against real hardware.
16. `total_log_fidelity` is exposed, but its exact mathematical relationship to `total_fidelity` was not independently verified.
17. Mapping time is the time reported by QMAP. It should not be confused with total benchmarking wall-clock time, which may include circuit construction, environment startup, conversion, and validation.
18. Heuristic search statistics should be recorded separately from final circuit-quality metrics.
19. Configuration values such as initial layout, mapping method, heuristic, architecture, and calibration source must be recorded for reproducibility.

### 14.11 Metric Classification Summary

| Metric Group | Classification | Status |
|---|---|---|
| Input circuit width and gate statistics | Native API | Verified |
| Output circuit width and gate statistics | Native API | Verified |
| Routing SWAP count | Native API | Verified |
| Direction reversal count | Native API | Verified |
| Additional gate count | Native API | Verified |
| Mapping time and timeout | Native API | Verified |
| Heuristic search statistics | Native API | API and runtime inspected |
| Total fidelity | Native estimate | Verified with synthetic calibration |
| Output circuit depth | Derived | Verified through returned Qiskit circuit |
| Output gate counts by type | External | Available through returned Qiskit circuit |
| Measurement count | External | Available through returned Qiskit circuit |
| Classical-bit count | Not verified | No QMAP-native metric established |
| T-count | Not verified | Not independently validated |
| T-depth | Not verified | No QMAP-native implementation established |
| Clifford count | Not verified | No QMAP-native implementation established |
| Output `CircuitInfo.layers` as circuit depth | Not verified | Observed zero in tested mapped outputs |
| Exact interpretation of total log fidelity | Not verified | Requires further investigation |

**Integration recommendation:** Use QMAP's `MappingResults` object as the authoritative source for native mapping and routing metrics. Use the returned Qiskit circuit for framework-side output metrics, explicitly identifying their provenance. Record the architecture, initial layout, mapping method, heuristic, calibration source, and measurement-insertion configuration with every benchmark result.

Detailed findings: [QMAP_Metrics.md](QMAP_Metrics.md)



## 15. Quartz-Specific Metrics

### 15.1 Environment Details

| Property | Value |
|---|---|
| Python Version | 3.11.17 |
| Quartz Version | 0.1.0 |
| Conda Environment | `transpiler-quartz` |
| Python Package | `quartz` |
| Import Location | `/home/cdac/Desktop/Transpilers/quartz/python/quartz/__init__.py` |
| PyTorch Version | 2.1.1+cpu |
| DGL Version | 1.1.3 |
| NumPy Version | 1.26.4 |

Quartz was tested using its local source checkout.

The runtime required the correct working directory and compatible shared-library configuration. The Quartz context also required the selected gate set to include all gates present in the input circuit. In particular, omitting `x` from the gate set produced a context error and could cause a segmentation fault.

### 15.2 Architecture and Metric Source

Quartz provides a graph-based circuit representation through `PyGraph`.

The inspected API exposes graph-level properties and node/edge accessors. The graph's nodes contain gate metadata that can be used to derive additional circuit metrics.

The primary metric sources are:

- `PyGraph` properties for native graph metrics.
- `PyNode` and `PyGate` metadata for derived gate metrics.
- `PyDAG` for qubit-count information in the separately tested DAG representation.

Quartz does not expose all common circuit metrics directly through `PyGraph`.

### 15.3 Native APIs

| Metric | API / Property | Classification |
|---|---|---|
| Total operation count | `graph.gate_count` | Native API |
| Circuit depth | `graph.depth` | Native API |
| CNOT count | `graph.cx_count` | Native API |
| T-count | `graph.t_count` | Native API |
| Graph node count | `graph.num_nodes` | Native API |
| Graph edge count | `graph.num_edges` | Native API |
| Qubit count (PyDAG representation) | `dag.num_qubits` | Native API |

The `PyGraph` properties are accessed without parentheses.

`PyDAG.num_qubits` was validated for empty DAG objects constructed with different qubit counts. This does not establish a qubit-count property for a populated `PyGraph`.

### 15.4 Derived Metrics

| Metric | API / Method | Classification |
|---|---|---|
| 1-qubit gate count | Count graph nodes whose `node.gate.num_qubits == 1` | Derived |
| 2-qubit gate count | Count graph nodes whose `node.gate.num_qubits == 2` | Derived |
| Gate count by type | Group graph nodes by `node.gate_tp` | Derived |
| SWAP count | Count graph nodes whose gate type matches `get_gate_type_from_str("swap")` | Derived |
| T-depth | Dependency-aware calculation over graph nodes and edges, counting T and TDG operations | Derived |
| Clifford count | Classify recognized fixed Clifford gate types | Derived (restricted classification) |

For gate-type classification, Quartz exposes:

- `node.gate`
- `node.gate_tp`
- `node.gate.num_qubits`
- `node.gate.num_parameters`

The graph's `all_edges()` method returns tuples in the following form:

```python
(
    source_node_id,
    destination_node_id,
    source_qubit_index,
    destination_qubit_index
)
```

These edges can be used to reconstruct operation dependencies for derived metrics such as T-depth.

### 15.5 Unsupported and Unverified Metrics

| Metric | Finding | Classification |
|---|---|---|
| Qubit count through populated PyGraph | No verified PyGraph qubit-count accessor identified | Not verified |
| Classical bit count | Parser ignores `creg` declarations | Not supported |
| Measurement count | Parser ignores measurement statements | Not supported |
| Estimated fidelity | No verified fidelity or noise-estimation API identified | Not verified |

The Quartz QASM parser explicitly ignores measurement and classical-register declarations in the inspected implementation.

Consequently, measurement and classical-bit counts cannot be recovered reliably from the parsed graph in the tested workflow.

### 15.6 Gate Metadata and Gate Types

The inspected Python API exposes the following relevant metadata:

| Object | Property / Method | Purpose |
|---|---|---|
| `PyNode` | `gate` | Associated gate object |
| `PyNode` | `gate_tp` | Gate type identifier |
| `PyNode` | `guid` | Graph node identifier |
| `PyNode` | `node_guid` | Node GUID |
| `PyGate` | `tp` | Gate type |
| `PyGate` | `num_qubits` | Gate arity |
| `PyGate` | `num_parameters` | Number of gate parameters |
| `PyGate` | `is_commutative()` | Commutativity check |
| `PyGate` | `is_parameter_gate()` | Parameter-gate check |
| `PyGate` | `is_parametrized_gate()` | Parametrized-gate check |
| `PyGate` | `is_quantum_gate()` | Quantum-gate check |
| `PyGate` | `is_toffoli_gate()` | Toffoli-gate check |

The inspected Python interface exposes the number of parameters but does not expose the parameter values through the tested `PyGate` and `PyNode` APIs.

Therefore, parameterized gates cannot always be classified as Clifford or non-Clifford based on their actual rotation angles.

### 15.7 Gate-Type Identification

The inspected gate-type identifiers included:

| Gate | Gate Type ID |
|---|---:|
| H | 0 |
| X | 1 |
| Y | 2 |
| RX | 3 |
| RY | 4 |
| RZ | 5 |
| CX | 6 |
| CCX | 7 |
| Z | 12 |
| S | 13 |
| Sdg | 14 |
| T | 15 |
| Tdg | 16 |
| SWAP | 18 |
| CZ | 27 |

Gate types can be resolved using:

```python
quartz.get_gate_type_from_str("swap")
```

The inspected function returned `None` for `"measure"`.

The identifiers above were observed in the inspected Quartz source and runtime environment. They should not be assumed to be stable across unrelated versions without validation.

### 15.8 Runtime Validation

A test circuit containing H, CX, T, and TDG operations was parsed into a Quartz graph.

Observed results:

| Metric | Result |
|---|---:|
| Gate count | 4 |
| Circuit depth | 3 |
| CNOT count | 1 |
| T-count | 2 |
| Graph node count | 4 |
| Graph edge count | 3 |
| 1-qubit gate count | 3 |
| 2-qubit gate count | 1 |

The graph's node arities correctly identified the three single-qubit operations and one two-qubit operation.

### 15.9 T-Depth Validation

T-depth was derived using graph dependencies and counting both T and TDG nodes.

The following cases were tested:

| Test Case | Gate Count | Graph Depth | T-Count | Derived T-Depth |
|---|---:|---:|---:|---:|
| Parallel T gates | 2 | 1 | 2 | 1 |
| Sequential T gates | 2 | 2 | 2 | 2 |
| Interleaved T gates | 3 | 2 | 2 | 2 |
| T gates connected by CX | 3 | 3 | 2 | 2 |
| Two parallel T layers | 4 | 1 | 4 | 1 |
| Two sequential SWAP gates | 2 | 2 | 0 | 0 |

The tests confirmed that graph dependencies distinguish parallel T operations from sequential T operations.

The derived T-depth is a framework-calculated metric. Quartz does not expose a native T-depth property through the inspected API.

### 15.10 Clifford Classification

The inspected fixed-gate set includes the following Clifford gates:

- H
- X
- Y
- Z
- S
- Sdg
- CX
- CZ
- SWAP

The following gates are non-Clifford in their standard fixed-gate forms:

- T
- TDG
- CCX
- CCZ

Parameterized rotations require angle-aware classification. Since the inspected `PyGate` and `PyNode` Python interfaces expose parameter counts but not parameter values, a complete general Clifford count cannot be established from this metadata alone.

Therefore, Clifford count should be treated as a restricted derived metric based on recognized fixed gate types.

### 15.11 Parser and Graph Interpretation Notes

1. `PyGraph.gate_count` reports the graph's total gate count.
2. `PyGraph.depth` reports graph circuit depth.
3. `PyGraph.cx_count` reports the number of CNOT operations.
4. `PyGraph.t_count` counts both T and TDG operations.
5. `PyGraph.num_nodes` is the number of graph operation nodes. It is not the circuit qubit count.
6. `PyGraph.num_edges` reports graph dependency edges. It is not the number of gates or qubits.
7. `PyGraph.all_nodes()` provides the graph nodes used for derived gate counts.
8. `PyGraph.all_edges()` provides operation dependency information, including the source and destination qubit indices.
9. `PyDAG.num_qubits` is available for the PyDAG representation, but its availability must not be generalized to `PyGraph`.
10. The inspected QASM parser ignores `measure` and `creg` statements. Do not report zero measurements or zero classical bits as if those were valid circuit measurements.
11. Parameterized-gate values were not exposed through the inspected Python node/gate metadata. Parameter-angle-dependent classification is therefore incomplete.
12. T-depth must be derived using graph dependencies rather than counting T gates alone.
13. The Clifford classification is restricted to recognized fixed gate types. It is not a complete general-purpose Clifford classifier.
14. No fidelity, noise, or error-estimation API was identified in the inspected Quartz source and runtime tests.
15. The selected Quartz context gate set must include every gate used by the input circuit. An incomplete gate set can cause context errors and unstable runtime behavior.
16. The tested parser and graph behavior should be associated with the inspected Quartz version and source checkout.

**Integration recommendation:** Use `PyGraph` native properties for operation count, depth, CNOT count, and T-count. Derive gate-arity counts, gate-type counts, SWAP count, and T-depth from graph nodes and dependencies. Do not use graph node count as qubit count, and do not infer measurement or classical-bit counts from the tested parsed graph.

Detailed findings: [Quartz_Metrics.md](Quartz_Metrics.md)

## 16. staq-Specific Metrics

### 16.1 Environment Details

| Property | Value |
|---|---|
| Python Version | 3.11.17 |
| Python Binding | `pystaq` |
| Conda Environment | `transpiler-staq` |
| Module Type | Compiled pybind11 extension |
| Main Python Namespace | `pystaq` |
| Module location | `$CONDA_PREFIX/lib/python3.11/site-packages/pystaq.cpython-311-x86_64-linux-gnu.so` |
| Input Format | OpenQASM |
| Primary Metrics API | `Program.get_resources()` |

The installed environment does not expose a Python module named `staq`. The usable Python binding is `pystaq`.
### 16.2 Relevant API

The following classes and functions were identified in the `pystaq` module.

| API | Description |
|---|---|
| `Program` | Represents a parsed OpenQASM program and provides resource-reporting and conversion methods. |
| `Device` | Represents a device configuration, including connectivity and edge fidelity information. |
| `parse_str(qasm)` | Parses an OpenQASM string and returns a `Program` object. |
| `parse_file(path)` | Parses an OpenQASM file and returns a `Program` object. |
| `compile(prog, optimization_level, ...)` | Compiles the program in place using the selected optimization level. |
| `desugar(prog)` | Desugars the program in place. |
| `simplify(prog, ...)` | Simplifies the program in place. |
| `inline(prog, ...)` | Inlines gate definitions in the program. |
| `rotation_fold(prog, ...)` | Performs rotation folding. |
| `cnot_resynth(prog)` | Performs CNOT resynthesis. |
| `qasm_synth(prog, ...)` | Performs QASM synthesis. |
| `map(prog, ...)` | Performs mapping using the selected layout and mapper. |
| `synthesize_oracles(prog)` | Performs oracle synthesis. |
| `lattice_surgery(prog)` | Performs lattice-surgery-related processing. |
| `grid_synth(theta, ...)` | Performs grid synthesis for a rotation angle. |

The primary API for collecting circuit resource metrics is:

```python
Program.get_resources(
    box_gates=False,
    unbox_qelib=False,
    no_merge_dagger=False
) -> str
```

The method returns a textual resource report rather than a Python dictionary.

### 16.3 Native Metrics

`Program.get_resources()` exposes the following resource information.

| Metric | Availability | API / Resource Field | Notes |
|---|---|---|---|
| Qubit count | Native API | `qubits` | Reported directly in the resource output. |
| Classical bit count | Native API | `cbits` | Reported directly in the resource output. |
| Circuit depth | Native API | `depth` | Reported directly in the resource output. |
| Gate count by type | Native API | Individual gate entries | Reports counts for gates such as `h`, `x`, `cx`, `t`, `tdg`, `swap`, and `ccx`. |
| Measurement count | Native API | `measurement` | Reported as a separate resource entry. |
| SWAP count | Native API | `swap` | Reported as a gate-specific resource entry. |
| T-count | Native API | `t` | By default, T and TDG counts are combined. |
| Separate T and TDG counts | Native API | `t`, `tdg` | Available with `no_merge_dagger=True`. |

Example resource output:

```text
Resources used:
  depth: 3
  measurement: 2
  cx: 1
  h: 1
  cbits: 2
  qubits: 2
```

The exact entries depend on the input circuit and the selected resource-reporting options.

### 16.4 Derived Metrics

The following metrics are not returned as dedicated aggregate fields by `get_resources()`. They can be calculated by parsing and classifying the gate entries.

| Metric | Availability | Calculation Method | Notes |
|---|---|---|---|
| Total operation count | Derived | Sum the counts of recognized quantum gate entries. | Measurement and barrier entries must be excluded when calculating the gate-only total. |
| 1-qubit gate count | Derived | Sum counts of gates classified as single-qubit gates. | Requires gate-arity metadata. |
| 2-qubit gate count | Derived | Sum counts of gates classified as two-qubit gates. | Requires gate-arity metadata. |
| Clifford count | Derived | Sum counts of gates belonging to the selected Clifford gate set. | Requires an explicitly documented gate classification. Parameterized rotations require angle-aware classification. |

For the total operation count, the benchmarking framework should define whether measurement operations are included. To maintain consistency with a gate-only metric, measurement and barrier entries should be excluded.

The gate-arity classification must distinguish multi-qubit gates correctly. For example, `ccx` is a three-qubit gate and must not be included in the 2-qubit gate count.

### 16.5 Resource Reporting Options

The `get_resources()` method provides three options that affect the resource report.

| Option | Default | Behaviour | Benchmarking Consideration |
|---|---|---|---|
| `box_gates` | `False` | Controls whether gate boxes are retained in the resource analysis. | The tested circuit did not show a change in the reported resources when this option was enabled. |
| `unbox_qelib` | `False` | Expands QELIB gate definitions into their constituent operations. | Produces a different gate representation. Use the default setting for the logical gate-level report and record unboxed results separately if required. |
| `no_merge_dagger` | `False` | Prevents merging dagger gate counts with their corresponding non-dagger gates. | Enables separate reporting of T and TDG counts. |

#### 16.5.1 Default T and TDG Reporting

By default, T and TDG gates are combined under the `t` resource entry.

For a circuit containing one T gate and one TDG gate, the default report produces:

```text
t: 2
```

With `no_merge_dagger=True`, the report exposes the two gate types separately:

```text
t: 1
tdg: 1
```

The benchmarking framework should use a consistent setting across all circuits. If separate T and TDG counts are required, enable `no_merge_dagger=True`.

#### 16.5.2 QELIB Gate Expansion

With `unbox_qelib=True`, QELIB gate definitions are expanded into lower-level gate operations.

For example, the resource report can contain entries such as:

```text
u1(0.785398)
u2(0,3.14159)
```

These entries represent a different gate-level view from the default logical resource report. They should not be mixed with default resource results when comparing transpiler outputs.

### 16.6 Compilation and Before/After Metrics

The `pystaq.compile()` function modifies the supplied `Program` object in place and returns `None`.

Its inspected signature is:

```python
compile(
    prog,
    optimization_level,
    no_correction=False,
    no_fixpoint=False,
    clear_decls=False,
    inline_stdlib=False,
    ancilla_name='anc'
) -> None
```

Therefore, input and output metrics should be collected from the same program object at the appropriate stages:

1. Parse the input OpenQASM program.
2. Collect the initial resource report.
3. Apply the selected compilation or optimization level.
4. Collect the resource report again.
5. Parse and store the input and output metrics separately.

Example workflow:

```python
import pystaq

qasm = """
OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];
creg c[3];

h q[0];
cx q[0],q[1];
t q[1];
tdg q[2];
swap q[0],q[2];
ccx q[0],q[1],q[2];

measure q -> c;
"""

program = pystaq.parse_str(qasm)

# Input metrics
input_resources = program.get_resources()

# Compile the program in place
pystaq.compile(program, optimization_level=2)

# Output metrics
output_resources = program.get_resources()

print("INPUT RESOURCES")
print(input_resources)

print("OUTPUT RESOURCES")
print(output_resources)
```

For comparisons between optimization levels, each level should be tested using a fresh `Program` instance parsed from the original input QASM. Reusing an already optimized program would make the results dependent on the order in which optimization levels are tested.

### 16.7 Compilation Runtime Validation

Compilation was tested using a circuit containing H, CX, T, TDG, SWAP, CCX, and measurement operations.

The initial resource report was:

| Metric | Input |
|---|---:|
| Qubits | 3 |
| Classical bits | 3 |
| Circuit depth | 6 |
| H count | 2 |
| CX count | 1 |
| Combined T/TDG count | 2 |
| SWAP count | 1 |
| CCX count | 1 |
| Measurement count | 3 |

The following results were observed:

| Metric | Input | Optimization Level 0 | Optimization Level 1 | Optimization Level 2 | Optimization Level 3 |
|---|---:|---:|---:|---:|---:|
| Circuit depth | 6 | 6 | 6 | 16 | 20 |
| H count | 2 | 2 | 2 | 4 | 4 |
| CX count | 1 | 1 | 1 | 7 | 9 |
| S count | 0 | 0 | 0 | 1 | 1 |
| T count (combined) | 2 | 2 | 2 | 7 | 7 |
| SWAP count | 1 | 1 | 1 | 1 | 1 |
| CCX count | 1 | 1 | 1 | 0 | 0 |
| Measurement count | 3 | 3 | 3 | 3 | 3 |

The results demonstrate that optimization levels 2 and 3 decomposed the CCX operation into other gate operations. This changed the gate counts and increased the reported circuit depth for the tested circuit.

These values are specific to the tested input circuit and should not be treated as general performance characteristics of the optimization levels.

### 16.8 Device API and Estimated Fidelity

The `Device` class provides device-configuration methods, including:

```python
Device.add_edge(control, target, directed=False, fidelity=...)
Device.set_fidelity(arg0, arg1)
```

These methods allow connectivity and edge-fidelity information to be configured.

However, the inspected API did not establish a circuit-level estimated-fidelity metric that can be directly collected from a compiled program.

Consequently:

- Device edge-fidelity configuration is available.
- A circuit-level estimated-fidelity result was not verified.
- Device fidelity configuration must not be reported as an estimated circuit fidelity metric.

### 16.9 Runtime Validation Summary

The following cases were tested against `Program.get_resources()`.

| Test Case | Expected / Verified Behaviour | Result |
|---|---|---|
| Single-qubit H and T circuit | Correct qubit count, depth, and gate counts | PASS |
| Two-qubit H, CX, and X circuit | Correct gate counts and depth | PASS |
| Parallel H gates on separate qubits | Depth reported as 1 | PASS |
| Sequential H, X, and T gates on one qubit | Depth reported as 3 | PASS |
| Measurement circuit | Measurement and classical-bit counts reported | PASS |
| T and TDG gates | Combined by default under `t` | PASS |
| T and TDG with `no_merge_dagger=True` | Separate `t` and `tdg` entries | PASS |
| SWAP gate | SWAP count reported correctly | PASS |
| CCX gate | CCX count reported correctly | PASS |
| Measurement-only circuit | Measurement, classical-bit, qubit, and depth values reported | PASS |
| Barrier circuit | Barrier entry reported; barrier did not increase depth in the tested circuit | PASS |
| Parallel T gates | Depth reported as 1 | PASS |
| Sequential T gates | Depth reported as 2 | PASS |
| Compilation optimization levels 0 and 1 | Tested resource counts remained unchanged | PASS |
| Compilation optimization levels 2 and 3 | CCX decomposed and resource counts changed | PASS |

### 16.10 Resource Report Parsing Considerations

Since `Program.get_resources()` returns a string, the benchmarking framework needs a parser to convert the report into structured metric data.

The parser should:

1. Extract metadata fields such as `depth`, `qubits`, and `cbits`.
2. Extract gate-specific resource entries and their counts.
3. Preserve parameterized gate names instead of silently discarding them.
4. Identify measurement entries separately from quantum gate entries.
5. Identify barrier entries separately from quantum gate entries.
6. Preserve unknown resource entries for future compatibility.
7. Handle both combined and separate T/TDG reporting.
8. Store the resource-report options used to generate each result.

A normalized internal representation could use the following structure:

```python
{
    "qubit_count": 2,
    "classical_bit_count": 2,
    "circuit_depth": 3,
    "gate_counts": {
        "cx": 1,
        "h": 1
    },
    "measurement_count": 2,
    "barrier_count": 0,
    "t_count": 0,
    "tdg_count": 0,
    "raw_resource_report": "..."
}
```

The values above are an illustrative normalized representation. The actual parser must populate them from the resource report returned for each circuit.

The raw resource report should also be retained so that parsing decisions can be audited and revised without rerunning the transpiler.

### 16.11 Limitations and Unverified Metrics

| Metric / Capability | Status | Reason |
|---|---|---|
| T-depth | Not verified | No native T-depth field or dedicated T-depth API was identified in the inspected interface. |
| Estimated fidelity | Not verified | Device edge-fidelity configuration exists, but no circuit-level estimated-fidelity API was identified. |
| Native total operation count | Not available as a dedicated field | Must be calculated by summing the appropriate gate entries. |
| Native 1-qubit gate count | Not available as a dedicated aggregate field | Must be derived from gate counts and gate-arity metadata. |
| Native 2-qubit gate count | Not available as a dedicated aggregate field | Must be derived from gate counts and gate-arity metadata. |
| Native Clifford count | Not available as a dedicated field | Requires a documented gate classification and angle-aware handling of parameterized rotations. |
| Structured resource output | Not available | `get_resources()` returns a textual report that must be parsed. |

### 16.12 Final Metric Classification

| Metric | Classification | Implementation |
|---|---|---|
| Qubit count | Native API | Parse `qubits` from `Program.get_resources()`. |
| Classical bit count | Native API | Parse `cbits` from `Program.get_resources()`. |
| Total operation count | Derived | Sum recognized quantum gate counts, excluding measurement and barrier entries for a gate-only metric. |
| 1-qubit gate count | Derived | Classify gate entries using gate-arity metadata. |
| 2-qubit gate count | Derived | Classify gate entries using gate-arity metadata. |
| Gate count by type | Native API | Parse individual gate entries from the resource report. |
| Circuit depth | Native API | Parse `depth` from `Program.get_resources()`. |
| Measurement count | Native API | Parse `measurement` from the resource report. |
| SWAP count | Native API | Parse `swap` from the resource report. |
| T-count | Native API | Parse `t`; use `no_merge_dagger=True` if separate T and TDG counts are required. |
| T-depth | Not verified | No dedicated API or resource-report field identified. |
| Clifford count | Derived | Apply a documented Clifford gate classification to the reported gate counts. |
| Estimated fidelity | Not verified | No circuit-level estimated-fidelity API identified. |

**Conclusion:** staq exposes a useful native resource-reporting interface through `Program.get_resources()`. It directly provides qubit count, classical bit count, circuit depth, gate counts by type, measurement count, SWAP count, and T-count. Aggregate gate metrics and Clifford count can be calculated by the benchmarking framework. T-depth and circuit-level estimated fidelity were not verified through the inspected API.


## 17. TKET-Specific Metrics

TKET (`pytket`) exposes a broad set of circuit metrics through its native `Circuit`, `Op`, and `ResourceData` APIs. These metrics can be used to evaluate circuit size, gate composition, circuit depth, non-Clifford resources, and the effects of TKET compilation passes.

### 17.1 Native Circuit Metrics

| Metric | TKET API | Classification | Notes |
|---|---|---|---|
| Qubit count | `Circuit.n_qubits` | Native API | Returns the number of qubits in the circuit. |
| Classical bit count | `Circuit.n_bits` | Native API | Returns the number of classical bits. |
| Total operation count | `Circuit.n_gates` | Native API | Returns the total number of operations, including measurements. |
| 1-qubit gate count | `Circuit.n_1qb_gates()` | Native API | Returns the number of one-qubit gates. |
| 2-qubit gate count | `Circuit.n_2qb_gates()` | Native API | Returns the number of two-qubit gates. |
| N-qubit gate count | `Circuit.n_nqb_gates(size)` | Native API | Counts operations acting on exactly the specified number of qubits. |
| Gate count by type | `Circuit.n_gates_of_type(OpType)` | Native API | Returns the number of operations of a specified operation type. |
| Operation-type counts | `Circuit.get_resources().get_op_type_count()` | Native API | Returns a dictionary containing operation counts grouped by operation type. |
| Circuit depth | `Circuit.depth()` | Native API | Returns circuit depth. Barrier vertices are excluded from this depth calculation. |
| Two-qubit depth | `Circuit.depth_2q()` | Native API | Returns the depth of the sub-DAG consisting of operations with two quantum wires. |
| Measurement count | `Circuit.n_gates_of_type(OpType.Measure)` | Native API | Counts measurement operations. |
| SWAP count | `Circuit.n_gates_of_type(OpType.SWAP)` | Native API | Counts explicit SWAP operations. |
| T count | `Circuit.n_gates_of_type(OpType.T)` | Native API | Counts T gates. Tdg operations should be counted separately when required. |
| Tdg count | `Circuit.n_gates_of_type(OpType.Tdg)` | Native API | Counts Tdg gates. |
| T-depth | `Circuit.depth_by_type({OpType.T, OpType.Tdg})` | Native API | Calculates combined T/Tdg depth, accounting for parallel operations. |

### 17.2 ResourceData Metrics

The `Circuit.get_resources()` method returns a `ResourceData` object that exposes additional circuit resource information.

| Metric | TKET API | Classification | Notes |
|---|---|---|---|
| Gate depth | `ResourceData.get_gate_depth()` | Native API | Returns resource gate depth. Unlike `Circuit.depth()`, this can include barriers. |
| Two-qubit gate depth | `ResourceData.get_two_qubit_gate_depth()` | Native API | Returns two-qubit gate-depth resource information. |
| Operation-type count | `ResourceData.get_op_type_count()` | Native API | Returns operation counts grouped by operation type. |
| Operation-type depth | `ResourceData.get_op_type_depth()` | Native API | Returns operation-depth information grouped by operation type. |

The operation-type count and depth methods return dictionaries without requiring an operation-type argument. The dictionaries can be inspected to obtain individual gate counts and depths.

For circuits containing resource bounds, the returned resource information may represent minimum and maximum values. The benchmarking framework should preserve these bounds rather than assuming that every resource estimate is an exact value.

### 17.3 Gate Classification and Clifford Metrics

TKET provides gate-level classification through the `Op` object returned by `Circuit.get_commands()`.

| Metric | TKET API | Classification | Notes |
|---|---|---|---|
| Operation name | `Op.get_name()` | Native API | Returns the operation name. |
| Operation type | `Op.type` | Native API | Returns the corresponding `OpType`. |
| Operation parameters | `Op.params` | Native API | Returns the operation parameters. |
| Clifford classification | `Op.is_clifford()` | Native API | Checks whether the operation belongs to the Clifford group. |
| Clifford operation-type classification | `Op.is_clifford_type()` | Native API | Checks whether the operation belongs to a recognized Clifford operation type. |
| Clifford count | Iterate over `Circuit.get_commands()` and evaluate `command.op.is_clifford()` | Derived from native API | Counts operations classified as Clifford, excluding non-unitary operations. |
| Non-Clifford count | Iterate over `Circuit.get_commands()` and evaluate `command.op.is_clifford()` | Derived from native API | Counts operations classified as non-Clifford, excluding non-unitary operations. |

**Important Clifford classification considerations:**

- `Op.is_clifford()` is the preferred method for parameter-aware Clifford classification.
- TKET documents that a `True` result guarantees that the operation is Clifford, but a `False` result does not necessarily prove that the operation is non-Clifford.
- Some parameterized operations that are mathematically Clifford may not be detected as Clifford by this method.
- `Op.is_clifford_type()` checks the operation type rather than the actual parameterized operation. It should not be used as the primary method for parameter-aware Clifford counting.
- Non-unitary operations such as measurement, reset, and barriers should be excluded from both Clifford and non-Clifford gate counts.

The benchmarking framework should therefore report these counts as TKET-classified Clifford and non-Clifford operations, rather than treating the classification as a complete mathematical proof for every possible operation.

### 17.4 Compilation and Optimization Metrics

TKET provides compilation passes that can transform a circuit and affect its gate composition, gate count, and depth.

| Pass | TKET API | Classification | Notes |
|---|---|---|---|
| Decompose boxes | `DecomposeBoxes()` | Native API | Decomposes supported circuit boxes into their constituent operations. |
| Full peephole optimization | `FullPeepholeOptimise()` | Native API | Applies peephole optimizations to the circuit. |
| TKET synthesis | `SynthesiseTket()` | Native API | Synthesizes circuit operations using TKET's synthesis routines. |

The `BasePass.apply(circuit)` method applies a compilation pass and returns a Boolean indicating whether the circuit was modified.

The benchmarking framework should collect the relevant circuit metrics both before and after applying a compilation pass.

Recommended before-and-after metrics include:

- Total operation count
- One-qubit gate count
- Two-qubit gate count
- Three-or-more-qubit gate count
- Gate count by operation type
- Circuit depth
- Two-qubit depth
- T count and Tdg count
- Combined T/Tdg depth
- SWAP count
- Clifford and non-Clifford counts

Compilation passes may increase the total gate count or circuit depth while decomposing higher-level operations into a target gate set. Therefore, a reduction in total gate count or depth should not be assumed for every pass.

### 17.5 Metrics Requiring Framework-Level Calculation or Further Verification

| Metric | Classification | Notes |
|---|---|---|
| Combined T count (T + Tdg) | Derived from native API | Calculate by adding the separately obtained T and Tdg counts. |
| Three-or-more-qubit gate count | Derived from native API | Aggregate `n_nqb_gates(size)` over the required operation arities. |
| Clifford count | Derived from native API | Iterate over circuit commands and use `Op.is_clifford()`, excluding non-unitary operations. |
| Non-Clifford count | Derived from native API | Use the same operation-level classification, with the documented conservative-detection limitation. |
| Gate count excluding measurements | Derived from native API | Calculate from operation-type counts while explicitly excluding non-unitary operations. |
| Estimated circuit fidelity | Not verified | No verified circuit-level fidelity metric was established through the inspected `Circuit` APIs. |
| Calibration-based fidelity | Not verified | Should not be inferred from the circuit structure alone. |

### 17.6 API Behavior and Implementation Considerations

1. **Method invocation:** `n_1qb_gates()`, `n_2qb_gates()`, and `n_nqb_gates(size)` are methods and must be called with parentheses and the required argument.

2. **N-qubit gate counting:** `n_nqb_gates(size)` counts operations acting on exactly the specified number of qubits. For example, `n_nqb_gates(3)` counts three-qubit operations.

3. **Measurement operations:** Measurements contribute to `n_gates`, but should be treated separately when calculating unitary gate metrics.

4. **Barrier handling:** `Circuit.depth()` excludes barrier vertices. `ResourceData.get_gate_depth()` may include barriers. The benchmarking framework should retain this distinction when reporting circuit depth.

5. **T-depth calculation:** Use `depth_by_type({OpType.T, OpType.Tdg})` to calculate combined T/Tdg depth. Do not calculate combined T-depth by simply adding the individual T-depth and Tdg-depth values, because the two operation types may execute in parallel.

6. **Resource bounds:** Resource information may contain minimum and maximum bounds. Preserve both values whenever the returned resource data represents a range.

7. **Operation classification:** `Op.is_gate()` alone should not be used to identify unitary operations because measurement operations may also return `True`. Explicitly exclude non-unitary operation types before calculating Clifford and non-Clifford counts.

8. **Post-compilation measurement:** Recalculate all circuit metrics after each compilation pass. Compilation can change gate composition, operation count, and circuit depth.

9. **Operation-type dictionaries:** Use `get_op_type_count()` and `get_op_type_depth()` without arguments, then inspect the returned dictionaries for individual operation information.

### 17.7 Overall Assessment

TKET provides native APIs for most structural circuit metrics required by the benchmarking framework, including qubit count, classical bit count, operation count, gate counts by arity and type, circuit depth, two-qubit depth, measurement count, SWAP count, and T/Tdg resources.

It also provides operation-level Clifford classification through `Op.is_clifford()`. However, this classification is conservative and should be documented accordingly.

The main framework-level responsibilities are to aggregate selected operation counts, calculate Clifford and non-Clifford totals while excluding non-unitary operations, preserve resource bounds, and consistently collect metrics before and after compilation passes.

Estimated circuit fidelity remains unverified through the inspected TKET circuit APIs.


## 18. Tweedledum-Specific Metrics

### 18.1 Environment and API Details

| Property | Value |
|---|---|
| Python module | `tweedledum` |
| Underlying extension | `tweedledum._tweedledum` |
| Python environment | `transpiler-tweedledum-cpython310` |
| Python version | 3.10 |
| Package import location | `/home/cdac/Desktop/Transpilers/tweedledum/tweedledum/python/tweedledum/__init__.py` |
| Package version | Not established during discovery |

Tweedledum provides a `Circuit` representation with instruction iteration and a collection of circuit-analysis passes. The findings below are based on API inspection and runtime tests using programmatically constructed circuits.

### 18.2 Native Circuit Metrics

| Metric | Tweedledum API | Classification | Notes |
|---|---|---|---|
| Qubit count | `circuit.num_qubits()` | Native API | Returns the number of quantum wires. |
| Classical bit count | `circuit.num_cbits()` | Native API | Returns the number of classical bits. |
| Ancilla count | `circuit.num_ancillae()` | Native API | Returns the number of ancilla wires. |
| Total wire count | `circuit.num_wires()` | Native API | Returns the total number of circuit wires. |
| Instruction count | `len(circuit)` | Native API | Counts all instructions, including measurements and barriers. |
| Circuit depth | `tweedledum.passes.compute_depth(circuit)` | Native API | Returns an integer circuit depth. |
| ASAP layers | `tweedledum.passes.compute_asap_layers(circuit)` | Native API | Returns one layer index per instruction. |
| ALAP layers | `tweedledum.passes.compute_alap_layers(circuit)` | Native API | Returns one layer index per instruction. |
| Critical paths | `tweedledum.passes.compute_critical_paths(circuit)` | Native API | Returns lists of `InstRef` objects; mapping UIDs to full instruction metadata remains incomplete. |
| Circuit cuts | `tweedledum.passes.compute_cuts(circuit, int)` | Native API | API exposed and identified; not included in the common metric matrix. |
| Control count | `instruction.num_controls()` | Limited | Method exists, but controlled-gate behavior was not validated. |

### 18.3 Instruction Inspection

The circuit supports iteration over its instructions. Each tested instruction exposes the following methods:

| API | Description | Classification |
|---|---|---|
| `instruction.kind()` | Returns the instruction kind as a string | Native API |
| `instruction.num_qubits()` | Returns the number of quantum operands | Native API |
| `instruction.num_cbits()` | Returns the number of classical operands | Native API |
| `instruction.num_controls()` | Returns the number of controls | Native API (behavior not validated for controlled gates) |
| `instruction.num_wires()` | Returns the number of wires | Native API |
| `instruction.qubits()` | Returns the instruction's qubit operands | Native API |
| `instruction.cbits()` | Returns the instruction's classical-bit operands | Native API |

`Instruction.py_op()` was inspected but failed when called because the Python binding could not convert its return value. It should not be used by the benchmarking adapter in the tested environment.

### 18.4 Verified Gate Identifiers

The following `kind()` values were confirmed through runtime construction and instruction iteration.

| Operator | `Instruction.kind()` | Quantum operands |
|---|---|---:|
| H | `std.h` | 1 |
| X | `std.x` | 1 |
| Y | `std.y` | 1 |
| Z | `std.z` | 1 |
| S | `std.s` | 1 |
| Sdg | `std.sdg` | 1 |
| T | `std.t` | 1 |
| Tdg | `std.tdg` | 1 |
| SWAP | `std.swap` | 2 |
| Rx | `std.rx` | 1 |
| Ry | `std.ry` | 1 |
| Rz | `std.rz` | 1 |
| P | `std.p` | 1 |
| RXX | `ising.rxx` | 2 |
| RYY | `ising.ryy` | 2 |
| RZZ | `ising.rzz` | 2 |
| Sx | `py_op` | 1 |
| Sxdg | `py_op` | 1 |
| Measurement | `std.m` | 1 |
| Barrier | `meta.barrier` | 1 in the tested representation |

**Generic Python operator limitation:** Sx and Sxdg both produce `py_op`. Their identities cannot be distinguished using `kind()` alone. The attempted `Instruction.py_op()` access failed during nanobind return conversion. The framework should retain `py_op` as a generic category unless another verified identification mechanism is implemented.

### 18.5 Derived Gate Metrics

Tweedledum does not provide a usable aggregate gate-count result through the tested Python binding. The framework should iterate over the circuit and derive gate metrics from `kind()` and `num_qubits()`.

| Metric | Derivation | Classification | Notes |
|---|---|---|---|
| Total quantum gate count | Count instructions excluding `std.m` and `meta.barrier` | Derived | For the tested instruction set. Explicitly classify any additional non-unitary instructions. |
| Gate count by type | Count occurrences of each `instruction.kind()` | Derived | `py_op` remains generic. |
| One-qubit gate count | Count gate instructions where `num_qubits() == 1` | Derived | Exclude measurement and barrier first. |
| Two-qubit gate count | Count gate instructions where `num_qubits() == 2` | Derived | SWAP, RXX, RYY, and RZZ are included as single two-qubit instructions. |
| Multi-qubit gate count | Count gate instructions where `num_qubits() > 2` | Derived | The extraction logic is defined, but no greater-than-two-qubit operator was validated. |
| Measurement count | Count `std.m` instructions | Derived | Measurements are excluded from quantum gate count. |
| Barrier count | Count `meta.barrier` instructions | Derived | Barriers are excluded from quantum gate count. |
| SWAP count | Count `std.swap` instructions | Derived | Counts explicit native SWAP instructions. |
| T-count | Count `std.t` and `std.tdg` instructions | Derived | Includes both T and Tdg. |

The instruction count returned by `len(circuit)` is not equivalent to quantum gate count because it includes measurement and barrier instructions.

### 18.6 T-Depth

**Classification: Derived**

No dedicated T-depth API was identified. T-depth can be calculated by counting the distinct ASAP or ALAP scheduling layers occupied by T and Tdg instructions.

```python
asap_layers = tweedledum.passes.compute_asap_layers(circuit)

t_layers = {
    layer
    for instruction, layer in zip(circuit, asap_layers)
    if instruction.kind() in ("std.t", "std.tdg")
}

t_depth = len(t_layers)
```

The same method can be applied to ALAP layers.

Runtime validation covered the following cases:

| Test Case | T-Count | Circuit Depth | Derived T-Depth |
|---|---:|---:|---:|
| Two parallel T gates on separate qubits | 2 | 1 | 1 |
| Sequential T and Tdg on the same qubit | 2 | 2 | 2 |
| T, barrier, T on the same qubit | 2 | 3 | 2 |

ASAP and ALAP layer-based T-depth agreed in these test cases.

**Interpretation limitation:** This metric is the number of distinct scheduling layers occupied by T/Tdg instructions in the current circuit representation. It is not a globally minimized T-depth after Clifford+T resynthesis. Barriers must be excluded from T-layer counting; barrier layer assignments showed unusual behavior in a mixed test.

### 18.7 Clifford and Non-Clifford Counts

**Classification: Derived (restricted fixed-gate set)**

No verified general-purpose Clifford-classification API was identified. For the tested fixed gates, the framework can apply the following mathematical classification.

| Gate | Identifier | Classification |
|---|---|---|
| H | `std.h` | Clifford |
| X | `std.x` | Clifford |
| Y | `std.y` | Clifford |
| Z | `std.z` | Clifford |
| S | `std.s` | Clifford |
| Sdg | `std.sdg` | Clifford |
| SWAP | `std.swap` | Clifford |
| T | `std.t` | Non-Clifford |
| Tdg | `std.tdg` | Non-Clifford |

Measurements (`std.m`) and barriers (`meta.barrier`) must be excluded from both counts.

The classification is restricted. Parameterized rotations and phase operations require angle-aware handling. RXX, RYY, and RZZ require parameter-aware classification. Generic `py_op` instructions cannot be classified from `kind()` alone. Controlled-gate behavior has not been validated.

Runtime validation using H, X, Y, Z, S, Sdg, SWAP, T, Tdg, measurement, and barrier instructions produced:

| Metric | Observed Value |
|---|---:|
| Restricted Clifford count | 7 |
| Restricted non-Clifford count | 2 |
| Excluded instructions | 2 |
| Total instructions | 11 |

These values matched the expected classifications for the tested fixed gates. They must not be presented as comprehensive Clifford classification for arbitrary Tweedledum circuits.

### 18.8 Critical-Path and Scheduling Analysis

Tweedledum exposes:

```python
tweedledum.passes.compute_critical_paths(circuit)
```

The function returns a list of critical paths, each containing `InstRef` objects. `InstRef.uid()` is available and returns an instruction-reference UID.

The critical-path API was validated and returned multiple paths for the test circuit. However, a reliable mapping from the returned UIDs to the complete instruction metadata was not established. The API is therefore available for critical-path analysis, but detailed per-gate critical-path reporting requires additional adapter work.

### 18.9 API Limitations and Failed Binding Paths

| API / Capability | Observed Result | Classification |
|---|---|---|
| `passes.count_operators(circuit)` | Declared C++ unordered-map return type fails Python binding conversion | Limited / unusable in tested binding |
| `Circuit.from_qasm_string(str)` | `TypeError: incompatible function arguments` | Exposed but unusable in tested binding |
| `Circuit.from_qasm_string(bytes)` | `TypeError: incompatible function arguments` | Exposed but unusable in tested binding |
| `Circuit.from_qasm_file(str_path)` | `TypeError: incompatible function arguments` | Exposed but unusable in tested binding |
| `Instruction.py_op()` | Nanobind return-conversion `TypeError` | Unusable in tested binding |
| Controlled-gate construction and inspection | No controlled-gate test completed | Not verified |
| General parameter-aware Clifford classification | No verified API | Not verified |
| Circuit-level estimated fidelity | No verified API | Not verified |

The QASM methods advertise a `std::string_view` argument, but both Python strings and bytes were rejected in the installed environment. This is recorded as a Python binding limitation; it does not prove that the underlying C++ parser lacks QASM support.

### 18.10 Runtime Metric Validation

A constructed circuit containing H, X, Rz, S, T, Tdg, two SWAP instructions, two measurements, and one barrier was used to validate metric extraction.

| Metric | Observed Value |
|---|---:|
| Circuit length / instruction count | 11 |
| Qubit count | 4 |
| Classical bit count | 2 |
| Quantum gate count | 8 |
| One-qubit gate count | 6 |
| Two-qubit gate count | 2 |
| Multi-qubit gate count | 0 |
| Measurement count | 2 |
| Barrier count | 1 |
| T-count | 2 |

The observed gate-kind counts were:

| Gate Identifier | Count |
|---|---:|
| `meta.barrier` | 1 |
| `std.h` | 1 |
| `std.m` | 2 |
| `std.rz` | 1 |
| `std.s` | 1 |
| `std.swap` | 2 |
| `std.t` | 1 |
| `std.tdg` | 1 |
| `std.x` | 1 |

All seven expected-value checks in the metric extraction test passed.

A separate operator test successfully inserted and enumerated 18 instructions, including the standard gates, RXX/RYY/RZZ, Sx, and Sxdg. The latter two both appeared as `py_op`.

### 18.11 Metric Interpretation and Integration Notes

1. Treat `len(circuit)` as instruction count, not quantum gate count.
2. Exclude `std.m` and `meta.barrier` from quantum gate counts.
3. Use `instruction.num_qubits()` to derive gate arity. Do not count a native SWAP as three CNOT gates unless a separate decomposition stage actually performs that transformation.
4. Use `instruction.kind()` for gate-type counts, but preserve `py_op` as an unresolved generic operator category.
5. Count both `std.t` and `std.tdg` in T-count.
6. Derive T-depth from distinct T/Tdg scheduling layers and record whether ASAP or ALAP layers were used.
7. Treat the tested Clifford classification as a restricted fixed-gate classification, not a complete classifier for arbitrary parameterized or controlled operations.
8. `num_controls()` is available, but do not rely on controlled-gate counts until a controlled-gate construction test validates its semantics.
9. The `count_operators()` return-conversion failure means gate counts should be derived by instruction iteration in the current Python environment.
10. Do not rely on the tested QASM import methods in the adapter until the binding issue is resolved or an alternative import path is validated.
11. Critical-path results are available as `InstRef` objects, but detailed instruction mapping requires further implementation.
12. No fidelity or gate-error estimate should be reported as a Tweedledum-native metric based on the inspected API.

### 18.12 Overall Assessment

Tweedledum provides native circuit dimensions, instruction iteration, circuit depth, ASAP/ALAP scheduling layers, and critical-path analysis. Its instruction metadata is sufficient to derive common structural metrics such as gate counts by type and arity, measurements, barriers, SWAP count, and T-count.

T-depth can be derived from scheduling layers, while Clifford and non-Clifford counts can be calculated only for a restricted, explicitly documented fixed-gate set. The current Python binding has important limitations: QASM import calls reject the tested argument types, aggregate operator counting fails return conversion, and generic `py_op` instructions prevent identification of Sx versus Sxdg.

Tweedledum is therefore suitable for circuit-structure and depth benchmarking through its verified native and derived metrics, provided the framework records these limitations and does not claim unsupported fidelity, controlled-gate, or general Clifford-analysis capabilities.

Detailed findings: [Tweedledum_Metrics.md](Tweedledum_Metrics.md)
