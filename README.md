# airworlds44 | AI evaluation and tooling

I work on two questions: does a model comparison measure what it claims, and what happens when model output doesn't look the way a tool expects?

## Projects

### [Voice Eval Lab](https://github.com/airworlds44/voice-eval-lab)

A one-reader pilot gave Whisper Base.en a 7.2 percentage-point lead over Tiny.en on noisy speech. On matched clean and noisy clips from 40 LibriSpeech readers, that lead shrank to 0.84 points. The 95% reader-bootstrap interval ran from −2.04 to +3.76 points: too wide to name a winner. [See the edit counts](https://github.com/airworlds44/voice-eval-lab/blob/main/speaker-eval-report.json) or [replay the uncertainty analysis](https://github.com/airworlds44/voice-eval-lab/blob/main/speaker_uncertainty.py) without model weights or audio.

### [Venom](https://github.com/airworlds44/venom)

A Python CLI for running the same prompts across OpenAI and Anthropic models, checking responses with deterministic rules, and saving JSONL runs and HTML reports. The [example report](https://github.com/airworlds44/venom/blob/main/docs/demo-report.html) uses synthetic data to show the workflow without API calls. It's not a benchmark of either provider.

## Merged upstream

- [kev · evaluation](https://github.com/jaredpalmer/kev/pull/305): Fixed a scoring table that included unanswerable questions the paired comparison excluded. Replaying saved predictions showed that scores changed but the ranking held on the published development data.
- [RuFlo · embeddings](https://github.com/ruvnet/ruflo/pull/5316): Stopped the local loader from substituting MiniLM for a different configured model just because both produced 384-dimensional vectors.
- [Unsloth Studio · model output](https://github.com/unslothai/unsloth/pull/22799): Fixed a case where Studio discarded a valid chat title when a model put blank lines after its reasoning block. Added two regression tests.

I direct AI-assisted work on these projects. The benchmark and pull requests document what was run, what wasn't, and how to check the results.
