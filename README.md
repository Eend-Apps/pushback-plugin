<p align="center"><img src=".claude-plugin/icon.png" width="128" height="128" alt="Pushback logo: PB on two yellow flap tiles"></p>

# Pushback

[![mcptry](https://mcptry.com/badge/app.thepushback/pushback)](https://mcptry.com/servers/app.thepushback/pushback)

Your flights, live, in Claude. Pushback is a flight tracker for people who fly a lot. This plugin connects Claude to your Pushback Board so you can ask about your flights in your own words and add the ones you already have.

## What you can ask

- "What's the gate for my flight tomorrow?"
- "Is QF1 running late?"
- "Show me the aircraft on my next flight."
- "Which lounges can I get into before my flight to Singapore?"
- "What lounges can I use at Sydney?"
- "Is there a quiet space at Singapore airport?"
- "Here's my booking email. Add these flights to Pushback."
- "How is Heathrow running right now?"
- "Was my flight late enough to claim compensation?"

Every time is the local time of the airport it belongs to, with its zone.

## What is in this plugin

- **The Pushback MCP server** at `https://thepushback.app/mcp` (remote, streamable HTTP). Its tools read the flights on your Board, look flights up, read a booking email you give it, add a flight you already have, keep your seat and booking reference, remove a flight from your Board (only when you ask), and show seat maps, menus, routes, aircraft, lounges, what airports and airlines publish for travellers who need help (quiet spaces, the Sunflower lanyard, assistance) and airport delays. Some answers come with a card drawn in the chat.
- **Two skills**: `pushback-get-started` (a short tour using your own flights) and `find-missing-flights` (compare booking emails you give Claude with your Board and add what is missing once you say yes).

## Not legal advice

What Pushback says about compensation or refunds for a delayed or cancelled flight (EU261, UK261, Canada's APPR, the US refund rule) is general information about passenger rights, not professional legal advice. Every amount is one you *may* be owed: the airline decides, and the regulator can be asked after that. Any claim letter is a draft you check and send yourself.

Pushback never books, changes or cancels a ticket. Adding a flight tracks one you already have. Removing a flight only stops tracking it, and Claude asks you first.

## Sign-in

You need a Pushback account. The first time a tool needs your Board, Claude opens Pushback's sign-in page (`pond.eend.app/api/connect`, run by eend, the company that makes Pushback). Sign in and press Allow. You can remove an assistant at any time on the same page, and its key stops working at once.

## What it sends and where

- Claude sends each tool call (for example a flight number and date, or the text of a booking email you asked it to read) to `https://thepushback.app/mcp`, which answers from Pushback's own service.
- Cards drawn in the chat load pictures from `pond.eend.app` (airline liveries), `t.plnspttrs.net` (credited aircraft photos from Planespotters.net), and, for the 3D seat map and route globe, `cdn.jsdelivr.net`, `fonts.googleapis.com` and `fonts.gstatic.com`. Cards fetch no data.
- The plugin runs nothing on your computer and holds no keys of its own.

## Privacy

Pushback's privacy policy is at https://thepushback.app/privacy. It covers what we collect (the flights on your Board, and the requests an assistant sends us), why, who we share it with, how long we keep it, and how to reach us. We never receive your chats, only the requests the assistant sends.

## Support

hello@eend.app · https://thepushback.app/support
