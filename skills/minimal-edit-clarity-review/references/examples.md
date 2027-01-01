# Worked examples

Use these to calibrate how light the edits should be and how generously to flag clarity.

## Example 1: basic paragraph

**Input**

> Our company have been working on new things for a long time. It really helps customers alot. They like it.

**Output**

### 1. Edited Text
Our company has been working on new things for a long time. It helps customers a lot. They like it.

### 2. Lines Needing Clarity
1. **Original line:** "Our company have been working on new things for a long time."
   - **Issue:** Vague wording ("new things," "a long time")
   - **Severity:** Medium
   - **Question for author:** What kind of new products or services, and for roughly how many years?
2. **Original line:** "It really helps customers alot."
   - **Issue:** Unclear reference ("It") and unexplained claim
   - **Severity:** Medium
   - **Question for author:** What does "It" refer to, and how does it help customers?
3. **Original line:** "They like it."
   - **Issue:** Unclear references ("They," "it") and unsupported claim
   - **Severity:** Medium
   - **Question for author:** Who are "They," and what do they like?

3 lines flagged (High: 0, Medium: 3, Low: 0) out of 3 total sentences.

## Example 2: what NOT to do (restructuring and clarity fixes)

**Input sentence:** "Being reviewed by the team, the budget was something we thought was kind of high."

**Wrong (do not do this):** "The team reviewed the budget and found it too high." → restructures, switches voice, resolves ambiguity, and changes meaning.

**Right:** Leave the structure alone. A legal edit is at most a word-level swap such as "kind of" → "fairly" (Fluency), only if it clearly improves the line. Flag the sentence:

1. **Original line:** "Being reviewed by the team, the budget was something we thought was kind of high."
   - **Issue:** Ambiguous modifier and roundabout phrasing
   - **Severity:** Medium
   - **Question for author:** Who found the budget high, the team or "we"?

If the swap is not clearly better, leave the sentence unchanged ("when unsure, leave it").

## Example 3: already-clean text

**Input:** "The meeting starts at 9:00 a.m. Please arrive ten minutes early."

**Output**

### 1. Edited Text
The meeting starts at 9:00 a.m. Please arrive ten minutes early.

### 2. Lines Needing Clarity
No unclear lines found.

(Only output "No unclear lines found" after genuinely checking: a missing location, time zone, or "which meeting?" could justify a Low flag when context is absent.)

## Example 4: engagement edits stay at word level

| Original | Edited | Legal? |
|---|---|---|
| "The results were good." | "The results were strong." | Yes, a precise word swap. Only do it if "good" is clearly vague in context. |
| "It is very important to note that sales rose." | "It is important to note that sales rose." | Yes, filler removal. |
| "Sales rose, which was great." | "Sales soared." | No. Restructures and changes meaning. |
| "We just want to help." | "We want to help." | Yes, filler removal. |

## Example 5: grammar fix that would require restructuring

**Input sentence:** "Walking down the street, the trees looked beautiful."

Dangling modifier. Fixing it means rewriting the sentence, so leave it as is and flag:

1. **Original line:** "Walking down the street, the trees looked beautiful."
   - **Issue:** Ambiguous modifier (who is walking?)
   - **Severity:** Low
   - **Question for author:** Who is walking down the street?
