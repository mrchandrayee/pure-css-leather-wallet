# Pure CSS Leather Wallet

A runnable recreation of the uploaded 11.5-second video.

## Source-visible content reproduced
- Heading: `PURE CSS` and `LEATHER WALLET`
- Brown leather wallet with a stitched front pocket
- Three partially inserted cards: GOLD, PLATINUM, SIGNATURE
- Member names and card-number text visible as examples
- Wallet balance: `$18,450` / `Available Balance`
- Eye icon and small AV wallet mark
- Black background with subtle grid
- End screen: `COMMENT "AV" 👇` and `FOLLOW FOR MORE UI IDEAS 🚀`

## Implementation
- HTML and CSS only — no JavaScript.
- Layered card elements with gradients, chip details and shadows.
- Leather pocket shape, dashed stitch outline and curved pocket top.
- CSS keyframe animation lifts the cards in sequence.
- Responsive layout for narrow and wide screens.
- `prefers-reduced-motion` support.

## Run
```bash
python3 -m http.server 8000
```
Open http://localhost:8000

## Source extraction accuracy
The video shows an HTML/CSS code preview, and some CSS declarations and HTML class names can be read, including `.wallet`, `.wallet-back`, `.gold-card`, `.platinum-card`, `.signature-card`, `.pocket`, and `.stitch`. The tiny editor text is not fully legible, so this project recreates the visible result and animation rather than claiming to be a byte-for-byte copy of the creator's complete source.
