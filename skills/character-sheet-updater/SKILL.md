---
name: character-sheet-updater
description: Update a character reference sheet using a new story chapter. Takes the previous sheet plus a chapter (fanfiction or original fiction) and returns a complete revised sheet reflecting what changed, such as relationships, knowledge, abilities, injuries, possessions, status, and new characters. Use whenever the user shares a chapter and a character sheet and asks to update, refresh, sync, or revise the sheet, or says things like "update my characters after this chapter", "new sheet from this", or "what changed for them". Also use if they ask to build a first sheet from a chapter. Do NOT use for expanding, proofreading, or critiquing the chapter itself.
---

# Character Sheet Updater

Produce the next version of a character sheet: what is true about each character at the end of this chapter. The sheet is used later to expand and check chapters, so a wrong entry spreads into future writing. Record only what the text supports.

## Who reads the sheet
- `chapter-expander` writes thoughts, gestures and dialogue to fit it. Sheet entries override canon, and canon fills any gap.
- `minimal-edit-clarity-review` checks behaviour, speech, thoughts, feelings, appearance, age, abilities, relationships, history and timeline against it.

So:
- A canon character's lasting change must be written down, or the expander will fall back to canon. If a character returns to canon, say so in the entry rather than leaving the old difference.
- Keep voice, history and timeline entries up to date too, including how a character speaks to particular people.
- Note which chapter the sheet is current to, and what caused a major change, so the review can tell growth from out-of-character behaviour.
- Use the author's own draft where possible. If the chapter was expanded by AI, ask about details that may have been added in expansion before recording them.

## Inputs
- The chapter (pasted or uploaded).
- The previous sheet. If it is missing, ask for it, unless the user wants a first sheet.

Read both completely before writing. If there are several chapters, apply them in story order.

## Keep the author's sheet
- Keep the same format, headings, field names, order, and wording style.
- Carry every unaffected entry over unchanged. Never drop or compress anything because this chapter didn't mention it.
- Add a new field only if an important change fits nowhere else.
- For canon characters, a sheet may list only differences from canon. Keep it that way, and don't fill in canon facts.

## What to update
- Relationships and how each side feels (these can differ)
- Knowledge: what they learned, wrongly believe, or still don't know
- Secrets: who now knows
- Abilities, limits, injuries, health
- Age, appearance, title, role, home, location, possessions
- Goals, fears, promises, unresolved tensions
- Lasting shifts in personality or speech
- New characters who are named or likely to return (fill only what the text shows)
- Deaths and departures (mark the status, keep the entry)

## Deciding what counts
- **Clear and lasting** (shown or stated): update the sheet.
- **Temporary** (a mood, a fresh wound, current location): record it only in a current-state field. Add "Current state" to a character if needed, and clear items the chapter resolves.
- **Replaced facts:** write the new state, keeping the old one briefly if it matters, e.g. "Allies (enemies until Ch. 7)".
- **Contradictions or possibly out-of-character behaviour:** don't change the sheet. It may be a draft slip or deliberate. Ask the author.
- **Hints and subtext:** don't record as fact. Ask, or leave out.
- **Flashbacks, dreams, lies, rumours:** don't treat as present fact. A flashback can add backstory. A lie belongs under who believes it.
- If you don't know the chapter number, write "this chapter".

## Output
1. The **complete** updated sheet, ready to paste into the next session. Save it as a file in the same format as the original (Markdown if it was pasted) when file tools are available. No change markers inside it.
2. In the reply, **What changed:** one line per change, as `Character, field: old → new (the moment in the chapter that shows it)`.
3. **Needs your call:** contradictions and ambiguities as short questions. Omit if there are none.

If nothing changed, say so and return no new sheet.

## Check before returning
- Every character and field from the old sheet is still there.
- Every change appears under "What changed" and traces to the chapter.
- Nothing was invented or guessed.
- Unresolved contradictions are still as the old sheet had them.
