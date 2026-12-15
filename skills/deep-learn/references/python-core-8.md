# Python Core 8: Zero-Gap Mastery Curriculum (Ch. 3-5)

Tutor-facing reference. Teach **one mechanic at a time**, turn by turn. Never paste a whole
section at the learner. Reveal each part only when its stage is reached (see `SKILL.md`).
The **Expected output / Strong answer / Reference solution** lines are for the tutor only: do not
show them before the learner has predicted, attempted or answered.

Each mechanic has the same seven parts:

1. Mental Model & Memory Picture
2. DSA & AI Engineering Payoff
3. PRIMM Drill (Predict, Run, Investigate, Modify, Make)
4. Parsons Problem (fallback when stuck on Make)
5. Bug-Hunt Trap
6. Feynman Check Prompt
7. Spaced-Recall Card

| # | Chapter | Mechanic |
|---|---------|----------|
| 1 | Ch. 3 | Indexing and slicing |
| 2 | Ch. 3 | f-strings, `len()`, `list.append()` |
| 3 | Ch. 4 | Control flow and loops (`if`, `for`, `range`, `enumerate`) |
| 4 | Ch. 4 | Functions and default arguments (mutable default bug) |
| 5 | Ch. 5 | List comprehensions |
| 6 | Ch. 5 | Tuples and unpacking |
| 7 | Ch. 5 | Sets |
| 8 | Ch. 5 | Dicts |

---

## 1. Ch. 3: Indexing and Slicing (`s[0]`, `s[-1]`, `s[1:4]`, `s[::-1]`)

### Mental Model & Memory Picture

An index is an **offset from the start**, not a "position number". The first item is 0 steps from
the start. A negative index counts **back from the end** (`-1` is `len(s) - 1`).

```
s = "python"

 item:      p    y    t    h    o    n
 index:     0    1    2    3    4    5      (offset from start)
 negative: -6   -5   -4   -3   -2   -1      (offset from end)
 cut-points:0    1    2    3    4    5    6   <- slices cut BETWEEN items

 s[1:4]  -> cuts 1..4  -> "yth"    (start included, stop excluded: half-open [1, 4))
 s[:3]   -> cuts 0..3  -> "pyt"
 s[-3:]  -> cuts 3..6  -> "hon"
 s[::-1] -> step -1, whole thing  -> "nohtyp"
```

Rules to make explicit:

- Slice form is `s[start:stop:step]`, half-open `[start, stop)`. `stop - start` is the length
  (for step 1). `s[:k] + s[k:] == s` for any `k`.
- **Indexing raises `IndexError` when out of range; slicing never does.** Slice bounds are clamped.
  `"abc"[10:20]` is `""`.
- Strings and tuples are **immutable**; lists are **mutable**. `s[0] = "P"` on a str is a `TypeError`.
- A slice **builds a new object** (a shallow copy, O(k) time/space). `a[:]` is the idiom for a shallow
  list copy: new outer list, same inner objects.
- `step` negative walks right to left; omitted `start`/`stop` default to the ends in that direction.

### DSA & AI Engineering Payoff

- Two pointers: `lo, hi = 0, len(xs) - 1`, indexing `xs[lo]`, `xs[hi]`, or `xs[-1]` for the tail.
- Palindrome / reverse: `s == s[::-1]`.
- Sliding windows: `xs[i:i + k]` (watch cost: each slice is O(k)).
- Batching and chunking token lists: `tokens[i:i + size]` for context windows; `ids[-max_len:]` to keep
  the most recent tokens (with a trap, see Bug-Hunt).

### PRIMM Drill

**Predict** (learner states exact output of every value before running):

```python
s = "python"
print(s[1:4], s[-1], s[::-1], s[10:20] == "")
xs = [1, 2, 3, 4, 5]
ys = xs[:]
ys[0] = 99
print(xs, ys, xs[-2:], xs[::2])
```

Expected output:

```
yth n nohtyp True
[1, 2, 3, 4, 5] [99, 2, 3, 4, 5] [4, 5] [1, 3, 5]
```

Expected trap: learners say `s[1:4]` is `"ytho"` (treating stop as inclusive), or expect `s[10:20]`
to raise.

**Run:** execute, then circle the delta between prediction and reality.

**Investigate** (1-2 at a time):

- What does `s[10]` do, and why does `s[10:20]` behave differently? (Index must name one real item;
  a slice is a range request that is clamped.)
- Why is `len(s[1:4])` always `4 - 1`? (Half-open: stop minus start.)
- After `ys = xs[:]`, are `xs` and `ys` the same object? What if `xs` held inner lists?
  (New outer list, shared inner objects.)

**Modify:** change the slice to return `"hon"` using a **negative** index; then return every other
character of `s`; then make it reverse only the last three characters.

**Make (blank slate):** write `is_palindrome(s)` and `chunks(xs, size)` returning a list of consecutive
slices, the last possibly shorter. Test: `chunks([1,2,3,4,5], 2) == [[1,2],[3,4],[5]]`.

Reference solution:

```python
def is_palindrome(s):
    return s == s[::-1]

def chunks(xs, size):
    return [xs[i:i + size] for i in range(0, len(xs), size)]

assert is_palindrome("level") and not is_palindrome("python")
assert chunks([1, 2, 3, 4, 5], 2) == [[1, 2], [3, 4], [5]]
```

### Parsons Problem (scrambled; learner orders and indents)

Goal: `is_palindrome` ignoring case.

```
    return cleaned == cleaned[::-1]
def is_palindrome(s):
    cleaned = s.lower()
```

Correct order: `def` line, then `cleaned = s.lower()` (indented), then the `return` (indented).

### Bug-Hunt Trap

```python
# BROKEN: meant "the last k items". Fails for k = 0.
def last_k(xs, k):
    return xs[-k:]

print(last_k([1, 2, 3], 2))   # [2, 3]  (looks fine)
print(last_k([1, 2, 3], 0))   # [1, 2, 3]  (expected [])
```

Misconception targeted: `-0 == 0`, so `xs[-0:]` is `xs[0:]`, the whole list. A negative `k` flips `-k`
positive, so `xs[-k:]` slices from the front instead of returning `[]`. (When `k > len(xs)`, slice bounds
are clamped to 0, so `xs[-k:]` returns the whole list, which happens to be correct.) The strong fix handles
`k == 0`, `k > len(xs)` (clamped to 0) and `k < 0` (start past the end gives `[]`):

