# Wan AI online: HappyWan and Wan 3.0 by Alibaba, no GPU needed, plus prompts

Wan is Alibaba's family of video models. Wan 2.1 and 2.2 are open source and many people run them on their own GPU. Wan 3.0 (24 August 2026) makes clips of up to 30 seconds with sound but has no public weights. HappyWan (early December 2026) goes up to 45 seconds, from text, from a start and end photo, or from up to 10 reference photos.

**[Try Wan 3.0 and HappyWan on Viralio →](https://viralio.ro/en/ai/wan?utm_source=github&utm_medium=repo&utm_campaign=wan-ai-guide)** · one account for 100+ AI models · free account with 10 credits, no card

## Wan 3.0 and HappyWan at a glance

| | |
|---|---|
| Max length | 45 s (HappyWan), 30 s (Wan 3.0) |
| Max resolution | 1080p |
| Sound | Native |
| Price on Viralio | From 0.5 credits per second |
| Also on Viralio | Wan 2.7, 2.6, 2.5, 2.2, 2.1 and Wan 2.7 Image |

Prices as of December 2026; the current ones are always shown in the app before you generate and on the [pricing page](https://viralio.ro/en/pricing?utm_source=github&utm_medium=repo&utm_campaign=wan-ai-guide).

## How to use Wan 3.0 and HappyWan online

1. Create a free account on [viralio.ro](https://viralio.ro/en/?utm_source=github&utm_medium=repo&utm_campaign=wan-ai-guide) (Google or email code, 10 credits, no card).
2. Open the [Wan 3.0 and HappyWan page](https://viralio.ro/en/ai/wan?utm_source=github&utm_medium=repo&utm_campaign=wan-ai-guide) and click **Generate**, or pick Wan 3.0 and HappyWan in the studio.
3. Paste a prompt from below, choose the format and quality. The cost appears before you press Generate.
4. Download the result, or find it later in your library.

## Prompts you can copy

### Two characters from references (HappyWan, 30 s)

```text
The character from @img1 walks into a busy café, orders a coffee and sits by the window next to the character from @img2, they talk and laugh, it's raining outside, handheld camera following them, café sounds, 9:16
```

### Nature (16:9)

```text
Waterfall in a tropical rainforest, mist, sunbeams through the foliage, slow-moving water, cinematic 1080p, sound of water and birds, 16:9
```

### Product from a reference (Wan 3.0)

```text
Use the product photo as a reference: a coffee maker on a marble countertop, steam rising, a hand presses the button and coffee pours into the cup, macro camera slowly pulling back, sound of pouring coffee, 9:16
```

## Tips for Wan 3.0 and HappyWan

- Refer to reference photos as @img1, @img2 in the prompt.
- Wan 2.1 1.3B runs on an 8 GB GPU if you want to self-host; for Wan 3.0 and HappyWan there are no public weights.
- Use the cheaper older Wan versions for drafts.

## The prompt formula

A prompt that works has five parts, in this order:

1. **Subject**: who or what, with 2–3 concrete details.
2. **Action**: what happens, in order, with one clear motion.
3. **Setting and light**: where, time of day, light source.
4. **Camera**: shot size and one camera move (tracking, orbit, push in, drone).
5. **Format and sound**: aspect ratio (9:16, 16:9, 1:1), style, and what we hear.

More templates: [ai-video-prompts](https://github.com/ViralioAI/ai-video-prompts).

## FAQ

**Do I need a GPU or ComfyUI?**  
No. The whole Wan family runs in the Viralio video studio.

**Is it on the free account?**  
Wan video starts from the Starter plan; the free credits work for images, Wan 2.7 Image included.

**Can I use it from Claude or Claude Code?**
Yes, with the [Viralio MCP connector](https://github.com/ViralioAI/viralio-mcp).

## Other model guides

[Veo 3.1](https://github.com/ViralioAI/veo-3-1-guide) · [Kling AI](https://github.com/ViralioAI/kling-ai-guide) · [Seedance 2.5](https://github.com/ViralioAI/seedance-2-5-guide) · [Nano Banana 3](https://github.com/ViralioAI/nano-banana-3-guide) · [Runway Gen-4.5](https://github.com/ViralioAI/runway-gen-4-5-guide) · [GPT Image 2](https://github.com/ViralioAI/gpt-image-2-guide) · [MiniMax H3 (Hailuo)](https://github.com/ViralioAI/minimax-hailuo-guide)

## About Viralio

[Viralio](https://viralio.ro/en/?utm_source=github&utm_medium=repo&utm_campaign=wan-ai-guide) is an AI studio for content creators, made by CABA FAMILY S.R.L. (Romania). One account and one credit balance for 100+ AI video, image and voice models, with the cost shown before you generate. Interface in English, Romanian, French and Spanish. Free account with 10 credits, no card; paid plans from €10/month ([pricing](https://viralio.ro/en/pricing?utm_source=github&utm_medium=repo&utm_campaign=wan-ai-guide)).

We don't train our own foundation models and we are not affiliated with Wan's maker: the models come from Google, Kuaishou, ByteDance, Alibaba, OpenAI, Runway, MiniMax and other labs. Viralio is the single account, the price before you generate and the tools around them.

- Website: https://viralio.ro/en/?utm_source=github&utm_medium=repo&utm_campaign=wan-ai-guide
- Examples on Hugging Face: https://huggingface.co/spaces/viralio/ai-video-image-examples
- All guides: https://github.com/ViralioAI
