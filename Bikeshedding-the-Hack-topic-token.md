Hack pipes use **topic references** as **placeholders** in their pipes’ RHS bodies. The body expressions essentially acts as an inner lexical scope, in which the placeholder is statically bound to their left-hand side’s (LHS) value, once the LHS is evaluated. This allows the RHS to be any expression, not only simple unary function calls; you simply write the code you would have without pipes, but now you can postfix-chain the expressions like in jQuery or other [fluent interfaces](https://en.wikipedia.org/wiki/Fluent_interface).

Assuming that Hack pipes are chosen by TC39, the placeholder’s spelling would need to be **bikeshedded**. Possible spellings can be sorted into four categories: nullary operators, keywords, and special variables (although any special variable would be likely be blocked by several TC39 members).

[Discussion is ongoing in issue #91](https://github.com/tc39/proposal-pipeline-operator/issues/91).

## Criteria for choosing the token

**Parsing simplicity**: Does the topic make parsing more complex or contextual for computer or human readers?

**Visual distinguishability**: Is the topic easy to identify when humans quickly scan code? How often will other symbols resemble the topic reference? Does visual noise frequently blur into ASCII soup?

**Textual brevity**: Does it make code excessively more verbose?

**Typing easiness**: Is it difficult to type in common keyboard formats?

When judging how each candidate topic token fulfills these criteria, we must weigh its benefits and costs by how often we expect them to occur in code.

Expected Benefit<br>
= Expected Number of Occurrences<br>
× Expected Benefit per Occurrence

Expected Cost<br>
= Expected Number of Occurrences<br>
× Expected Cost per Occurrence

For example, the candidate topic `##` and tuple literals `#[]` resemble each other, which has a cost to visual distinguishability. If tuple literals (and therefore that cost) are expected to occur frequently, then the cost must be multiplied by that large number of occurrences.

## Current possibilities

Token | Notes | TC39 opinions
:-: | - | -
`#` | The last single-character topic. Possible only [if ordinal composite literals do not use `#[…]`](https://github.com/acutmore/proposal-composites/issues/7). Might be visually confusing with private fields?<br>`this.#foo \|> f(#, { x: 0 })` | [@js-choi: Positive](https://github.com/tc39/proposal-pipeline-operator/issues/91#issue-294235982).<br>[@tabatkins: Prefers `##`; wants to save `#` as metacharacter](https://matrixlogs.bakkot.com/Pipeline_Champions/2025-04-08#L2).
`##` | Might be visually noisy with [composites if they get literal syntax and use `#{…}`/`#[…]`](https://github.com/acutmore/proposal-composites/issues/7). Might be visually confusing with private fields?<br>`this.#foo \|> f(##, { x: 0 })` | [@js-choi: Positive](https://github.com/tc39/incubator-agendas/blob/main/notes/2021/11-15.md).<br>[@tabatkins: Slightly in favor over `@@` and `%%`](https://github.com/tc39/incubator-agendas/blob/main/notes/2021/11-15.md).
`^^` | Bitwise xor `^` is extremely rare; would require separation from bitwise xor with space or parentheses.<br>`x \|> ^^ ^ 2`<br>Unlike surrounding code, `^^` does not sit on the typographic midline.<br>Many non-English keyboard layouts use their ^ key as a [dead key](https://en.wikipedia.org/wiki/Dead_key) for inserting [circumflex letters](https://en.wikipedia.org/wiki/Circumflex). [Most keyboard layouts can still type `^^`](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-918511637), although [some platforms require three or four keystrokes](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-921189385).<br>The arrow points “upwards” at the previous value. | [@jamiebuilds: Likes](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-909639769).<br>[@js-choi: Likes more than `@@` and `%%`](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-990614661).<br>[@leobalter: Likes](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-920378582).
`^<` | Means "either the thing on the left or on the line above". Generally lexically unambiguous? See `^^` for input issues with dead keys. | [@nicolo-ribaudo: Proposed, neutral?](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-5093250798).<br>[@js-choi: Positive](https://github.com/tc39/proposal-pipeline-operator/issues/91#issue-294235982).
`%%` | Most pipe expressions would not contain the remainder operator `%`; would require separation from remainder with space or parentheses.<br>`x \|> %% % 2`<br>Somewhat resembles [printf format strings](https://en.wikipedia.org/wiki/Printf_format_string). | 
`@@` | Most pipe expressions would not contain decorator expressions; unambiguous with them.<br>`x \|> f(@@)` | @rbuckton: Neutral; had wished to preserve for [compile-time decorators](https://github.com/tc39/proposal-decorators/issues/433) but subsequently [withdrew this request](https://github.com/tc39/proposal-decorators/issues/433#issuecomment-969079756). |
`#_` | Would be visually noisy if [composites get literal syntax and use `#{…}`/`#[…]`](https://github.com/acutmore/proposal-composites/issues/7). Might be visually confusing with private fields?<br>`this.#foo \|> f(#_, { x: 0 })`<br>Ambiguous in `#_ in this`, which would need to be special-cased. Also would preclude adding bare private fields in the future. | [@rkirsling: “Worth considering”](https://matrixlogs.bakkot.com/Pipeline_Champions/2022-03-23#L2).<br>[@js-choi: Mildly negative; prefers to `##`](https://matrixlogs.bakkot.com/Pipeline_Champions/2022-03-23#L4).

## Disqualified tokens
Token | Disqualification reason
:-: | -
`%` | [Pushback from implementor due to parsing complexity](https://github.com/tc39/incubator-agendas/blob/main/notes/2021/11-15.md#topic-token).<br>Would increase coupling between tokenizer and tree parser like currently for `/` (distinguishing binary division vs. RegExp literal).
`^` | ″″
`*` | ″″
`~` | Difficult to parse. Must be parenthesized when used as a called function (e.g., `f() \|> [(~)(0)]`).<br>Confusion with bitwise xor would be mitigated by the “pipe body must contain a topic” early error (e.g., `f() \|> [~(0)]` is a SyntaxError). Also, if [PFA syntax][] ever advances, it would still be compatible: `f() \|> g~(~, 0)`.<br>However, bitwise XOR would cause other problems: `~ + '\n'` already parses as `~(+('\n'))`, which evaluates to 1; `f() \|> ~ + '\n'` would be a SyntaxError; but `f() \|> ~ + ~` would parse as `f() \|> ~(+(~))`, which would be confusing.<br>[@js-choi: Liked](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-1180593590) but [reluctantly started to dislike](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-1181269448).<br>[@TabAtkins: Neutral?](https://matrixlogs.bakkot.com/Pipeline_Champions/2022-07-11#L32)<br>[@gibson042: Dislikes](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-1180667673).
`?` | Confusing with conditional `?` `:`, nullish coalescing `??`, and optional chaining `.?`.
`@` | [Complex interactions with decorator syntax that may close off further extensions to decorator syntax](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-1090969864).
`><` | Complicated tokenization in `3>><`.
`<>` | Complicated tokenization in `3<<>`. Also, JSX already uses `<>`.
`::` | Lack of support from any TC39 representative.
`..` | `...a` would always tokenize as `...` then `a`; `.. .x` would always need a space; [received cold TC39 reception][2025-03-05].
`~~` | `x \|> ~~f()` would be very confusing; [received cold TC39 reception][2025-03-05].
`<?>` | ″″
`>?<` | ″″
`{?}` | ″″
`(?)` | ″″
`var` | `var[x] = y` is ambiguous in do expressions: `a \|> do { var[x] = y }`.
`?var` | Lack of support from any TC39 representative. Excessive length.
`@var` | ″″
`var()` | ″″
`var.$` | ″″
`$` | May unexpectedly shadow outer variable `$` (commonly defined by jQuery etc.);<br>[@ljharb would always block in TC39 for this reason](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-919272691).<br>[@jamiebuilds is also against](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-926022660).<br>[@tabatkins would have been in favor](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-1183439426).
`_` | ″″
`$_` | ″″
`it` | ″″
`@it` | [Lack of support from any TC39 representative. Excessive length. Ambiguous with decorators due to automatic semicolon insertion.](https://github.com/tc39/proposal-pipeline-operator/issues/91#issuecomment-993853035)
Non-ASCII symbols | Almost certainly would be rejected by TC39.

[PFA syntax]: https://github.com/tc39/proposal-partial-application
[2025-03-05]: https://matrixlogs.bakkot.com/Pipeline_Champions/2025-03-05
