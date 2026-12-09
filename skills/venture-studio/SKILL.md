---
name: venture-studio
description: "Use for questions about companies, startups, markets, competitors, customers, investors, funding rounds, exits, founders, people, jobs, patents or grants, anywhere in the world and in any language. Triggers include \"tell me about X\", \"who competes with X\", \"a startup I met, who else does this\", \"who are X's customers\", \"how much did X raise and from whom\", \"who invests in\", \"most active seed funds in climate\", \"who raised\", \"who bought\", \"biggest exits this year\", \"find companies that\", \"X vs Y\", \"is X a safe vendor\", \"should I join X\", \"who should I pitch\", \"analyze this market\", \"how big is the drone delivery market\", \"jobs at AI startups in Berlin\", \"who holds patents on lidar\", \"grants for medical devices\", \"founders who left Google to start a company\" and trends of any year, as \"VC trends 2016\" or \"is seed down\". Venture Studio's `ask` tool answers from a sourced catalogue with cards the person sees."
---

# Venture Studio

Venture Studio holds a catalogue of companies, investors, people, rounds, exits, jobs, patents, grants and markets, worldwide,
with a source on its rows. It is best for counts, lists and figures that need a source: who raised, who bought whom, who
competes, who invests in a field, and how a market moved by year. Recalled figures about companies are often out of date, so
the catalogue is a good place to start.

## How to answer

1. Call `ask` in the person's own words and language. One ask is most often enough: a company's card already holds its
   profile, and its buttons open the rest. Add asks in the same call only for a second subject or a part the question is
   about, up to 8.
2. The answer comes back as a card the person already sees, with buttons for more. Say what it shows in a few lines rather
   than repeating its tables, and point to a button where the person may want more.

## What one ask gives

| Ask | What comes back | Buttons on the card |
|---|---|---|
| A company: "Upwind", or its site "upwind.io" (surest) | What it does, sectors, headquarters, founded, employees, status, raised, last round, valuation, business model, latest moves | Founders, Executives, Board, Funding, Acquisitions, Latest news, Competitors, Customers, Partners, Products, Patents, Open roles, Tech stack, Web presence, Suppliers, Compliance, Market |
| An investor: "Cyberstarts" | Investments by year, median round, portfolio companies, co-investors, exits | Investments, Co-investors, Partners, Latest news, Web presence |
| A person: "Assaf Rappaport" | Roles, education, companies founded, investments | Investments, Founded with |
| A company's market: "Upwind market" | The company card opened on its Market part: the market the catalogue placed it in (CNAPP for Upwind), research firms' sizes, growth, the leaders they name, drivers and barriers | The company's other buttons. No Market button means no market placed: ask the market by name |
| A field: "cloud security" | Overview with figures, leaders, markets, latest rounds and exits | Tabs: Market, Leaders, Sectors, Funding, Exits, Hiring, Patents, News |
| A field's tab: "cloud security news", "fintech funding in israel last month" | That tab whole, with the field's figures | The other tabs |
| A list: "cyber startups in israel" | Companies with what each does, raised and last round, and what they share | More rows, the map |

Ask a part of a record only when the question is about that part ("Upwind competitors", "Upwind funding"). For "their
market", ask "<company> market" rather than a field word of your own.

## Then decide what else the question needs

1. Get the facts first. Read each answer, and its read_as, before the next step.
2. A question about data (who raised, how many, who bought, who competes, which investors) is answered by the cards. Stop
   there when they answer it.
3. Ask again only for what the question needs and the answer lacks, or in other words where read_as is not what you meant.
4. Add the web where the question goes past data: why something happened, how a product works or compares, what people say
   about it, prices and terms, or news from the last few days. Put each web fact's link right after it.
5. When the answer picks or judges a group (likely buyers, whom to pitch, the closest rivals), call `fact_check` with the
   companies, the claims and where each came from.
6. Take every figure and year from the cards or a linked page, so each one carries its source. A stage asked is a company's
   last round, and a company that was acquired or listed is no longer a startup.
7. End with the likely next question in one line.
