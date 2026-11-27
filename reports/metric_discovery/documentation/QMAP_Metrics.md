
# QMAP Metrics Documentation

## 1. Overview

This document describes the circuit, routing, performance, search, and hardware-aware metrics available through **MQT QMAP**, based on source inspection and runtime validation.

QMAP is a quantum circuit mapper that maps logical quantum circuits to a target architecture while considering connectivity constraints, gate direction, and optional hardware calibration properties.

### Tested Environment

| Component | Version / Details |
|---|---|
| Operating System | Ubuntu |
| Python | 3.12.15 |
| MQT QMAP | 3.11.0 |
| Qiskit | 2.5.2 |
| Qiskit QASM3 Import | 0.6.0 |
| Conda Environment | `transpiler-qmap` |
| QMAP Import Namespace | `mqt.qmap` |
| Qiskit Integration | `mqt.qmap.plugins.qiskit.sc` |

### Main APIs

```python
from qiskit import QuantumCircuit
from mqt.qmap.plugins.qiskit.sc import compile_
from mqt.qmap.sc import Arch, InitialLayout
```

The main mapping function is:

```python
mapped_circuit, results = compile_(
    circuit,
    arch=Arch.IBMQ_Bogota,
)
```

The function returns:

- A mapped Qiskit `QuantumCircuit`.
- A QMAP `MappingResults` object containing mapping information and metrics.

---

## 2. Metric Sources

QMAP exposes metrics through multiple objects.

### 2.1 MappingResults

The mapping function returns a `MappingResults` object.

Important attributes:

| Attribute | Description |
|---|---|
| `input_` | Information about the input circuit |
| `output` | Information about the mapped circuit |
| `configuration` | Mapping configuration |
| `time` | Mapping execution time in seconds |
| `timeout` | Indicates whether mapping timed out |
| `mapped_circuit` | Mapped circuit representation |
| `heuristic_benchmark` | Overall heuristic search statistics |
| `layer_heuristic_benchmark` | Search statistics for individual layers |
| `wcnf` | Weighted CNF representation, when generated |

### 2.2 CircuitInfo

Both `results.input_` and `results.output` expose a `CircuitInfo` object.

Verified attributes:

| Attribute | Description |
|---|---|
| `name` | Circuit name |
| `qubits` | Number of qubits |
| `gates` | Number of gates |
| `single_qubit_gates` | Number of single-qubit gates |
| `cnots` | Number of CNOT gates |
| `layers` | Circuit layer information |
| `total_fidelity` | Total estimated circuit fidelity |
| `total_log_fidelity` | Total logarithmic fidelity metric |
| `swaps` | Number of SWAP operations |
| `direction_reverse` | Number of CNOT direction reversals |

These are native QMAP metrics.

### 2.3 HeuristicBenchmarkInfo

Available through:

```python
results.heuristic_benchmark
```

Verified attributes:

| Attribute | Description |
|---|---|
| `expanded_nodes` | Number of search nodes expanded |
| `generated_nodes` | Number of search nodes generated |
| `time_per_node` | Time per search node in seconds |
| `average_branching_factor` | Average branching factor |
| `effective_branching_factor` | Effective branching factor |

### 2.4 LayerHeuristicBenchmarkInfo

Available through:

```python
results.layer_heuristic_benchmark
```

This is a list of per-layer search statistics.

Verified attributes:

| Attribute | Description |
|---|---|
| `expanded_nodes` | Number of expanded nodes |
| `generated_nodes` | Number of generated nodes |
| `expanded_nodes_after_first_solution` | Expanded nodes after finding the first solution |
| `expanded_nodes_after_optimal_solution` | Expanded nodes after finding an optimal solution |
| `solution_nodes` | Number of solution nodes |
| `solution_nodes_after_optimal_solution` | Solution nodes after the optimal solution |
| `solution_depth` | Search solution depth |
| `time_per_node` | Time per node |
| `average_branching_factor` | Average branching factor |
| `effective_branching_factor` | Effective branching factor |
| `early_termination` | Indicates early termination |

