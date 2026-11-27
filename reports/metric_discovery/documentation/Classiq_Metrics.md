
# Classiq Transpiler – Metric Discovery

## 1. Environment Details

| Property | Value |
|---|---|
| Transpiler | Classiq |
| Initially inspected SDK version | 1.32.0 |
| Updated SDK version | 1.37.0 |
| Python version | 3.11 |
| Conda environment | `transpiler-classiq` |
| Inspection method | Python API introspection and installed source-code inspection |
| Runtime validation | Blocked by HTTP 403 authorization error |

**Important:** API inspection was initially performed using Classiq SDK 1.32.0. SDK 1.32.0 was rejected by the Classiq server as unsupported. The environment was subsequently upgraded to 1.37.0. Synthesis testing with 1.37.0 reached the Classiq API but failed with HTTP 403 (user not authorized).

Therefore, the findings below are based primarily on installed SDK source inspection, not successful runtime synthesis.

## 2. Native Metric APIs

Classiq exposes two metric functions.

### 2.1 Logical Circuit Metrics

**API:**

```python
classiq.get_circuit_metrics(quantum_program)
```

**Function signature:**

```python
get_circuit_metrics(
    quantum_program: QuantumProgram
) -> CircuitMetrics
```

**Purpose:** Returns logical resource estimates for a synthesized quantum program.

The returned `CircuitMetrics` object contains:

- `width`
- `depth`
- `count_ops`

**Implementation:**

```python
def get_circuit_metrics(quantum_program: QuantumProgram) -> CircuitMetrics:
    return async_utils.run(get_circuit_metrics_async(quantum_program))
```

The function delegates metric retrieval to an asynchronous API operation. For parametric programs, depth and operation counts may be returned as symbolic string expressions instead of integers.

### 2.2 Hardware-Transpiled Circuit Metrics

**API:**

```python
classiq.get_transpiled_circuit_metrics(quantum_program)
```

**Function signature:**

```python
get_transpiled_circuit_metrics(
    quantum_program: QuantumProgram
) -> CircuitMetrics
```

**Purpose:** Returns hardware resource estimates for a transpiled quantum program.

**Implementation:**

```python
def get_transpiled_circuit_metrics(quantum_program: QuantumProgram) -> CircuitMetrics:
    tc = quantum_program.__dict__.get("transpiled_circuit")
    if isinstance(tc, TranspiledCircuitData):
        return tc.get_circuit_metrics()
    return async_utils.run(get_transpiled_circuit_metrics_async(quantum_program))
```

The function has two possible paths:

1. If transpiled circuit data is already available as `TranspiledCircuitData`, it retrieves the stored metrics directly.
2. Otherwise, it requests the transpiled metrics through the asynchronous Classiq API.

## 3. CircuitMetrics Data Model

**Source:**

```python
from classiq.interface.ide.visual_model import CircuitMetrics
```

**Inspected model:**

```python
class CircuitMetrics(pydantic.BaseModel):
    width: int
    depth: int | str
    count_ops: dict[str, int | str]

    @property
    def circuit_metrics(self) -> "CircuitMetrics":
        return self
```

| Field | Type | Description |
|---|---|---|
| `width` | `int` | Circuit width |
| `depth` | `int \| str` | Circuit depth; may be symbolic for parametric programs |
| `count_ops` | `dict[str, int \| str]` | Operation counts grouped by operation name |

The `circuit_metrics` property returns the same metrics object. It does not calculate additional metrics.

## 4. TranspiledCircuitData

**Source:**

`classiq/interface/generator/quantum_program.py`

**Inspected structure:**

```python
class TranspiledCircuitData(CircuitCodeInterface):
    width: int = 0
    depth: int
    count_ops: dict[str, int]
    logical_to_physical_input_qubit_map: list[int]
    logical_to_physical_output_qubit_map: list[int]

    def get_circuit_metrics(self) -> CircuitMetrics:
        return CircuitMetrics(
            width=self.width,
            depth=self.depth,
            count_ops=self.count_ops
        )
```

**Important observations:**

- Width, depth and operation counts are stored fields.
- `get_circuit_metrics()` packages the existing fields into a `CircuitMetrics` object.
- It does not independently calculate circuit depth or gate counts.
- The data model also exposes logical-to-physical qubit mapping information.

## 5. Lazy Transpilation Metric Retrieval

Classiq also implements `_LazyTranspiledCircuitProxy`.

The proxy is used when transpiled circuit data is not immediately available.

