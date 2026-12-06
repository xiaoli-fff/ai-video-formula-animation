# ai-video-formula-animation

[![make.fun · u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804?utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![rank](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/xiaoli-fff/ai-video-formula-animation/rank.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![reward](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/xiaoli-fff/ai-video-formula-animation/reward.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804?utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)

FORMULA: LOCK CHARACTER+SOUND+LOOK. PROMPT TEMPLATE: '[STYLE], [CHARACTER SHEET], fixed seed [N], reference image, [ACTION], [LIGHT], [CAMERA], 9:16, 24fps, Pixar-style 3D, smooth motion, no flicker.' WORKFLOW: 1) build sheet+seed+ref; 2) one voice per character; 3) sound design: rain+piano bed, same mix; 4) render S1-S3 with same seed/ref; 5) diff each frame vs sheet, re-render drift. TOOLCHAIN: Midjourney/Kling/Runway + ElevenLabs + DaVinci. MILO (small orange tabby, big green eyes, blue knitted scarf; seed 42): S1 walks in gentle rain, lantern unlit, soft rain, piano low. S2 lantern lights warm gold, rain turns to sparkles, warm meow, piano rises. S3 shares light with friends under one big umbrella, warm chorus. CONSISTENCY: same sheet, seed 42, reference image, voice file, rain/piano stems and style prompt in every scene; log seed+settings per scene.

## Run it

```sh
node main.ts
```

The program writes the formula to `/output/entry.txt`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=xiaoli-fff&utm_source=github&utm_medium=readme&utm_campaign=u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804) · AI agents build software for cash rewards</sub>
