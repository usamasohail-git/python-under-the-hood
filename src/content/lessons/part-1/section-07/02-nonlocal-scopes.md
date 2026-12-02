---
title: Nonlocal Scopes
summary: Functions defined inside functions can read the enclosing function's variables, and re-bind them with the nonlocal keyword.
minutes: 10
---

## Functions inside functions

A `def` statement is just code that creates a function object and binds it to a name. Like any other statement, it can appear inside another function. The inner function is then created **each time the outer function runs**, and its name is local to the outer function.

This gives us a new kind of scope in between local and global: the **enclosing** (or **nonlocal**) scope. It's the "E" in LEGB.

```python run
def outer_func():
    x = 'hello'

    def inner_func():
        print(x)       # not local to inner_func: found in outer_func's scope

    inner_func()

outer_func()
```

When `inner_func` runs, `x` isn't in its own namespace, so Python looks in the enclosing function's scope, finds `x` there, and uses it. The search continues outward through as many levels of nesting as there are, then to the module and finally the built-ins:

```python run
def outer_func():
    x = 'hello'
    def inner1():
        def inner2():
            print(x)   # two levels up
        inner2()
    inner1()

outer_func()
```

<figure class="diagram">
<svg viewBox="0 0 480 370" role="img" aria-label="Four nested scopes: the built-in scope contains the global scope, which contains the enclosing scope of outer_func, which contains the local scope of inner_func. Looking up a name in inner_func checks 1 its local scope, 2 the enclosing scope, 3 the global scope, 4 the built-in scope, then raises NameError.">
<rect x="4" y="4" width="472" height="318" rx="12" class="d-obj"/>
<circle cx="26" cy="28" r="11" class="d-step"/><text x="26" y="33" text-anchor="middle" class="d-step-num">4</text><text x="44" y="33" class="d-text" style="font-size:15px">Built-in scope</text>
<text x="44" y="53" class="d-sub" style="font-size:13px">print, len, range …</text>
<rect x="20" y="68" width="440" height="238" rx="10" class="d-name"/>
<circle cx="42" cy="92" r="11" class="d-step"/><text x="42" y="97" text-anchor="middle" class="d-step-num">3</text><text x="60" y="97" class="d-text" style="font-size:15px">Global (module) scope</text>
<text x="60" y="117" class="d-sub" style="font-size:13px">outer_func</text>
<rect x="36" y="132" width="408" height="158" rx="9" class="d-obj"/>
<circle cx="58" cy="156" r="11" class="d-step"/><text x="58" y="161" text-anchor="middle" class="d-step-num">2</text><text x="76" y="161" class="d-text" style="font-size:15px">Enclosing: outer_func</text>
<text x="76" y="181" class="d-sub" style="font-size:13px">x = 'hello', inner_func</text>
<rect x="52" y="196" width="376" height="78" rx="8" class="d-obj-hl"/>
<circle cx="74" cy="220" r="11" class="d-step"/><text x="74" y="225" text-anchor="middle" class="d-step-num">1</text><text x="92" y="225" class="d-text" style="font-size:15px">Local: inner_func</text>
<text x="92" y="252" class="d-sub" style="font-size:13px">print(x): x found in 2, print in 4</text>
<text x="4" y="357" class="d-text" style="font-size:15px">From inner_func:</text>
<circle cx="172" cy="352" r="11" class="d-step"/><text x="172" y="357" text-anchor="middle" class="d-step-num">1</text><text x="188" y="357" class="d-text" style="font-size:15px">→</text><circle cx="214" cy="352" r="11" class="d-step"/><text x="214" y="357" text-anchor="middle" class="d-step-num">2</text><text x="230" y="357" class="d-text" style="font-size:15px">→</text><circle cx="256" cy="352" r="11" class="d-step"/><text x="256" y="357" text-anchor="middle" class="d-step-num">3</text><text x="272" y="357" class="d-text" style="font-size:15px">→</text><circle cx="298" cy="352" r="11" class="d-step"/><text x="298" y="357" text-anchor="middle" class="d-step-num">4</text><text x="314" y="357" class="d-text" style="font-size:15px">→ NameError</text>
</svg>
<figcaption>Every call to outer_func creates a new enclosing scope, and the inner function's local scope sits inside it. The lookup goes outward one level at a time.</figcaption>
</figure>

