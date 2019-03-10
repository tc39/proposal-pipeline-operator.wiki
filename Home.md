# Overview

The threads are becoming unwieldy, so here's the current status of the pipeline proposals.

- [Proposal 0: Original / Minimal Proposal](#proposal0-original-minimal-proposal) ([explainer #0](https://github.com/tc39/proposal-pipeline-operator/blob/master/README.md), [specification #0](https://github.com/tc39/proposal-pipeline-operator/blob/master/spec.html))
- [Proposal 1: F-sharp Style Only](#proposal-1-f-sharp-style-only-with-await) ([explainer #1](https://github.com/valtech-nyc/proposal-fsharp-pipelines), [spec #1](https://valtech-nyc.github.io/proposal-fsharp-pipelines/))
- <del>[Proposal 2: Hack Style Only](#proposal-2-hack-style-only)</del>
- <del>[Proposal 3: Split Mix](#proposal-3-split-mix)</del>
- [Proposal 4: Smart Mix](#proposal-4-smart-mix) ([explainer #4](https://github.com/js-choi/proposal-smart-pipelines/blob/master/readme.md), [specification #4](https://jschoi.org/18/es-smart-pipelines/spec))

***

- [2018-03-20 TC39 Presentation](https://docs.google.com/presentation/d/1eFFRK1wLIazIuK0F6fY974OIDvvWXS890XAMB59PUBA/edit?ts=5aa931f1#slide=id.g34fce93f9f_0_208)

## Goals

- **Requirement:** Easy composition of functions for immediate invocation
- **Requirement:** Usable with any function arity
- **Requirement:** Able to `await` in the middle of a pipeline
- **Requirement:** Method calls without binding
- **Nice to have:** Other arbitrary expressions (arithmetic operations, array/object literals, new constructed objects, etc.)

## Summary of proposals’ behavior
| Proposal | Original/minimal proposal (F# only) | Proposal 1 (F# only + await) | Proposal 4 ([smart pipelines](https://github.com/js-choi/proposal-smart-pipelines/)) |
| --- | --- | --- | --- |
| `x \|> o.p` | `o.p(x)` | `o.p(x)` | `o.p(x)` |
| `x \|> (o.p)` | `o.p(x)` | `o.p(x)` | Early Syntax Error: Topic-style pipeline needs topic reference `#`. Use<br> `x \|> o.p` or<br>`x \|> (o.p)(#)`. |
| `x \|> o.p(y)` | `o.p(y)(x)` | `o.p(y)(x)` | Early Syntax Error: Topic-style pipeline needs topic reference `#`. Use<br> `x \|> f(y, #)`,<br>`x \|> f(#, y)`, or<br>`x \|> f(y)(#)`. |
| `x \|> await` | Early Syntax Error: `await` not supported | `await x`: await the value `x` | Early Syntax Error: Topic-style pipeline needs topic reference `#`. Use<br> `x \|> await #`. |
| `x \|> (await)` | `(await)(x)` – Syntax Error: Unexpected `)` | `(await)(x)` – Syntax Error: Unexpected `)` | Early Syntax Error: Topic-style pipeline needs topic reference `#`. Use<br> `x \|> await #`. |
| `x \|> await o.p` | Syntax Error: `await` not supported | `(await x) o.p` – Syntax Error: Unexpected `o.p` | **Without Feature BA**:<br>Early Syntax Error: Topic-style pipeline needs topic reference `#`. Use<br> `x \|> await o.p(#)` or<br>`x \|> (await o.p)(#)`.<br>**With Feature BA**:<br>`await o.p(x)` |
| `x \|> (await o.p)` | Syntax Error: `await` not supported | `(await o.p)(x)` | Early Syntax Error: Topic-style pipeline needs topic reference `#`. Use<br> `x \|> await o.p(#)` or<br>`x \|> (await o.p)(#)`. |
| `x \|> await o.p(y)` | Syntax Error: `await` not supported | `(await o.p(y))(x)` | Early Syntax Error: Topic-style pipeline needs topic reference `#`. Use<br> `x \|> await o.p(y, #)`,<br>`x \|> await o.p(#, y)`,<br>`x \|> await o.p(y)(#)`,<br>`x \|> (await o.p(y))(#)`,<br>`x \|> (await o.p)(#)`, or<br>`x \|> await #`. |
| `x \|> new` | Syntax Error | Syntax Error | Syntax Error |
| `x \|> (new)` | `(new)(x)` – Syntax Error: Unexpected `)` | `(new)(x)` – Syntax Error: Unexpected `)` | `(new)(x)` – Syntax Error: Unexpected `)` |
| `x \|> new o.p` | TypeError: `new o.p` is not a function; it is an instance of `o.p`. | TypeError: `new o.p` is not a function; it is an instance of `o.p`. | **Without Feature BC**:<br>Early Syntax Error: Topic-style pipeline needs topic reference `#`. Use<br> `x \|> await o.p(#)` or<br>`x \|> (await o.p)(#)`.<br>**With Feature BC**:<br>`new o.p(x)` |
| `x \|> (new o.p)` | TypeError: `(new o.p)` is not a function; it is an instance of `o.p`. | TypeError: `(new o.p)` is not a function; it is an instance of `o.p`. | Early Syntax Error: Topic-style pipeline needs topic reference `#`. Use<br> `x \|> await o.p(#)` or<br>`x \|> (await o.p)(#)`. |
| `x \|> new o.p(y)` | TypeError: `(new o.p)` is not a function; it is an instance of `o.p`. | TypeError: `(new o.p)` is not a function; it is an instance of `o.p`. | Early Syntax Error: Topic-style pipeline needs topic reference `#`. Use<br> `x \|> new o.p(y, #)`,<br>`x \|> new o.p(#, y)`,<br>`x \|> new o.p(y)(#)`,<br>`x \|> (new o.p(y))(#)`,<br>`x \|> (new o.p)(#)`, or<br>`x \|> new #`. |
| `x \|> () => y` | Syntax Error: Unexpected `=>`. Use<br> `x \|> (() => y)` instead | Undecided | Early Syntax Error: Unexpected `=>`. Use<br> `x \|> (() => y)(#)` or<br>`x \|> (() => #)`. |
| `x \|> (() => y)` | `(() => y)(x)` | `(() => y)(x)` | Early Syntax Error: Topic-style pipeline needs topic reference `#`. Use<br> `x \|> (() => y)(#)` or<br>`x \|> (() => #)`. |

## Proposal 0: Original Minimal Proposal
The F-Sharp (F# / F♯) style `|>` invokes the right-hand side with the evaluated result of the left. It has also been called "implicit call", "tacit" and "point-free" style. Proposal 0 is specifically for F-Sharp style **only**. [Proposal 1](#proposal-1-f-sharp-style-only-with-await) *also* includes F-Sharp style only *but* also includes a special `await` form. [Proposal 3](#proposal-3-split-mix) and [Proposal 4](#proposal-4-smart-mix) *also* include F-Sharp style *but mix* it with Hack style.

Characteristics:

- Potentially the conceptually simplest proposal
- Only sync unary function calls are handled
- Does not handle async calls (that is, `await`)
- Makes unary function calls especially terse (including for curried functions), but not ergonomic (without an added solution) for anything else: object/array literals, arithmetic operations, `yield`/`yield *` expressions

Current debates:

- See [2018-03-20 TC39 Presentation](https://docs.google.com/presentation/d/1eFFRK1wLIazIuK0F6fY974OIDvvWXS890XAMB59PUBA/edit?ts=5aa931f1#slide=id.g34fce93f9f_0_208)

## Proposal 1: F-Sharp Style Only with `await`

The F-Sharp (F# / F♯) style `|>` invokes the right-hand side with the evaluated result of the left. It has also been called "implicit call", "tacit" and "point-free" style. Proposal 1 is specifically for F-Sharp style only **along with** a special syntax for `await`. [Proposal 0] is similar **except** it forbids `await` in its RHS. [Proposal 3](#proposal-3-split-mix) and [Proposal 4](#proposal-4-smart-mix) *also* include F-Sharp style **but mix** it with Hack style, and they also handle `await` using that Hack style rather than a special case.

```js
// Basic Usage
x |> f     //-->  f(x)
x |> f(y)  //-->  f(y)(x)

// 2+ Arity Usage
x |> (a => f(a,10))   //-->  f(x,10)

// Async Solution
x |> f |> await       //-->  await f(x)
x |> f |> await |> g  //-->  g(await f(x))

// Arbitrary Expressions
f(x) |> (a => a.data)           //-->  f(x).data
f(x) |> (a => a[a.length-1])    //-->  let temp=f(x), temp[temp.length-1]
f(x) |> (a => ({ result: a }))  //-->  { result: f(x) }

// Complex example
anArray
  |> (a => pickEveryN(a, 2))
  |> (a => a.filter(...))
  |> makeQuery
  |> (a => readDB(a, config))
  |> await
  |> extractRemoteUrl
  |> fetch
  |> await
  |> parse
  |> console.log;
```

Characteristics:

- Offers a special bare `|> await` form as a solution for async
- May or may not require arrow function with parentheses
- Makes unary and curried functions especially terse, but not ergonomic (without an added solution) for anything else: object/array literals, arithmetic operations, `yield`/`yield *` expressions

Current debates:

- Are arrow functions too verbose for 2+ arity functions?
  - Potential solution: [Partial application proposal](https://github.com/rbuckton/proposal-partial-application)
  - Potential solution: Hack-style placeholders ([Proposal 3: Split Mix](#proposal-3-split-mix) and [Proposal 4: Smart Mix](#proposal-4-smart-mix))
- Are arrow functions too verbose for arbitrary expressions?
  - No currently proposed solutions except pre-creating functions for those expressions.
- Just like with `await`, arrow functions cannot handle `yield` and `yield *`. Should F-sharp style also have syntax for `yield` and `yield *` expressions? See [issue #90](https://github.com/tc39/proposal-pipeline-operator/issues/90).

## Proposal 2: Hack Style Only

The Hack style `|>` evaluates the left-hand side and assigns it to a temporary binding scoped to the right-hand side. First proposed in [issue #84](https://github.com/tc39/proposal-pipeline-operator/issues/84). It has also been called "binding", "placeholder", and "parameterized" style. Proposal 2 is specifically for Hack style **only**, modulo some possible minor enhancements; Proposals 3 and 4 also have Hack Style.

These examples use `#` as the placeholder for illustration only; what exact token it is is under debate. Previous versions of this page also used `■` instead of `#` for illustrative purposes. See [issue #91](https://github.com/tc39/proposal-pipeline-operator/issues/91).

```js
// Basic Usage
x |> f(#)     //-->   f(x)
x |> f(y)(#)  //-->   f(y)(x)
x |> f        //-->   Syntax Error

// 2+ Arity Usage
x |> f(#,10)   //-->  f(x,10)

// Async Solution (Note this would not require special casing)
x |> await f(#)          //-->  await f(x)
x |> await f(#) |> g(#)  //-->  g(await f(x))

// Arbitrary Expressions
f(x) |> #.data           //-->  f(x).data
f(x) |> #[#.length-1]    //-->  let temp=f(x), temp[temp.length-1]
f(x) |> { result: # }    //-->  { result: f(x) }

// Complex Example
anArray
  |> pickEveryN(#, 2)
  |> #.filter(...)
  |> makeQuery(#)
  |> await readDB(#, config)
  |> extractRemoteUrl(#)
  |> fetch(#)
  |> await #
  |> parse(#)
  |> console.log(#);
```

Characteristics:

- Fully explicit (no implicit invocations)
- Works great for 2+ arity functions and arbitrary expressions (including `await`, `yield`, and `yield *`)
- Use with unary functions is not bad, but not the best either
- Not as ergonomic as F-sharp style for curried functions
- Depending on chosen placeholder token ([issue #91](https://github.com/tc39/proposal-pipeline-operator/issues/91)), may or may not be incompatible with the [partial application proposal](https://github.com/rbuckton/proposal-partial-application)

Current debates:


- What should the placeholder (`#` above) be?
  - A summary table of the bikeshedded possibilities is in [issue #91](https://github.com/tc39/proposal-pipeline-operator/issues/91).

- How should nested pipelines work?
  - Ban nested pipelines or allow full variable scoping & shadowing behavior?
  - [This comment in issue #84](https://github.com/tc39/proposal-pipeline-operator/issues/84#issuecomment-360681313).

- Should an additional operator be added to appease curried function use?
  - `|>>` would behave like the F-sharp style proposal
  - Or `|>` could be F-sharp style while `|:` or something else would be Hack style
  - See [Proposal 3: Split Mix](#proposal-3-split-mix)

- [Should right-hand expressions with no placeholders be a syntax error?](https://github.com/tc39/proposal-pipeline-operator/issues/84#issuecomment-362767598)

## Proposal 3: Split Mix

Since both F-sharp and Hack style proposals have desirable properties, it's worth considering proposals that mix them together in a cohesive manner. Discussed in [issue #89](https://github.com/tc39/proposal-pipeline-operator/issues/89); previously discussed in [issue #75](https://github.com/tc39/proposal-pipeline-operator/issues/75) and [issue #84](https://github.com/tc39/proposal-pipeline-operator/issues/84).

Split mix proposes:

- One operator for implicit invocation (F-sharp style), e.g., `|>`
- One operator for explicit placeholders (Hack style), e.g., `|:` or `|>>`

```js
// Basic Usage
x |> f     //-->   Syntax Error
x |: f(#)  //-->   f(x)

x |> f(y)     //-->   f(y)(x)
x |: f(y)(#)  //-->   Syntax Error

// 2+ Arity Usage
x |: f(#,10)   //-->  f(x,10)

// Async Solution (Note this would not require special casing)
x |: await f(#)       //-->  await f(x)
x |: await f(#) |> g  //-->  g(await f(x))

// Arbitrary Expressions
f(x) |: #.data           //-->  f(x).data
f(x) |: #[#.length-1]    //-->  let temp=f(x), temp[temp.length-1]
f(x) |: { result: # }    //-->  { result: f(x) }

// Complex Example
anArray
  |: pickEveryN(#, 2)
  |: #.filter(...)
  |> makeQuery
  |: await readDB(#, config)
  |> extractRemoteUrl
  |> fetch
  |: await #
  |> parse
  |> console.log;
```

Characteristics:

- All benefits of two main proposals while avoiding their downsides.
- Compatible with the [partial application proposal](https://github.com/rbuckton/proposal-partial-application)

Current debates:

- Do we really need to add two operators for pipelining?
- What should the operators look like?
- Same issue for placeholder token as in [Proposal 2](#proposal-2-hack-style) (see [issue #91](https://github.com/tc39/proposal-pipeline-operator/issues/91)).
- Because Hack style could take care of `await`, `yield`, and `yield *`, would F-sharp style still need to have special cases for `|> await`, etc.?

## Proposal 4: Smart Mix
[Smart Pipelines **Explainer**](https://github.com/js-choi/proposal-smart-pipelines/blob/master/readme.md)\
[Smart Pipelines **Specification**](https://jschoi.org/18/es-smart-pipelines/spec)

***

- Combine features of the two main proposals into a single operator.
- Topic style: Hack behavior by default (requires use of a `#`, otherwise early syntax error)
- Bare style: F-sharp behavior when body is a “simple” reference: one or more identifiers separated by `.`, like `console.log`; no parentheses, brackets, braces, or other operators, otherwise must be topic style
- Early syntax error when any non-bare (i.e., topic-style) body does not contain a placeholder, to ensure easy distinguishability between Hack mode and F-sharp mode (e.g., `x |> f(a, b)` is invalid and must be distinguished as `x |> f(#, a, b)`, `x |> f(a, #, b)`, `x |> f(a, b, #)`, or `x |> f(a, b)(#)`.

```js
// Basic Usage
x |> f     //-->   f(x)
x |> f(#)  //-->   f(x)

// 2+ Arity Usage
x |> f(y)     //-->   Syntax Error
x |> f(y, #)  //-->   f(y, x)
x |> f(#, y)  //-->   f(x, y)
x |> f(y)(#)  //-->   f(y)(x)

// Async Solution (Note this would not require special casing)
x |> await f(#)       //-->  await f(x)
x |> await f(#) |> g  //-->  g(await f(x))

// Arbitrary Expressions
f(x) |> #.data           //-->  f(x).data
f(x) |> #[#.length-1]    //-->  let temp=f(x), temp[temp.length-1]
f(x) |> { result: # }    //-->  { result: f(x) }

// Complex Example
anArray
  |> pickEveryN(#, 2)
  |> #.filter($ => $ > 0)
  |> makeQuery
  |> await readDB(#, config)
  |> extractRemoteUrl
  |> await fetch(#)
  |> parse
  |> new User.Result(#)
  |> console.log;
```

Characteristics:

- [Smart Pipelines **Explainer**](https://github.com/js-choi/proposal-smart-pipelines/blob/master/readme.md)
- [Smart Pipelines **Specification**](https://jschoi.org/18/es-smart-pipelines/spec)
- All benefits of two main proposals while avoiding their downsides
- Only one operator required
- Method binding naturally occurs: `… |> document.querySelector |> …` is same as `… |> document.querySelector(#) |> …`
- Does not need additional [partial application syntax](https://github.com/tc39/proposal-partial-application)
- A single extension could address partial application (`+> f(#, 5, 2)`), function composition (`+> f |> g |> h(#, 1) |> # + 1`), and many kinds of method extraction `+> console.log`, subsuming all those use cases
- An extension to bare style (**Feature BC**) would enable tacit construction of new objects: `x |> new Foo` would be `x |> new Foo(#)` → `new Foo(x)`
- Another extension to bare style (**Feature BA**) would enable tacit awaited function calls: `x |> await bar` is `await bar(x)` rather than `(await bar)(x)`
- Other extensions can integrate with [pattern matching](https://github.com/tc39/proposal-pattern-matching), [block parameters](https://github.com/samuelgoto/proposal-block-params), [lifted pipelines](https://github.com/isiahmeadows/lifted-pipeline-strawman/blob/master/README.md#syntax-for-loops-and-pipeline-manipulation), error `catch`ing, `for` loops
- Leaving out the `#` in a non-bare-style such as `x |> f(1, 2)` is an early Syntax Error, preventing garden-path syntax, preventing infinitely nested lookahead, and preventing accidental misinterpretation of a function call as an expression
- Auto-curried function-returning functions require a `(#)` at the end, e.g., `value |> filter(pred)(#)`
- Discussed in [issue #100](https://github.com/tc39/proposal-pipeline-operator/issues/100); first proposed in [issue #75](https://github.com/tc39/proposal-pipeline-operator/issues/75) and [issue #89](https://github.com/tc39/proposal-pipeline-operator/issues/89)

Current debates:

- Is this behavior too confusing? Can this be mitigated with a simple-enough syntax? How may the syntax be designed to avoid footguns?
- Same issue for placeholder token as in [Proposal 2](#proposal-2-hack-style) ([issue #91](https://github.com/tc39/proposal-pipeline-operator/issues/91)).
- Same issue for unnecessity of special casing the F-sharp style `|> await`, `|> yield`, and `|> yield *` as in [Proposal 3](#proposal-3-split-mix).

## Legacy headings

### Proposal 1: F-Sharp Style
This heading is the old name of [Proposal 1: F-sharp Style Only](#proposal-1-f-sharp-style-only-with-await).

### Proposal 1: F-Sharp Style Only
This heading is the old name of [Proposal 1: F-sharp Style Only with `await`](#proposal-1-f-sharp-style-only-with-await).

### Proposal 2: Hack Style
This heading is the old name of [Proposal 2: Hack Style Only](#proposal-2-hack-style-only).