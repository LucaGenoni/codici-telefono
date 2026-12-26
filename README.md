# I codici del telefono

An Italian guide to the codes you type on the phone keypad: call forwarding, call waiting and voicemail.

**Open it:** https://lucagenoni.github.io/codici-telefono/

The site is in Italian, because it covers the Italian mobile operators. It is not affiliated with any of them.

## What it does

- **Guided setup.** It walks you through reading the current settings with five read-only codes, asks what you want to happen when someone calls, and prepares the codes for your operator. The page cannot read the phone's reply, so it asks you what it says.
- **List of codes.** Every code can be searched and copied, with your own numbers already filled in.
- **Simulator.** Four phones, two of them in a call, one calling and one receiving the forwarded calls. You enter a code and hear what each phone hears while the seconds pass.
- **PDF.** The same list on five A4 pages, in a [dark version](codici-telefono.pdf) and a [version for printing](codici-telefono-stampa.pdf).

The page is a single file with no libraries. The numbers you type stay on your device: a Content Security Policy blocks every network request from the page, and the numbers are kept only until you close the tab.

## How to try it

Open the link above, or download `index.html` and open it in a browser. It also works offline. On an Android phone the "Apri nel tastierino" button opens the dialler with the code already typed.

To try the simulator, open "Simulatore", choose telephone A, send `#43#` and let C call A: C hears the busy tone.

## Sources

- Codes: ETSI TS 122 030 (3GPP TS 22.030).
- Behaviour of the services: ETSI TS 122 004, 122 082, 122 083, 122 084 and 122 088.
- Tones: the ITU-T E.180 list, entry for Italy.
- Operator numbers, services and prices: mostly the operators' own pages, read on 25 and 26 December 2026. Entries marked † come partly from guides, press, forums or business pages.
- Manufacturer codes: manufacturer pages, Android source code and published tests. The ones marked "solo da guide" come from guides only.

## Limits

- No code has been tested on a real phone. A network may refuse a code or behave differently from the standard.
- Numbers, services and prices change. Check with your operator before relying on them.
- The simulator follows the standard, not a specific network. Its engine was compared with a second model on 39,925,890 scenarios without differences, but these are not all the possible sequences of actions.

## Fonts

Instrument Serif, Instrument Sans and a renamed subset of IBM Plex Mono, under the SIL Open Font License 1.1. The licences are in [`font-licenses/`](font-licenses/).
