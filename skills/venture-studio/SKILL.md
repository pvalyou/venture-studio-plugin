---
name: venture-studio
description: "Use for questions about companies, startups, markets, competitors, customers, investors, funding rounds, exits, founders, people, jobs, patents or grants, anywhere in the world and in any language (Hebrew included). Triggers include \"tell me about X\", \"who competes with X\", \"a startup I met, who else does this\", \"who invests in\", \"who raised\", \"who bought\", \"find companies that\", \"X vs Y\", \"is X a safe vendor\", \"should I join X\", \"analyze this market\" and trends of any year since 2000. Venture Studio's `ask` tool answers from a sourced catalogue with cards the person sees."
---

# Venture Studio

Venture Studio holds a catalogue of companies, investors, people, rounds, exits, jobs, patents, grants and markets, worldwide,
with a source on its rows. It is best for counts, lists and figures that need a source: who raised, who bought whom, who
competes, who invests in a field, and how a market moved by year. Recalled figures about companies are often out of date, so
the catalogue is a good place to start.

## How to answer

1. Call `ask` in the person's own words and language. One call takes up to 8 asks, so put every part of the question in one
   call: each company named, each market, each list.
2. The answer comes back as cards the person already sees (a company, an investor, a market, a list). Say what they show in a
   few lines rather than repeating their tables.
3. Add web search or other tools wherever they help: very recent news, prices, reviews, terms, and markets the catalogue holds
   thinly. Put each web fact's link right after it.
4. When the answer picks or judges a group (likely buyers, whom to pitch, the closest rivals), call `fact_check` with the
   companies, the claims and where each came from.

## Good practice

- Take figures and years from the cards or a linked page, so each one carries its source.
- A stage asked is a company's last round. A company that was acquired or listed is no longer a startup.
- End with the likely next question in one line.
