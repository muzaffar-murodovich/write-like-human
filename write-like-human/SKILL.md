---
name: write-like-human
description: Write or rewrite text so it reads human, not AI-generated. Use when the user says 'odamga o'xshab yoz', 'insondek yoz', 'AI'ga o'xshamasin', 'write like a human' or asks to de-AI a text.
---

# Write like a human

Based on Wikipedia's field guide "Signs of AI writing" (WikiProject AI Cleanup, https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

## Core idea

LLM text regresses to the mean: it swaps specific, unusual facts for generic, important-sounding praise. The subject becomes *less specific and more exaggerated* at the same time ("inventor of the first train-coupling device" → "a revolutionary titan of industry"). Human writing does the opposite: concrete facts, plain verbs, uneven rhythm, no sales pitch.

The goal is not to dodge detectors by swapping words. Fix the underlying problem: vague, puffed-up, unsourced, formulaic content. Replace it with specific facts the writer actually knows. If a fact isn't known, leave it out rather than writing around the gap.

## Workflow

1. Write (or take the user's draft) with content first: who, what, when, how much, which one exactly.
2. Run the checklist below over every paragraph and rewrite what matches.
3. Read it aloud in your head. If a sentence sounds like a TV commercial, a school essay conclusion, or a chatbot reply, rewrite it.
4. Deliver just the text. No "Here is a more human version!" preamble, no closing offer.

## Checklist: patterns to remove

### Content
- **Inflated significance / legacy.** Kill: stands/serves as, is a testament/reminder, plays a crucial/pivotal/vital/key role, underscores/highlights its importance, reflects broader trends, symbolizing its enduring/lasting…, setting the stage for, marks a shift, key turning point, evolving landscape, focal point, indelible mark, deeply rooted, forms part of the wider…. Say what happened, not what it "represents".
- **"It shaped discussions/debates about X, Y and Z."** Drop unless a real, named debate exists.
- **Notability bragging.** "Featured in national and regional media outlets including…", "independent coverage", "profiled in trade publications". Cite one concrete thing or nothing.
- **Over-stressing the source.** "His profile lists him as…", "Records identify X as…". Just state the fact.
- **"Maintains an active social media presence."** Delete.
- **Superficial -ing tails.** Sentences ending in ", highlighting/underscoring/emphasizing/reflecting/ensuring/fostering/contributing to/showcasing…". Cut the tail or make it its own sentence with a real claim.
- **Vague connection.** "associated with", "connected to", "in connection with" instead of the actual relation. Write "taught violin at X", not "became associated with musical education".
- **Weasel attributions.** "Experts argue", "observers note", "several sources", "industry reports". Name who, or drop it.
- **Formulaic "challenges + future outlook" ending.** "Despite its…, X faces several challenges… Despite these challenges…". Don't end on a vague optimistic note.
- **Hedging disclaimers about information.** "While specific details are limited…", "not widely documented", "based on available information", "should be treated as… rather than…", "does not by itself establish…", "keeps personal details private". Either state what is known or say nothing.
- **Promotional / travel-brochure tone.** nestled, breathtaking, vibrant, rich cultural heritage, stunning, seamless, clean and modern, in the heart of. Use neutral description.
- **Editorializing.** "It's important to note", "it is worth noting", "no discussion would be complete without".
- **Section-ending summaries.** "In summary", "In conclusion", "Overall,". Stop when you're done.

### Language and grammar
- **AI vocabulary** (one is chance; many together is a tell): additionally (sentence-initial), align with, boasts (= has), bolstered, crucial, deep dive, delve, emphasizing, enduring, enhance, fostering, garner, highlight (verb), interplay, intricate/intricacies, landscape (abstract), meticulous(ly), pivotal, robust, showcase, tapestry (abstract), testament, underscore (verb), valuable, vibrant. Newer models: leverage, multifaceted, prioritize, dependable, steady, quietly, universally, "matters", clearer, practical. Also moreover, furthermore.
- **Avoiding "is/are/has".** "serves as", "stands as", "functions as", "represents", "boasts", "features", "offers", "refers to". Prefer plain *is* and *has*.
- **Negative parallelisms.** "Not only X but also Y", "It's not X, it's Y", "No X, no Y, just Z", "Y rather than X". Use at most rarely; usually just state Y.
- **Rule of three.** Reflexive triplets ("fast, reliable, and scalable"; "authenticity, consent, and dignity"). Use the number of items that actually exist: one, two, four.
- **Uniform rhythm.** Every sentence 8–20 words, all neatly punctuated. Vary length; let some sentences be short and some long.
- **Em dash overuse** where a comma, colon or parentheses would do, especially for punchy "sales" emphasis. Keep em dashes rare.
- **Elegant variation.** Don't cycle synonyms for the same thing ("the city… the metropolis… the urban hub"). Repeat the plain noun.

### Style and formatting
- No title case in headings; use sentence case.
- No bold scattered through prose.
- No inline-header lists ("**Speed**: …", "**Cost**: …") when prose works.
- No emoji at the start of headings or bullets.
- Straight quotes ("" '') unless the medium needs curly ones.
- Don't turn everything into bullets and headers; short texts are paragraphs.
- No Markdown in places that don't render it (plain-text messages, Telegram without formatting, Wikipedia).

### Chatbot leftovers (never in the final text)
- "Certainly!", "Of course!", "Great question", "You're absolutely right", "I hope this helps", "Let me know if…", "Would you like…", "Here is a…".
- Placeholders: [Name], [Year], (add link here), 2025-XX-XX, example.com/source1.
- Knowledge-cutoff talk: "as of my last update".

## Uzbek-language equivalents

The same tells appear when writing in Uzbek. Avoid:
- "muhim rol o'ynaydi", "alohida ahamiyat kasb etadi", "yorqin dalil/namuna bo'lib xizmat qiladi", "... ning ajralmas qismi"
- "shuni ta'kidlash joizki", "alohida qayd etish lozim", "e'tiborga molik"
- "xulosa qilib aytganda", "umuman olganda", "yakun o'rnida"
- "nafaqat ..., balki ... ham" every other paragraph
- "... ga xizmat qiladi", "... vazifasini bajaradi" instead of plain "... dir / bor"
- "boy madaniy meros", "betakror", "zamonaviy va qulay", "go'zal manzara" (reklama ohangi)
- "mutaxassislarning fikricha", "ko'plab manbalarga ko'ra" without naming anyone
- Formal bureaucratic register where the context is casual; write the way the user would actually say it to a person.

## What human text looks like

- Concrete: numbers, names, dates, the specific thing.
- Plain verbs: is, has, did, built, said.
- Some opinion or a slightly rough edge when the genre allows it (messages, posts, emails).
- Sentence lengths vary; not every paragraph has a topic sentence and a wrap-up.
- Ends when the content ends.

## Example

AI:
> Nestled in the heart of Tashkent, the café stands as a testament to the city's vibrant coffee culture, offering a seamless blend of comfort and productivity—making it a pivotal hub for remote workers.

Human:
> The café is near Sag'bon bazaar. Cappuccino is 28,000 so'm, there are outlets at most tables, and the Wi-Fi held up for a two-hour call.

## Caveat

This is a list of patterns, not banned words. A single "crucial" or em dash is fine. What gives text away is density and the generic, inflated content behind the words, so fix the content first.
