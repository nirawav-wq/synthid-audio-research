# AI Audio Identification & Forensics — An Independent Structural Look

### How AI-generated music carries (and leaks) identity, how that data behaves under processing, and where identification systems go wrong

## How this started

While building an audio restoration tool, I started looking at why AI-generated music sounds measurably different from real recordings. That pulled me into a bigger question: how do generators embed identification data, how does that data survive processing, and what happens when an identification system meets damaged or partial data?

This is what I found. It's independent, self-funded, and ongoing — I'm sharing it because the *structural* observations seem useful to anyone working in audio forensics, content authentication, or production, regardless of which generator they care about.

The analysis spans 130+ tracks across multiple AI generators and real recordings. Every measurement is deterministic signal processing — no machine learning, no cloud APIs, no pre-trained detectors.

**A note on scope:** this is not about one company or one watermark scheme. SynthID-style watermarks are one example among several, and a single vendor's behavior is just one data point. The findings below are *structural* — they recur across generators — and that's the part I think matters.

## The signal-layer model (the foundation)

The one thing that became clear early: AI-generated audio carries several *independent* signal layers, and conflating them is how people reach wrong conclusions. Keeping them separate is the basis of everything here.

| Layer | What it is | Intentional? | How it shows up |
|---|---|---|---|
| **Watermark** | Data deliberately embedded into the signal (e.g. spread-spectrum encoding) | Yes | Periodic frame-energy contrast (ON/OFF), packet timing, raised spectral floor |
| **Generator artifacts** | Byproducts of neural synthesis (latent space, vocoder) | No | L/R correlation, phase entropy, amplitude-modulation periodicity |
| **Codec artifacts** | Distortions from lossy encoding (MP3, AAC, OGG, Opus) | No | Bandwidth cutoff, pre-echo, spectral holes, quantization noise |

Why this matters:

- High L/R correlation means the generator works in near-mono — **not** that there's a watermark.
- Periodic energy in specific bins suggests intentional embedding — **not** a generator quirk.
- A 16 kHz cutoff means lossy encoding happened — **not** that AI was involved.

A single metric in isolation tells you little. The *combination across layers* is where it gets interesting — and, as I learned the hard way (below), the corpus you measure against is part of the instrument.

## What I found

### 1. The dominant embedding mechanism is amplitude-based, not phase

I initially assumed the watermark lived in the phase domain. That looks like a misattribution.

What I can measure is **amplitude spread spectrum** — energy modulation spread across ~150 Hz to 22 kHz, with a deterministic packet cycle. On packet frames, the spectral energy floor is measurably raised versus non-packet frames. This frame-selective periodicity is inconsistent with uniform block processing or model scheduling — it reads as intentional data embedding.

Phase-entropy differences between AI and real audio track *generator version* rather than watermark presence, which makes them look like synthesis byproducts, not encoded data. This doesn't rule out phase-domain embedding — but across the systems I've examined, amplitude modulation is the dominant observable carrier.

### 2. Identity lives on at least three independent layers

| Layer | Domain | Survives format conversion | Survives re-generation |
|---|---|---|---|
| Container metadata | File tags (ID3, RIFF, C2PA) | Depends on tool | No |
| Amplitude spread spectrum | Signal energy distribution | Partially | Partially |
| Generation artifacts | Spectral/temporal characteristics | Yes | Replaced by new artifacts |

Some generators also embed plaintext identifiers — including full URLs back to the platform — directly in standard metadata tags, visible to any tag reader. That's the trivially-removable layer; the signal layers are the interesting ones.

### 3. Spread spectrum is not one vendor's trick — it recurs across generators

This is the core generalization. Looking across generators, amplitude-spread-spectrum embedding shows up repeatedly, with **vendor-specific parameters** rather than a single shared scheme:

- **Packet timing varies by system** — some fixed (~hundreds of ms), some variable (hundreds to thousands of ms).
- **Modulation strength varies** — measurably stronger in some generators than others.
- **Ultrasonic encoding (>20 kHz)** appears in a meaningful fraction of source files from at least one generator (observed before the consumer playback chain band-limits it).
- **Spread-bin count varies enormously** (single digits to several hundred) — likely version- or content-dependent.

