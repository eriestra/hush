# Assembly guide · Hush Kit 01

![Exploded view of the Hush robot, with its antenna, eyes, teeth, boots and accessories arranged on model kit frames](art/assembly.png)

## 01 · Lay out the parts

You need a browser, a coding tool that can read local files and an empty folder for your build. The [extension blueprint](skills/build-hush/BLUEPRINT.md) covers the browser and blocking rules. This page covers the artwork and timing. To start with the animation alone, use the [player prompt](PROMPTS.md#first-build).

For a fast first build, start with [Ad Chomper](media/endings/01-chomp.mp4). The background stays still, the robot taps a foot, the ticket disappears into its mouth and a heart floats up.

## 02 · Set the stage

Find the [assets](skills/build-hush/assets). The stage measures **480 × 270 pixels**. All positions start from its upper left corner.

| Layer, back to front | Placement | What to do |
| --- | --- | --- |
| Star field | 0, 0 | Fill the stage with [sky.png](skills/build-hush/assets/sky.png). |
| Waiting character | 0, 0 | Loop 24 cells from [chomp-wait.png](skills/build-hush/assets/sprites/chomp-wait.png) at 12 frames per second. |
| Framed ticket | 250, 81 | Place [ticket.png](skills/build-hush/assets/ticket.png) at its original 156 × 95 size. |
| Optional moving picture | 256, 87 | Fit the [YAP! sample](skills/build-hush/assets/YAP.mp4) inside the 144 × 81 ticket window. |

Scale all layers together. Keep the edges crisp. Each animation sheet has six columns of 480 × 270 cells. Read across each row, starting at the top left.

## 03 · Time the bite

First try the plain red ticket for two seconds. At the end, remove the ticket and the waiting character together. Leave the sky in place. Play the first **25 cells** of [chomp-end.png](skills/build-hush/assets/sprites/chomp-end.png) once at **24 frames per second**. The red ticket is already part of this animation. A second ticket will look like leftovers.

For sound, start [chomp.wav](skills/build-hush/assets/sound/chomp.wav) on the first frame of the ending. The bite is timed into the sound. Leave sound off until someone chooses it.

## 04 · Add a moving ad

Start the fictional spot full-size, shrink it into the ticket window over about a third of a second and let it run muted at up to 16×. Use its actual end or the chosen sample cut to start the ending. The full 48-second spot takes around three seconds at 16×.

In the reel, YAP! follows the action. The reusable sheets switch to a red ticket as the ending begins. This gives every build the same timing without capturing a video frame.

When a browser rule blocks a request, there’s no picture to shrink. Use the red ticket immediately. If a Skip control is available, let the program resume as soon as it works. The character can finish over the moving picture. Give the viewer a way to turn the animation off.

## 05 · Add the other ten

Use the [frame chart](skills/build-hush/FRAMES.md). Give each ending a button, plus two choices.

- **Auto** uses the original length of the sample when available. Up to 10 seconds gets a quick gag, over 10 through 30 gets a longer setup, and anything longer gets the full performance. Unknown lengths use the whole set.
- **Shuffle all 11** cycles through a shuffled set. Start a fresh set when it runs out and avoid repeating the last pick immediately.

Choose once at the start. The countdown should never change the cast halfway through a scene.

## 06 · First flight

- Play 6, 20 and 48 seconds in Auto. Compare each choice with the [frame chart](skills/build-hush/FRAMES.md).
- Play the unknown-length sample. Confirm it can choose from the full set.
- Stop a sample, then immediately start another. Only one character and one sound should be active.
- Test with sound off and reduced motion on. Keep a still frame and a short completion message available.
- Check that the longest title fits on a phone, then try a keyboard.

The player should run locally with only the included files. To use the idea in another project, start with media you control and check the rules of any service you connect.
