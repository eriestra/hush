# Hush · Ad blocker blueprint

**Give me my video back as soon as you can. The duck can finish on its own time.**

Use this brief with a coding tool to build your own browser extension. The first build has one job. Block a specific test ad while a program keeps playing. Then decide which parts belong in your version.

## What the viewer sees

| What happened | What the player does | What Hush can show |
| --- | --- | --- |
| The browser blocked the ad request | The program keeps moving | A red ticket gets eaten. There is no ad frame to show. |
| The player offered Skip | Use the enabled control, then confirm the program resumed | The character finishes over the program. |
| The ad played through | Restore the original playback settings when the break ends | A miniature picture can disappear into the animation. |
| A file was missing or playback failed | Leave the program usable and show the failure | No victory animation or credit for a block. |

The Hush reels use the third row with a fictional commercial. Use the first row for the blocking test. Give the viewer an instant, quiet option with no animations.

## Draw the workbench

1. **Program.** Make a local test page with a moving picture and a clock that counts upward. A short original clip with a visible timer makes pauses easy to spot.
2. **Ad slot.** Give a separate media element its own address on the local test server. Serve [YAP!](assets/YAP.mp4) there. A button should request the ad once. Use a different address for the program and for the sample preview.
3. **Extension.** Ask for Chrome Manifest V3 with a small popup. Include an off switch, a choice of ending and an optional preview. Start with the test rule off. Make the control reflect the browser’s actual setting.
4. **One rule.** Use Chrome’s [declarative request rules](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest). Match the exact local ad URL, the test page’s initiating host and the media resource type. Exclude every other request, including the address of the same file in the preview. An enabled ruleset and a confirmed match are different things.
5. **One result.** Have the test page or the extension’s page component display the outcome. Use the test runner to verify a blocked request in the browser and compare it with the local server’s request count. A generic error, a timeout or a cached response is insufficient evidence. If the UI cannot verify a match, say “Unavailable.”
6. **One ending.** Read the [frame chart](FRAMES.md). Start with Ad Chomper and [the ticket](assets/ticket.png). A finished animation must release its canvas and sound. Give the player all keyboard and pointer input.

## Run a fair test

Start each run with a fresh request. Disable caching for the test media and reload the test page after changing the rule. Otherwise the video element can reuse the clip it already has. Test in a separate browser profile. Keep everything local.

| Change one thing | Evidence to look for |
| --- | --- |
| Rule off | YAP! loads and plays. The server sees a media request. |
| Rule on | The browser reports the block. Zero matching requests reach the server. The program clock advances. |
| Same file at the preview address | The preview still plays with the rule on. |
| Rule off again | YAP! loads again without reinstalling anything. |
| Wrong address or server error | The program keeps moving. No success message appears. |
| Animation disabled | The rule has the same effect. The player returns immediately. |

## Add the moving miniature

Use a second test in which the ad loads. Start with the program playing. Save its time, volume, mute state and rate. Offer a Skip button partway through the break. As soon as the control works, return the program to its previous position and rate. Verify that the program moves before the animation finishes. A stalled or rejected Skip request leaves the manual control accessible.

For a separate finite ad clip, experiment with faster muted playback. If a program and an ad share one timeline, keep its position intact. Pick one ending from the original ad duration, if known, and keep it until the break ends. Unknown durations can draw from all eleven. Never hold the viewer for the punchline.

## Make it yours

Choose the sites and behavior explicitly. Ask your coding tool to explain each [browser permission](https://developer.chrome.com/docs/extensions/develop/concepts/declare-permissions) and keep access as narrow as the feature allows. Store settings on the device. Leave viewing history, account data and recordings out of the design. Check the rules of each service before adapting the model. A local test establishes only what happened on that test page.

Try a completely different ending, a tiny progress bar or absolute silence. What would you keep after a month?