| Property | Behaviour |
|---|---|
| `outputs` | Fetches exported circuit representation |
| `qasm` | Fetches exported QASM representation |
| `depth` | Fetches transpiled metrics |
| `count_ops` | Fetches transpiled metrics |
| `get_circuit_metrics()` | Retrieves and packages transpiled metrics |
| Repeated metric access | Uses cached results |

The proxy retrieves metrics through:

```python
from classiq.quantum_program import get_transpiled_circuit_metrics
```

Its `get_circuit_metrics()` method constructs the metrics object using:

- Width from `quantum_program.data.width`
- Depth from the retrieved transpiled metrics
- Operation counts from the retrieved transpiled metrics

Therefore, in the lazy-proxy path, width is taken from the quantum program's data rather than independently calculated from the transpiled QASM.

## 6. Metric Availability and Classification

The following classification is based on inspected SDK APIs and source code.

| Metric | Logical Circuit | Hardware-Transpiled Circuit | Classification |
|---|---|---|---|
| Qubit count / width | `width` | `width` | Native API (width; exact semantics not runtime-verified) |
| Classical bit count | Not exposed | Not exposed | Not verified |
| Total operation count | Sum of `count_ops` values | Sum of `count_ops` values | Derived |
| 1-qubit gate count | Derivable from `count_ops` | Derivable from `count_ops` | Derived |
| 2-qubit gate count | Derivable from `count_ops` | Derivable from `count_ops` | Derived |
| Gate count by type | `count_ops` | `count_ops` | Native API |
| Circuit depth | `depth` | `depth` | Native API |
| Measurement count | Requires operation-name verification | Requires operation-name verification | Not verified |
| SWAP count | Requires operation-name verification | Requires operation-name verification | Not verified |
| T-count | Requires operation-name verification | Requires operation-name verification | Not verified |
| T-depth | Not exposed in inspected APIs | Not exposed in inspected APIs | Not verified |
| Clifford count | Requires gate classification | Requires gate classification | Not verified |
| Estimated fidelity | Not exposed in inspected APIs | Not exposed in inspected APIs | Not verified |

**Classification notes:**

- `width` is the native field exposed by Classiq. Its exact relationship to logical qubit count and physical hardware width still requires runtime validation.
- Total operation count can be calculated by summing numeric values in `count_ops`, provided the counts are numeric rather than symbolic.
- Single-qubit and two-qubit gate counts require operation-name classification and reliable gate arity information.
- Measurement and SWAP counts may be derivable if the corresponding operations are represented explicitly in `count_ops`.
- T-count and Clifford count require reliable identification of the relevant gate operations.
- T-depth and estimated fidelity were not found in the inspected metric model or transpiled data structure.
- Classical bit count was not found in the inspected metric APIs.

## 7. Logical Versus Hardware-Transpiled Metrics

Classiq provides separate APIs for two circuit stages.

| Aspect | Logical Stage | Hardware-Transpiled Stage |
|---|---|---|
| API | `get_circuit_metrics()` | `get_transpiled_circuit_metrics()` |
| Width | Native | Native |
| Depth | Native | Native |
| Operation counts | Native | Native |
| Hardware-specific transformations | Not represented as hardware-transpiled metrics | Represented at the transpiled stage |

These stages should be recorded separately in the benchmarking application. They should not be treated as interchangeable measurements.

## 8. Runtime Validation Status

A small two-qubit circuit containing Hadamard and CNOT operations was prepared for testing.

The first synthesis attempt with SDK 1.32.0 failed because the Classiq server rejected that SDK version as unsupported.

The SDK was upgraded to 1.37.0. The subsequent synthesis request reached the Classiq API but returned:

```text
HTTP 403: User is not authorized to perform this action.
```

Consequently:

- Synthesis was not completed.
- Actual logical metric values were not obtained.
- Actual hardware-transpiled metric values were not obtained.
- Operation-name conventions in `count_ops` were not runtime-verified.
- Width semantics were not independently validated.

The source-level API findings are documented, but runtime validation remains pending.

## 9. Conclusion

Classiq provides native logical and hardware-transpiled resource metric APIs.

The directly exposed metric categories are:

1. Circuit width
2. Circuit depth
3. Operation counts by type

Total operation count and gate-arity-specific counts can potentially be derived from the operation-count dictionary, subject to numeric values and reliable operation classification.

Additional metrics such as measurement count, SWAP count, T-count, T-depth, Clifford count, classical bit count and estimated fidelity are not confirmed as directly exposed by the inspected APIs.

**Overall status:** Source-level API discovery completed; runtime validation pending due to Classiq account authorization (HTTP 403).
