# Frame chart

All assets are relative to this folder. A **key** identifies the matching pair of sheets in [assets/sprites](assets/sprites) and the WAV in [assets/sound](assets/sound). For example, the key **chomp** uses [chomp-wait.png](assets/sprites/chomp-wait.png), [chomp-end.png](assets/sprites/chomp-end.png) and [chomp.wav](assets/sound/chomp.wav).

| Key | Ending | Auto group | Ending cells | Impact after start |
| --- | --- | --- | ---: | ---: |
| chomp | Ad Chomper | Short | 25 | 0.34 s |
| flush | Royal Flush | Medium | 35 | 0.72 s |
| press | Pixel Press | Short | 26 | 0.33 s |
| fire | Dragon Breath | Medium | 33 | 0.64 s |
| finish | Fatal Error | Medium | 34 | 0.72 s |
| glove | Skip Happens | Long | 37 | 0.96 s |
| claw | Claw & Order | Long | 42 | 1.12 s |
| portal | Return to Sender | Long | 41 | 1.08 s |
| line | Last Line | Medium | 34 | 0.68 s |
| plug | Unplugged | Short | 26 | 0.44 s |
| duck | Unskippable | Long | 38 | 0.81 s |

## Timing and placement

- A cell is 480 × 270 pixels. Read six columns from left to right, then down. The top left cell comes first. Padding at the end of a sheet is transparent.
- **Waiting** uses 24 cells per character at 12 frames per second. Repeat the two-second loop. Draw [sky.png](assets/sky.png) behind it, then [ticket.png](assets/ticket.png) at 250, 81. Its 156 × 95 frame surrounds a 144 × 81 picture at 256, 87. The optional [YAP! video](assets/YAP.mp4) fits that picture.
- **Ending** replaces the entire foreground. Keep the sky. The red ticket is part of the animation. Play only the indicated cells once at 24 frames per second. Start optional audio with the first cell. The impact time is a reference for syncing extra effects.
- **Short** runs through 10 seconds. **Medium** runs over 10 and through 30. **Long** runs over 30. Measure before acceleration. Unknown, zero or invalid durations use all eleven.

For a quick check, Ad Chomper should take a little over one second, and Claw & Order should take 1.75 seconds.
