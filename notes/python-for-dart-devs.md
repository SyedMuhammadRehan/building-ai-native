# Python for Dart Developers — P0 Warmup

> **Phase:** P0 · Python Warmup (the starting line)
> **Date:** 2026-06-24
> **Audience:** A Flutter/Dart dev (4 yrs) learning Python's *syntax*, not programming itself.
> **Mental model to hold above everything:** Python is **dynamically typed with optional, unenforced type hints**. Dart is **statically typed and sound-ish**. That one sentence is the source of ~80% of your future confusion.

---

## Contents

1. [Variables, types, type hints](#1-variables-types-type-hints)
2. [Functions and lambdas](#2-functions-and-lambdas)
3. [Lists, dicts, sets](#3-lists-dicts-sets)
4. [Classes and inheritance](#4-classes-and-inheritance)
5. [Async / await](#5-async--await)
6. [List comprehensions](#6-list-comprehensions-the-killer-feature)
7. [The syntax traps that will trip you](#7-the-traps-that-will-trip-you)
8. [Check your understanding](#check-your-understanding)
9. [Next steps](#next-steps)

---

## 1. Variables, types, type hints

```dart
// Dart
final String name = 'Rehan';
var age = 30;            // inferred int
int? maybe = null;       // nullable
const pi = 3.14;         // compile-time const
```

```python
# Python
name: str = "Rehan"      # the ": str" is a HINT, not a constraint
age = 30                 # no var/final/let — just a name binding
maybe: int | None = None # 3.10+ union syntax; None is Python's null
PI = 3.14                # no const keyword. UPPER_CASE = "please don't reassign"
```

**The difference that matters:** Dart's type annotations are checked by the compiler. Python's are *ignored at runtime* — they exist for `mypy`/`pyright` and your editor only. This runs without error:

```python
def double(x: int) -> int:
    return x * 2

double("hi")   # returns "hihi" — Python does NOT stop you
```

In Dart that's a compile error. In Python it's a Tuesday. You **must** run a type checker (`pyright` or `mypy`) in CI or the hints are decorative. They're closer to Dart's `// ignore:` comments than to real types: advisory.

- No `final`/`const` for variables. "Constant" is a naming convention (`UPPER_SNAKE_CASE`), not a language feature.
- Immutability in Python lives in the *type* (tuple, frozenset, str), never in the binding.

---

## 2. Functions and lambdas

```dart
// Dart
int add(int a, int b) => a + b;
void greet(String name, {int age = 0, required String city}) {}
final square = (int x) => x * x;
final block = (int x) { final y = x + 1; return y; };  // multi-statement closure
```

```python
# Python
def add(a: int, b: int) -> int:
    return a + b

# named args ≈ Dart named params, but ANY param can be passed by name:
def greet(name: str, age: int = 0, *, city: str) -> None: ...
#                                   ^ everything after * is keyword-only (≈ Dart's {})

square = lambda x: x * x        # SINGLE EXPRESSION ONLY
```

**The difference that bites:** Python lambdas are crippled — one expression, no statements, no blocks. There is no multi-line lambda. The moment you need a statement (a loop, an assignment, an `if` block), promote it to a named `def`. Coming from Dart's full anonymous closures `(x) { ...statements... }`, this is a downgrade. Live with it.

- `*args` → variadic positional, arrives as a **tuple**.
- `**kwargs` → variadic keyword, arrives as a **dict**.
- No clean Dart equivalent; you'll see both everywhere in FastAPI and library code.

---

## 3. Lists, dicts, sets

```dart
// Dart
final nums = [1, 2, 3];
final map = {'a': 1, 'b': 2};
final set = {1, 2, 3};
final last = nums[nums.length - 1];
final missing = map['x'];      // returns null, no throw
```

```python
# Python
nums = [1, 2, 3]
m = {"a": 1, "b": 2}
s = {1, 2, 3}
last = nums[-1]                # negative indexing — Dart has nothing like this
chunk = nums[1:3]              # slicing → [2, 3]. Dart has no slice syntax.
rev = nums[::-1]               # reversed copy. Painfully elegant.

m["x"]                         # KeyError EXCEPTION — does NOT return null
m.get("x")                     # None — this is your null-safe access
m.get("x", 0)                  # None-replacement with a default
```

**Three things that will trip you:**

- `m["x"]` on a missing key **throws** `KeyError`. In Dart, `map['x']` quietly returns `null`. So `.get()` is your `?.` reflex — train it now.
- Empty set is `set()`, **not** `{}`. `{}` is an empty *dict*. Genuine footgun.
- Negative indexing and slicing (`nums[-1]`, `nums[1:3]`, `nums[::-1]`) are the biggest quality-of-life win over Dart. Use them.

---

## 4. Classes and inheritance

```dart
// Dart
class User {
  final String name;
  int age;
  User(this.name, {this.age = 0});
  void birthday() => age++;
}
class Admin extends User {
  Admin(String name) : super(name);
}
```

```python
# Python — verbose version
class User:
    def __init__(self, name: str, age: int = 0) -> None:
        self.name = name          # NO field declarations. Attributes are born in __init__.
        self.age = age

    def birthday(self) -> None:   # 'self' is EXPLICIT, always the first param
        self.age += 1

class Admin(User):                # inheritance: parens, not 'extends'
    def __init__(self, name: str) -> None:
        super().__init__(name)
```

**The differences:**

- **`self` is explicit.** Every method's first parameter is `self`. There is no implicit `this`. `__init__` is the constructor; there's no `new` keyword — you just call `User("Rehan")`.
- **No field declarations.** Attributes spring into existence when you assign `self.x = ...`. No class-body list of fields like Dart. Feels loose coming from Dart. It is.

**The fix you'll actually use — `@dataclass`:**

```python
from dataclasses import dataclass

@dataclass
class User:
    name: str
    age: int = 0

    def birthday(self) -> None:
        self.age += 1
```

Maps almost 1:1 to a Dart data class — auto-generates `__init__`, `__repr__`, `__eq__`. **This is your default reach.**

And note: **Pydantic models** (which you'll live in for FastAPI) are this idea *plus runtime validation* — they're the one place Python actually enforces your types. "Pydantic models are like Dart's typed classes with runtime validation built in." Hold that for Week 1.

No interfaces. Python uses duck typing, or `Protocol`/ABCs when you want structure. Don't look for `implements`.

---

## 5. Async / await

```dart
// Dart
Future<int> fetch() async {
  await Future.delayed(Duration(seconds: 1));
  return 42;
}
void main() async {
  final results = await Future.wait([fetch(), fetch()]);
}
```

```python
# Python
import asyncio

async def fetch() -> int:
    await asyncio.sleep(1)
    return 42

async def main() -> None:
    results = await asyncio.gather(fetch(), fetch())   # ≈ Future.wait

asyncio.run(main())   # you need an explicit event loop entry point
```

**The deep difference (senior-level — internalize it):**

- **Dart Futures are eager (hot).** Calling an `async` function runs its body synchronously up to the first `await`, and the Future is already in flight. Calling it *is* starting it.
- **Python coroutines are lazy (cold).** Calling `async def fetch()` runs *nothing*. It returns a coroutine object that sits inert until you `await` it or schedule it as a task.

```python
fetch()                        # does NOTHING. Returns a coroutine, runs zero code.
await fetch()                  # NOW it runs.
asyncio.create_task(fetch())   # schedules it to run concurrently
```

A Dart dev's instinct — "call it, then await later for concurrency" — produces code that never runs in Python (and a "coroutine was never awaited" warning). To run things concurrently you must explicitly `gather()` or `create_task()`.

Also: Python is single-threaded with a GIL. `asyncio` gives you concurrency for **I/O** (network, disk), not parallelism for CPU. For your stack — Claude API calls, DB queries — that's exactly what you want.

---

## 6. List comprehensions (the killer feature)

You have a partial analog — Dart's collection-`for`/`if` — so this clicks fast.

```dart
// Dart
final doubled = nums.map((x) => x * 2).toList();
final evens = [for (var x in nums) if (x.isEven) x];
```

```python
# Python
doubled = [x * 2 for x in nums]
evens = [x for x in nums if x % 2 == 0]

# dict comprehension — no Dart equivalent this clean:
squares = {x: x * x for x in nums}

# set comprehension:
unique = {x % 3 for x in nums}

# nested (read left-to-right as nested for loops):
pairs = [(i, j) for i in range(3) for j in range(3) if i != j]
```

Reading order: `[EXPRESSION for VAR in ITERABLE if CONDITION]`. The expression comes *first*, which reads backwards until it clicks.

- Idiomatic Python uses comprehensions where a Dart dev reaches for `.map().where().toList()`.
- Writing a manual `for` loop that `.append()`s to a list is the **junior tell**. Use a comprehension.
- **Rule:** if it needs `if/else` branching or grows past one line of logic, use a real loop. Comprehensions are for *transform/filter*, not for cramming logic.

---

## 7. The traps that will trip you

**Syntax-level, day-one:**

1. **Indentation IS the syntax.** No braces. A colon `:` opens a block, indentation defines it. Mix tabs and spaces and your code won't run.
   ```python
   if x > 0:
       do_thing()      # 4 spaces. consistently. forever.
   ```

2. **`None`, `True`, `False` are capitalized.** Operators are words: `and`, `or`, `not` — not `&&`, `||`, `!`. `null`/`true`/`&&` are all syntax errors.

3. **f-strings vs Dart interpolation.** `f"Hello {name}, you are {age + 1}"`. **You need the `f` prefix** — `"Hello {name}"` without it prints the literal braces. Dart's `"$name"` always interpolates; Python makes you opt in per-string.

4. **Truthiness of collections.** Empty collections, `0`, `""`, and `None` are all *falsy*:
   ```python
   items = []
   if items:        # means "if items is NON-EMPTY"
       ...
   if not items:    # idiomatic "is empty / is None"
   ```
   In Dart `if (items)` is a type error. In Python `if items:` *is* the idiom. It bundles "empty" and "None" together, which can hide bugs.

5. **Comparison: `==` vs `is`.** `==` compares value (like Dart's `==`). `is` compares identity (like Dart's `identical()`). **Use `is` only for `None`/`True`/`False`** — `if x is None:`. Using `is` on numbers/strings sometimes works (interning) and sometimes silently doesn't. That intermittent correctness is the trap.

**Two deeper traps (not syntax, but each costs an hour):**

6. **Mutable default arguments** — the most infamous Python footgun:
   ```python
   def add_item(item, basket=[]):     # WRONG
       basket.append(item)
       return basket

   add_item("a")   # ['a']
   add_item("b")   # ['a', 'b']  ← same list, shared across ALL calls
   ```
   The default `[]` is created **once**, at function-definition time, and reused. Fix:
   ```python
   def add_item(item, basket: list | None = None):   # CORRECT
       if basket is None:
           basket = []
       basket.append(item)
       return basket
   ```
   Dart's default values must be const, so you never hit this. Python lets you shoot yourself.

7. **Type hints don't run (again, because it matters).** `pyright`/`mypy` are not optional in a serious codebase. Without them, `: int` is a lie the runtime ignores. Set this up Week 1.

---

## Check your understanding

> You write `result = my_async_func()` (no `await`) expecting it to start running in the background so you can `await result` later, the way you would in Dart. **What actually happens in Python, and what's the correct way to get that "fire it now, await later" behavior?**

(Answer in chat — a shallow answer gets pushed on.)

---

## Next steps

- **P0-2:** 10 micro-exercises — *you* write the code, I review. (This is where the "type it yourself, don't let Claude do it all" rule kicks in.)
- **Prereq:** Python actually installed (P0 task #1) before exercises.
- **Week 1 (P1):** First FastAPI service calling Claude. The `@dataclass` → Pydantic bridge from §4 becomes load-bearing there.
