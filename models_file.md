# 1. What is `on_delete = models.CASCADE` in Django?

In Django models, when you create a **ForeignKey relationship**, you must tell Django what should happen when the **referenced object is deleted**.

This behavior is controlled by the **`on_delete` argument**.

Example:

```python
from django.db import models

class Author(models.Model):
    name = models.CharField(max_length=100)

class Book(models.Model):
    title = models.CharField(max_length=200)
    author = models.ForeignKey(Author, on_delete=models.CASCADE)
```

Here:

* `Book` depends on `Author`
* Each book belongs to an author

---

### What does `CASCADE` mean?

`CASCADE` means:

> If the **parent object is deleted**, all related child objects will also be deleted automatically.

Example:

Database data:

| Author | Book          |
| ------ | ------------- |
| John   | Django Basics |
| John   | Python Guide  |

If **John is deleted**, then:

| Author | Book            |
| ------ | --------------- |
| John | Django Basics |
| John | Python Guide  |

Both books are **deleted automatically**.

So:

```
Delete Parent → Delete Children
```

---

### Why does Django require `on_delete`?

Because Django must know **how to maintain database integrity**.

Without it, deleting a parent could leave **orphan records**.

Example:

```
Book → author_id = 5
But author 5 no longer exists
```

That would break the database.

---

### Other `on_delete` options

#### 1. `CASCADE`

Delete related objects.

```
Author deleted → all books deleted
```

---

#### 2. `PROTECT`

Prevents deletion if related objects exist.

Example:

```
Cannot delete Author because Books exist
```

Error occurs.

---

#### 3. `SET_NULL`

Sets the foreign key to `NULL`.

Example:

```python
author = models.ForeignKey(Author, on_delete=models.SET_NULL, null=True)
```

If author is deleted:

```
Book.author = NULL
```

Book still exists.

---

#### 4. `SET_DEFAULT`

Sets the field to a default value.

Example:

```python
author = models.ForeignKey(Author, on_delete=models.SET_DEFAULT, default=1)
```

---

#### 5. `DO_NOTHING`

Django does nothing.

But this can cause **database errors**, so it’s rarely used.

---

### Real-world example

Think of **YouTube**.

Channel → Videos

If channel is deleted:

* Videos may also be deleted (`CASCADE`)
* Or remain but show "Unknown Channel" (`SET_NULL`)

---

# 2. Django Fields (Broad Understanding)

Fields define **what kind of data a model can store**.

Example:

```python
class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()
    email = models.EmailField()
```

Here each attribute is a **field**.

Django converts these fields into **database columns**.

---

# Common Django Fields

### 1. `CharField`

Stores short text.

Example:

```python
name = models.CharField(max_length=100)
```

Used for:

* names
* titles
* usernames

`max_length` is required.

---

### 2. `TextField`

Stores **long text**.

Example:

```python
description = models.TextField()
```

Used for:

* blog posts
* comments
* descriptions

---

### 3. `IntegerField`

Stores integers.

```python
age = models.IntegerField()
```

---

### 4. `FloatField`

Stores decimal numbers.

```python
price = models.FloatField()
```

---

### 5. `BooleanField`

Stores True or False.

```python
is_active = models.BooleanField(default=True)
```

---

### 6. `DateField`

Stores date.

```python
date_of_birth = models.DateField()
```

---

### 7. `DateTimeField`

Stores date + time.

```python
created_at = models.DateTimeField(auto_now_add=True)
```

`auto_now_add=True` → automatically set when created.

---

### 8. `EmailField`

Validates email automatically.

```python
email = models.EmailField()
```

---

### 9. `FileField`

Stores uploaded files.

```python
file = models.FileField(upload_to='uploads/')
```

---

### 10. `ImageField`

Stores images.

```python
image = models.ImageField(upload_to='images/')
```

---

### 11. `ForeignKey`

Creates relationship between models.

```python
author = models.ForeignKey(Author, on_delete=models.CASCADE)
```

---

### 12. `ManyToManyField`

Used when **many objects relate to many objects**.

Example:

Students ↔ Courses

```python
courses = models.ManyToManyField(Course)
```

---

# Validators in Django

Validators ensure **data entered is valid**.

Example:

```
Age cannot be negative
Email must be valid
Password must be strong
```

---

### Example Validator

```python
from django.core.validators import MinValueValidator

age = models.IntegerField(validators=[MinValueValidator(18)])
```

Meaning:

```
age must be >= 18
```

---

### Common Validators

#### 1. `MinValueValidator`

Minimum value allowed.

```python
price = models.IntegerField(validators=[MinValueValidator(1)])
```

---

#### 2. `MaxValueValidator`

Maximum value allowed.

```python
rating = models.IntegerField(validators=[MaxValueValidator(5)])
```

---

#### 3. `EmailValidator`

Validates email format.

---

#### 4. `RegexValidator`

Validates using regular expressions.

Example phone number validation.

```python
from django.core.validators import RegexValidator

phone = models.CharField(
    max_length=10,
    validators=[RegexValidator(r'^\d{10}$')]
)
```

---

### Why Validators are important

They prevent **invalid data entering the database**.

Example:

Without validator:

```
age = -200
```

With validator:

```
ValidationError
```

---

# 3. Difference Between Python Module and Python Class

This is a **pure Python concept**, not Django-specific.

---

# Python Module

A **module is a Python file containing code**.

Example file:

```
math_utils.py
```

Inside:

```python
def add(a, b):
    return a + b

def multiply(a, b):
    return a * b
```

This file is a **module**.

You import it like this:

```python
import math_utils

math_utils.add(2,3)
```

So:

```
Module = Python file
```

---

# Python Class

A **class is a blueprint for creating objects**.

Example:

```python
class Car:
    def __init__(self, name):
        self.name = name

    def drive(self):
        print(self.name, "is driving")
```

Using the class:

```python
c = Car("BMW")
c.drive()
```

Output:

```
BMW is driving
```

---

# Simple Difference

| Module                                 | Class                          |
| -------------------------------------- | ------------------------------ |
| Python file                            | Blueprint for objects          |
| Contains functions, classes, variables | Defines attributes and methods |
| Imported using `import`                | Instantiated using objects     |
| Example: `math.py`                     | Example: `class Car`           |

---

### Example together

File:

```
vehicles.py   ← module
```

Inside:

```python
class Car:
    pass

class Bike:
    pass
```

Here:

```
vehicles.py = module
Car = class
Bike = class
```

---

# Quick Summary

### `on_delete=CASCADE`

```
Delete parent → delete related child objects
```

---

### Fields

Fields define **database columns**.

Examples:

```
CharField
IntegerField
BooleanField
EmailField
DateTimeField
ForeignKey
ManyToManyField
```

---

### Validators

Used to **validate data before saving**.

Examples:

```
MinValueValidator
MaxValueValidator
EmailValidator
RegexValidator
```

---

### Module vs Class

```
Module → Python file
Class → Blueprint for objects
```

---