```python
def last_k(xs, k):
    return xs[max(len(xs) - k, 0):]

assert last_k([1, 2, 3], 2) == [2, 3]
assert last_k([1, 2, 3], 0) == []
assert last_k([1, 2, 3], 5) == [1, 2, 3]
```

Ask the learner to read the output first, name which line is wrong, and trace the slice bounds
before they are allowed to fix it.

### Feynman Check Prompt

"Explain to a friend who has never coded why `word[1:4]` gives three letters and why `word[::-1]`
reverses it, without using the words 'index' or 'slice'."

A strong answer includes: counting starts at 0 (distance from the start); the stop position is
excluded (a gap between letters, "cut before this letter"); a negative step walks backwards; the result
is a **new** string, the original is unchanged.

### Spaced-Recall Card

- **Front:** `xs = [10, 20, 30, 40, 50]`. Give `xs[1:4]`, `xs[-2:]`, `xs[::-1]`, `xs[9:]`, and say which
  of those lines could ever raise.
- **Back:** `[20, 30, 40]`, `[40, 50]`, `[50, 40, 30, 20, 10]`, `[]`; none raise (only plain indexing like
  `xs[9]` raises `IndexError`). Half-open `[start, stop)`; slices copy.

---

## 2. Ch. 3: f-strings (`f"{x}"`), `len()`, `list.append()`

### Mental Model & Memory Picture

**f-strings:** everything inside `{}` is a real Python **expression**, evaluated at the moment the
f-string runs, then formatted by the optional spec after `:`.

```
f"{expr!r:spec}"
    |    |   +-- format spec, e.g. .2f  ,  >8  ,  05d  ,  ,  ,  .1%
    |    +------ conversion: !r (repr)  !s (str)
    +----------- any expression: x, a+b, d["k"], fn(x), x if c else y

f"{x=}"  -> "x=<repr of x>"   (self-documenting, Python 3.8+; great for debugging)
```

**`len(x)`** reads a stored size field on built-in containers (list, str, tuple, dict, set): **O(1)**, it
does not count anything.

**`list.append(x)`** mutates the list **in place**, amortized O(1) (the list over-allocates, so the
occasional resize is spread out), and **returns `None`**.

```
xs ----> [ 1 | 2 ]        xs.append(3)
xs ----> [ 1 | 2 | 3 ]    same list object, same name, returns None

xs = xs.append(3)   # rebinds xs to None. The list is now unreachable.
```

`append(x)` adds **one** item (even if `x` is a list); `extend(it)` adds each item of an iterable.
`xs.append([4, 5])` makes a nested list; `xs.extend([4, 5])` adds two items.

### DSA & AI Engineering Payoff

- Stack: `stack.append(x)` to push, `stack.pop()` to pop the last item (both amortized O(1)).
- Accumulating results in a loop: `out.append(...)` then `return out`.
- Structured prompt templates and logs: `f"Q: {question}\nA:"`, `f"epoch {e:03d} loss={loss:.4f}"`,
  `f"{acc:.1%}"`, and `f"{n_tokens=}"` while debugging.
- Guarding on size: `if len(batch) == batch_size:` (O(1), safe in a hot loop).

### PRIMM Drill

**Predict:**

```python
xs = [1, 2]
ys = xs.append(3)
xs.append([4, 5])
xs.extend([6, 7])
print(xs, ys, len(xs))
name, score = "ada", 0.91234
print(f"{name!r} {score:.2f} {score:.1%} {len(xs) * 2} {7:03d} {1234567:,}")
```

Expected output:

```
[1, 2, 3, [4, 5], 6, 7] None 6
'ada' 0.91 91.2% 12 007 1,234,567
```

Expected trap: learners predict `ys` is `[1, 2, 3]`, think `len(xs)` is 7 (counting the inner list's
items), or think `{score:.2f}` rounds `score` itself (it only formats; `score` is unchanged).

**Run**, then compare.

**Investigate:**

- Why is `ys` `None`? Which object did `append` change? (The list `xs`; the return value is separate.)
- Why is `len(xs)` 6 and not 7? (`append` of a list adds one item that happens to be a list.)
- Does `f"{x}"` take a snapshot of `x` when the f-string is created, or when it runs? (When the
  f-string expression runs, each time.)

**Modify:** change `.2f` to show 3 decimals; make `{name!r}` print without quotes; print
`score` as a right-aligned width-10 field (`{score:>10.2f}`).

**Make:** write `log_line(epoch, loss, acc)` returning a string like `epoch 003 | loss 0.1235 | acc 91.2%`,
then `collect_evens(nums)` using a loop and `append`.

Reference solution:

```python
def log_line(epoch, loss, acc):
    return f"epoch {epoch:03d} | loss {loss:.4f} | acc {acc:.1%}"

def collect_evens(nums):
    out = []
    for n in nums:
        if n % 2 == 0:
            out.append(n)
    return out

assert log_line(3, 0.123456, 0.9123) == "epoch 003 | loss 0.1235 | acc 91.2%"
assert collect_evens([1, 2, 3, 4]) == [2, 4]
```

### Parsons Problem

Goal: push items onto a stack, then pop them all (result must be reversed order).

```
    return out
    stack = []
        out.append(stack.pop())
for x in items:
    out = []
    while stack:
        stack.append(x)
def reverse_via_stack(items):
```

(Indentation shown is deliberately scrambled too: the learner orders **and** indents.)

Correct order:

```python
def reverse_via_stack(items):
    stack = []
    for x in items:
        stack.append(x)
    out = []
    while stack:
        out.append(stack.pop())
    return out

assert reverse_via_stack([1, 2, 3]) == [3, 2, 1]
```

### Bug-Hunt Trap

```python
# BROKEN: crashes on the second iteration
def doubled(items):
    out = []
    for it in items:
        out = out.append(it * 2)
    return out

print(doubled([1, 2, 3]))
```

What happens: after the first loop `out` is `None`; the second `out.append` raises
`AttributeError: 'NoneType' object has no attribute 'append'`. Misconception: `append` returns the
new list (that is the *immutable* style, like `s = s + "x"`). Fix: call `out.append(it * 2)` without
assigning. Make the learner read the traceback and say what `out` is at that moment before fixing.

### Feynman Check Prompt

"Why does `xs = xs.append(1)` break a list, when `s = s + 'a'` is a perfectly normal thing to do with a
string?"

