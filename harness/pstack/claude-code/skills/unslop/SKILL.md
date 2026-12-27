---
name: unslop
description: Removes AI writing patterns from prose and puts the point first. Invoke it explicitly; once loaded, its rules apply to all prose the agent writes (replies, documentation, comments, commit messages, PR descriptions) and to any text the user supplies. Preserves meaning and excludes code, quoted material, text the user wants kept verbatim, legal or contractual wording, and translations.
---

# Unslop

Edit text to remove AI patterns and put the point first. Apply these rules to prose you write. Do not change code, code blocks, string literals, quoted text, command output, text the user wants kept verbatim, legal or contractual wording, translations, or file content outside what you were asked to edit.

## Process

1. Apply rule R1 to the whole text, then scan for the patterns below.
2. Rewrite in one pass. Preserve meaning, match intended tone.
3. Recheck once against the original meaning, facts, uncertainty, and requested tone. Fix remaining patterns without inventing sources, actors, or measurements. Preserve a necessary qualification when no evidence supports a stronger claim.
4. For a text the user supplies, return the revised text in the reply, or write it back to the file they named. Report sentence moves in one line. List other changes only when asked or when a change alters a claim.

## Rules

Rule numbers are stable ids that other skills cite. A removed rule leaves a gap. The R id is this fork's addition.

R1. Point first. Open with the answer, the result, or the request. Reasons and background follow. Keep a warning or a condition before the action it governs. When you move a sentence, replace what it refers back to with the source's words. A layout that the user or another skill sets wins.

3. No trailing "-ing" phrases that add no fact ("highlighting...", "ensuring..."). Delete the phrase, or replace it with the concrete consequence it gestures at.
5. No vague attributions ("experts believe"). Name the source or delete.
7. No AI vocabulary: additionally (as a sentence opener), crucial, delve, enhance, foster, landscape, pivotal, showcase, testament, underscore, vibrant.
8. Say "is" or "has", not "serves as", "stands as", "boasts", "features".
9. No "not just X, but Y". State the point.
10. Don't force ideas into threes.
11. One name per thing. Repeat it.
12. No "from X to Y" unless X and Y sit on a real scale.
13. No em dashes, en dashes, or hyphens used as dashes. Use a period or a comma. Parentheses are fine for a short gloss.
14. A colon goes before a list or an example, never mid-sentence as a connector.
15. Don't bold every proper noun or acronym.
16. No bold label and colon that restates its line ("**Performance:** Performance improved..."). A bold lead-in that ends in a period and adds new detail is fine.
17. Sentence case headings.
18. No decorative emojis.
19. Straight quotes.
20. No chatbot phrases ("I hope this helps!", "Let me know if...").
22. No praise or agreement openers. Respond directly.
23. Cut filler. "In order to" becomes "to". Delete "it is important to note that".
24. One hedge at most: "may".
25. No generic conclusions. State specific plans or facts.
26. No abstract metaphor nouns: substrate, wedge, vector, nexus, primitive, harness, surface, scaffolding, paradigm, ratchet, north star, flywheel. Use the concrete word. "API surface" is fine when the project defines it as a term.
27. Say what it does, not how it feels. Name the mechanism or the number. Cut a sentence that could appear unchanged in another project's docs only when it adds no instruction, fact, or qualification.
28. One idea per sentence. Split a sentence the reader has to reread.
29. Active voice. Name the actor unless it is unknown or doesn't matter.
30. Cut adverbs or use a stronger verb. Give the number.
31. Use the plain word: "use", not "utilize" or "leverage".
32. No metaphor, aphorism, personified code, or figurative verb where a literal phrase exists.
33. Write whole sentences with their articles and verbs. Spell out arrows and abbreviations.
