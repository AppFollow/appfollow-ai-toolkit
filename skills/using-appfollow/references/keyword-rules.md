# Keyword rules

Shared by the keyword skills (`aso-audit`, `keyword-tracking`). Each skill says where it applies them.

## Competitor-name filter

1. **Brand part.** The text of a title before the first ":", " - ", " – ", " — " or "|", trimmed. With
   none of these, a rival's brand part is the title's first word, or its first two words when the first
   is a named ignored word ("The Quiet" for "The Quiet Hour"). A short first word stays: "Qo" for "Qo
   Sleep". The app's own is in item 2.
2. **The app's own name.** Its brand part when the title has a separator. Otherwise, the shortest
   leading part of the title that, written with or without spaces, is a tracked term the app ranks 1 to
   10 for: "Lumoqi" for "Lumoqi Meditation & Sleep" when the app ranks #1 for "lumoqi". With no such
   term, the title's first word, or its first two words when the first is a named ignored word.
3. **Brands.** The app's own name, every competitor in the collection (`list_apps`, free), every app a
   store search shows at #1 for its own name, and any rivals the skill finds in search.
4. **Match.** Ignore case, spaces and punctuation, and read "&" as "and". A term carries a brand when:
   - it contains the words of a brand's **full title** as consecutive words once the named ignored words
     are removed from both, when the title has two or more words left, whatever its brand part: for a
     rival titled "Thistle: Meditation & Sleep", "thistle meditation sleep" and "thistle meditation and
     sleep app" carry the brand and "thistle guided meditation sleep" does not. Item 5 still holds: a
     full title made only of ordinary words is not a brand;
   - it contains a **name** anywhere, once spaces are removed from both. A name is a brand part of
     two or more words, or one word that is not an everyday word of the market's language: "dream
     tide app", "dreamtide" and "dreamtideapp" carry "Dream Tide". A one-word name under 3 letters matches only as a whole word of the term. A name written as one word that
     joins everyday words ("BetterRest") matches only written together ("betterrest"); the spaced
     phrase ("better rest") is ordinary words;
   - ignored words aside, it is only an **everyday-word** brand part (one dictionary word, such as
     "Serene") that is not an ordinary word (item 5), and that app ranks 1 to 3 for it in a search or in
     its keyword list. Otherwise, and in
     any longer term that is not a full title above ("serene sleep sounds"), an everyday word is just a
     word.
5. **Ordinary words are not brands.** A brand part or full title of two or more words made only of
   ordinary words is not a brand. Ordinary words: the app's own words (Relevance, item 1) outside its
   own name, words in 3 or more titles of one search's top 10 (once searches have run), and ignored
   words. The app's own name is never an ordinary word. For a meditation app, "Daily Meditation App" is
   not a brand.
6. **Mixed alphabets.** A term mixing letters of two alphabets, such as a Latin word spelled with a
   Cyrillic "а", is removed as junk.
7. **Suggested words.** A suggested word is checked through the term it came from: it is allowed when
   that term carries no brand. A word already in the app's own text is never removed for matching a
   rival's brand.
8. **Example.** For a rival titled "Hushvane: Sleep & Meditation", "hushvane", "hushvane app",
   "hushvaneapp" and "hushvane sleep & meditation" are removed and "meditation" stays.

## Relevance

1. **Own words.** The words of the app's title, subtitle and pasted keyword field.
2. **Relevant term.** A term someone looking for this app could type: it names what the app is or
   does, or a need it serves. Judge it from the app's title, subtitle, store category and the terms it
   ranks 1 to 100 for. Not relevant: another category's activity, an unrelated topic, or a run of
   names.
3. **Example.** For "Lumoqi Meditation & Sleep" with the subtitle "Daily journal & timer", "stress
   relief", "breathe" and "sleep sounds" are relevant; "meditation app yoga workout", "relax banking"
   and "cbt dbt visual meditation hum" are not.
