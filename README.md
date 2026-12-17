# Trayce's Dog Grooming: demo website

Concept site for **Trayce's Dog Grooming**, 3010 Williams Dr #226 (Williamsburg Village), Georgetown, TX 78628 ((512) 869-2544).
Plain HTML/CSS/JS, no build step.

## The pitch (pain points it fixes)
- No price list → prices by dog size (small / medium / large / XL) with example breeds.
- Only way to book is calling → appointment request form (dog, breed, size, service, date).
- A perfect 5.0 hidden on Google → review wall and counters.

## Real vs. guessed
| Item | Source |
|---|---|
| Name, address, phone, 5.0 / 25 reviews, solo groomer | Google Maps, Dec 2026 |
| All prices and size bands | **Guess**: typical Central Texas ranges. Confirm |
| Hours ("by appointment") | **Guess** |
| Review quotes | Placeholders. Pick real ones with the owner |
| Before/after photos | Placeholders. Pull from Google/Facebook when available |

The form is a demo and sends nothing. Wire it to a real endpoint and validate on the server before launch.
Young Serif + Figtree (self-hosted, OFL). Strict CSP, accessible tabs and form, reduced-motion support.
