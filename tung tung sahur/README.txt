# Chibi Character Pack

This pack contains 15 expression/pose PNGs based on the supplied chibi reference.

## Assets
- cool.png
- waving.png
- shy.png
- surprised.png
- thinking.png
- angry.png
- crying.png
- holding-heart.png
- excited.png
- relaxed.png
- peeking.png
- lying-down.png
- finger-guns.png
- sleeping.png
- love.png

## Suggested website usage
Use these as alternate character states in a reusable React component. Keep the character image contained (object-fit: contain), preserve its aspect ratio, and switch the image based on dialogue/game state. Add only subtle CSS movement (float, bounce, small entrance transitions); do not stretch, recolor, or redraw the assets.

## Important note
The source sheet was generated with a checkerboard-style preview background. The individual PNGs have had the outside checkerboard removed automatically, but inspect edges before production because small remnants may remain around complex outlines.

## Suggested Codex prompt
Create a reusable `ChibiCharacter` component using the PNGs in this pack. Support the states:
`cool`, `waving`, `shy`, `surprised`, `thinking`, `angry`, `crying`, `holding-heart`, `excited`, `relaxed`, `peeking`, `lying-down`, `finger-guns`, `sleeping`, and `love`.
Map dialogue and mini-game outcomes to suitable states. Use `cool` as the default/idle state, `waving` for greetings, `thinking` for questions, `surprised` for unexpected answers, `shy` for affectionate moments, `excited` for wins, `angry` for playful losses, `holding-heart` or `love` for sweet moments, and `sleeping` for idle/end-of-session moments. Add accessible alt text and a graceful fallback to `cool.png` if an asset is missing.
