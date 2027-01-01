# Deeper catalog of AI tells

Use this after `structures.md` and `words-and-phrases.md`. Each entry: what it looks like, why it is a tell, the fix.

## Inflated significance
An ordinary fact dressed as pivotal. Keep the fact, drop the dressing.
- Before: "The institute was established in 1989, marking a pivotal moment in the evolution of regional statistics."
- After: "The institute was established in 1989 as part of a wider move to decentralize government work."
- Stock "challenges and outlook" sections and "the future looks bright" paragraphs: cut. End on the last concrete fact.

## Shallow -ing phrases
- Before: "The temple is painted blue, green, and gold, symbolizing bluebonnets and the Gulf, reflecting the community's deep connection to the land."
- After: "The temple is painted blue, green, and gold to evoke bluebonnets and the Gulf."

## Sales language
- Before: "Nestled within the breathtaking region of Gonder, the town stands as a vibrant hub with a rich cultural heritage."
- After: "The town is in the Gonder region of Ethiopia."

## Borrowed authority
- Before: "Experts believe it plays a crucial role in the regional ecosystem."
- After: name who, or state the measurable fact ("It averages about 15 centimeters wide").

## Vague connection
- Before: "He is associated with the orchestra."
- After: "He founded and conducts the orchestra." (only if you know the relationship)

## Writing about the document instead of its subject
Cut: what a section replaced (outside change logs and release notes), how the text was assembled ("compiled from", "anything unconfirmed is flagged"), and layout the reader can already see ("the table below compares"). Keep a source credit the reader can follow and any caveat that changes what they should do.
- Before: "This function was added to replace the previous approach, which caused O(n²) performance."
- After: "This function uses a hash map for O(1) lookups."

## Heading restated in the first sentence
A heading followed by a one-line paragraph that repeats it ("## Performance / Speed matters."). Cut the repeat.

## Knowledge-limit guesses
- Before: "Details about her early life are not publicly available. She likely grew up in a middle-class household."
- After: "The sources say nothing about her early life." (or omit the section)

## Writing for the wrong reader
A reply in a thread re-explains background the other person already has, so the decision arrives last. Lead with the decision. Keep only the reasoning that would change whether the reader agrees, plus any link needed to act. Leave diagnosis and proof for the ticket or doc. Act on this only when you can see the surrounding conversation or the text is clearly a reply; otherwise ask or leave it.
- Before: a paragraph restating the bug, the query, the numbers, then "so I'd open a separate ticket."
- After: "Agreed, this is a workaround. I'd rather keep this PR account-specific and open a separate ticket for the shared-code fix and the backfill."

## Why these happen (use for judgment calls)
- Staging: the sentence signals importance instead of adding a fact.
- Rhythm by rule: triads and dashes everywhere.
- Inflation: ordinary facts dressed as pivotal or expert-backed.
- Formatting by rule: bold and title case on every item.
- Leftovers: chat wrappers and drafting moves never meant for the reader.
- Wrong reader: background rebuilt for someone who already has it.
Word habits shift with every model release. The structural habits persist, so they take priority over word lists.