A strong answer includes: `append` changes the existing list in place and returns nothing (`None`);
assignment then points the name at `None`; strings are immutable so `+` must build a new string and
you must capture it; "in place" vs "returns a new object" is the key contrast.

### Spaced-Recall Card

- **Front:** What does `ys = [1].append(2)` leave in `ys`, and what does `f"{0.5:.1%} {3=}"` print?
- **Back:** `ys` is `None`; `append` mutates in place and returns `None`. The f-string prints
  `50.0% 3=3`. `len` is O(1); `append` is amortized O(1).

---

## 3. Ch. 4: Control Flow and Loops (`if/elif/else`, `for x in items`, `range()`, `enumerate()`)

### Mental Model & Memory Picture

- **Truthiness:** `if x:` runs when `x` is truthy. Falsy values: `0`, `0.0`, `""`, `[]`, `()`, `{}`,
  `set()`, `None`, `False`. Everything else is truthy (including `"0"`, `" "`, `[0]`).
- `if/elif/else` checks top to bottom and runs **only the first** true branch.
- `for x in items` takes **elements** from an iterator one at a time. There is no manual index.
- `range(start, stop, step)` is **lazy** (O(1) memory: stores three numbers) and half-open like slices.
- `enumerate(items, start=0)` yields `(index, value)` pairs without a counter variable.

```
for x in [10, 20, 30]:           range(2, 10, 3)  -> 2, 5, 8   (10 excluded)
   |                             range(5, 0, -2)  -> 5, 3, 1   (0 excluded)
   +-- asks the list's iterator
       "next?" until it says "done"

enumerate("ab", start=1) -> (1,'a'), (2,'b')
```

Do not change a list's length while looping over it: the iterator tracks a position, and removals
shift items under it.

### DSA & AI Engineering Payoff

- Array and graph traversals: `for v in graph[u]:`.
- Guard clauses and early exits: `if not nums: return 0` at the top removes nesting.
- Index-aware loops (Two Sum, "find the position"): `for i, x in enumerate(nums):`.
- Training loops: `for epoch in range(n_epochs):`, `for step, batch in enumerate(loader, start=1):`.
- Truthiness checks on empty batches or missing results (`if not batch: continue`), with the caveat that
  `0` is falsy: use `is None` when `0` is a valid value.

### PRIMM Drill

**Predict:**

```python
for i, ch in enumerate("ab", start=1):
    print(i, ch)
print(list(range(5, 0, -2)), list(range(3)))
print(bool([]), bool([0]), bool(""), bool(" "), bool(0.0))
x = 7
if x > 5:
    print("big")
elif x > 3:
    print("medium")
else:
    print("small")
```

Expected output:

```
1 a
2 b
[5, 3, 1] [0, 1, 2]
False True False True False
big
```

Expected trap: `bool([0])` is `True` (non-empty list), and `elif x > 3` does **not** run even though
true: only the first matching branch runs. Also `range(5, 0, -2)` excludes 0.

**Investigate:**

- Why does `range(3)` produce `0, 1, 2` and not `1, 2, 3`? (Start 0, stop excluded.)
- What is the memory cost of `range(10**9)`? (Constant: it stores start/stop/step.)
- What would `if x:` do when `x = 0` and `0` is a legitimate score? (Skips it: use `x is not None`.)

**Modify:** loop in reverse over a list using `range(len(xs) - 1, -1, -1)`; then rewrite it using `reversed(xs)`;
make `enumerate` start at 10.

**Make:** write `first_negative_index(nums)` returning the index of the first negative number or `-1`
(use `enumerate` and an early `return`), and `fizz(n)` returning `"Fizz"` for multiples of 3,
`"Buzz"` for 5, `"FizzBuzz"` for both, else `str(n)`.

Reference solution:

```python
def first_negative_index(nums):
    for i, x in enumerate(nums):
        if x < 0:
            return i
    return -1

def fizz(n):
    if n % 15 == 0:
        return "FizzBuzz"
    elif n % 3 == 0:
        return "Fizz"
    elif n % 5 == 0:
        return "Buzz"
    return str(n)

assert first_negative_index([3, 0, -2, -5]) == 2
assert first_negative_index([1, 2]) == -1
assert [fizz(n) for n in (1, 3, 5, 15)] == ["1", "Fizz", "Buzz", "FizzBuzz"]
```

### Parsons Problem

Goal: Two Sum brute-force returning the pair of indices.

```
            if nums[i] + nums[j] == target:
    return None
def two_sum(nums, target):
    for i in range(len(nums)):
                return [i, j]
        for j in range(i + 1, len(nums)):
```

Correct order: `def`, `for i`, `for j`, `if`, `return [i, j]`, then `return None` back at function level.

### Bug-Hunt Trap

```python
# BROKEN: expected [1, 3, 5], got something else
nums = [2, 4, 6, 8, 1, 3, 5]
for x in nums:
    if x % 2 == 0:
        nums.remove(x)
print(nums)   # [4, 8, 1, 3, 5]
```

Misconception: the loop sees every original element. Actually, removing shifts items left while the
iterator's position moves right, so it skips neighbours (here `4` and `8` survive). Fix: build a new list
(`nums = [x for x in nums if x % 2 != 0]`) or iterate over a copy (`for x in nums[:]`). Ask the learner
to trace the iterator position and the list after each step on paper first.

### Feynman Check Prompt

"Why can `for x in range(1_000_000_000)` start immediately, and why would `for i in range(len(xs))` be
a worse choice than `for i, x in enumerate(xs)` when you need both?"

A strong answer includes: `range` doesn't build a list, it computes each number on demand; `enumerate`
hands over index and value together so there is no `xs[i]` lookup and no off-by-one risk; `for` pulls
items from an iterator until it is exhausted.

### Spaced-Recall Card

