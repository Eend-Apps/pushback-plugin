---
name: find-missing-flights
description: Find flights in booking emails that are not on the person's Pushback Board yet, and add them once they say yes. Use when the person asks to find or add flights from their email or booking confirmations.
---

# Find missing flights in booking emails

Pushback never reads anyone's mail. The emails come from the person: pasted into the chat, or found with a mail connection they have asked you to use for this.

1. Gather the booking emails the person points you to (confirmations, e-tickets, itineraries, seat or schedule changes, cancellations). Skip fare sales and reminders with no booking in them. Keep the date each email was sent.
2. For each booking email, call `parse_booking` with the booking part of the email as `text`.
3. Call `check_bookings` once with every result: each email's `sent` date, `subject`, and the `flights` and `cancellations` that `parse_booking` returned (up to 25 emails a call).
4. Show the person, briefly: flights missing from their Board, flights with a seat, cabin or booking reference to fill in, anything where the email differs from the Board, and flights an email cancelled that are still on the Board. Say each time as the airport's local time with its zone.
5. Add, fill in or remove only what they say yes to: `add_flight` with each `item`, `set_seat_and_booking` for a seat or reference, `remove_flight` with `confirm: true` only for a flight they asked to remove.

Removing a flight only stops Pushback tracking it. Nothing here books, changes or cancels a ticket with an airline.
