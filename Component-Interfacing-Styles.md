# Component Styles

## Modules

Implementing a component as a Module Class. Similar to standard HDL concepts.

### Declaration 

```python
class NewComponent(Module):
  def __init__(self, param1, param2, **kwargs):
    # Pass all parameters that are declared for this component to `Module`
    super().__init__(**kwargs)

    # Define the IO
    self.Io += Input(...)
    ...

    # Implement the logic
    ...
```

### Instantiation

```python
class TopLevel(Module):
  def __init__(self, **kwargs):
     ...
     # Specialize by creating an object, instantiate with instance()

     new_inst = NewComponent(10,20).instance(io={...})

```

## Functional

Implement a component as a Signal Generator. Similar to a hardware Macro.

```python
# Single Output Component
def encoder(data_in: Signal, param1="onehot") -> Signal :
  ...
  return encoded_data

# Multi Output Component
def full_adder(a, b) -> tuple[Signal, Signal]:
  ...
  return result, carry
```

Instantiation

```python
class TopLevel(Module):
  ...
  # Single output component
  self.io.onehot <<= encoder(self.io.a)

  # Multi Output Component
  sum, carry = full_adder(self.io.a, self.io.b)
  self.io.sum <<= sum
  self.io.carry <<= carry

```

# Comparisons

| Module | Functions |
|--------|-----------|
| Advantage ||
| Concept closer to SV | More intuitive to Python User |
| Higher Flexibility on implementation | Less Verbose Code |
| Easier inspection with `.io` and `.elaborate`| |
| Disadvantage ||
| Very verbose code | Nested Design can be clumsy |
| | Cannot elaborate directly for inspection |
| | Passing Output with Arguments can be risky |


# When to use?

- Function Style
  - Component with Single Output
  - Simple design with few variants
  - Strict toward control flow
  - Bus/Interface Generation / Factory Methods

- Module Style
  - Many I/O ports / Dynamic I/O generation
  - Complex Control Flow
    - Complex Pipelines (multistage with feedback, back-pressured)
  - Integrating Components