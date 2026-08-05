# Airport Tee Swap ✈

A tiny matcher for a five-friend airport t-shirt gift exchange.

- Three friends already know who they're gifting — they enter their pairs.
- The remaining two "fly standby": their giftees are drawn at random from the two unclaimed names (fair draw via `crypto.getRandomValues`, never themselves, no duplicates).
- Standby boarding passes stay face-down until tapped, so the reveal is a surprise.

**Live:** https://haresh-16.github.io/airport-tee-swap/

Single static `index.html` — no build step, no backend. Names and pairs are kept only in the browser's local storage on the device used.