These metrics are available natively but are primarily useful for studying the mapping algorithm rather than measuring circuit quality.

---

## 3. Circuit Metrics

### 3.1 Input Circuit Metrics

Access input circuit information through:

```python
results.input_
```

Example:

```python
input_info = results.input_

input_qubits = input_info.qubits
input_gates = input_info.gates
input_single_qubit_gates = input_info.single_qubit_gates
input_cnots = input_info.cnots
input_layers = input_info.layers
```

Verified metrics:

| Metric | API | Classification |
|---|---|---|
| Input qubit count | `results.input_.qubits` | Native |
| Input gate count | `results.input_.gates` | Native |
| Input single-qubit gate count | `results.input_.single_qubit_gates` | Native |
| Input CNOT count | `results.input_.cnots` | Native |
| Input layers | `results.input_.layers` | Native |

### 3.2 Mapped Circuit Metrics

Access mapped circuit information through:

```python
results.output
```

Example:

```python
output_info = results.output

output_qubits = output_info.qubits
output_gates = output_info.gates
output_single_qubit_gates = output_info.single_qubit_gates
output_cnots = output_info.cnots
output_swaps = output_info.swaps
output_direction_reverse = output_info.direction_reverse
```

Verified metrics:

| Metric | API | Classification |
|---|---|---|
| Output qubit count | `results.output.qubits` | Native |
| Output gate count | `results.output.gates` | Native |
| Output single-qubit gate count | `results.output.single_qubit_gates` | Native |
| Output CNOT count | `results.output.cnots` | Native |
| Output SWAP count | `results.output.swaps` | Native |
| Output direction reversal count | `results.output.direction_reverse` | Native |

### 3.3 Output Circuit Depth

QMAP's `CircuitInfo` exposes a `layers` attribute.

However, runtime validation showed:

```text
Input CircuitInfo:
layers = 5

Mapped CircuitInfo:
layers = 0
```

The returned Qiskit mapped circuit had a nonzero depth.

Therefore, `results.output.layers` must not currently be treated as a reliable mapped-circuit depth metric.

Use the returned Qiskit circuit instead:

```python
output_depth = mapped_circuit.depth()
```

Classification:

| Metric | Source | Classification |
|---|---|---|
| Input layers | `results.input_.layers` | Native |
| Output layers | `results.output.layers` | Native API, but unvalidated |
| Output circuit depth | `mapped_circuit.depth()` | Derived using Qiskit |

---

## 4. Routing Metrics

QMAP performs routing to satisfy the target architecture's connectivity constraints.

The following metrics are particularly important for benchmarking.

### 4.1 SWAP Count

API:

```python
results.output.swaps
```

This reports the number of SWAP operations introduced during mapping.

Runtime validation:

With the default dynamic initial layout:

```text
SWAP count = 0
```

With identity initial layout:

```text
SWAP count = 4
```

The identity-layout test produced four SWAP operations in the mapped Qiskit circuit.

### 4.2 Additional Gate Count

API:

```python
results.json()["statistics"]["additional_gates"]
```

This is available through the JSON representation of `MappingResults`.

Runtime validation with four SWAP operations:

```text
Input gates:       5
Output gates:     17
Additional gates: 12
SWAP count:        4
```

QMAP decomposed each SWAP into three CNOT gates for its internal gate statistics.

Therefore:

```text
Additional gates = 4 × 3 = 12
```

This matched the observed increase in the QMAP gate count.

Important distinction:

- `results.output.swaps` reports the number of SWAP operations.
- `results.output.gates` reports QMAP's internal mapped gate count.
- `additional_gates` reports the additional gate count.
- The returned Qiskit circuit may represent routing SWAPs as explicit SWAP operations.

Do not calculate additional gates by simply subtracting Qiskit's mapped circuit size from the input circuit size.

