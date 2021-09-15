Hack pipes use **topic references** as **placeholders** in their pipes’ RHS bodies. The body expressions essentially acts as an inner lexical scope, in which the placeholder is statically bound to their left-hand side’s (LHS) value, once the LHS is evaluated. This allows the RHS to be any expression, not only simple unary function calls; you simply write the code you would have without pipes, but now you can postfix-chain the expressions like in jQuery or other [fluent interfaces](https://en.wikipedia.org/wiki/Fluent_interface).

Assuming that Hack pipes are chosen by TC39, the placeholder’s spelling would need to be **bikeshedded**. Possible spellings can be sorted into four categories: nullary operators, keywords, and special variables (although any special variable would be likely be blocked by several TC39 members).

## Current possibilities

Token | Typing | Terseness | Readability | Notes | TC39 opinions
:-: | - | - | - | - | -
`^` | Easy (but see notes). | Very terse. | Very visually distinguish&shy;able,<br>even more than `%`.<br><small>Less read&shy;able near bitwise-xor operations (but this is a very rare operation).</small> | <p>Many non-English keyboard layouts use their ^ key as a [dead key](https://en.wikipedia.org/wiki/Dead_key) for inserting [circumflex letters](https://en.wikipedia.org/wiki/Circumflex). However, this is not a big problem: an [investigation about ^ keys by @jamiebuilds](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-918511637) found that these keyboard layouts generally insert `^` directly if **not followed by a vowel**, and the topic token would **never be followed by a letter**.<p>Unambiguous with bitwise xor `^`.<p>The arrow points “upwards” at the previous value. | [@jamiebuilds: Likes](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-909639769). [@js-choi: Likes (slightly more than `%`)](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-919228167). [@leobalter: Likes (slightly less than `%`)](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-920378582).
`%` | Very easy. | Very terse. | Very visually distinguish&shy;able. <small>Less read&shy;able near remainder operations (but this is a relatively uncommon operation).</small> | <p>Unambiguous with remainder `%`.<p>Resembles [printf format strings](https://en.wikipedia.org/wiki/Printf_format_string).<p>Resembles [Clojure’s `#(%)` expressions](https://clojure.org/reference/reader). | [@tabatkins: Neutral](https://github.com/js-choi/proposal-hack-pipes/issues/2#issuecomment-849179767). [@js-choi: Likes (slightly less than `^`)](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-919228167). [@leobalter: Likes (slightly less than `%`)](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-920378582).
`##` | Very easy. | Somewhat terse. | Visually distinguishable except with `#` private fields. | | [@js-choi: Neutral, prefers `^` and `%`](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-363464262). |
`::` | Very easy. | Somewhat terse. | Visually distinguishable except in `?` `:` conditional expressions. | Might conflict with other Stage-1 proposals. | [@js-choi: Neutral, prefers `^` and `%`](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-920204572). |
`@@` | Very easy. | Somewhat terse. | Visually distinguishable except near `@` decorator expressions. | | |
`><` | Very easy. | Somewhat terse. | Poorly visually distinguishable. Some&shy;what noisy. | Noise due to frequently nearby pipes `\|>`, as well as with less-than `<`, and greater-than `>`. |  | 
`<>` | Very easy. | Somewhat terse. | ″″ | ″″ Also [conflicts with JSX and E4X](https://github.com/tc39/proposal-pipeline-operator/issues/75#issuecomment-360332349). | [@ljharb: Probably against](https://github.com/tc39/proposal-pipeline-operator/issues/75#issuecomment-360332349).
`<?>` | Easy. | Verbose. | Very visually distinguish&shy;able. | | [@ljharb: First proposer; no opinion yet](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-362946212).
`{?}` | Easy. | Verbose. | Very visually distinguish&shy;able. | Possibly conflicts with [higher-order functional operators](proposal-functional-operators). | ″″
`(?)` | Easy. | Verbose. | Poorly dis&shy;tin&shy;guish&shy;able. | Dif&shy;fi&shy;cult to visually distinguish from parenthesized expression? Would be unmotivated complexity if syntactic partial application not done. | [@zenparsing: Against](https://github.com/tc39/proposal-pipeline-operator/issues/89#issuecomment-363414895).
Pre&shy;fixed key&shy;words<br>E.g., `?var`<br> | Easy. | Very verbose. | Not very visually distinguishable from overloaded keyword. | Cf. [syntactic partial application’s `?this`](https://github.com/tc39/proposal-partial-application/issues/23). |
Called key&shy;words<br>E.g., `var()` | Easy. | Very verbose. | Not very visually distinguishable from overloaded keyword. | Cf. [temporary bindings’ `var(…)`](https://github.com/tc39/proposal-pipeline-operator/issues/95). May be extendible to an explicitly parameterized form: `var()` with no explicit binding, `var($)` with an earlier explicit `$` binding, etc. |
Key&shy;word pseudo-pro&shy;per&shy;ties<br>E.g., `var.$` | Easy. | Very verbose. | Not very visually distinguishable from the overloaded keyword. | 

## Disqualified tokens
Token | Disqualification reason
:-: | -
`@` | `@(expression)` is ambiguous with decorators.
`#` | `#[0]` is ambiguous with tuples.
`?` | Very confusing with conditional `?` `:` and nullish coalescing `??`<br>(and also with optional chaining `.?`).
`var` | `var[x] = y` is ambiguous in do expressions: `a \|> do { var[x] = y }`.
`$` | May unexpectedly shadow outer variables; [@ljharb would always block in TC39 for this reason](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-919272691).
`_` | ″″
`$_` | ″″
`it` | ″″
Non-ASCII symbols | Almost certainly would be rejected by TC39.
