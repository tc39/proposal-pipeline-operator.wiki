Hack pipes use **topic references** as **placeholders** in their pipes’ RHS bodies. The body expressions essentially acts as an inner lexical scope, in which the placeholder is statically bound to their left-hand side’s (LHS) value, once the LHS is evaluated. This allows the RHS to be any expression, not only simple unary function calls; you simply write the code you would have without pipes, but now you can postfix-chain the expressions like in jQuery or other [fluent interfaces](https://en.wikipedia.org/wiki/Fluent_interface).

Assuming that Hack pipes are chosen by TC39, the placeholder’s spelling would need to be **bikeshedded**. Possible spellings can be sorted into four categories: nullary operators, keywords, and special variables (although any special variable would be likely be blocked by several TC39 members).

## Current possibilities

Token | Typing | Visual terseness | Visual ambiguity | Notes | TC39 opinions
:-: | - | - | - | - | -
`^` | Easy (but see notes). | Very terse. | Bitwise xor `^` is extremely rare, so a scanning human reader would readily distinguish `^` as a topic `^` rather than bitwise xor `^`. (Note: Operator overloading in the future might make `^` as binary operator more common, but `^` is expected to be still generally uncommon even then.) | <p>Many non-English keyboard layouts use their ^ key as a [dead key](https://en.wikipedia.org/wiki/Dead_key) for inserting [circumflex letters](https://en.wikipedia.org/wiki/Circumflex). However, this is not a big problem: an [investigation about ^ keys by @jamiebuilds](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-918511637) found that these keyboard layouts generally insert `^` directly if **not followed by a vowel**, and the topic token would **never be followed by a letter**.<p>Unambiguous with bitwise xor `^`.<p>The arrow points “upwards” at the previous value. | <p>[@jamiebuilds: Likes](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-909639769).<p>[@js-choi: Likes (slightly more than `%`)](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-919228167).<p>[@leobalter: Likes (slightly less than `%`)](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-920378582).
`%` | Very easy. | Very terse. | Remainder `%` is somewhat rare, so a scanning human reader would probably readily distinguish `%` as a topic rather than bitwise xor, to a lesser degree than `^`. | <p>Unambiguous with remainder `%`.<p>Resembles [printf format strings](https://en.wikipedia.org/wiki/Printf_format_string).<p>Resembles [Clojure’s `#(%)` expressions](https://clojure.org/reference/reader). | <p>[@tabatkins: Neutral](https://github.com/js-choi/proposal-hack-pipes/issues/2#issuecomment-849179767).<p>[@js-choi: Likes (slightly less than `^`)](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-919228167).<p>[@leobalter: Likes (slightly less than `%`)](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-920378582).
`@@` | Very easy. | Somewhat terse. | Decorator `@` is common in some modules, so a scanning human reader might have some difficulty in readily visually distinguishing `##` as a topic rather than a decorator. However, decorators would be isolated to class/property/function declarations, which decreases visual ambiguity. | | <p>[@js-choi: Neutral, prefers `^` and `%`](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-920204572). |
`##` | Very easy. | Somewhat terse. | Private-field `#` is common in some modules’ expressions, so a scanning human reader might have some difficulty in readily visually distinguishing `##` as a topic rather than a field. | | <p>[@js-choi: Neutral, prefers `^` and `%`](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-363464262). |
`::` | Very easy. | Somewhat terse. | `?` `:` conditional expressions and object literals `{` `:` `,` `}` are very common, so a scanning human reader might have some difficulty in readily visually distinguishing `::` as a topic rather than a conditional operator or object-literal key. | Might conflict with other Stage-1 proposals. | <p>[@js-choi: Neutral, prefers `^` and `%`](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-920204572). |
`><` | Very easy. | Somewhat terse. | Greater-than `>` and less-than `<` are very common; `>` also occurs in `\|>`, which will always be nearby any topic. A scanning human reader would have much difficulty in readily visually distinguishing `><` as a topic rather than a comparison operator or another pipe operator. | | | 
`<>` | Very easy. | Somewhat terse. | ″″ | ″″ Also [conflicts with JSX and E4X](https://github.com/tc39/proposal-pipeline-operator/issues/75#issuecomment-360332349). | [@ljharb: Probably against](https://github.com/tc39/proposal-pipeline-operator/issues/75#issuecomment-360332349).
`<?>` | Easy. | Verbose. | | | <p>[@ljharb: First proposer; no opinion yet](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-362946212).
`{?}` | Easy. | Verbose. | | Possibly conflicts with [higher-order functional operators](proposal-functional-operators). | ″″ |
`(?)` | Easy. | Verbose. | | | <p>[@zenparsing: Against](https://github.com/tc39/proposal-pipeline-operator/issues/89#issuecomment-363414895).
`?var` | Easy. | Very verbose. | Although `var` is generally discouraged compared to `let` and `const`, it will probably never be deprecated like `with` was, and [it must continue to remain usable](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-920240548). Some codebases use `var` often, and a scanning human reader might have much difficulty in readily visually distinguishing `?var` from `var`. | |
`var()` | Easy. | Very verbose. | ″″ | May be extendible to an [explicitly parameterized form](https://github.com/tc39/proposal-pipeline-operator/issues/203): `var()` with no explicit binding, `var($)` with an earlier explicit `$` binding, etc. |
`var.$` | Easy. | Very verbose. | ″″ | ″″ |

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