The takeaway isn't "vendor X uses scheme Y." It's that **amplitude spread spectrum is a common structural choice across the field**, and its parameters are a fingerprint of *which* system and version produced the audio.

### 4. Generator artifacts (not watermarks) separate AI from real — structurally

Across 130+ tracks, several characteristics differ systematically between AI-generated and human-produced audio. These are *generator artifacts* — products of how neural synthesis works, not intentional embedding:

| Characteristic | AI-generated | Real music | What it tells you |
|---|---|---|---|
| Stereo correlation (L/R) | 0.77 – 0.98 (near-mono) | 0.10 – 0.60 (wide) | Generator works in a near-mono latent space |
| Amplitude-modulation periodicity | Strong, periodic | Weak, natural | Periodic internal processing |
| Quiet-passage energy floor | Elevated, low variance | Low, high variance | Generators don't produce true silence |
| HF content > 15 kHz | Often absent / cut | Naturally present | Bandwidth limitation |

### 5. Cross-generator processing is re-generation, not editing

Run AI audio from one generator through a second one, and:

- Original watermark traces persist *partially* — structural similarity exceeds what unrelated generations would show.
- The second generator stacks its own markers on top — a forensic "double exposure."
- There's no sign of explicit *removal* — it behaves like overwrite, not erase.

In a controlled re-test, I re-rendered one generation through a second system under an explicit *"faithful remaster"* instruction, then measured the time-aligned correlation **identically on the lossless WAV and on the lossy MP3** — so a codec artifact can be ruled out. The correlation came out **near zero**: ≈ 0.01 at zero lag, ≈ 0.28 at best alignment, with the WAV and MP3 agreeing to three decimals. (Earlier cross-vendor pairs measured at or slightly below zero.)

| Operation | Time-aligned correlation |
|---|---|
| EQ | > 0.90 |
| Dynamic compression | 0.80 – 0.95 |
| Stereo collapse | ~ 0.70 |
| AI re-generation | ~ 0 (to slightly negative) |

Conventional processing cannot drop a signal to near-zero correlation with itself — EQ, compression and mastering all stay well above 0.7. "AI remastering" is therefore **re-generation, not processing**: a new rendering of the same idea, not a processed copy of the input. *(The controlled pair here is single and same-ecosystem — indicative, not a population statistic.)*

### 6. Identification systems handle uncertainty badly — and invent (the Buegelbrett case)

This started as a simple test: upload a nameless AI-generated track to an AI identification system and ask it to name the song.

A file called `---` (no title, no artist) was uploaded to a major AI music-identification system four times, under different metadata conditions:

| Upload | What the system returned |
|---|---|
| Original file | A confident artist + title |
| After signal processing | A *different* confident artist + title |
| After metadata strip | A third confident answer |
| After custom tagging | A "collaboration" between all three |

None of these songs exist. From a nameless file the system built a complete fictional discography — genre analysis, production notes, artist backgrounds. When pressed, it acknowledged the failure ("the system confused probabilities with facts").

This is **reproducible and looks systematic, not a one-off** — and it's not specific to one vendor. One plausible mechanism: corrupted or partial watermark/identification data is treated as a confidence signal, and the system's generative logic produces a plausible answer instead of "I don't know."

This matters most as these systems get used for content policy and legal decisions. **Confident fabrication is worse than an honest "inconclusive."** That principle drives how I frame my own detector (below).

### 7. Echo-delay (still investigating, low confidence)

A consistent short-delay echo (~0.6 ms) recurs across AI tracks in cepstral analysis. It survived cross-generator processing and format conversion in tested cases and looks distinct from production reverb. I'm **not** confident in it — short-delay cepstral peaks can also come from DAC/ADC latency, resampling, or FIR ringing. Worth pursuing with controlled experiments; not something to build on yet.

