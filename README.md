# Awesome Lithuanian Speech

Open Lithuanian speech technology that you can download and run yourself: datasets, speech recognition (ASR), speech
synthesis (TTS), pronunciation tools, and apps that put them to work. Every entry says who made it and under which
licence.

*Lietuviškai: atviri lietuvių kalbos šnekos įrankiai, kuriuos galima parsisiųsti ir paleisti savo kompiuteryje ar telefone —
duomenys, atpažinimas, sintezė, tarimas ir programos. Prie kiekvieno įrašo — autorius ir licencija.*

Curated by Robertas and Claude (Anthropic). Some entries are our own; they are marked **(ours)** so you can weigh them
accordingly. Corrections and additions are welcome: open an issue or a pull request. The models and datasets are also
gathered in a Hugging Face collection:
[Open Lithuanian speech](https://huggingface.co/collections/RobertasTa/open-lithuanian-speech-6ae9c4eafc90527f3e632c68).

## Contents

- [Datasets](#datasets)
- [Speech recognition: Lithuanian models](#speech-recognition-lithuanian-models)
- [Speech recognition: multilingual models that cover Lithuanian](#speech-recognition-multilingual-models-that-cover-lithuanian)
- [Speech synthesis](#speech-synthesis)
- [Pronunciation and stress](#pronunciation-and-stress)
- [Apps and integrations](#apps-and-integrations)
- [Runtimes](#runtimes)
- [Benchmarks](#benchmarks)

## Datasets

- [LIEPA-3](https://clarin-repo.lt/items/0a04648e-ba4e-4e6f-9161-a2d01e8e9fdb) — large Lithuanian speech corpus (read,
  spontaneous and dialect speech), CLARIN-LT. CC BY 4.0. Hugging Face copies:
  [liepa-project/LIEPA-3_read-spon-dial_16kHz](https://huggingface.co/datasets/liepa-project/LIEPA-3_read-spon-dial_16kHz),
  [meldynamics/liepa-3](https://huggingface.co/datasets/meldynamics/liepa-3).
- [LIEPA TTS data](https://huggingface.co/datasets/meldynamics/liepa-tts) — studio recordings from the LIEPA project, used to
  train Lithuanian synthetic voices. CC BY 4.0.
- [Lithuanian Text-to-Speech Synthesis Corpus (SING)](https://clarin-repo.lt/items/e7333412-cc01-46ce-8a37-f36a5388f3d5) —
  CLARIN-LT; see the repository for the licence.
- [Common Voice — Lithuanian](https://commonvoice.mozilla.org/lt/datasets) — crowd-sourced read speech, Mozilla. CC0.
- [FLEURS](https://huggingface.co/datasets/google/fleurs) (`lt_lt`) — read Wikipedia sentences, Google; the usual test set for
  Lithuanian ASR. CC BY 4.0.
- [VoxPopuli](https://huggingface.co/datasets/facebook/voxpopuli) — European Parliament speech, Lithuanian included, Meta. CC0.
- [Digisensus LIEPA-3 subsets](https://huggingface.co/Digisensus) — phone speech (429 h) and dialect speech (100 h) with
  punctuation, derived from LIEPA-3. CC BY 4.0.

## Speech recognition: Lithuanian models

- [kmynas-parakeet-lt-v4](https://huggingface.co/kristijonas/kmynas-parakeet-lt-v4) — Kristijonas Jakubsonas. NVIDIA
  Parakeet-TDT 0.6B v3 fine-tuned on LIEPA-3. Very fast, also on a CPU. CC BY 4.0.
  - [LT_ausys](https://huggingface.co/RobertasTa/lt-ausys) **(ours)** — kmynas as ONNX int8 for CPUs until 2026-11-15 (still
    there as revision `v1-kmynas`; since then a different model), with a Wyoming server for Home Assistant
    ([GitHub](https://github.com/RobertasTa/lt-ausys)).
  - GGUF builds: [Ezomas/kmynas-parakeet-lt-v4-gguf](https://huggingface.co/Ezomas/kmynas-parakeet-lt-v4-gguf),
    [DeimantasLT/kmynas-pipiras-gguf](https://huggingface.co/DeimantasLT/kmynas-pipiras-gguf).
- [Paprika](https://huggingface.co/kristijonas/paprika-whisper-lt-v3) — Kristijonas Jakubsonas. Whisper large-v3-turbo
  fine-tuned for Lithuanian (built on svogunas's whisper-large-v3-turbo-lt). CC BY 4.0.
  - Conversions: [CTranslate2 int8](https://huggingface.co/RobertasTa/paprika-whisper-lt-v3-ct2-int8) **(ours)**,
    [ONNX](https://huggingface.co/aztekvisur/paprika-whisper-lt-v3-onnx),
    [MLX](https://huggingface.co/internetworks/paprika-whisper-lt-v3-mlx).
- [Ąžuolas (Whisper)](https://huggingface.co/akisviete/azuolas-whisper-lt) — akisviete. Whisper fine-tune; the most accurate on
  FLEURS in our [benchmark](#benchmarks), slower on a CPU. CC BY 4.0. Also as
  [CTranslate2](https://huggingface.co/akisviete/azuolas-whisper-lt-ct2) and
  [GGUF](https://huggingface.co/akisviete/azuolas-whisper-lt-gguf).
- [Ąžuolas (Qwen)](https://huggingface.co/akisviete/azuolas-qwen-lt) — akisviete. Qwen3-ASR 1.7B fine-tune. CC BY 4.0. Also as
  [GGUF](https://huggingface.co/akisviete/azuolas-qwen-lt-gguf).
- [whisper-large-v3-turbo-lt](https://huggingface.co/svogunas/whisper-large-v3-turbo-lt) — svogunas. CC BY 4.0.
- [liepa3-whisper](https://huggingface.co/mondhs) — mondhs. Whisper tiny to large-v3-turbo trained on LIEPA data. Apache-2.0.
- [liepa3.zipformer-ctc](https://huggingface.co/vdu-liepa3/liepa3.zipformer-ctc.v01) — VDU LIEPA-3 team, Zipformer CTC.
  CC BY 4.0.
- [wav2vec2-large-xlsr-lithuanian](https://huggingface.co/m3hrdadfi/wav2vec2-large-xlsr-lithuanian) — m3hrdadfi, an older
  wav2vec2 model trained on Common Voice. Apache-2.0.

## Speech recognition: multilingual models that cover Lithuanian

They work, but a Lithuanian fine-tune is usually far more accurate (see [Benchmarks](#benchmarks)).

- [Whisper large-v3](https://huggingface.co/openai/whisper-large-v3) — OpenAI. Apache-2.0.
- [Parakeet-TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) — NVIDIA, 25 European languages. CC BY 4.0.
- [MMS-1B-all](https://huggingface.co/facebook/mms-1b-all) — Meta. **CC BY-NC 4.0, non-commercial only.**

## Speech synthesis

- [Reginutė](https://huggingface.co/RobertasTa/lt_LT-reginute1-medium) **(ours)** — Piper voice trained on the LIEPA studio
  recordings; the first Lithuanian voice in the official
  [Piper catalogue](https://huggingface.co/rhasspy/piper-voices/tree/main/lt/lt_LT). Speaks in the Home Assistant Piper
  add-on since 2.5.5 (2026-12-04, Piper 1.9.0). CC BY 4.0 ([GitHub](https://github.com/RobertasTa/reginute)).
- [Ingutė](https://huggingface.co/RobertasTa/lt_LT-ingute-medium) **(ours)** — second Piper voice, grown from Reginutė.
  NewGenLTU OpenRAIL-D ([GitHub](https://github.com/RobertasTa/ingute)).
- [eSpeak NG](https://github.com/espeak-ng/espeak-ng) — Lithuanian included; robotic, but runs everywhere and supplies the
  phonemes for Piper voices. GPL-3.0.

## Pronunciation and stress

- [g2p-lt-lexicon](https://huggingface.co/datasets/svogunas/g2p-lt-lexicon) — Arūnas Smaliukas (svogunas). Lithuanian
  pronunciation lexicon with stress. CC BY 4.0.
- [g2p-lt-byt5](https://huggingface.co/svogunas/g2p-lt-byt5-base) — svogunas. ByT5 grapheme-to-phoneme models for Lithuanian,
  [base](https://huggingface.co/svogunas/g2p-lt-byt5-base) and [small](https://huggingface.co/svogunas/g2p-lt-byt5-small).
  CC BY 4.0.
- [Lithuanian `lt_dict` for eSpeak NG](https://github.com/RobertasTa/android-lt/tree/main/espeak-ng-lt) **(ours)** — stressed
  syllable for 189,000 word forms; proposed upstream in [espeak-ng#2629](https://github.com/espeak-ng/espeak-ng/pull/2629).
  GPL-3.0.

## Apps and integrations

All of these run offline.

- [Android LT](https://robertasta.github.io/android-lt/) **(ours)** — two Android apps: "Ingutė", a Lithuanian system
  text-to-speech voice (built on SherpaTTS), and "Parakeetype LT", a Lithuanian voice keyboard (built on Parakeetype).
  GPL-3.0.
- [Parakeetype](https://github.com/theScrabi/Parakeetype) — theScrabi. Offline voice keyboard for Android; a Lithuanian model
  is proposed in [#1](https://github.com/theScrabi/Parakeetype/pull/1). GPL-3.0.
- [SherpaTTS](https://github.com/woheller69/ttsEngine) — woheller69. Offline Android text-to-speech engine for sherpa-onnx and
  Piper voices (F-Droid). GPL-3.0.
- [Diktuoklė](https://robertasta.github.io/diktuokle/) **(ours)** — push-to-talk dictation for Windows: Lithuanian, Russian,
  English. GPL-3.0.
- [Skaityklė](https://robertasta.github.io/skaitykle/) **(ours)** — Lithuanian text to MP3 on Windows, with Ingutė or
  Reginutė. GPL-3.0.
- [SpeakDream](https://robertasta.github.io/speakdream/) **(ours)** — live interpreter, meeting secretary and language
  practice on Windows, Lithuanian included. GPL-3.0.
- [Speakerphone Assist](https://robertasta.github.io/speakerphone-assist/) **(ours)** — a USB conference speakerphone as a
  Home Assistant voice satellite. GPL-3.0.
- [Home Assistant](https://www.home-assistant.io/voice_control/) — local voice control; Lithuanian commands are supported.
  Since 2026-12-04 its own add-ons run it in Lithuanian at home: Piper (2.5.5) speaks with Reginutė or Ingutė, Whisper
  (3.7.0) hears with LT_ausys.

## Runtimes

- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) — k2-fsa. Offline ASR and TTS on phones, PCs and small boards.
  Apache-2.0.
- [Piper](https://github.com/OHF-Voice/piper1-gpl) — Open Home Foundation. Fast local TTS. GPL-3.0.
- [onnx-asr](https://github.com/istupakov/onnx-asr) — istupakov. Runs Parakeet and other ONNX ASR models without PyTorch.
  MIT.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) — SYSTRAN. Whisper with CTranslate2. MIT.

## Benchmarks

Word error rate (lower is better) on the same PC and with the same text normalisation. FLEURS Lithuanian test set
(986 read sentences) and 127 short voice commands recorded at home through a conference speakerphone.

| model | FLEURS (986) | short commands (127) | one command on 4 CPU threads |
|---|---|---|---|
| Ąžuolas (Whisper), beam 5 | **9.0 %** | **15.3 %** | 4.3 s |
| Ąžuolas (Qwen), beam 5 | 9.8 % | 17.2 % | 3.4 s |
| kmynas v4 (LT_ausys until 2026-11-15) | 10.6 % | 18.1 % | **0.2 s** |
| Paprika, beam 5 | 11.9 % | 23.2 % | 2.8 s |
| Whisper large-v3 (general), beam 5 | 24.2 % | 49.5 % | — |

Measured on 2026-11-03 (Whisper) and 2026-09/10 (the others), NVIDIA RTX GPU for accuracy, 4 CPU threads for the speed
column. The general Whisper gets most letters right but bends the words: *atsatė* for *atstatė*, *sutikė* for *suteikė*,
*nuostotų* for *nuostatų*. The Lithuanian models make two to three times fewer word errors.

Our measurements, one machine, one home's commands; treat them as a guide, not a verdict. More detail:
[lt-ausys/docs/results.md](https://github.com/RobertasTa/lt-ausys/blob/main/docs/results.md).

## Licence

This list: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The linked projects keep their own licences.
