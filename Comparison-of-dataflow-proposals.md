# Comparison of JavaScript dataflow proposals

As of 2021-11, there are five Stage-1-or-2 TC39 proposals that are related to
**dataflows** on JavaScript values – in which data is quickly modified by
localized processing without having to assign each step to a temporary variable.
These five overlapping proposals are:

* A [pipe operator `|>`][pipe] (this repository).
* A [partial function application (PFA) operator][PFA] `~(` `)`.
* A [bind-this operator][bind-this] `::`.
* An [extensions syntax][extensions] that includes two operators `::` and
  `::` `:` and an extraction statement `::{` `}` `from`.
* [Function.pipe, pipeAsync, flow, and flowAsync][Function.pipe] functions.

[pipe]: https://github.com/tc39/proposal-pipeline-operator
[PFA]: https://github.com/tc39/proposal-partial-application
[bind-this]: https://github.com/tc39/proposal-bind-this
[extensions]: https://github.com/tc39/proposal-extensions
[Function.pipe]: https://github.com/js-choi/proposal-function-pipe-flow

Multiple TC39 representatives have expressed concerns about redundancies between
these proposals. This table and diagram compare each of them in order to
holistically consider the entire space of solutions. Ordinary method chaining is
also included as a standard of comparison.

* `method` is a function that uses the `this` binding.
* `receiver` is an object that will receiver a function via its `this` binding.
* `ns.fn`, `fn0`, and `fn1` are functions that do not use the `this` binding.
* `ns` is a non-constructor object. The extensions syntax’s ternary `::` `:`
  operator is polymorphic depending on whether its middle operand is a
  constructor or not. For more information, see the [2020-11 extensions
  presentation][] and the [extensions–bind-this comparison document][].

[2020-11 extensions presentation]: https://johnhax.net/2020/tc39-nov-ext/slide
[extensions–bind-this comparison document]: https://github.com/tc39/proposal-bind-this/blob/main/extensions-comparison.md

<table>
<thead>
<tr>
<th>

Use case

</th>
<th>

Method calling `.` `(` `)`

</th>
<th>

Pipe operator `|>`

</th>
<th>

PFA operator `~(` `)`

</th>
<th>

Bind-this operator `::`

</th>
<th>

Extensions syntax

</th>
<th>

Function.pipe etc.

</th>
</tr>
</thead>

<tbody>
<tr>
<td>

Dataflow through `receiver` of `method` that `receiver` already has

</td>
<td>

```js
receiver.method()
```

</td>
<td>

```js
receiver |> ^^.method()
```

</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>

Dataflow through `obj.method` (when not already owned by its `receiver`)

</td>
<td></td>
<td>

```js
receiver |> obj.method.call(^^)
```

</td>
<td></td>
<td>

```js
receiver::obj.method()
```

</td>
<td>

```js
receiver::(obj.method)()
```

</td>
<td></td>
</tr>
<tr>
<td>

Dataflow through `arg0` of unary `ns.fn`

</td>
<td></td>
<td>

```js
arg0 |> ns.fn(^^)
```

</td>
<td></td>
<td></td>
<td>

```js
arg0::ns:fn()
```

</td>
<td>

```js
Function.pipe(arg0, ns.fn)
```

</td>
</tr>
<tr>
<td>

Dataflow through `arg0` of n-ary `ns.fn`

</td>
<td></td>
<td>

```js
arg0 |> ns.fn(^^, arg1, arg2)
```

</td>
<td></td>
<td></td>
<td>

```js
arg0::ns:fn(arg1, arg2)
```

</td>
<td>

```js
Function.pipe(arg0,
  arg0 => ns.fn(arg0, arg1, arg2),
)
```

</td>
</tr>
<tr>
<td>

Dataflow through non-zeroth argument of n-ary `ns.fn`

</td>
<td></td>
<td>

```js
arg1 |> ns.fn(arg0, ^^, arg2)
```

</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>

Dataflow through `await arg0` of async unary `ns.fn`

</td>
<td></td>
<td>

```js
await arg0 |> await ns.fn(^^)
```

