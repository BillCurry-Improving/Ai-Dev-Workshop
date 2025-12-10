# Intro to AI for Dev Notes

## Slide 12

### Context in Windsurf
Yes, open tabs are automatically included in context, along with several other sources.

### Default Context Sources
Windsurf's Cascade automatically considers:

- **Current file and other open files** - These are prioritized as they're often highly relevant to your current work
- **Entire local codebase** - Indexed automatically, with relevant snippets retrieved by Windsurf's RAG (retrieval-augmented generation) engine
- **Past actions and intent** - Cascade builds understanding from your editing patterns and terminal activity

### Additional Context Features
- Pro users get expanded context lengths, increased indexing limits, and higher limits on custom/pinned context
- Teams/Enterprise can index remote repositories across multiple repos
- @-mentions allow you to explicitly reference specific files, conversations, or other context
- Knowledge Base (Teams/Enterprise only) enables pulling in Google Docs as shared team context

The system uses an optimized RAG approach to construct relevant, context-rich prompts, which helps reduce hallucinations and improve code suggestions.

## Slide 22
### INVEST Criteria


- **Independent**
The story should be self-contained and not depend heavily on other stories. This makes prioritization and implementation easier.


- **Negotiable**
A user story is not a rigid contract; it should be open to discussion and refinement during backlog grooming and sprint planning.


- **Valuable**
The story must deliver clear value to the end user or stakeholder. If it doesn’t provide value, it shouldn’t exist.


- **Estimable**
The team should be able to estimate the effort required to complete the story. If it’s too vague or complex, break it down.


- **Small**
The story should be small enough to be completed within a single iteration (usually 1–2 weeks). Large stories should be split into smaller ones.


- **Testable**
There must be clear acceptance criteria so the story can be verified. If you can’t test it, you can’t confirm it’s done.