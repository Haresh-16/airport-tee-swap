# Airport Tee Swap ✈

Async gift-exchange matcher for a five-friend airport t-shirt swap.

**Flow:** create a board with the five names and mark the three who already know who they're gifting → send everyone one link → each person taps their name and sets a PIN on first visit → the three "pre-booked" friends file their pairs from their own devices, whenever → the instant the third entry lands, the two standby friends are drawn automatically (fair draw via `crypto.getRandomValues`, no self-gifting, no duplicates) → each person signs in and sees **only their own** boarding pass.

**Stack:** GitHub Pages (static hosting) + Firebase Realtime Database free tier (shared state). Security rules (`firebase.rules.json`) make every record write-once: PINs can't be replaced, filed pairs can't be edited, the draw can't be redone. Giftee claims are transactional, so two people can never pick the same person. Reads require knowing the unguessable room link.

`classic.html` is the original single-phone version for when all five are in one room.

**Live:** https://haresh-16.github.io/airport-tee-swap/
