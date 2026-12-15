# Hush · Workshop prompts

Open the unpacked kit in your coding tool. Paste one prompt at a time. The tool needs access to the assets folder as well as the instructions.

## Build your extension

> Help me vibe code my own ad-blocking browser extension. Read skills/build-hush/BLUEPRINT.md, skills/build-hush/FRAMES.md and ASSEMBLY.md. Create a new sibling project for the implementation. Start with a local test page, a short moving program with a visible clock, and a separate slot for the included YAP! ad. Build a Chrome Manifest V3 extension with an on/off switch, an ending picker and a local preview. Give the browser one narrow rule for that slot’s exact media request. Keep the rule off initially. Show me the permissions and what each one does. Test both settings in a temporary profile. Verify the request at the browser and server, verify the program clock keeps moving, and let the robot eat the red ticket once. A blocked request has no video to play. Keep the kit intact and give me my own source folder, a working demonstration and the measured results.

## Give the player priority

> Add a second test mode in which the player receives the YAP! spot and offers Skip partway through. Shrink the picture, use Skip as soon as it’s enabled and let the ending finish over the moving program. Keep a visible manual control if Skip fails. Record the time between the Skip cue and resumed program motion. Show separate results for blocked, skipped, played through and unavailable. Verify that a shared program timeline never jumps, a missing file never counts as a successful block and the player works with animations off.

## Adapt the design

> Help me adapt my project to a site or player I choose. Inspect its documented controls, permission needs and rules. Identify which content can be distinguished reliably and show how to allow it again. Keep the scope to the chosen site. If a program and ad share a stream, leave the stream intact. Test ordinary playback, controls, navigation, captions and undo. Summarize what works, what is uncertain and what stayed untouched.

## First build

> Build me a small offline browser demo called Hush. Read ASSEMBLY.md and skills/build-hush/FRAMES.md in this kit. Work in a new sibling folder and keep the kit unchanged. Use the supplied artwork, sounds and fictional YAP! commercial. Start with Ad Chomper on the star field. Give me Play sample, Stop and Replay. Play the sample muted, shrink it into the little ticket window and run it at up to 16×. At the end, swap the live picture for the supplied ending animation exactly once. The ticket is already drawn into the ending. Make the optional sound opt-in, support reduced motion, and keep the picture crisp on a small screen. Run it, test it and give me a working local preview. Keep the player self-contained.

## Fill the arcade

> Expand my working Hush demo to all eleven endings. Use the exact cell counts and groupings in the frame chart. Add a favorite selector, Shuffle all 11 and Auto. Give me 6, 20 and 48 second cuts of the included sample, plus a case where the duration is unknown. Pick once when each sample starts. Rotate through each group before repeating. Test all eleven, the 10 and 30 second boundaries, the unknown case and stopping during an effect. Show me the results and open the local preview.

## Make a model of my own

> Design one original 8-bit ending for my local build. Start with an unexpected consequence, like a vending machine returning a much smaller vending machine. Keep the 480 × 270 stage and the existing ticket position. Draw three poses first. Make a short looping wait and a single ending, with separate transparent sheets and a timing note. Test it with the supplied fictional sample. Use the existing format so I can keep it beside the other eleven.

## Test the finished model

> Test the local player using only files next to the build. Check that the length used at the start stays fixed, the right ending runs once, sound stays off until selected, Stop releases playback, and repeated starts leave no extra animations. Try a phone-size window and reduced motion. Confirm that the build makes no external requests. Fix any failures and summarize what you actually verified.
