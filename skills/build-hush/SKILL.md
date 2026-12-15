---
name: build-hush
description: Assemble or test a Hush Vibe Kit ad-blocking extension or standalone player with the supplied pixel art, sound effects and fictional YAP! ad. Use when the builder asks for Hush, its browser extension blueprint, a local blocking test, a player preview, or animation choices based on ad length.
---

# Build Hush

Read [FRAMES.md](FRAMES.md) before laying out the stage. Resolve assets relative to this skill folder. Keep the original kit intact. Create the implementation in a separate local workspace or in the project the builder identifies.

## Choose the build

For an ad blocker, follow [BLUEPRINT.md](BLUEPRINT.md). Start with one exact media request on a local test page, verify both settings and show that the program keeps moving. Separate blocked, skipped and played-through outcomes. A failed network request alone proves nothing. Finish the joke independently of playback. Include a permission summary and a way to turn the feature off.

For a standalone animation or player preview, start below. Both builds use the same art and timing. Only shrink a moving sample if it actually loaded. For a blocked request use the included red ticket.

## Assemble a first run

1. Check that the assets folder contains the sky, ticket, sample, 22 sheets and 11 WAVs. Build the player preview with the bundled media. Keep it self-contained so the animation can be tested independently.
2. Assemble Ad Chomper first. Follow the layer order, dimensions and frame counts in the chart. Scale the stage as a unit with crisp pixels.
3. Start on user input. Mute the fictional sample, shrink it into the picture window over about 0.3 seconds and request up to 16× playback. Use the actual media position for a short cut and the ended signal for a full run. Honor supported rates if the browser limits speed.
4. On completion, remove the sample, border and waiting character together. Play the ending on the same sky once. Start its matching sound on the first cell only if enabled. The red ticket is part of each ending sheet. Finish with “Gone is fun!” and a replay option.

## Assemble the full set

- Offer all eleven named choices, Auto and Shuffle all 11. Use the chart for the names, frame counts and length groups. Select once per run. Shuffle within the chosen group without replacement and avoid immediate repeats when refilling.
- Provide 6, 20 and 48 second sample choices. For an unknown duration, use a 20 second cut and withhold its duration from the chooser.
- Enable Stop throughout playback. Stop, replay and navigation must cancel pending animation, release media and silence effects. Keep audio off by default. Under reduced motion, use a still and a brief completion message.
- Keep playback controls keyboard accessible. Make the current selection and outcome readable without relying on color or sound.

## Verify the model

Run the result locally. Check every ending, exact boundaries at 10 and 30 seconds, invalid lengths, rapid restart, sound off, reduced motion and a phone viewport. Verify that no third-party resources load. Report actual test results and provide the working private preview and output location. Keep the build out of the kit and leave publishing to the builder.