### 4.3 CNOT Direction Reversal

API:

```python
results.output.direction_reverse
```

This reports the number of CNOT direction reversals required during mapping.

Runtime validation used a directed linear architecture:

```text
0 -> 1
1 -> 2
2 -> 3
3 -> 4
```

The test circuit contained four CNOT operations:

```python
qc.cx(1, 0)  # Reverse direction
qc.cx(2, 1)  # Reverse direction
qc.cx(2, 3)  # Forward direction
qc.cx(4, 3)  # Reverse direction
```

QMAP reported:

```text
direction_reverse = 3
```

The mapped circuit contained 12 additional Hadamard gates.

A reversed CNOT can be implemented using Hadamard conjugation:

```text
H on control
H on target
CX with reversed operands
H on control
H on target
```

Thus, each direction reversal adds four Hadamard gates in the observed mapping.

For three reversals:

```text
Additional Hadamard gates = 3 × 4 = 12
```

Observed gate statistics:

| Metric | Input | Mapped |
|---|---:|---:|
| Total gates | 6 | 18 |
| Single-qubit gates | 2 | 14 |
| CNOT gates | 4 | 4 |
| SWAP gates | 0 | 0 |
| Direction reversals | - | 3 |

The observed counts are consistent with QMAP's direction-reversal metric.

### 4.4 Recommended Routing Metrics

| Metric | API | Classification |
|---|---|---|
| SWAP count | `results.output.swaps` | Native |
| Direction reversal count | `results.output.direction_reverse` | Native |
| Additional gates | `results.json()["statistics"]["additional_gates"]` | Native result statistic |
| Output CNOT count | `results.output.cnots` | Native |
| Output gate count | `results.output.gates` | Native |
| Output depth | `mapped_circuit.depth()` | Derived using Qiskit |

---

## 5. Performance Metrics

### 5.1 Mapping Execution Time

API:

```python
results.time
```

This reports mapping execution time in seconds.

The same value is available in:

```python
results.json()["statistics"]["mapping_time"]
```

Runtime examples:

| Test | Mapping Time |
|---|---:|
| Initial dynamic-layout test | 2.4705e-05 s |
| Dynamic-layout routing test | 2.5996e-05 s |
| Identity-layout routing test | 5.0781e-05 s |
| Calibrated backend test | 2.9217e-05 s |

These are individual observed runs, not statistically representative performance measurements.

For benchmarking, use repeated runs and separate warm-up runs where appropriate.

### 5.2 Timeout Status

API:

```python
results.timeout
```

This indicates whether the mapping process timed out.

Observed result:

```text
timeout = False
```

Classification: Native.

### 5.3 Heuristic Search Statistics

Access:

```python
benchmark = results.heuristic_benchmark
```

Example:

```python
expanded_nodes = benchmark.expanded_nodes
generated_nodes = benchmark.generated_nodes
time_per_node = benchmark.time_per_node
average_branching_factor = benchmark.average_branching_factor
effective_branching_factor = benchmark.effective_branching_factor
```

Observed identity-layout test:

```text
expanded_nodes: 4
generated_nodes: 16
time_per_node: 4.33975e-06
average_branching_factor: 2.75
effective_branching_factor: 0.9999999999625098
```

These metrics can help analyze the computational behavior of the heuristic mapper.

They should not be interpreted as direct circuit-quality metrics.

---

## 6. Hardware-Aware Metrics

QMAP supports hardware calibration properties through its architecture and calibration APIs.

### 6.1 Architecture Loading

API:

```python
from mqt.qmap.plugins.qiskit.sc import load_architecture

architecture = load_architecture(Arch.IBMQ_Bogota)
```

### 6.2 Calibration Loading

API:

```python
from mqt.qmap.plugins.qiskit.sc import load_calibration

load_calibration(
    architecture,
    calibration,
)
```