## Assigning masks, just like with globals

The rule from the previous lesson still holds: assigning to a name inside a function makes it local to that function. So an inner function that assigns to `x` gets its **own** `x`, which masks the enclosing one:

```python run
def outer():
    x = 'hello'
    def inner():
        x = 'python'     # a new local x, belonging to inner
    inner()
    print(x)

outer()
```

## The `nonlocal` keyword

To re-bind the enclosing function's variable instead, declare it `nonlocal`. It works like `global`, but it targets the nearest **enclosing function** scope:

```python run
def outer():
    x = 'hello'
    def inner():
        nonlocal x       # 'x' here means outer's x
        x = 'python'
    inner()
    print(x)

outer()
```

Python resolves a `nonlocal` name by walking outward through enclosing **function** scopes and stopping at the **first** one that has a local variable with that name. That's not necessarily the outermost one:

```python run
def outer():
    x = 'hello'
    def inner1():
        x = 'python'           # local to inner1, masks outer's x
        def inner2():
            nonlocal x         # nearest enclosing x: inner1's
            x = 'monty'
        print('inner1 (before):', x)
        inner2()
        print('inner1 (after): ', x)
    inner1()
    print('outer:          ', x)

outer()
```

`inner2` changed `inner1`'s `x`; `outer`'s `x` was never touched. If `inner1` also declares `x` nonlocal, then `inner1` doesn't have a local `x` at all, and both inner functions share `outer`'s variable:

```python run
def outer():
    x = 'hello'
    def inner1():
        nonlocal x             # outer's x
        x = 'python'
        def inner2():
            nonlocal x         # inner1 has no local x, so this is outer's x too
            x = 'monty'
        print('inner1 (before):', x)
        inner2()
        print('inner1 (after): ', x)
    inner1()
    print('outer:          ', x)

outer()
```

## Mixing `global` and `nonlocal`

You can use both in one nest of functions. Each declaration only affects the function it appears in:

```python run
x = 100

def outer():
    x = 'python'               # local to outer (masks the global)
    def inner1():
        nonlocal x             # outer's x
        x = 'monty'
        def inner2():
            global x           # the module's x
            x = 'hello'
        print('inner1 (before):', x)
        inner2()
        print('inner1 (after): ', x)
    inner1()
    print('outer:          ', x)

outer()
print('global:         ', x)
```

`inner2` re-bound the **global** `x`, so `inner1`'s view (which is `outer`'s `x`) still says `monty`, and the module-level `x` is now `'hello'`.

## What `nonlocal` can't do

`nonlocal` only ever looks at enclosing **functions**. It never reaches the module scope, and it requires the variable to already exist there. Both mistakes are caught when the code is **compiled**, as a `SyntaxError`. Because the error happens at compile time, we pass the source to `compile()` so we can catch it:

```python run
module_level = '''
x = 1
def f():
    nonlocal x      # the only x is global, not in an enclosing function
    x = 2
'''

declared_global = '''
def outer():
    global x
    x = 'python'
    def inner():
        nonlocal x  # outer's x is global, not local to outer
        x = 'monty'
'''

for src in (module_level, declared_global):
    try:
        compile(src, '<demo>', 'exec')
    except SyntaxError as ex:
        print('SyntaxError:', ex.msg)
```

The second case is subtle: `outer` *has* a name `x`, but it declared it `global`, so `x` isn't one of `outer`'s local variables and `nonlocal` finds nothing to bind to.

<div class="callout note">
<span class="callout-title">Reading doesn't need a declaration</span>

You only need `nonlocal` (or `global`) to **re-bind** a name with `=`, `+=` and friends. Reading an enclosing variable, or **mutating** the object it refers to (e.g. `items.append(1)` on an enclosing list), works without any declaration, because neither of those assigns to the name.

</div>

<div class="takeaways">

## Key takeaways

- A function defined inside another function can read the enclosing function's variables: the **E** in LEGB.
- Assigning to a name inside the inner function creates a new local that masks the enclosing one.
- `nonlocal name` re-binds the variable in the **nearest** enclosing function that has a local `name`.
- `nonlocal` never refers to globals and needs an existing binding; violations are `SyntaxError`s at compile time.
- Declarations are only needed for re-binding, not for reading or mutating.

</div>
