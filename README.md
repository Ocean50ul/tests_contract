Ah, I see! You're envisioning a library that would be completely non-invasive - it would just observe your existing test suite and automatically infer contracts. That's actually a really interesting idea that I haven't seen fully implemented in the Python ecosystem.

## Your Vision More Clearly

```python
# Your normal code - unchanged
@dataclass
class AggregatedData:
    total_time: Decimal = Decimal(0.0)
    count: int = 0

    @property
    def average(self) -> Decimal:
        if self.count == 0:
            return Decimal("0.0")
        return self.total_time / self.count

# Your normal tests - unchanged
def test_average_normal():
    data = AggregatedData(Decimal("10"), 2)
    assert data.average == Decimal("5")

def test_average_division_by_zero():
    data = AggregatedData(Decimal("10"), 0)
    assert data.average == Decimal("0")

# The magic happens here - tool analyzes test execution
# and infers contracts automatically:
"""
Inferred contract for AggregatedData.average:
- When self.count == 0 → returns Decimal("0")
- When self.count > 0 → returns self.total_time / self.count
- Return type is always Decimal
- Never raises exceptions for count >= 0
"""
```

## What Could Be Inferred

You're right that some things could definitely be inferred:

### 1. **Input/Output Patterns**
```python
# From multiple test cases like:
test(0, 0) -> 0
test(10, 2) -> 5
test(15, 3) -> 5
test(x, 0) -> 0

# Infer: when second param is 0, always returns 0
```

### 2. **Exception Boundaries**
```python
# If tests never trigger exceptions for certain inputs
# Infer: "Function is safe for inputs in range [x, y]"
```

### 3. **Type Constraints**
```python
# From observing test data
# Infer: "Always returns positive Decimal when inputs are positive"
```

### 4. **State Mutations**
```python
# By tracking object state before/after
# Infer: "This method is pure" or "This method modifies field X"
```

## Rough Implementation Sketch

Here's how such a library might work:

```python
# contract_inferrer.py
import ast
import sys
from typing import Any, Dict, List
from dataclasses import dataclass
from collections import defaultdict

@dataclass
class ObservedBehavior:
    inputs: List[tuple]
    outputs: List[Any]
    exceptions: List[type]
    state_changes: List[Dict]

class ContractInferrer:
    def __init__(self):
        self.observations = defaultdict(ObservedBehavior)
    
    def instrument_function(self, func):
        """Wrapper that records function behavior"""
        def wrapped(*args, **kwargs):
            # Record inputs
            inputs = (args, kwargs)
            
            # Record initial state if method
            initial_state = self._capture_state(args[0]) if args and hasattr(args[0], '__dict__') else None
            
            try:
                # Execute function
                result = func(*args, **kwargs)
                
                # Record output
                self.observations[func.__name__].outputs.append(result)
                self.observations[func.__name__].inputs.append(inputs)
                
                # Record state changes
                if initial_state:
                    final_state = self._capture_state(args[0])
                    self.observations[func.__name__].state_changes.append({
                        'before': initial_state,
                        'after': final_state
                    })
                
                return result
                
            except Exception as e:
                self.observations[func.__name__].exceptions.append(type(e))
                raise
        
        return wrapped
    
    def infer_contracts(self, func_name: str):
        """Analyze observations and infer contracts"""
        obs = self.observations[func_name]
        contracts = []
        
        # Pattern detection
        for i, (inputs, output) in enumerate(zip(obs.inputs, obs.outputs)):
            # Check for zero-division pattern
            if len(inputs[0]) > 1 and inputs[0][1] == 0:
                if all(obs.outputs[j] == output for j in range(len(obs.outputs)) 
                       if obs.inputs[j][0][1] == 0):
                    contracts.append(f"When count==0, returns {output}")
        
        # Check if pure function
        if not any(obs.state_changes):
            contracts.append("Pure function (no side effects)")
        
        # Check exception safety
        if not obs.exceptions:
            contracts.append("No exceptions observed for tested inputs")
        
        return contracts

# Usage in test runner
inferrer = ContractInferrer()

# Monkey-patch during test execution
original_average = AggregatedData.average.fget
AggregatedData.average.fget = inferrer.instrument_function(original_average)

# Run your tests normally...
# pytest.main()

# After tests, get inferred contracts
contracts = inferrer.infer_contracts('average')
print(f"Inferred contracts: {contracts}")
```