- **Front:** What is `list(range(2, 11, 4))`, what does `enumerate(["a"], start=5)` yield, and is `[0]` truthy?
- **Back:** `[2, 6, 10]` (stop excluded: 10 is below 11 so it's included; the next, 14, is past the stop);
  `(5, "a")`; yes, truthy (non-empty list).

---

## 4. Ch. 4: Functions and Default Arguments (`def`, `return`, `def f(x=[])`)

### Mental Model & Memory Picture

- `def` is an **executable statement**: it builds a function object and binds the name. Functions are
  first-class objects (storable, passable, with attributes like `f.__defaults__`).
- `return` exits immediately. No `return` (or bare `return`) gives `None`.
- Scope: reads look **local, then enclosing, then global, then built-in**. Assigning to a name anywhere in
  the function makes it local for the **whole** function body.
- **Default values are evaluated once, at `def` time**, and stored on the function object.

```
def add(x, acc=[]):        <- at THIS moment, [] is created ONCE
    acc.append(x)
    return acc

add.__defaults__  -->  ( [ ] ,)        one list, owned by the function object
                          ^
call add(1) -> acc is that list -> [1]
call add(2) -> acc is the SAME list -> [1, 2]      <- state leaks across calls
```

Immutable defaults (`0`, `None`, `""`, tuples) are safe because they can't be mutated. The canonical
fix is the **`None` sentinel**:

```python
def add(x, acc=None):
    if acc is None:     # `is None`, not `if not acc`: a caller's empty list must be kept
        acc = []
    acc.append(x)
    return acc
```

### DSA & AI Engineering Payoff

- Recursion and DFS helpers: `def dfs(node, visited=None):` with the `None` sentinel (a shared default
  `visited` would silently persist across searches and skip nodes on the second call).
- Memoization caches: a **deliberate** `cache={}` default is a valid trick, but only if you intend the sharing
  (otherwise use `functools.lru_cache` or a closure).
- Config / hyperparameter defaults: `def train(lr=1e-3, epochs=10, tags=None)`.
- API handlers and batch builders: a mutable default leaks one request's data into the next, a real source of
  cross-user bugs.

### PRIMM Drill

**Predict:**

```python
def add(x, acc=[]):
    acc.append(x)
    return acc

print(add(1))
print(add(2))
print(add.__defaults__)
print(add(3, []))

def fixed(x, acc=None):
    if acc is None:
        acc = []
    acc.append(x)
    return acc

print(fixed(1), fixed(2))
```

Expected output:

```
[1]
[1, 2]
([1, 2],)
[3]
[1] [2]
```

Expected trap: predicting `[2]` for the second call; the default list is created once, and
`add(3, [])` is fine because the caller supplied a fresh list.

**Investigate:**

- When is `[]` created: each call, or when `def` runs? How does `add.__defaults__` prove it?
- Why is `def f(n=0)` safe but `def f(l=[])` not? (Mutation vs rebinding.)
- Why `if acc is None` and not `if not acc`? (A caller passing their own empty list would be replaced and
  their list never updated.)

**Modify:** change `fixed` to take `tags=None` and return a list that starts with `"base"`; then make a
function that returns **two** values (`min`, `max`) and check what type comes back (a tuple).

**Make:** write `append_to(x, target=None)` with the sentinel pattern and `make_counter()` using a closure
that returns a function which reports how many times it has been called.

Reference solution:

```python
def append_to(x, target=None):
    if target is None:
        target = []
    target.append(x)
    return target

def make_counter():
    count = 0
    def counter():
        nonlocal count
        count += 1
        return count
    return counter

assert append_to(1) == [1] and append_to(2) == [2]
mine = []
assert append_to(5, mine) is mine and mine == [5]
c = make_counter()
assert (c(), c(), c()) == (1, 2, 3)
```

### Parsons Problem

Goal: the sentinel fix.

```
    return acc
    if acc is None:
def add(x, acc=None):
        acc = []
    acc.append(x)
```

Correct order: `def add(x, acc=None):`, `if acc is None:`, `acc = []` (inside the `if`), `acc.append(x)`,
`return acc`.

### Bug-Hunt Trap

```python
# BROKEN: every batch after the first contains old items
def add_to_batch(item, batch=[]):
    batch.append(item)
    return batch

b1 = add_to_batch("a")
b2 = add_to_batch("b")
print(b1, b2, b1 is b2)   # ['a', 'b'] ['a', 'b'] True
```

Misconception: a default argument is rebuilt on each call. Both results are the **same list object**, which
is why even `b1` changed after the second call. Fix: `batch=None` sentinel. Have the learner name `b1 is
b2` as the smoking gun before fixing.

### Feynman Check Prompt

"A friend says `def f(x=[])` gives you a fresh empty list every time you call `f()`. Explain what really
happens and show the fix."

A strong answer includes: the default expression runs once when `def` executes; that single object is
stored on the function; every call without an argument gets the same object; mutation persists; fix with
`None` and create the list inside the body (`is None` check).

### Spaced-Recall Card

- **Front:** `def f(x, acc=[]): acc.append(x); return acc`. What do `f(1)` then `f(2)` return, and what is the
  fix?
- **Back:** `[1]` then `[1, 2]` (same list; default is built once at `def` time, stored in `f.__defaults__`).
  Fix: `acc=None`, then `if acc is None: acc = []`.

---

## 5. Ch. 5: List Comprehensions (`[x * 2 for x in nums if x > 0]`)

### Mental Model & Memory Picture

A comprehension is a **loop that builds a new list**. Read it in this order: `for` first, `if` second,
the leading expression last.

```
[ x * 2   for x in nums   if x > 0 ]
  ^^^^^   ^^^^^^^^^^^^^   ^^^^^^^^
  3.output  1.loop          2.filter (optional; drops items)

[ x if x > 0 else 0   for x in nums ]     <- conditional EXPRESSION goes on the left,
  ^^^^^^^^^^^^^^^^^^                         keeps every item, no filter
```

- Always allocates a **new** list (the source is untouched).
- The loop variable does not leak into the surrounding scope in Python 3.
- Readability limit: at most 1-2 `for`/`if` clauses; otherwise write a normal loop.
- Aliasing trap: `[[]] * 3` repeats the **same** inner list three times; `[[] for _ in range(3)]` builds
  three separate lists.

```
[[0]*2] * 2     g --> [ •, • ]            [[0]*2 for _ in range(2)]   h --> [ •, • ]
                       |  |                                                 |    |
                       +--+--> [0, 0]  (one shared row)                      v    v
                                                                          [0,0]  [0,0]
```

### DSA & AI Engineering Payoff

- Adjacency list initialisation: `graph = [[] for _ in range(n)]`.
- DP / grid initialisation: `dp = [[0] * cols for _ in range(rows)]`.
- Feature and token preprocessing: `[t.lower() for t in tokens if t.isalpha()]`.
- Filtering model outputs: `[p for p in preds if p.score >= threshold]`.

### PRIMM Drill

**Predict:**

```python
nums = [3, -1, 0, 4]
print([x * 2 for x in nums if x > 0])
print([x if x > 0 else 0 for x in nums])
g = [[0] * 2] * 2
g[0][0] = 1
h = [[0] * 2 for _ in range(2)]
h[0][0] = 1
print(g, h)
```

Expected output:

```
[6, 8]
[3, 0, 0, 4]
[[1, 0], [1, 0]] [[1, 0], [0, 0]]
```

Expected trap: `g` changes **both** rows. The `[0] * 2` inside is fine (ints are immutable); it's the
outer `*` that copies the **reference** to one row. Learners also confuse `if` at the end (filter) with
`if ... else` at the front (per-item choice).

**Investigate:**

- How many items can the output have when the clause is `... if cond` (filter) vs `x if cond else y`
  (map)? (Filter: at most the input length; map: exactly the input length.)
- Why does `[[0] * 2] * 2` alias but `[0] * 2` doesn't harm? (Immutable ints vs shared mutable row.)
- Evaluate `[x for x in range(3)]` then `print(x)`: does `x` exist? (No, in Python 3: NameError.)

**Modify:** make the first comprehension square instead of double; add a second condition so only even
results remain; flatten `[[1, 2], [3]]` with a two-`for` comprehension and decide if you'd keep it as a
comprehension (two clauses: borderline okay).

**Make:** write `clean_tokens(tokens)` (lowercase, keep alphabetic only) and `make_grid(rows, cols, fill=0)`.

Reference solution:

```python
def clean_tokens(tokens):
    return [t.lower() for t in tokens if t.isalpha()]

def make_grid(rows, cols, fill=0):
    return [[fill] * cols for _ in range(rows)]

assert clean_tokens(["Hi", "42", "There!", "ok"]) == ["hi", "ok"]
grid = make_grid(2, 3)
grid[0][0] = 1
assert grid == [[1, 0, 0], [0, 0, 0]]
```

### Parsons Problem

Goal: squares of the even numbers.

```
        squares.append(n * n)
squares = []
    if n % 2 == 0:
for n in nums:
```

Then ask the learner to collapse it into one comprehension: `[n * n for n in nums if n % 2 == 0]`. Check
they place the filter at the end.

### Bug-Hunt Trap

```python
# BROKEN: adjacency list shared across all nodes
n = 3
graph = [[]] * n
graph[0].append(1)
print(graph)   # [[1], [1], [1]]
```

Misconception: `[[]] * n` creates `n` independent lists. It creates `n` references to **one** list.
Fix: `graph = [[] for _ in range(n)]`. Ask the learner to confirm with `graph[0] is graph[1]` before fixing.

### Feynman Check Prompt

"Describe `[w.lower() for w in words if len(w) > 2]` in plain English, in the order Python executes it. Then say
why `[[]] * 3` is dangerous but `[0] * 3` is not."

A strong answer includes: loop over each word; skip those with 2 or fewer letters; lowercase the survivors;
collect into a **new** list. `*` copies references, so three names for one mutable list shares edits;
ints can't be edited in place, so sharing is harmless.

### Spaced-Recall Card

- **Front:** Spot the difference: `[x for x in xs if x > 0]` vs `[x if x > 0 else 0 for x in xs]`; and the safe way
  to build a 3x4 grid of zeros.
- **Back:** First **filters** (can shrink the list); second **maps** (same length). Grid:
  `[[0] * 4 for _ in range(3)]` (never `[[0] * 4] * 3`).

---

## 6. Ch. 5: Tuples and Unpacking (`a, b = pair`, `for idx, val in enumerate(nums):`)

### Mental Model & Memory Picture

A tuple is an **immutable, fixed-size sequence**. Commas make tuples, not parentheses:
`t = 1, 2` and `(5,)` (one item needs the trailing comma; `(5)` is just the int 5).

```
pair = (3, "x")          unpacking matches STRUCTURE (left shape == right shape)
a, b = pair      ->  a = 3 ; b = "x"
a, b = b, a      ->  swap with no temp (right side builds the tuple first)
first, *rest = [10, 20, 30]  -> first = 10 ; rest = [20, 30]   (rest is always a list)
_, y = (1, 2)    ->  _ is a throwaway name by convention

for idx, val in enumerate(nums):   <- each step unpacks a (idx, val) tuple
for u, v in edges:                  <- each edge is a (u, v) tuple
```

- **Hashable** when every element is hashable: `(1, 2)` works as a dict key or set element;
  `([1], 2)` raises `TypeError: unhashable type: 'list'`.
- **Shallow immutability:** the tuple's slots can't be reassigned, but a mutable item inside can still be
  mutated: `t = (1, [2]); t[1].append(3)` is allowed.
- Wrong sizes in unpacking raise `ValueError` (too many / not enough values).
- A function that "returns two values" returns **one tuple**.

### DSA & AI Engineering Payoff

- Grid coordinates in a `visited` set: `visited.add((r, c))`.
- Heap items: `heapq.heappush(heap, (dist, node))` (tuples compare element by element, so `dist` orders it).
- Multiple returns: `return best_score, best_index`.
- Swaps in sort/partition and two-pointer code: `xs[i], xs[j] = xs[j], xs[i]`.
- Batches of `(x, y)` pairs: `for features, label in dataset:`.

### PRIMM Drill

**Predict:**

```python
a, b = 1, 2
a, b = b, a
first, *rest = [10, 20, 30]
t = (1, [2])
t[1].append(3)
point = (2, 3)
seen = {point}
print(a, b, first, rest, t, (2, 3) in seen, (5,), type((5)).__name__)
```

Expected output:

```
2 1 10 [20, 30] (1, [2, 3]) True (5,) int
```

Expected trap: believing a tuple's contents can never change (a list inside can); `(5)` is an int;
`rest` is a list, not a tuple.

**Investigate:**

- What exactly does the right side of `a, b = b, a` build before the assignment? (A tuple `(b, a)`.)
- Why can `(2, 3)` live in a set but `[2, 3]` can't? (Hashing requires immutability.)
- What happens with `x, y = (1, 2, 3)`? (`ValueError: too many values to unpack`.)

**Modify:** unpack the last item with `*init, last = nums`; ignore the middle of `(1, 2, 3)` with
`first, _, third`; return `(min, max)` from a function and unpack at the call site.

**Make:** write `min_max(nums)` returning a tuple, `neighbors(r, c)` returning the four `(row, col)` tuples around
a cell, and use `for i, x in enumerate(nums, start=1)` to build a `{x: i}` ranking dict in a loop.

Reference solution:

```python
def min_max(nums):
    return min(nums), max(nums)

def neighbors(r, c):
    return [(r - 1, c), (r + 1, c), (r, c - 1), (r, c + 1)]

lo, hi = min_max([4, 1, 9])
assert (lo, hi) == (1, 9)
assert (0, 1) in neighbors(0, 0) and len(neighbors(0, 0)) == 4
rank = {}
for i, x in enumerate([5, 3, 8], start=1):
    rank[x] = i
assert rank == {5: 1, 3: 2, 8: 3}
```

### Parsons Problem

Goal: swap `xs[i]` and `xs[j]` with no temp, then reverse a list in place with two pointers.

```
    lo, hi = lo + 1, hi - 1
    xs[lo], xs[hi] = xs[hi], xs[lo]
lo, hi = 0, len(xs) - 1
while lo < hi:
```

Correct order: `lo, hi = 0, len(xs) - 1`, `while lo < hi:`, swap line, update line (both indented).

### Bug-Hunt Trap

```python
# BROKEN: crashes on the first visit
visited = set()
r, c = 0, 0
visited.add([r, c])
```

What happens: `TypeError: unhashable type: 'list'`. Misconception: any "pair" is usable as a set element.
Hashing needs an immutable item. Fix: `visited.add((r, c))`. Follow-up bug to show afterwards:
`for a, b in [(1, 2, 3)]:` raises `ValueError`; ask the learner to read the message and say what shape the
left side expects.

### Feynman Check Prompt

"Explain why `(1, 2)` can be a dictionary key and `[1, 2]` can't, and what `a, b = b, a` does under the hood."

A strong answer includes: keys must have a stable hash, so they can't change after insertion; tuples can't
change (assuming their contents are hashable), lists can; the right side is evaluated into a tuple first,
then assigned to the names in order, so the old values aren't lost.

### Spaced-Recall Card

- **Front:** After `x, *y = "abc"` what are `x` and `y`? Why does `{[0, 0]}` fail but `{(0, 0)}` work? What
  is `(7)` vs `(7,)`?
- **Back:** `x = "a"`, `y = ["b", "c"]`. Lists are unhashable (mutable), tuples are hashable if their items
  are. `(7)` is an int; `(7,)` is a 1-tuple.

---

## 7. Ch. 5: Sets (`seen = set()`, `x in seen`)

### Mental Model & Memory Picture

A set is a **hash table of unique, hashable items** with no order guarantee and no duplicates. Membership
is "hash the item, jump to its bucket": **O(1) average**. On a list it's a scan: **O(n)**.

```
 hash(x) % size  ->  bucket
 +--------+
 | 0: -   |
 | 1: 'a' |    x in seen  : hash, jump, compare       ~ O(1) average
 | 2: -   |    x in list  : compare with each item     O(n)
 | 3: 'c' |
 +--------+
```

- **Empty set is `set()`**, never `{}` (that's an empty **dict**). `{1, 2}` is a set literal.
- Items must be hashable (no lists, dicts, sets; tuples of hashables are fine).
- Operations: `s.add(x)`, `s.discard(x)` (silent if absent) vs `s.remove(x)` (**KeyError** if absent),
  `a & b` intersection, `a | b` union, `a - b` difference, `a ^ b` symmetric difference.
- Don't rely on iteration order. For deterministic output, use `sorted(s)`.

### DSA & AI Engineering Payoff

- BFS/DFS `visited` sets: O(1) "have I been here?".
- Duplicate detection (Contains Duplicate), first repeated element.
- Vocabulary / stopword filtering: `[t for t in tokens if t not in STOPWORDS]` with `STOPWORDS` a set.
- Intersection in O(n + m) rather than O(n * m): `set(a) & set(b)`.
- Train/test leakage checks: `set(train_ids) & set(test_ids)` should be empty.

### PRIMM Drill

**Predict:**

```python
s = {}
t = set()
t.add(2)
t.add(2)
t.add(3)
t.discard(99)
print(type(s).__name__, len(t), {1, 2, 3} & {2, 3, 4}, {1, 2, 3} - {2}, sorted({3, 1, 2} | {5}))
```

Expected output:

```
dict 2 {2, 3} {1, 3} [1, 2, 3, 5]
```

Expected trap: `{}` is a dict; adding `2` twice leaves one `2`; `discard` of a missing item is silent
(`remove` would raise `KeyError`). Set print order is not guaranteed for the general case, which is why the
last one uses `sorted`.

**Investigate:**

- Why is `x in some_set` O(1) average but `x in some_list` O(n)? (Hash jump vs linear scan.)
- What breaks if you try `{[1, 2]}`? Why? (Unhashable.)
- When would you use `remove` over `discard`? (When absence is a bug you want to hear about.)

**Modify:** deduplicate a list while keeping order using a `seen` set and a result list; find the words
shared by two sentences; find elements in `a` but not `b`.

**Make:** write `has_duplicate(xs)` and `common(a, b)` returning a sorted list of shared items.

Reference solution:

```python
def has_duplicate(xs):
    seen = set()
    for x in xs:
        if x in seen:
            return True
        seen.add(x)
    return False

def common(a, b):
    return sorted(set(a) & set(b))

def dedupe_keep_order(xs):
    seen = set()
    out = []
    for x in xs:
        if x not in seen:
            seen.add(x)
            out.append(x)
    return out

assert has_duplicate([1, 2, 1]) and not has_duplicate([1, 2, 3])
assert common([1, 2, 3, 3], [3, 2, 9]) == [2, 3]
assert dedupe_keep_order([3, 1, 3, 2, 1]) == [3, 1, 2]
```

### Parsons Problem

Goal: `has_duplicate`.

```
        seen.add(x)
    return False
    seen = set()
        if x in seen:
def has_duplicate(xs):
    for x in xs:
            return True
```

Correct order: `def`, `seen = set()`, `for x in xs:`, `if x in seen:`, `return True`, `seen.add(x)`
(inside the `for`, after the `if`), `return False`.

### Bug-Hunt Trap

```python
# BROKEN (slow, not wrong): O(n^2) duplicate check on 1,000,000 ids
def has_dup(xs):
    seen = []
    for x in xs:
        if x in seen:
            return True
        seen.append(x)
    return False
```

Misconception: a list is fine for membership tests. Each `x in seen` scans the whole list, so total work is
quadratic. Fix: `seen = set()` and `seen.add(x)`. Ask the learner to estimate roughly how many comparisons
a list needs for 10,000 unique items (about 50 million) versus about 10,000 hash lookups.

Second trap to raise if time allows: `visited = {}` then `visited.add(node)` raises
`AttributeError: 'dict' object has no attribute 'add'`.

### Feynman Check Prompt

"Why is checking `x in seen` fast for a set but slow for a list? And why must you write `set()` for an
empty one?"

A strong answer includes: a set computes where the item would live from its hash and goes straight there
(average constant time); a list has no such map, so it must compare against each item; `{}` is the
empty dict literal for historical reasons, `set()` is the empty set; items must be hashable and the set
holds only one of each.

### Spaced-Recall Card

- **Front:** What does `{}` create? What are `a & b`, `a - b`, and the difference between `discard` and
  `remove`? Cost of `x in s` for a set vs a list?
- **Back:** An empty dict (use `set()`). `&` common items; `-` items in `a` not in `b`. `discard` is silent
  on a missing item, `remove` raises `KeyError`. O(1) average vs O(n).

---

## 8. Ch. 5: Dicts (`d.get(k, 0)`, `for k, v in d.items():`, dict comprehensions)

### Mental Model & Memory Picture

A dict is a **hash table mapping hashable keys to values**: O(1) average lookup/insert/delete. Since
Python 3.7 it preserves **insertion order**.

```
d = {"a": 2, "b": 1}

 key --hash--> slot --> value        d["a"]       -> 2     (KeyError if missing)
                                     d.get("z")    -> None  (no error)
 for k in d:           keys only     d.get("z", 0) -> 0     (your default)
 for k, v in d.items():  (k, v) tuples unpacked each step
 d.values()                          just the values
```

- `d[k]` **raises `KeyError`** if absent; `d.get(k, default)` doesn't and **doesn't insert**.
- Assigning to a missing key creates it (`d[k] = v`); `d[k] += 1` on a missing key is a `KeyError`
  (it reads first).
- Don't add or remove keys while iterating `d` (`RuntimeError: dictionary changed size during iteration`);
  iterate over `list(d)` or build a new dict.
- Dict comprehension: `{k: v for ... if ...}`: invert, filter, transform. If two keys share a value,
  inverting **overwrites** (last wins).

### DSA & AI Engineering Payoff

- Frequency maps: `counts[x] = counts.get(x, 0) + 1`.
- Two Sum / index maps: `seen[x] = i`, look up `target - x`.
- Adjacency lists: `graph = {u: [] for u in nodes}`.
- Token-to-ID vocabularies: `{tok: i for i, tok in enumerate(vocab)}` and `vocab.get(tok, unk_id)`.
- JSON / API payloads: `payload.get("text", "")`, `{k: v for k, v in cfg.items() if v is not None}`.

### PRIMM Drill

**Predict:**

```python
d = {}
for w in "a b a".split():
    d[w] = d.get(w, 0) + 1
inv = {v: k for k, v in d.items()}
print(d, inv, d.get("z"), d.get("z", -1), "z" in d)
for k, v in d.items():
    print(k, v)
```

Expected output:

```
{'a': 2, 'b': 1} {2: 'a', 1: 'b'} None -1 False
a 2
b 1
```

Expected trap: `d.get("z")` is `None` (not an error) and does **not** add `"z"`; iteration order follows
insertion; learners forget `.items()` and get just keys (or a `ValueError` trying to unpack a string key).

**Investigate:**

- What would `d["z"]` do, and when is crashing preferable to `.get`? (KeyError; prefer it when a missing key
  is a bug.)
- What does `for x in d:` yield? (Keys.)
- What happens in `{v: k for k, v in {"a": 1, "b": 1}.items()}`? (`{1: "b"}`; last wins.)

**Modify:** count characters instead of words; keep only entries with count >= 2 using a dict comprehension;
swap `.get(w, 0) + 1` for `if w in d: d[w] += 1 else: d[w] = 1` and compare.

**Make:** write `freq(items)`, `two_sum(nums, target)` using a dict in one pass, and `build_vocab(tokens)`
assigning IDs in first-seen order.

Reference solution:

```python
def freq(items):
    counts = {}
    for x in items:
        counts[x] = counts.get(x, 0) + 1
    return counts

def two_sum(nums, target):
    seen = {}
    for i, x in enumerate(nums):
        need = target - x
        if need in seen:
            return [seen[need], i]
        seen[x] = i
    return None

def build_vocab(tokens):
    vocab = {}
    for tok in tokens:
        if tok not in vocab:
            vocab[tok] = len(vocab)
    return vocab

assert freq("abca") == {"a": 2, "b": 1, "c": 1}
assert two_sum([2, 7, 11, 15], 9) == [0, 1]
assert build_vocab(["the", "cat", "the"]) == {"the": 0, "cat": 1}
```

### Parsons Problem

Goal: `freq`.

```
    return counts
        counts[x] = counts.get(x, 0) + 1
    counts = {}
def freq(items):
    for x in items:
```

Correct order: `def`, `counts = {}`, `for x in items:`, the update line (inside the `for`), `return counts`.

### Bug-Hunt Trap

```python
# BROKEN: KeyError on the first word
def word_counts(text):
    counts = {}
    for w in text.split():
        counts[w] += 1
    return counts

print(word_counts("a b a"))
```

What happens: `KeyError: 'a'`. Misconception: `+=` on a missing key starts from zero. `d[k] += 1` reads `d[k]`
first. Fix: `counts[w] = counts.get(w, 0) + 1`. Variant to keep for later: `if d.get(k):` skips keys
whose value is `0`, because `0` is falsy; use `k in d`.

### Feynman Check Prompt

"Explain what a dictionary does when you ask for `d['cat']`, why `d.get('cat', 0)` doesn't crash, and why
`for k, v in d.items()` gives you both parts."

A strong answer includes: the key is hashed to find the slot, which holds the value; a missing key raises
`KeyError` for `[]` but `get` returns your default and leaves the dict unchanged; `.items()` yields
`(key, value)` tuples and the loop unpacks them; lookup is O(1) average; keys must be hashable.

### Spaced-Recall Card

- **Front:** How do you count items with a dict in one line of logic? What's the difference between `d[k]`
  and `d.get(k, 0)`? What does `for x in d` give you?
- **Back:** `counts[x] = counts.get(x, 0) + 1`. `d[k]` raises `KeyError` if missing, `get` returns the
  default without inserting. Keys (use `.items()` for `(key, value)`).

---

## Interleaved Capstone Challenges

Run these **after** the learner has finished at least the mechanics each one names. The learner first
**writes a plan in plain English** and **predicts the output of the sample call**, then codes. Reveal the
reference solution only after an attempt. Each is ~10-15 minutes.

### Capstone 1: Frequency + top-k filter (Mechanics 1, 2, 3, 5, 6, 8)

Write `top_k_words(text, k, min_len=3)`: lowercase the text, keep alphabetic words of length >= `min_len`,
count them in a dict, and return the `k` most frequent as `(word, count)` tuples, ties broken alphabetically.

```python
def top_k_words(text, k, min_len=3):
    words = [w for w in text.lower().split() if w.isalpha() and len(w) >= min_len]
    counts = {}
    for w in words:
        counts[w] = counts.get(w, 0) + 1
    ranked = sorted(counts.items(), key=lambda kv: (-kv[1], kv[0]))
    return ranked[:k]

assert top_k_words("the cat sat on the mat the cat ran", 2) == [("the", 3), ("cat", 2)]
assert top_k_words("a b c", 5) == []
assert top_k_words("dog dog cat", 0) == []
```

Probe: Why does `ranked[:5]` not crash when there are only 2 items (mechanic 1)? Why use a `(-count, word)`
sort key (mechanic 6: tuples compare element by element)?

### Capstone 2: BFS with `visited` and tuple unpacking (Mechanics 3, 4, 6, 7)

Given a grid of `0` (open) and `1` (wall), return the minimum number of steps from `start` to `goal` (both
`(row, col)` tuples), or `-1` if unreachable. Moves: up, down, left, right.

```python
from collections import deque

def shortest_path(grid, start, goal):
    rows, cols = len(grid), len(grid[0])
    queue = deque([(start, 0)])
    visited = {start}
    while queue:
        (r, c), dist = queue.popleft()
        if (r, c) == goal:
            return dist
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 0 and (nr, nc) not in visited:
                visited.add((nr, nc))
                queue.append(((nr, nc), dist + 1))
    return -1

g = [[0, 0, 0],
     [1, 1, 0],
     [0, 0, 0]]
assert shortest_path(g, (0, 0), (2, 0)) == 6
assert shortest_path([[0, 1], [1, 0]], (0, 0), (1, 1)) == -1
assert shortest_path(g, (0, 0), (0, 0)) == 0
```

Probe: What happens if `visited` holds lists instead of tuples? What if `visited = []` on a 1000x1000
grid (mechanic 7)? Why do you mark a cell visited **when enqueued**, not when popped?

### Capstone 3: Token vocabulary builder with safe lookup (Mechanics 2, 3, 5, 6, 7, 8)

Build `build_vocab(texts, stopwords, unk="<unk>")` that assigns IDs starting at 0 (with `unk` always ID 0)
for every non-stopword token in first-seen order, then `encode(text, vocab)` that maps tokens to IDs and uses
the `unk` ID for unknown tokens.

```python
def build_vocab(texts, stopwords, unk="<unk>"):
    stop = set(stopwords)
    vocab = {unk: 0}
    for text in texts:
        for tok in text.lower().split():
            if tok not in stop and tok not in vocab:
                vocab[tok] = len(vocab)
    return vocab

def encode(text, vocab, unk="<unk>"):
    unk_id = vocab[unk]
    return [vocab.get(tok, unk_id) for tok in text.lower().split()]

vocab = build_vocab(["The cat sat", "the dog sat down"], ["the"])
assert vocab == {"<unk>": 0, "cat": 1, "sat": 2, "dog": 3, "down": 4}
assert encode("the cat flew", vocab) == [0, 1, 0]
assert [t for t, i in vocab.items() if i == 2] == ["sat"]
inv = {i: t for t, i in vocab.items()}
assert inv[3] == "dog"
```

Probe: Why convert `stopwords` to a set? What does `vocab[tok]` do for an unseen token vs `vocab.get`? What
breaks if two tokens ever map to the same ID in the inverse dict?

### Capstone 4: Batching + the mutable-default trap fix (Mechanics 1, 2, 3, 4, 5)

The buggy code below is shipped. Predict its output, find **two** bugs, then fix and test.

```python
# BROKEN
def make_batches(items, size, batches=[]):
    for i in range(0, len(items), size):
        batches.append(items[i:i + size])
    return batches

print(make_batches([1, 2, 3], 2))   # [[1, 2], [3]]
print(make_batches([4, 5], 2))      # [[1, 2], [3], [4, 5]]  <- leaked
```

Bug 1: the shared mutable default leaks batches across calls. Bug 2 (probe): `size <= 0` makes
`range(..., 0)` raise `ValueError` for 0 or silently return nothing for negatives; a library function
should validate. Fixed version with a log line:

```python
def make_batches(items, size, batches=None):
    if size <= 0:
        raise ValueError(f"size must be positive, got {size=}")
    if batches is None:
        batches = []
    for i in range(0, len(items), size):
        batches.append(items[i:i + size])
    return batches

assert make_batches([1, 2, 3], 2) == [[1, 2], [3]]
assert make_batches([4, 5], 2) == [[4, 5]]
assert make_batches([], 3) == []
try:
    make_batches([1], 0)
except ValueError as e:
    assert str(e) == "size must be positive, got size=0"
else:
    raise AssertionError("expected ValueError")
```

Probe: Why does slicing the last batch with `items[i:i + size]` not raise `IndexError`? Rewrite the body as
a one-line list comprehension (and note you can then drop `batches` entirely: is the parameter worth keeping?).

---

## Tutor Notes: Mastery Gates and Mixing

- A mechanic is "done" only when the learner has (a) predicted before running, (b) made something from a
  blank slate or Parsons, (c) diagnosed a bug without being told which line, and (d) explained it in plain
  words. One correct answer is not enough.
- Run the Spaced-Recall Cards at Day 1, 3, 7, 14, 30 (see `pedagogy.md`). Mix cards from different
  mechanics in one sitting (interleaving).
- Progression: 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8; Capstone 1 after mechanic 8, Capstone 2 after 8,
  Capstone 3 after 8, Capstone 4 after 5 (earliest). Reorder to the learner's weak spots.