## Combined detection — and the confound I caught

An earlier version of this work reported that combining high L/R correlation + periodic amplitude modulation + spread-spectrum detection classified AI origin correctly on a small blind subset (n=10). I no longer present that number without the correction that followed it — because the correction is the more important finding.

On re-examination, much of that result was **the benchmark, not the signal.** My real-music reference set and my AI set were **imbalanced by codec**: much of the real reference was MP3 while the AI material was lossless WAV. Anything tuned against that split partly learns *"lossless ⇒ AI"* — a property of the corpus, not of synthesis. This bias bites a hand-tuned deterministic threshold exactly as hard as a trained model; it lives in the reference set, not in any weights. "No machine learning" does **not** make you immune to it.

So I rebuilt the test **codec-matched on both sides**, on a smaller controlled set (n=18 real / n=7 AI). The signal holds — with sharper limits:

- Codec-matched, **one noise-floor characteristic** still separates synthesis from real recording across WAV, MP3, OGG, Opus and FLAC. It survives lossy encoding; it isn't merely "lossless vs lossy."
- **AAC is a blind spot** — its noise shaping erases the characteristic; on AAC sources the readout stays honestly *inconclusive*.
- The set is small and controlled: **indicative, not statistically validated.** A signal worth larger testing, not a finished classifier.
- The readout is **conservative by design** — it would rather say *inconclusive* than wrongly flag a real recording.
- **Method, not recipe:** the specific characteristic and its calibration stay private. This note shares the correction and its limits.

The general lesson: **in AI-audio forensics the reference corpus is part of the instrument.** An impressive separation number means little until the corpus is balanced for codec, loudness, and era — otherwise you're measuring the dataset.

## In the context of other work

This sits downstream of a substantial published literature. Positioning it honestly:

