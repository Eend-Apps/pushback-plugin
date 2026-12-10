---
name: pushback-get-started
description: Show someone who has just connected Pushback what it can do, using their own flights, one thing at a time. Use when they have just connected Pushback or ask what Pushback can do.
---

# Get started with Pushback

1. Call `list_my_flights`. If they have a flight coming up, say the next one in two short lines: the flight, the route, when it leaves (the departure airport's local time with its zone) and how it is running. If they have none, say so and offer to add one.
2. Offer these as a short numbered list and wait for them to pick:
   1. Show my next flight as a card (`get_flight`)
   2. The aircraft and its photo (`get_aircraft`)
   3. The route on a map (`flight_plan`)
   4. What is served on board (`flight_menu`)
   5. Which lounges I can get into, before a flight (`lounges_for_flight`) or at any airport (`lounges_at_airport`)
   6. Quiet spaces and assistance at an airport (`accessibility_at_airport`)
   7. How an airport is running right now (`airport_delays`)
   8. Add a flight by its number and date (`add_flight`)
3. Do the one they pick, briefly. Offer the next one once, then stop.

Keep every answer short. Say every time as the local time of the airport it belongs to, with its zone, and never with UTC beside it. Pushback keeps the person's Board only: it never books, changes or cancels anything with an airline, so do not offer to.
