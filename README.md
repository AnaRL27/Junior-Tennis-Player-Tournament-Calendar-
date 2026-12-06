# Junior ITF Tournament Scheduler 

## The Plan

**Who will use it.** Junior tennis players (18 and under) and their parents or coaches who plan a year of ITF tournaments. The platform's purpose is to help junior tennis players plan their travel and budget for the year. There is a strategy behind choosing which countries to go to depending on the time of year, the surface of the courts, and whether you want to challenge yourself and play a level up or build confidence and play a level down. Another important aspect is budgeting, making sure you plan your expenses properly according to your schedule. The person outside this course who will try it is my former college teammate, who planned their junior tournament travel the old-fashioned way, by searching through many different websites.

**What they choose or type, and what they see.** They filter the 2026 ITF junior calendar by level (J30 to J500, Junior Grand Slams, ITF Junior Finals), gender, surface, month and country. Or they type a sentence like "I'm a girl, I can spend $6,000, I want J100 to J200 clay events in Europe this summer." They see the matching tournaments in a table with an estimated cost for each trip, a chart of cost by country, and a running total for the tournaments they pick.

**Real data.** The tournaments table holds the real 2026 ITF World Tennis Tour Juniors calendar, which my Python script loads from the ITF calendar (https://www.itftennis.com/en/tours/world-tennis-tour-juniors/). Each row is one event: name, dates, city, country, level, gender and surface.

**Tables and how they connect.** tournaments (real) and country_costs (generated: estimated flight, hotel per night and food per day for each country). They join on country, so each tournament gets an estimated budget.

**AI step.** A model reads the sentence the player types and pulls out their gender, budget, levels, surface, region and months. Those values go into the SQL query as parameters, so a player can just describe their season instead of setting every filter.
Write your plan here and commit it before any code.

## How to use it

1. Open this folder in a terminal.
2. `uv sync`
3. `uv run marimo run <your-notebook>.py`, with the path to your notebook in place of `<your-notebook>.py`, angle brackets included.
