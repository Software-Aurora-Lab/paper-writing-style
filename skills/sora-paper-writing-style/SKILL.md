---
name: sora-paper-writing-style
description: Writing conventions for research papers, from Joshua Garcia’s Software Aurora (SORA) lab. Use whenever drafting, editing, or reviewing text for a research paper, supplement, rebuttal, or response letter, including LaTeX, even if the request does not mention style. Covers sentence mechanics, sentence openers, clear references, precise naming, and how to mark edits for co-authors.
---

# Paper-writing style

Conventions for research papers, written by Joshua Garcia for the Software Aurora (SORA) lab at the University of California, Irvine. Apply them on the first draft, so that a co-author does not have to correct them afterward. They cover prose in the paper, the supplement, and letters to editors and reviewers. They do not cover code, tables of numbers, or text quoted from other sources, which stays as the source wrote it.

Each rule below gives the reason for it, since a rule that is understood is applied correctly in cases the examples do not cover.

Citations, how a paper is framed, and what to check before submission are covered in the companion skill `sora-paper-review-standards`.

## Mechanics

Check each of these against the finished text.

- **Em dashes are closed up**—no space before or after. In LaTeX, write `word---word`. This rule is about em dashes only: Leave hyphens and en dashes (`--` in number ranges such as 10--20) as they are, and do not turn one into an em dash.
- **Quotation marks are curly.** In LaTeX, write ``` ``text'' ```, never `"text"`.
- **Oxford comma, always:** “parsing, analysis, and reporting,” not “parsing, analysis and reporting.”
- **Compound modifiers are hyphenated** when they come before the noun: open-source system, real-world program, safety-critical scenario. After the noun, no hyphen is needed (“the system is open source”).
- **Capital after a colon when a full sentence follows.** When a list or a phrase follows, keep it lowercase.
  - Full sentence: “The result is surprising: Most failures occur before the first test runs.”
  - Phrase: “We use three machines: two servers and a workstation.”
  - Run-in headings count too: “\textbf{Imperfect inputs:} The input may itself be defective.”

## Sentence openers

- **No sentence begins with a coordinating conjunction** (And, But, So, Yet, Or, Nor). Delete the conjunction, join the clause to the previous sentence with a comma, or use a word such as “however” inside the sentence.
  - Not “Yet existing tools miss these bugs.” Instead: “Existing tools, however, miss these bugs.”
- **No sentence begins with “Because.”** Put the claim first and the reason second, so that the reader meets the main point before its justification.
  - Not “Because the tool uses its own parser, we first validate that parser.” Instead: “The tool uses its own parser, so we first validate that parser.”

## Clear references

A reader should never have to work out what a word points to.

- **A noun follows “this,” “that,” “these,” and “those.”** A bare “this” makes the reader reconstruct the idea it stands for.
  - Not “This is why the check covers every link.” Instead: “This requirement is why the check covers every link.”
  - Not “This reduces the search space.” Instead: “This pruning step reduces the search space.”
- **Every “it” has one possible antecedent.** When several nouns sit between the pronoun and what it refers to, repeat the noun. Repetition that keeps the meaning clear is better than variety. An “it” that continues the grammatical subject of the previous sentence, as in a run of parallel sentences about the same tool, is clear and needs no change.
- **A definite noun phrase points to something already named.** “The constraint” is unclear if no constraint has been introduced.

## Precision

- **Name things by their real names.** Write the venue, tool, dataset, or document in full on first use (“IEEE Transactions on Software Engineering,” not “the journal”).
- **Add the specific type to a generic noun.** “Test generators,” not “generators”; “bug bounty programs,” not “programs,” wherever the bare noun could mean several things.
- **Do not rank or compare without support.** If nothing in the paper or a cited source supports “more than” or “less than,” state both factors without ranking them.
- **Keep numbers, counts, and time spans exact and consistent.** A number in the abstract must match the tables, and a phrase must not contradict a date or count given elsewhere.
- **Avoid repeating a verb or phrase within a few sentences.** Replace one of the two with a synonym that is not already nearby. Technical terms are exempt: Once a term names a concept, keep using that term.
- **Describe what was done accurately.** Do not inflate a contribution (“the first,” “comprehensive”) beyond what the evidence shows, and do not understate real work.

## Marking edits

- **Wrap each substantive edit in a highlight macro**, one per author with its own color, so that co-authors can see what changed. Keep the macro on only the changed words.
- **Turn the highlighting off before submission**, and confirm that no colored text remains in the PDF.
- **Do not rewrite a co-author’s paragraph wholesale** to fix style. Make the smallest change that fixes the problem, since a full rewrite hides what changed and can alter the meaning.

## Check before handing text back

1. Em dashes closed up; no hyphen or en dash turned into an em dash.
2. Quotation marks curly.
3. Oxford comma in every series.
4. Compound modifiers hyphenated before the noun.
5. Capital after a colon when a full sentence follows; lowercase for a list or phrase.
6. No sentence opening with And, But, So, Yet, Or, Nor, or Because.
7. A noun after every “this,” “that,” “these,” and “those.”
8. Every “it” has one possible antecedent.
9. Numbers consistent across the abstract, text, tables, and conclusion.
10. Edits wrapped in a highlight macro.
