# Overview

The threads are becoming unwieldy, so here's the current status of the pipeline proposals.

- [Proposal 1: F-sharp Style Only](#proposal-1-f-sharp-style)
- [Proposal 2: Hack Style Only](#proposal-2-hack-style)
- [Proposal 3: Split Mix](#proposal-3-split-mix)
- [Proposal 4: Smart Mix](#proposal-4-smart-mix)

## Goals

- **Requirement:** Easy composition of functions for immediate invocation
- **Requirement:** Usable with any function arity
- **Requirement:** Able to `await` in the middle of a pipeline
- **Nice to have?:** Able to `yield` or `yield *` in the middle of a pipeline
- **Nice to have:** Other arbitrary expressions (arithmetic operations, array/object literals, etc.)

## Proposal 1: F-Sharp Style Only

The F-Sharp (F# / F♯) style `|>` invokes the right-hand side with the evaluated result of the left. It has also been called "implicit call", "tacit" and "point-free" style. Proposal 1 is specifically for F-Sharp style **only**, modulo some possible minor enhancements; Proposals 3 and 4 also include F-Sharp style.

As of 2018-02-07, F-Sharp style is the closest match to both:
* The current state of the actual [Pipeline Operator proposal](https://github.com/tc39/proposal-pipeline-operator).
* The current [babel implementation](https://babeljs.io/repl/build/5099/#?babili=false&browsers=&build=&builtIns=false&code_lz=MYewdgzgLgBAhgEwTAvDAHqgfDAntjGAajwChTRJYoALAJwFMHUYAmGAHx0QQAoBGAJSkgA&debug=false&forceAllTransforms=false&shippedProposals=false&circleciRepo=&evaluate=true&fileSize=false&lineWrap=false&presets=es2015%2Creact%2Cstage-0&prettier=false&targets=&version=7.0.0-beta.2%2Bpr.6335&envVersion=) of this operator.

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

  - Conceptually simplest
  - `|> await` seems to be a good async solution
  - Works great with unary and curried functions, but not very ergonomic (without an added solution) for anything else: object/array literals, arithmetic operations, `yield`/`yield *` expressions

Current debates:

- Are arrow functions too verbose for 2+ arity functions?
  - Potential solution: [Partial application proposal](https://github.com/rbuckton/proposal-partial-application)
  - Potential solution: Hack-style placeholders ([Proposal 3: Split Mix](#proposal-3-split-mix) and [Proposal 4: Smart Mix](#proposal-4-smart-mix))
- Are arrow functions verbose for arbitrary expressions?
  - No currently proposed solutions.
- Just like with `await`, arrow functions cannot handle `yield` and `yield *`. Should F-sharp style also have syntax for `yield` and `yield *` expressions? See [issue #90](https://github.com/tc39/proposal-pipeline-operator/issues/90).

## Proposal 2: Hack Style Only

The Hack style `|>` evaluates the left-hand side and assigns it to a temporary binding scoped to the right-hand side. First proposed in [issue #84](../../issues/84). It has also been called "binding", "placeholder", and "parameterized" style. Proposal 2 is specifically for Hack style **only**, modulo some possible minor enhancements; Proposals 3 and 4 also have Hack Style.

```js
// Basic Usage
x |> f($)     //-->   f(x)
x |> f(y)($)  //-->   f(y)(x)
x |> f        //-->   Syntax Error

// 2+ Arity Usage
x |> f($,10)   //-->  f(x,10)

// Async Solution (Note this would not require special casing)
x |> await f($)          //-->  await f(x)
x |> await f($) |> g($)  //-->  g(await f(x))

// Arbitrary Expressions
f(x) |> $.data           //-->  f(x).data
f(x) |> $[$.length-1]    //-->  let temp=f(x), temp[temp.length-1]
f(x) |> { result: $ }    //-->  { result: f(x) }

// Complex Example
anArray
  |> pickEveryN($, 2)
  |> $.filter(...)
  |> makeQuery($)
  |> await readDB($, config)
  |> extractRemoteUrl($)
  |> fetch($)
  |> await $
  |> parse($)
  |> console.log($);
```

Characteristics:

- Fully explicit (no implicit invocations)
- Works great for 2+ arity functions and arbitrary expressions (including `await`, `yield`, and `yield *`)
- Use with unary functions is not bad, but not the best either
- Not as ergonomic as F-sharp style for curried functions
- Depending on chosen placeholder token ([issue #91](../../issues/91)), may or may not be incompatible with the [partial application proposal](https://github.com/rbuckton/proposal-partial-application)

Current debates:

- Is `$` a bad choice?
  - **Pro:** It's a valid identifier and looks like what it behaves like: a variable.
  - **Con:** It's a valid identifier and could clash with common libraries like jQuery.
- Should an operator be used instead of `$` ?
  - `?` was original proposal, but due to arbitrary expressions it gets too confusing with the [optional chaining](https://github.com/TC39/proposal-optional-chaining) and [nullish coalescing](https://github.com/tc39/proposal-nullish-coalescing) proposals.
  - `^^`, `><`, and `%%` have also been proposed.
  - [`<>` would conflict with JSX and E4X](https://github.com/tc39/proposal-pipeline-operator/issues/75#issuecomment-360332349).
- How should nested pipelines work?
  - [To summarize](https://github.com/tc39/proposal-pipeline-operator/issues/84#issuecomment-360681313): Ban nested pipelines or allow full variable scoping & shadowing behavior?
- Is this proposal's behavior too difficult to teach?
- Should an additional operator be added to appease curried function use?
  - `|>>` would behave like the F-sharp style proposal
  - Or `|>` could be F-sharp style while `|:` or something else would be Hack style
  - See [Proposal 3: Split Mix](#proposal-3-split-mix)
- [Should right-hand expressions with no placeholders be a syntax error?](https://github.com/tc39/proposal-pipeline-operator/issues/84#issuecomment-362767598) Does not apply to mix proposals

## Proposal 3: Split Mix

Since both F-sharp and Hack style proposals have desirable properties, it's worth considering proposals that mix them together in a cohesive manner. Discussed in [issue #89](../../issues/89); previously discussed in [issue #75](../../issues/75) and [issue #84](../../issues/84).

Split mix proposes:

- One operator for implicit invocation (F-sharp style), e.g., `|>`
- One operator for explicit placeholders (Hack style), e.g., `|:` or `|>>`

```js
// Basic Usage
x |> f     //-->   f(x)
x |: f($)  //-->   f(x)

x |> f(y)     //-->   f(y)(x)
x |: f(y)($)  //-->   Syntax Error

// 2+ Arity Usage
x |: f($,10)   //-->  f(x,10)

// Async Solution (Note this would not require special casing)
x |: await f($)       //-->  await f(x)
x |: await f($) |> g  //-->  g(await f(x))

// Arbitrary Expressions
f(x) |: $.data           //-->  f(x).data
f(x) |: $[$.length-1]    //-->  let temp=f(x), temp[temp.length-1]
f(x) |: { result: $ }    //-->  { result: f(x) }

// Complex Example
anArray
  |: pickEveryN($, 2)
  |: $.filter(...)
  |> makeQuery
  |: await readDB($, config)
  |> extractRemoteUrl
  |> fetch
  |: await $
  |> parse
  |> console.log;
```

Characteristics:

- All benefits of two main proposals while avoiding their downsides.
- Compatible with the [partial application proposal](https://github.com/rbuckton/proposal-partial-application)

Current debates:

- Do we really need to add two operators for pipelining?
- What should the operators look like?
- Same issue for placeholder token as in [Proposal 2](#proposal-2-hack-style) (see [issue #91](../../issues/91)).
- Because Hack style could take care of `await`, `yield`, and `yield *`, would F-sharp style still need to have special cases for `|> await`, etc.?

## Proposal 4: Smart Mix

- Combine features of the two main propals into a single operator.
- F-sharp behavior by default, Hack behavior when placeholder is present.
- Discussed in [issue #89](../../issues/89); first proposed in [issue #75](../../issues/75).

```js
// Basic Usage
x |> f     //-->   f(x)
x |> f($)  //-->   f(x)

x |> f(y)     //-->   f(y)(x)
x |> f(y)($)  //-->   f(y)(x)

// 2+ Arity Usage
x |> f($,10)   //-->  f(x,10)

// Async Solution (Note this would not require special casing)
x |> await f($)       //-->  await f(x)
x |> await f($) |> g  //-->  g(await f(x))

// Arbitrary Expressions
f(x) |> $.data           //-->  f(x).data
f(x) |> $[$.length-1]    //-->  let temp=f(x), temp[temp.length-1]
f(x) |> { result: $ }    //-->  { result: f(x) }

// Complex Example
anArray
  |> pickEveryN($, 2)
  |> $.filter(...)
  |> makeQuery
  |> await readDB($, config)
  |> extractRemoteUrl
  |> fetch
  |> await $
  |> parse
  |> console.log;
```

Characteristics:

- All benefits of two main proposals while avoiding their downsides
- Only one operator required
- Depending on chosen placeholder token, may or may not be incompatible with the [partial-application proposal](https://github.com/rbuckton/proposal-partial-application) ([issue #91](../../issues/91))

Current debates:

- Is this behavior too confusing?
- Same issue for placeholder token as in [Proposal 2](#proposal-2-hack-style) ([issue #91](../../issues/91)).
- Same issue for unnecessity of special casing the F-sharp style `|> await`, `|> yield`, and `|> yield *` as in [Proposal 3](#proposal-3-split-mix).

## Legacy headings

### Proposal 1: F-Sharp Style
This heading is the old name of [Proposal 1: F-sharp Style Only](#proposal-1-f-sharp-style-only).

### Proposal 2: Hack Style
This heading is the old name of [Proposal 2: Hack Style Only](#proposal-2-hack-style-only).
