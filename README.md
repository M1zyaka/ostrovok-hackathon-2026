# о! Поехали · Ostrovok Hackathon 2026

Our team built a trip planner that works in Telegram. Travelers can describe a trip in a text or voice message, compare up to three options, and change their plans without starting over.

## My contribution

I handled data parsing and built both parts of the Telegram experience.

- **Telegram bot** — Travelers describe their plans in chat, answer follow-up questions, and receive reminders for the itinerary they choose.
- **Telegram Mini App** — Travelers compare hotels, routes, and estimated costs side by side. They can open hotel photos and review the full itinerary before choosing a trip.

The bot and Mini App share a trip plan through the same API. A date change in chat updates the options in the Mini App.

## Example trip

> Find a direct flight from Moscow to Antalya for two people, seven nights, under ₽250,000 including the hotel.

The bot asks for any missing details, such as departure dates. The Mini App then shows how each option fits the budget, including transfers and extra charges. To try different dates, the traveler can simply reply “Move the trip two days later.”

The hackathon demo uses simulated prices and availability. Checkout creates a sample order without charging the traveler or making a reservation.

**Telegram stack** · TypeScript · React · Telegram Bot API · Cloudflare Workers · D1

[Team repository](https://github.com/ostrovok-hackathon-2026/megateam) · Private, access required