</td>
<td></td>
<td></td>
<td></td>
<td>

```js
await Function.pipeAsync(arg0, ns.fn)
```

</td>
</tr>
<tr>
<td>

Dataflow through `await arg0` of async n-ary `ns.fn`

</td>
<td></td>
<td>

```js
await arg0 |> await ns.fn(^^, arg1, arg2)
```

</td>
<td></td>
<td></td>
<td></td>
<td>

```js
await Function.pipeAsync(await arg0,
  arg0 => ns.fn(arg0, arg1, arg2),
)
```

</td>
</tr>
<tr>
<td>

Dataflow through array literal

</td>
<td></td>
<td>

```js
element |> [ ^^ ]
```

</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>

Dataflow through object literal

</td>
<td></td>
<td>

```js
element |> { key: ^^ }
```

</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>

Dataflow through tuple literal

</td>
<td></td>
<td>

```js
element |> #[ ^^ ]
```

</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>

Dataflow through record literal

</td>
<td></td>
<td>

```js
element |> #{ key: ^^ }
```

</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>

Dataflow through template literal

</td>
<td></td>
<td>

```js
element |> `${ ^^ }`
```

</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>

Dataflow through arithmetic operation

</td>
<td></td>
<td>

```js
element |> ^^ + 1
```

</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>

Extraction of `property` descriptor from `obj`

</td>
<td>

```js
const property = Object
  .getOwnPropertyDescriptor(obj, 'property')
```

</td>
<td>

```js
const property = obj
  |> Object
    .getOwnPropertyDescriptor(^^, 'property')
```

</td>
<td></td>
<td></td>
<td>

```js
const ::{ property } from obj;
```

</td>
<td></td>
</tr>
<tr>
<td>

Dataflow through `receiver` of extracted `property` descriptor’s getter

</td>
<td></td>
<td>

```js
receiver |> property.get.call(^^)
```

</td>
<td></td>
<td>

```js
receiver::property.get()
```

</td>
<td>

```js
receiver::property
```

</td>
<td></td>
</tr>
<tr>
<td>

Setting `value` of extracted `property` descriptor in `receiver`

</td>
<td></td>
<td>

```js
receiver |> property.set.call(^^, value)
```

</td>
<td></td>
<td>

```js
receiver::property.set(value)
```

</td>
<td>

```js
receiver::property = value
```

</td>
<td></td>
</tr>
<tr>
<td>

Creating callback from `obj.method` bound to `receiver` with no arguments

</td>
<td></td>
<td>

```js
receiver |> obj.method.bind(^^)
```

</td>
<td></td>
<td>

```js
receiver::obj.method
```

</td>
<td></td>
<td></td>
</tr>
<tr>
<td>

Extracting `receiver.method` bound to `receiver` with no arguments

</td>
<td>

```js
receiver.method.bind(ns)
```

</td>
<td>

```js
receiver |> ^^.method.bind(^^)
```

</td>
<td>

```js
receiver.method~()
```

</td>
<td>

```js
receiver::receiver.method
```

</td>
<td></td>
<td></td>
</tr>
<tr>
<td>

Extracting n-ary `receiver.method` and `arg0`, omitting `arg1`

</td>
<td>

```js
receiver.method.bind(receiver, arg0)
```

</td>
<td>

```js
receiver.method.bind(receiver, arg0)
```

</td>
<td>

```js
receiver.method~(arg0, ?)
```

</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>

Creating sync callback by composing unary `fn0` and `fn1`

</td>
<td></td>
<td>

```js
(...args) => args
  |> fn0(...^^)
  |> fn1(...^^)
```

</td>
<td></td>
<td></td>
<td></td>
<td>

```js
Function.flow(fn0, fn1)
```

</td>
</tr>
<tr>
<td>

Creating async callback by composing unary `fn0` and `fn1`

</td>
<td></td>
<td>

```js
(...args) => args
  |> await fn0(...^^)
  |> await fn1(...^^)
```

</td>
<td></td>
<td></td>
<td></td>
<td>

```js
Function.flowAsync(fn0, fn1)
```

</td>
</tr>
</tbody>
</table>
