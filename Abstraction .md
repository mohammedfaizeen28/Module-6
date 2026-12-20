# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

class Rectangle(Shape):
    length = 10
    breadth = 5

    def calculate_area(self):
        return self.length * self.breadth

class Circle(Shape):
    radius = 7

    def calculate_area(self):
        return round(3.14159 * self.radius * self.radius, 2)

rec = Rectangle()
cir = Circle()
print("Area of the rectangle:", rec.calculate_area())
print("Area of the circle:", cir.calculate_area())
```

## Output

![Output](images/abstraction.png)

## Result

Thus, the Python program demonstrating abstraction using an abstract class Shape and its subclasses Rectangle and Circle was written and executed successfully.
