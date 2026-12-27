# Pocket TTS French for Core ML, with the Estelle voice

A French text-to-speech pack for iPhone and Mac, made for use with [FluidAudio](https://github.com/FluidInference/FluidAudio). FluidAudio doesn't list this small French model; the pack has the shape of its 6-layer packs (such as `italian`) and loads in their place. The files are in the [releases](../../releases). A release has no folders, so `--` in a file name stands for `/`.

## Where it comes from

- **Model:** [Pocket TTS](https://huggingface.co/kyutai/pocket-tts-without-voice-cloning) by Kyutai, `languages/french`, revision `1e08e6a23401048648a9fdcfde2f89348215c2a7`. CC BY 4.0.
- **Core ML version:** built from `v2.1/german` of [pocket-tts-coreml](https://huggingface.co/FluidInference/pocket-tts-coreml) by FluidInference. CC BY 4.0.
- **Voice:** `estelle`, from the recording `unmute-prod-website/developpeuse-3.wav` in [kyutai/tts-voices](https://huggingface.co/kyutai/tts-voices), offered by Kyutai as CC0. The voice file is Kyutai's own, unchanged.

## What was changed

- The weights of FluidInference's German Core ML pack were replaced with those of Kyutai's French model.
- The weights were reduced to 8 bits.
- The pack's other voices and its voice encoder were left out, so it can't imitate voices.

Kyutai and FluidInference did not make or endorse this version.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please keep the credits above when you pass it on.