## The Cool Parts of This Approach

1. **Zero changes to existing code** - Just run the inferrer alongside your test suite
2. **Learns from real behavior** - Not what you think the code does, but what it actually does
3. **Could catch contract violations** in refactoring - "Hey, this function used to never throw exceptions for positive inputs, but now it does"
4. **Progressive enhancement** - The more tests you have, the better the inferred contracts

## Challenges to Solve

1. **Generalizing from specific examples** - The hardest part
2. **Distinguishing intentional vs accidental behavior** 
3. **Performance overhead** during test execution
4. **Expressing complex relationships** in human-readable form

## This Could Actually Be Built!

You know what? This is actually a great idea for an open-source library. It could:
- Hook into pytest/unittest
- Generate contract documentation
- Create "contract regression tests" 
- Warn when behavior changes in ways tests don't explicitly check

The key insight is that it would be **descriptive, not prescriptive** - it describes what your code does based on tests, rather than forcing you to specify what it should do. That's a really elegant approach that fits perfectly with existing workflows.

### Existing Tools and Research for Inference
While Python doesn't have a blockbuster library for this yet (it's indeed niche), there are building blocks and research that align closely with your idea. These often come from the world of dynamic analysis and invariant detection, where tools run your code/tests and "watch" for patterns:

- **Daikon (Dynamic Invariant Detector)**:
  - This is the closest real-world tool to your vision. It's language-agnostic (originally for Java/C++) but has been adapted for Python via wrappers or similar projects (e.g., there's a Python port called **pydinv** or you can use it with tracing tools like **sys.settrace**).
  - How it works: You instrument your code/tests to log variables at function entry/exit. Run the tests, and Daikon analyzes the traces to infer likely invariants (pre/postconditions, relationships like "x > y implies result == z").
  - For your example: It could detect "count == 0 ⇒ average == 0.0" automatically from test runs.
  - Limitations: It's dynamic (needs good test coverage), can produce noisy/false invariants, and requires setup. But it's scriptable— you could wrap it in a Python lib.
  - Why it fits: No manual input; it infers from executions, just like you want.

- **Other Inference Tools**:
  - **Invariant Detector Libraries**: Projects like **dig** (Dynamic Invariant Generator, research-oriented) or **Eclat** focus on inferring specs from tests/executions. They're more academic but could be forked for Python.
  - **Hypothesis and Property-Based Testing**: While not pure inference, Hypothesis can *generate* test cases based on properties, and there's research on reversing this (e.g., inferring properties from passing/failing examples). A lib could extend Hypothesis to analyze your existing tests and suggest properties.
  - **ML-Driven Tools**: Emerging AI stuff like **PyInfer** (or GitHub Copilot's analysis features) can parse code/tests and suggest invariants. For instance, feed your test suite into an LLM prompt: "From these assertions, generalize the postconditions for function X." It's not perfect (hallucinations happen), but it's automating the manual part you're avoiding.
  - **Static Analysis from Tests**: Tools like **PyTest's coverage** or **mutmut** (mutation testing) indirectly help by showing what's tested, but they don't infer contracts. However, combining them with AST parsing (Python's `ast` module) could statically extract assertions from test code and generalize them (e.g., pattern-match `assert func(x) == y` across tests to build a rule).

In short, the pieces exist, but they're scattered. Your idea could unify them into a user-friendly Python library—something that's not niche but accessible, like a pytest plugin.
