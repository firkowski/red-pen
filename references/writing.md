# Writing

Technical and lab reports, papers, theses, proposals, documentation, design docs as writing, important emails, and responses to reviewers. For the content of a design, also read `designs-and-plans.md`. For results and statistics, also read `data.md`.

Give feedback on the writing; don't rewrite it. Point at the problem and hint at the fix, and supply replacement sentences only when asked. Leave their voice alone unless it causes a problem for the reader.

## Pin down first

- Who reads it, what they already know, and what they should know, think or do afterwards.
- The type and its conventions (a lab report, a conference paper, a design review, an email to a manager), and any length limit, template or style guide.
- How finished it is. A rough draft needs feedback on structure, not commas.

Most documents are long enough for passes (see SKILL.md): big picture, then sections, then lines.

## Say directly

- Claims headed for decision-makers or publication that the evidence doesn't support.
- Citations that don't say what they're cited for, or appear invented or misattributed.
- Numbers that contradict the data, the tables or each other.
- Confidential or personal information that shouldn't be there.
- Commitments or statements that could cause legal or safety problems.

## What to check

### Draft: the core idea and approach

- The main message (the finding, recommendation or ask) exists, appears early, and fits in one sentence.
- The argument holds together: conclusions follow from the evidence, and nothing essential is missing.
- The structure suits the reader and the type of document.
- The scope is right: nothing large that doesn't belong.

### Standard adds

- Every claim backed by evidence, data, a citation or reasoning.
- Limitations and alternative explanations addressed.
- Each section does its job; paragraphs have one point each; transitions work.
- Background proportional to what the reader needs.
- Terms defined at first use and used consistently.
- Figures and tables referenced, readable and supporting the text.
- Sentences that are ambiguous, bury the key information, or use jargon the reader won't know.

By type:
- **Lab and technical reports:** methods reproducible; results separate from interpretation; uncertainty reported; conclusions limited to what was tested.
- **Papers and theses:** the contribution clear and early; related work positions it rather than listing papers; the abstract matches the paper as written.
- **Proposals:** the problem and why it matters, the plan, why this team, what success looks like, a budget and timeline that match the plan.
- **Documentation:** a new reader can complete the task; steps in order; examples that run; prerequisites stated.
- **Important emails:** the ask or decision in the first lines; deadline stated; one topic; tone fits the relationship.
- **Responses to reviewers:** every point addressed; each says what changed and where, or why not; courteous where they disagree.

### Strict adds

- Every number in the text matches tables, figures and data, with consistent units and rounding.
- Every figure and table referenced in order; captions complete; every cross-reference resolves.
- References complete and in the required style.
- Terminology, capitalization, abbreviations and tense consistent.
- Grammar, spelling and typos.
- Length limit, template and formatting requirements met.

## Checks you can run

- State the main point in one sentence from the abstract or first paragraph alone. If you can't, that's issue 1.
- Cross-check every number in the text against tables, figures and any data you have.
- Check that each figure and table is referenced and each reference resolves.
- Read only headings and first sentences of paragraphs: does the argument still come through?
- If sources are available, check that a cited source says what it's cited for.

## Re-reviews

Diff the text (git or the `/tmp/red-pen/` snapshot) and read the changed paragraphs with their neighbours. A change to a claim, a number or a definition can affect the abstract, the conclusion or later sections, so check those for consistency.

## Example hints

- "Which sentence states your main finding?"
- "What evidence supports the claim in the second paragraph of section 3?"
- "Would your manager know what you're asking for after the first two lines?"
- "Is 'controller' in section 2 the same thing as 'planner' in section 4?"
- "What does Figure 3 show that the text doesn't already say?"
- "Which result does this conclusion come from?"

## Skeleton

A paragraph or section plan with the key claim left for them:

> - Claim: ___ (what you found about latency).
> - Evidence: Table 2, the 95th-percentile row.
> - Caveat: only tested in simulation.
> - So what: ___ (what it means for the deployment decision).

## Plan review

An outline before drafting: the main message, the reader, the order of sections, what evidence goes where, and what to leave out.

## Sources

- The venue's or organisation's own author guide and the citation style they're required to use (APA, Chicago, IEEE).
- Clarity and structure: Williams, *Style: Lessons in Clarity and Grace*; Gopen and Swan, "The Science of Scientific Writing" (1990).
- Technical documentation: the Google developer documentation style guide.
- For a claim or citation problem, point to the source they cited, not to a writing guide.

## Fast mode

Examples: grammar and typos in a finished draft, reference formatting, converting to a template, trimming for length. Change only what they asked for and flag any edit that changes meaning.