The calibration argument supports a string or Qiskit `Target`, among other supported forms.

### 6.3 Backend Import

QMAP also provides:

```python
from mqt.qmap.plugins.qiskit.sc import import_backend

architecture = import_backend(backend)
```

The inspected implementation performs the following operations:

```python
arch = Architecture()
arch.name = str(backend.name)
arch.num_qubits = backend.num_qubits
arch.coupling_map = set(backend.coupling_map.get_edges())
arch.properties = import_target(backend.target)
arch.properties.name = str(backend.name)
```

This imports:

- Backend name.
- Number of qubits.
- Coupling map.
- Target calibration properties.

### 6.4 Imported Calibration Properties

Runtime testing with Qiskit's `GenericBackendV2` confirmed that QMAP imported:

| Property | Description |
|---|---|
| `frequency` | Qubit frequency |
| `readout_error_rate` | Qubit readout error rate |
| `single_qubit_error_rate` | Single-qubit gate error rates |
| `two_qubit_error_rate` | Two-qubit gate error rates |
| `t1_time` | Qubit T1 relaxation time |
| `t2_time` | Qubit T2 coherence time |

The synthetic backend supplied nonzero gate and readout errors.

### 6.5 Total Fidelity

API:

```python
results.output.total_fidelity
```

The value represents QMAP's estimated total circuit fidelity using the available architecture and calibration properties.

Runtime observations:

| Test | Total Fidelity |
|---|---:|
| Default architecture test | 1.0 |
| Identity-layout routing test | 1.0 |
| Synthetic calibrated backend test | 0.9906060577075028 |

The synthetic calibration test produced a fidelity below 1.0, confirming that the metric responds to imported calibration properties.

Classification: Native, calibration-dependent.

### 6.6 Total Log Fidelity

API:

```python
results.output.total_log_fidelity
```

Runtime observation:

```text
total_log_fidelity = 0.013616651587302556
```

The metric is exposed by QMAP and is populated when calibration information is supplied.

Its exact mathematical relationship to `total_fidelity` has not yet been independently established.

Therefore:

- Record it as a separate native metric.
- Do not assume it is `log(total_fidelity)`.
- Do not derive it independently until its definition is confirmed.

Classification: Native, calibration-dependent; mathematical interpretation not independently verified.

### 6.7 Fidelity Limitations

The `GenericBackendV2` test uses synthetic calibration data generated by Qiskit.

It validates the metric integration and data flow, but does not represent real hardware fidelity.

For real hardware-oriented comparisons, use calibration properties from a real backend or a suitable calibration dataset.

---

## 7. QMAP JSON Results

The mapping result supports:

```python
data = results.json()
```

The observed JSON structure contains:

```python
{
    "circuit": {
        "cnots": 0,
        "gates": 0,
        "name": "",
        "qubits": 0,
        "single_qubit_gates": 0
    },
    "config": {},
    "mapped_circuit": {
        "cnots": 0,
        "gates": 0,
        "name": "",
        "qubits": 0,
        "single_qubit_gates": 0
    },
    "statistics": {
        "additional_gates": 0,
        "arch": "",
        "benchmark": {
            "average_branching_factor": 0.0,
            "effective_branching_factor": 0.0,
            "expanded_nodes": 0,
            "generated_nodes": 0,
            "seconds_per_node": 0.0
        },
        "layers": 0,
        "mapping_time": 0.0,
        "swaps": 0,
        "timeout": False,
        "total_fidelity": 1.0,
        "total_log_fidelity": 0.0
    }
}
```

The values above illustrate the structure; they are not default values guaranteed for every mapping run.

Useful JSON fields:

| JSON Path | Description |
|---|---|
| `circuit.qubits` | Input qubit count |
| `circuit.gates` | Input gate count |
| `circuit.single_qubit_gates` | Input single-qubit gate count |
| `circuit.cnots` | Input CNOT count |
| `mapped_circuit.qubits` | Mapped qubit count |
| `mapped_circuit.gates` | Mapped gate count |
| `mapped_circuit.single_qubit_gates` | Mapped single-qubit gate count |
| `mapped_circuit.cnots` | Mapped CNOT count |
| `statistics.additional_gates` | Additional gate count |
| `statistics.swaps` | SWAP count |
| `statistics.layers` | Mapping statistics layer value |
| `statistics.mapping_time` | Mapping execution time |
| `statistics.timeout` | Timeout status |
| `statistics.total_fidelity` | Total fidelity |
| `statistics.total_log_fidelity` | Total log fidelity |
| `statistics.benchmark.expanded_nodes` | Expanded search nodes |
| `statistics.benchmark.generated_nodes` | Generated search nodes |
| `statistics.benchmark.seconds_per_node` | Seconds per search node |

Note that the JSON output summary does not expose every attribute available in the Python `CircuitInfo` object. For example, `direction_reverse` should be collected directly from `results.output.direction_reverse`.

---

## 8. Configuration Options Relevant to Benchmarking

QMAP exposes several configuration enums.

### 8.1 InitialLayout

```python
from mqt.qmap.sc import InitialLayout
```

| Option | Value | Description |
|---|---:|---|
| `identity` | 0 | Identity initial placement |
| `static` | 1 | Static initial placement |
| `dynamic` | 2 | Dynamic initial placement |

The default observed in the Qiskit integration is `dynamic`.

Initial layout can substantially affect routing overhead.

The runtime tests demonstrated:

- Dynamic layout could arrange the logical qubits to avoid SWAP insertion.
- Identity layout preserved the initial placement and caused four SWAPs in the tested circuit.

For fair benchmarking, record the initial-layout configuration with every result.

### 8.2 Method

```python
from mqt.qmap.sc import Method
```

| Option | Value |
|---|---:|
| `exact` | 1 |
| `heuristic` | 2 |

The default observed mapping method is `heuristic`.

### 8.3 Heuristic

```python
from mqt.qmap.sc import Heuristic
```

| Option | Value |
|---|---:|
| `gate_count_max_distance` | 0 |
| `gate_count_sum_distance` | 1 |
| `gate_count_sum_distance_minus_shared_swaps` | 2 |
| `gate_count_max_distance_or_sum_distance_minus_shared_swaps` | 3 |
| `fidelity_best_location` | 4 |

These options represent alternative heuristic strategies. Their comparative performance has not yet been benchmarked.

### 8.4 Other Configuration Options

The QMAP configuration API also exposes:

- Layering strategy.
- Lookahead heuristic.
- Lookahead count.
- Lookahead factor.
- Early termination.
- Encoding.
- Commander grouping.
- SWAP reduction.
- SWAP limit.
- Pre-mapping optimizations.
- Post-mapping optimizations.
- Measurement insertion.
- Barriers between layers.

For reproducible benchmarking, store relevant configuration values alongside the metric results.

---

## 9. Runtime Validation Summary

The following tests were performed.

### Test 1: Basic Mapping

Input circuit:

- 3 qubits.
- 2 CNOT gates.
- 1 H gate.
- 1 T gate.

Configuration:

```python
arch=Arch.IBMQ_Bogota
```

Observed results:

```text
Input gates: 4
Output gates: 4
Input CNOTs: 2
Output CNOTs: 2
SWAPs: 0
Direction reversals: 0
Total fidelity: 1.0
Timeout: False
```

This validated basic circuit metrics and mapping-time access.

### Test 2: Dynamic Initial Layout

Input circuit:

- 5 qubits.
- 3 CNOT gates.
- 1 H gate.
- 1 T gate.

Configuration:

```python
arch=Arch.IBMQ_Bogota
initial_layout=InitialLayout.dynamic
```

QMAP dynamically placed logical qubits to satisfy the connectivity requirements.

Observed results:

