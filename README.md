# о! Поехали · Ostrovok Hackathon 2026

We built an AI travel assistant for the Ostrovok Hackathon. It takes a text or voice request, asks about missing details, and suggests up to three trips based on the traveler’s budget and preferences. If the dates or budget change, the assistant can revise the itinerary without asking the traveler to start over.

## My contribution

My main contribution was bringing the AI assistant to Telegram. I built the **Telegram bot** for text and voice conversations and the **Mini App** for comparing hotels, routes, and estimated costs side by side.

I connected both to the same API so travelers can switch between chat and the Mini App without losing their trip details. I also worked on parsing travel data.

## Example trip

> Find a direct flight from Moscow to Antalya for two people, seven nights, under ₽250,000 including the hotel.

The bot asks for any missing details, such as departure dates. The Mini App then shows how each option fits the budget, including transfers and extra charges. To try different dates, the traveler can simply reply “Move the trip two days later.”

The hackathon demo uses simulated prices and availability. Checkout creates a sample order without charging the traveler or making a reservation.

**Telegram stack** · TypeScript · React · Telegram Bot API · Cloudflare Workers · D1

[Team repository](https://github.com/ostrovok-hackathon-2026/megateam) · Private, access required
