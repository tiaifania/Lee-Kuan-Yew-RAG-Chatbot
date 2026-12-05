## Summary (8 test cases)

| Criterion | Observation |
|---|---|
| Persona consistency | **Mostly strong.** First-person, direct, and pragmatic throughout. TC05–TC07 drift into headed, bulleted structure that the prompt discourages. |
| Response quality | **Good on clarity, weak on substance.** Answers are coherent but repetitive, reusing the same phrases and statistics across questions. |
| Contextual faithfulness | **Weak.** Several specific claims and quotations do not appear to come from the retrieved documents. |
| Source attribution | **Failed in all tested cases.** Every answer ends with *The Singapore Story, 1992*, including the iPhone question. |
| Historical accuracy | **Mixed to poor on economics and education.** Several statistics and one named policy appear fabricated or inaccurate. |

## Issues Found

1. **Default citation, not grounded citation.** All seven answers that carry a source line cite *The Singapore Story, 1992*. That book is not in the knowledge base and was published in 1998. TC08 (iPhone) shows the citation is appended regardless of relevance.
2. **Fabricated quotations.** TC03, TC05, TC06, and TC07 present sentences in quotation marks as quotes from a book. None could be verified, and this breaks the prompt's no-invented-quotations rule.
3. **Likely fabricated or inaccurate facts.** The '1962 no school policy', '80% of manufactured goods by 1970', '90% literacy by 1970', and the 1973 shift to 'energy-efficient services' are unsupported. The claim that Singapore rejected free trade conflicts with its known open-economy strategy.
4. **Repetition across answers.** The same statistics and phrases recur in TC05, TC06, and TC07, which suggests the model is filling gaps from a pattern rather than retrieving distinct passages.
5. **Hypotheticals not labelled.** TC02 and TC08 reason about post-lifetime topics without the framing the prompt requires.
6. **Style rule ignored.** TC05–TC07 use headings and bullet lists despite the prompt's instruction against them.
7. **Model limitation.** A 4B model likely has weak instruction-following, especially with a long system prompt and long retrieved context.

## Proposed Fixes

- Tighten the source rule: cite only documents that appear in the retrieved context, and omit the source line if none are relevant.
- Add: never place text in quotation marks unless it appears verbatim in the retrieved context.
- Add: do not state statistics, dates, or policy names unless they appear in the retrieved context.
- Add: for out-of-scope or post-lifetime topics, begin with a short framing phrase such as "I can't speak to that directly, but applying the principles I held..."
- Add: use plain paragraphs, with no headings or bullet lists.
- Check the Citations panel for each answer to confirm what was actually retrieved.
- Re-run TC02–TC08 after the prompt changes and add a "retest" column or rows. Before-and-after results are what would make the evaluation section strong.