```text
Input gates: 5
Output gates: 5
SWAPs: 0
Direction reversals: 0
Additional gates: 0
```

This confirmed that the mapper can avoid routing overhead through initial placement.

### Test 3: Identity Initial Layout and SWAP Insertion

Configuration:

```python
arch=Arch.IBMQ_Bogota
initial_layout=InitialLayout.identity
```

Observed results:

```text
Input gates: 5
Output gates: 17
Input CNOTs: 3
Output CNOTs: 15
SWAPs: 4
Additional gates: 12
```

This validated:

- SWAP count.
- Additional gate count.
- Output gate count.
- Output CNOT count.

The additional 12 CNOTs corresponded to four SWAP operations decomposed into three CNOTs each in QMAP's internal statistics.

### Test 4: Synthetic Calibration and Direction Reversal

A Qiskit `GenericBackendV2` backend was created with:

- 5 qubits.
- Directed linear coupling map.
- Synthetic gate-error properties.
- Synthetic readout-error properties.
- Synthetic T1 and T2 values.

The backend was imported through:

```python
architecture = import_backend(backend)
```

The input circuit contained three reverse-direction CNOT operations and one forward-direction CNOT operation.

Observed results:

```text
Input gates: 6
Output gates: 18

Input single-qubit gates: 2
Output single-qubit gates: 14

Input CNOTs: 4
Output CNOTs: 4

SWAPs: 0
Direction reversals: 3

Additional gates: 12

Total fidelity: 0.9906060577075028
Total log fidelity: 0.013616651587302556

Timeout: False
```

This validated:

- Backend import.
- Calibration property import.
- Direction reversal count.
- Additional Hadamard gates.
- Calibration-dependent fidelity.

---

## 10. Final Metric Classification

| Metric | Source | Classification | Validation |
|---|---|---|---|
| Input qubit count | `results.input_.qubits` | Native | Verified |
| Input gate count | `results.input_.gates` | Native | Verified |
| Input single-qubit gate count | `results.input_.single_qubit_gates` | Native | Verified |
| Input CNOT count | `results.input_.cnots` | Native | Verified |
| Input layers | `results.input_.layers` | Native | Verified |
| Output qubit count | `results.output.qubits` | Native | Verified |
| Output gate count | `results.output.gates` | Native | Verified |
| Output single-qubit gate count | `results.output.single_qubit_gates` | Native | Verified |
| Output CNOT count | `results.output.cnots` | Native | Verified |
| Output layers | `results.output.layers` | Native API | Exposed, but unvalidated |
| Output depth | `mapped_circuit.depth()` | Derived | Verified through Qiskit |
| SWAP count | `results.output.swaps` | Native | Verified |
| Direction reversal count | `results.output.direction_reverse` | Native | Verified |
| Additional gate count | `results.json()["statistics"]["additional_gates"]` | Native result statistic | Verified |
| Mapping time | `results.time` | Native | Verified |
| Timeout status | `results.timeout` | Native | Verified |
| Total fidelity | `results.output.total_fidelity` | Native | Calibration-dependent; verified with synthetic properties |
| Total log fidelity | `results.output.total_log_fidelity` | Native | Value exposed; mathematical interpretation not independently verified |
| Expanded search nodes | `results.heuristic_benchmark.expanded_nodes` | Native | Verified |
| Generated search nodes | `results.heuristic_benchmark.generated_nodes` | Native | Verified |
| Time per node | `results.heuristic_benchmark.time_per_node` | Native | Verified |
| Average branching factor | `results.heuristic_benchmark.average_branching_factor` | Native | Verified |
| Effective branching factor | `results.heuristic_benchmark.effective_branching_factor` | Native | Verified |
| Per-layer search metrics | `results.layer_heuristic_benchmark` | Native | API inspected and runtime tested |

---

## 11. Recommended Metrics for the Benchmarking Application

The following metrics are recommended for the QMAP adapter.

### Circuit Metrics