4. **Suggested words.** A word comes only from a relevant term that carries no brand. A word that is not
   in the own words or in a term the app ranks 1 to 100 for must appear in at least two relevant
   terms. The report names the terms each new word comes from, so the owner can check it fits the app.

## Term in the text

A term is in the text when each of its words appears as a whole word in the title, the second field or
the pasted keyword field, ignoring case (the words may sit in different fields). "&" reads as "and", and
a plural ending in "s" matches its singular. Ignored words: words under 3 letters, and the named ignored
words "a", "an", "and", "the", "for", "with", "app", "apps", "free", "best", "good", "top". They need no
place in the text and are never suggested. A term made only of ignored words, such as "ai", must appear as a whole word.

## Keyword list health

From the app's keyword list; no extra call.

1. **Coverage.** The tracked terms, and the share ranked in the top 100.
2. **Title terms.** Tracked terms with one or two of the app's own words outside its own name, named
   ignored words aside, and no other word, that carry no brand ("meditation", "sleep meditation",
   "meditation app"), each with its rank or "not in the top 100". A short word such as "ai" or "vr"
   counts as a word unless it is a named ignored word (Term in the text), so "ai meditation" is a title
   term only when "ai" is one of the app's own words.
3. **Noise.** Tracked terms that carry another app's name or are not relevant: their count, with up to
   10 examples. For the noise count, when in doubt a term is relevant. With a keyword-tracking log, the
   verdicts follow Noise verdicts below.
4. **Poor list.** Noise is over 10% of the list, or more than 100 noise terms. Coverage alone never makes a list
   poor: a new app ranks for few terms whatever it tracks. A healthy list has noise under 10%.
5. **Full noise list.** Every noise term on the keyword-list pages read goes in the findings evidence,
   so the owner can remove them.

## Noise verdicts

Whether a term is relevant is a judgment, and judging the same list twice gives different answers. A
keyword-tracking log keeps each verdict (`tracked_terms`, `noise_terms`, `user_kept`), so with a log the
noise count changes only when the list, a known rival brand or a verdict changes. The keyword-tracking skill
writes these fields; the audit reads them and never changes a verdict.

1. **Kept verdicts.** A term keeps the verdict the log holds: a term in `noise_terms` stays noise, and a
   term in `tracked_terms` but not in `noise_terms` stays kept. Relevance is never judged again for a
   term the log holds; only terms not in `tracked_terms` are judged.
2. **Brands.** The competitor-name filter is a fixed rule, but it needs the store searches for its
   ordinary words. On a keyword-tracking full review, it runs on every kept term not in `user_kept`: a
   kept term that carries another app's brand becomes noise (reason `brand`), and the report names the
   brand and the terms. The app's own name is never noise here. The audit takes the log's verdicts as
   they are, so both skills count the same noise for the terms the log holds, on the keyword-list pages each one read. A check-in runs no searches, so it judges new terms
   for relevance only and leaves rival names to the next full review.
3. **The user decides, and wins.** Only the user turns noise back into kept, and the brand check in item 2
   is the one rule that makes a kept term noise. A term the user says is not noise
   goes into `user_kept` and leaves `noise_terms`, and no rule makes it noise again; a term the user
   calls noise goes into `noise_terms` with the reason `user` and leaves `user_kept`.
4. **Leaving the list.** A term no longer tracked leaves `tracked_terms`, `noise_terms` and `user_kept`.
5. **No verdicts yet.** Without a log, or with a log that has no `tracked_terms`, every term is judged.

## Small app

1. **Definition.** Fewer than 100 installs in a 28-day store-console window when the skill has that
   data; without it, fewer than 50 ratings in total (`list_apps`).
2. **Suggestions.** For a small app, suggested terms leave out popularity above 50 and put the lowest
   difficulty first. Popularity and difficulty of a term not tracked yet come from the candidates'
   `research_keywords` read; a score still computing (`scoreStatus` `pending`) shows "not yet known". Rank
   candidates by relevance and by how many sources suggest them.
