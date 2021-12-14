Hack pipes use **topic references** as **placeholders** in their pipes’ RHS bodies. The body expressions essentially acts as an inner lexical scope, in which the placeholder is statically bound to their left-hand side’s (LHS) value, once the LHS is evaluated. This allows the RHS to be any expression, not only simple unary function calls; you simply write the code you would have without pipes, but now you can postfix-chain the expressions like in jQuery or other [fluent interfaces](https://en.wikipedia.org/wiki/Fluent_interface).

Assuming that Hack pipes are chosen by TC39, the placeholder’s spelling would need to be **bikeshedded**. Possible spellings can be sorted into four categories: nullary operators, keywords, and special variables (although any special variable would be likely be blocked by several TC39 members).

[Discussion is ongoing in issue #91](https://github.com/tc39/proposal-pipeline-operator/issues/91).

## Current possibilities

Token | Typing | Visual terseness | Visual ambiguity | Notes | TC39 opinions
:-: | - | - | - | - | -
`#` | Very easy. | Very terse. | Most pipe expressions would not contain private fields. | Ambiguous with hash-style [tuples](https://github.com/tc39/proposal-record-tuple/) `#[ ]` but not with at-style tuples `@[ ]` or bar-style tuples `[\| \|]`. This is still unsettled; see [tc39/proposal-record-tuple#10](https://github.com/tc39/proposal-record-tuple/issues/10#issuecomment-993130019). | [@js-choi: Likes more than `@@` and `%%`](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-991073429).<br>[@littledan: Neutral](http://logs.libuv.org/tc39/2018-02-10).<br>[@tabatkins: Neutral, slightly aesthetically favored over `%`.](https://github.com/js-choi/proposal-hack-pipes/issues/2#issuecomment-849179767)
`^^` | Very easy. | Somewhat terse. | Bitwise xor `^` is extremely rare. Additionally, unlike surrounding code, `^^` does not sit on the typographic midline. | Many non-English keyboard layouts use their ^ key as a [dead key](https://en.wikipedia.org/wiki/Dead_key) for inserting [circumflex letters](https://en.wikipedia.org/wiki/Circumflex). However, this is not a big problem: an [investigation about ^ keys by @jamiebuilds](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-918511637) found that these keyboard layouts generally insert `^^` directly.<br>The arrow points “upwards” at the previous value. | [@jamiebuilds: Likes](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-909639769).<br>[@js-choi: Likes more than `@@` and `%%`](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-990614661).<br>[@leobalter: Likes](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-920378582).
`%%` | Very easy. | Somewhat terse. | Most pipe expressions would not contain the remainder operator `%`. | Somewhat resembles [printf format strings](https://en.wikipedia.org/wiki/Printf_format_string). | 
`@@` | Very easy. | Somewhat terse. | Most pipe expressions would not contain decorator expressions. | | @rbuckton: Neutral; had wished to preserve for [compile-time decorators](https://github.com/tc39/proposal-decorators/issues/433) but subsequently [withdrew this request](https://github.com/tc39/proposal-decorators/issues/433#issuecomment-969079756). |

## Disqualified tokens
Token | Disqualification reason
:-: | -
`%` | Would increase tokenizer complexity like currently for `/` (distinguishing binary division vs. RegExp literal).
`^` | ″″
`@` | `@(expression)` is ambiguous with decorators.
`?` | Confusing with conditional `?` `:`, nullish coalescing `??`, and optional chaining `.?`.
`##` | Confusing with tuple literals `#[]` and record literals `#{}`.
`::` | Lack of support from any TC39 representative.
`><` | ″″
`<>` | ″″
`\<?\>` | ″″
`\<?\>` | ″″
`{?}` | ″″
`(?)` | ″″
`var` | `var[x] = y` is ambiguous in do expressions: `a \|> do { var[x] = y }`.
`var` | `var[x] = y` is ambiguous in do expressions: `a \|> do { var[x] = y }`.
`?var` | Lack of support from any TC39 representative. Excessive length.
`@var` | ″″
`var()` | ″″
`var.$` | ″″
`$` | May unexpectedly shadow outer variables; [@ljharb would always block in TC39 for this reason](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-919272691). [@jamiebuilds is also against](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-926022660).
`_` | ″″
`$_` | ″″
`it` | ″″
`@it` | [Lack of support from any TC39 representative. Excessive length. Ambiguous with decorators due to automatic semicolon insertion.](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-993853035)
Non-ASCII symbols | Almost certainly would be rejected by TC39.