```python
{
    "input_qubits": results.input_.qubits,
    "input_gates": results.input_.gates,
    "input_single_qubit_gates": results.input_.single_qubit_gates,
    "input_cnots": results.input_.cnots,
    "input_layers": results.input_.layers,

    "output_qubits": results.output.qubits,
    "output_gates": results.output.gates,
    "output_single_qubit_gates": results.output.single_qubit_gates,
    "output_cnots": results.output.cnots,

    "output_depth": mapped_circuit.depth(),
}
```

### Routing Metrics

```python
{
    "swaps": results.output.swaps,
    "direction_reverse": results.output.direction_reverse,
    "additional_gates": results.json()["statistics"]["additional_gates"],
}
```

### Performance Metrics

```python
{
    "mapping_time": results.time,
    "timeout": results.timeout,

    "expanded_nodes": results.heuristic_benchmark.expanded_nodes,
    "generated_nodes": results.heuristic_benchmark.generated_nodes,
    "time_per_node": results.heuristic_benchmark.time_per_node,
    "average_branching_factor": results.heuristic_benchmark.average_branching_factor,
    "effective_branching_factor": results.heuristic_benchmark.effective_branching_factor,
}
```

### Hardware-Aware Metrics

```python
{
    "total_fidelity": results.output.total_fidelity,
    "total_log_fidelity": results.output.total_log_fidelity,
}
```

These values should be recorded as nullable fields when calibration is unavailable or unsupported.

### Configuration Metadata

The adapter should also record:

```python
{
    "mapping_method": "heuristic",
    "initial_layout": "dynamic",
    "architecture": "IBMQ_Bogota",
}
```

The actual configuration should be obtained from the run configuration rather than hardcoded.

---

## 12. Important Limitations and Notes

1. **Output layers:** `results.output.layers` returned zero in the tested mapped circuits. Do not use this value as output circuit depth.

2. **Output depth:** Use `mapped_circuit.depth()` for the Qiskit-derived output depth metric.

3. **SWAP representation:** QMAP's internal gate statistics count a SWAP as three CNOT gates, whereas the returned Qiskit circuit can expose explicit SWAP operations. Keep native and Qiskit gate-count conventions distinct.

4. **Additional gates:** `additional_gates` was consistent with the increase in QMAP's internal gate count in the routing test. Preserve the native value instead of recomputing it using Qiskit circuit size.

5. **Direction reversals:** The metric was validated using a directed coupling map. The observed three reversals produced 12 additional Hadamard gates.

6. **Fidelity:** Fidelity depends on architecture calibration properties. The synthetic backend test validates the integration, not real hardware performance.

7. **Total log fidelity:** The API exposes this metric, but its exact mathematical definition has not been independently confirmed.

8. **Mapping time:** The returned mapping time is a native QMAP measurement. For application-level performance benchmarking, also measure total wall-clock time externally if process startup, conversion, or serialization overhead must be included.

9. **Search statistics:** Search metrics are useful for algorithmic analysis but should not be treated as circuit-quality metrics.

10. **Configuration:** Initial layout and mapping heuristic can affect routing overhead. Record these settings with every benchmark result.

---

## 13. Conclusion

MQT QMAP exposes a useful set of native metrics for quantum circuit mapping and architecture-aware optimization.

Runtime testing verified its:

- Input and mapped circuit gate statistics.
- SWAP count and routing overhead.
- Additional gate count.
- CNOT direction reversal count.
- Mapping execution time and timeout status.
- Heuristic search statistics.
- Calibration import and hardware-aware fidelity estimation.

The main limitations identified are the unvalidated mapped-circuit `layers` field and the independently unconfirmed mathematical interpretation of `total_log_fidelity`.

For the benchmarking application, QMAP should use its native `CircuitInfo`, `MappingResults`, and `HeuristicBenchmarkInfo` values wherever available, with Qiskit-derived depth collected separately.