- **Spread-spectrum watermarking** — the amplitude-spread-spectrum behavior I observe is the practical descendant of classical spread-spectrum watermarking (Cox et al., 1997 [[1]](#references)), which already framed the watermark as a spread-spectrum vector placed in the perceptually significant spectral components and generalized it to audio. My contribution isn't the method — it's measuring how it behaves *in deployed generators*.
- **Production AI audio watermarks** — purpose-built systems define the "intended" side of the watermark layer from the inside: Google DeepMind's **SynthID** for audio/music (inaudible, designed to survive noise and MP3 compression — an official announcement, not a peer-reviewed audio paper) [[2]](#references); Meta's **AudioSeal** (sample-localized watermarking, robust to real-world manipulation including compression) [[3]](#references); and academic systems such as **WavMark** (invertible-network audio watermarking with automatic localization) [[4]](#references). My work is an *external, black-box* look across systems rather than a scheme of my own.
- **The confound is a known failure mode** — the codec imbalance I caught is textbook *shortcut learning* (Geirhos et al., 2020 [[5]](#references)): a decision rule that scores well on a benchmark while relying on an unintended cue. It directly mirrors anti-spoofing findings — most pointedly that ASVspoof-trained models can reach high accuracy from *silence length alone* (Müller et al., 2021 [[6]](#references)), that such detectors generalize poorly to in-the-wild audio (Müller et al., 2022 [[7]](#references)), and the documented codec/transmission-channel sensitivity of the ASVspoof challenge series [[8]](#references). I cite these because my own first result fell into exactly the trap they describe.

**What's different here:** a structural, cross-generator view of the *audio* domain (most prior reverse-engineering targeted images), how watermarks behave passing through multiple AI systems, parameter fingerprints that distinguish generators, and the fabrication problem in AI content identification.

## Research scope

| Metric | Value |
|---|---|
| Total tracks analyzed | 130+ |
| Generators covered | Multiple major AI music systems (current generations) |
| Real-music reference | Multiple genres, 1920s–2026, commercial and independent |
| Methods | Container forensics, spectral analysis, amplitude-modulation detection, cepstral echo analysis, cross-generator comparison, codec-matched classification |
| Detection status | Earlier n=10 blind result **superseded**; codec-matched re-test (n=18 real / 7 AI) holds across WAV/MP3/OGG/Opus/FLAC, AAC blind — indicative, not validated |
| Period | Oct 2023 – present (ongoing) |

**Not yet examined:** Udio, Stable Audio, MusicGen, Riffusion, Jukebox. If you have test material, I'm interested.

## Methodology

All analysis uses custom offline tools. No machine learning, no cloud services — every metric is deterministic and reproducible on raw samples, with no pre-trained models or external detection APIs.

The tooling grew out of **CRISP Recovery Engine** (PURPLNOVA) — an audio restoration and forensic tool I build — and its forensic view is what surfaced most of these measurements. If you want to run your own files and see how the analysis pipeline actually works (the per-stage forensic readout, the layer separation described above), there's more on the engine at **[purplnova.com](https://purplnova.com)**. The general method is laid out here; the specific characteristic and calibration behind the origin readout stay private — method, not recipe.

## Full research paper

A detailed technical paper covering the complete findings is available on request for academic researchers, journalists, audio professionals, and anyone working on AI content policy. Contact: nira.wav@gmail.com

## References

[1] I. J. Cox, J. Kilian, F. T. Leighton, T. Shamoon. "Secure Spread Spectrum Watermarking for Multimedia." *IEEE Transactions on Image Processing* 6(12):1673–1687, 1997. [doi:10.1109/83.650120](https://doi.org/10.1109/83.650120)

[2] Google DeepMind. "SynthID." Technology/product page — audio & music watermarking via Lyria, announced Nov 2023. <https://deepmind.google/models/synthid/> *(official announcement, not a peer-reviewed audio publication; the peer-reviewed SynthID Nature paper covers text, not audio).*

[3] R. San Roman, P. Fernandez, A. Défossez, T. Furon, T. Tran, H. Elsahar. "Proactive Detection of Voice Cloning with Localized Watermarking" (AudioSeal). *ICML 2024.* [arXiv:2401.17264](https://arxiv.org/abs/2401.17264)

[4] G. Chen, Y. Wu, S. Liu, T. Liu, X. Du, F. Wei. "WavMark: Watermarking for Audio Generation." [arXiv:2308.12770](https://arxiv.org/abs/2308.12770), 2023 (preprint).

[5] R. Geirhos, J.-H. Jacobsen, C. Michaelis, R. Zemel, W. Brendel, M. Bethge, F. A. Wichmann. "Shortcut Learning in Deep Neural Networks." *Nature Machine Intelligence* 2:665–673, 2020. [doi:10.1038/s42256-020-00257-z](https://doi.org/10.1038/s42256-020-00257-z)

[6] N. M. Müller, F. Dieckmann, P. Czempin, R. Canals, K. Böttinger, J. Williams. "Speech is Silver, Silence is Golden: What do ASVspoof-trained Models Really Learn?" *ASVspoof 2021 Workshop.* [arXiv:2106.12914](https://arxiv.org/abs/2106.12914)

[7] N. M. Müller, P. Czempin, F. Dieckmann, A. Froghyar, K. Böttinger. "Does Audio Deepfake Detection Generalize?" *Interspeech 2022*, pp. 2783–2787. [doi:10.21437/Interspeech.2022-108](https://doi.org/10.21437/Interspeech.2022-108)

[8] J. Yamagishi et al. "ASVspoof 2021: Towards Spoofed and Deepfake Speech Detection in the Wild." [arXiv:2210.02437](https://arxiv.org/abs/2210.02437), 2022. See also <https://www.asvspoof.org/>.

## License

Research findings: **CC BY-NC 4.0** — share with attribution, non-commercial.

nira.wav@gmail.com · [purplnova.com](https://purplnova.com) · purplnova.gumroad.com

*Independent research by an audio engineer who got curious. Self-funded, with no affiliation to any of the AI generators or platforms analyzed here.*

`#ai-audio` `#audio-forensics` `#watermark-research` `#content-authentication` `#spread-spectrum` `#cross-generator`
