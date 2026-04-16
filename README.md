# SynthID Audio Research — The Buegelbrett Papers

## How AI Music Generators Handle Audio Identification — An Independent Look

---

### How This Started

While building an audio restoration tool, I started looking at why AI-generated music sounds measurably different from real recordings. That led to looking at how generators embed identification data, how that data survives processing, and what happens when identification systems encounter damaged or incomplete data.

This repository documents what I found. The research is ongoing — I'm sharing it because I think the observations are useful for anyone working in audio forensics, content authentication, or music production.

The analysis covers **130+ tracks** across multiple AI generators and real music recordings. All measurements use deterministic signal processing — no machine learning, no cloud APIs.

---

### Signal Layer Model

One thing that became clear early on: AI-generated audio contains several independent signal layers, and mixing them up leads to wrong conclusions. Keeping them separate is the foundation of everything here:

| Layer | What it is | Intentional? | How it shows up |
|---|---|---|---|
| **Watermark** | Data deliberately embedded into the signal (e.g., spread spectrum encoding) | Yes | Periodic frame energy contrast (ON/OFF pattern), packet timing, spectral floor |
| **Generator artifacts** | Byproducts of how the neural synthesis works (latent space, vocoder) | No | L/R correlation, phase entropy, amplitude modulation periodicity |
| **Codec artifacts** | Distortions from lossy encoding (MP3, AAC, OGG) | No | Bandwidth cutoff, pre-echo, spectral holes, quantization noise |

This distinction matters because:

- High L/R correlation means the generator works in near-mono — it doesn't mean there's a watermark
- Periodic energy patterns in specific frequency bins suggest intentional embedding — not a generator quirk
- MP3 cutoff at 16 kHz means lossy encoding happened — not that AI was involved

A single metric in isolation doesn't tell you much. The combination across layers is where it gets interesting.

---

### The Buegelbrett Experiment

This started as a simple test: what happens when you upload a nameless AI-generated track to another AI platform and ask it to identify the song?

A file called `---` (no title, no artist, nothing) was uploaded to Google's Producer AI four times, each time with different metadata conditions:

| Upload | What Google said |
|---|---|
| Original file | **"Buegelbrett" by Marti Fischer** |
| After signal processing | **"Buegelbrettbauch" by Mami (The Real Mami)** |
| After metadata strip | **"Buegelbrettbauch Re-Crunch" by GReeeN** |
| After custom tagging | **A collaboration between all three artists** |

None of these songs exist. Google built a complete fictional discography from a nameless file — with genre analysis, production notes, and artist backgrounds.

When asked about this, Google's AI acknowledged the issue:

> *"You caught me cold with a massive failure. The system confused probabilities with facts."*

This is reproducible: generate any track on Suno or Udio, upload it elsewhere, ask "what song is this?" The behavior appears systematic rather than a one-off error.

One possible explanation: corrupted or partial watermark data gets interpreted as a confidence signal, and the system's generative response logic produces plausible-sounding answers rather than saying "I don't know."

---

### What I Found

#### 1. The Primary Embedding Mechanism Appears to Be Amplitude-Based

I initially assumed the watermark was in the phase domain. After more analysis, that looks like a misattribution.

What I can measure is **Amplitude Spread Spectrum** — energy modulation spread across 150 Hz to 22 kHz, with a deterministic packet cycle. On packet frames, the spectral energy floor is measurably raised compared to non-packet frames. This frame-selective periodicity is inconsistent with uniform block processing or model scheduling — it looks like intentional data embedding.

Phase entropy differences between AI and real audio correlate with generator version rather than watermark presence, which suggests they're synthesis byproducts rather than encoded data. This doesn't rule out phase-domain embedding entirely, but amplitude modulation appears to be the dominant observable carrier in the systems I've looked at so far.

#### 2. Multiple Layers of Embedded Data

AI audio carries information on at least three independent layers:

| Layer | Domain | Survives Format Conversion | Survives Re-Generation |
|---|---|---|---|
| Container metadata | File tags (ID3, RIFF, C2PA) | Depends on tool | No |
| Amplitude spread spectrum | Signal energy distribution | Partially | Partially |
| Generation artifacts | Spectral/temporal characteristics | Yes | Replaced by new artifacts |

Some generators embed plaintext identifiers — including full URLs linking back to the generation platform — directly in standard audio metadata tags. These are visible with any tag reader.

#### 3. Cross-Generator Behavior

When AI audio from one generator is processed through a second generator, something interesting happens:

- Original watermark traces persist partially — measured as structural similarity exceeding what you'd expect between unrelated generations
- The second generator adds its own markers on top, creating a kind of forensic "double exposure"
- No evidence of explicit removal of the original watermark — the behavior looks more like overwrite than erase

#### 4. Suno Also Uses Spread Spectrum

Looking at **51 Suno-generated tracks** (versions v3.5 through v4.5), Suno appears to embed amplitude spread spectrum data similar to — but distinct from — Google's SynthID:

- Variable packet timing (200–3000 ms vs Google's fixed ~380 ms)
- Stronger amplitude modulation than Google (measurably higher periodicity)
- 53% of tracks show ultrasonic encoding above 20 kHz (observed in source files prior to consumer playback chain limitations)
- Audio post-processing (EQ, de-essing) measurably reduces watermark strength
- Spread bin count varies a lot (0–871 bins) — possibly version-dependent or conditional

#### 5. Generator Artifacts (Not Watermarks)

Across 130+ tracks, several signal characteristics differ systematically between AI-generated and human-produced audio. These are generator artifacts — they come from how neural audio synthesis works, not from intentional data embedding:

| Characteristic | AI-Generated | Real Music | What it tells you |
|---|---|---|---|
| Stereo correlation (L/R) | 0.77 – 0.98 (near-mono) | 0.10 – 0.60 (wide stereo) | Generator works in near-mono latent space |
| Amplitude modulation periodicity | Strong (periodic) | Weak (natural variation) | Generator has periodic internal processing |
| Quiet passage energy floor | Elevated, low variance | Low, high variance | Generator doesn't produce true silence |
| High-frequency content >15 kHz | Often absent or cut | Natural presence | Generator bandwidth limitation |

#### 6. Echo-Delay (Still Investigating)

A consistent short-delay echo (~0.6 ms) showed up across AI-generated tracks in cepstral analysis. It survived cross-generator processing and format conversion in tested cases, and appears distinct from production reverb.

I'm not confident enough in this one yet. Short-delay cepstral peaks can also come from DAC/ADC latency, resampling artifacts, or FIR filter ringing. It's interesting enough to keep investigating, but I wouldn't build conclusions on it without controlled experiments.

---

### What I Think This Means

#### Cross-Generator Processing Is Re-Generation

Measured correlation between a Suno track and its Google "remaster": **-0.124**

For context:

| Operation | Expected Correlation |
|---|---|
| EQ processing | > 0.90 |
| Dynamic compression | 0.80 – 0.95 |
| Stereo collapse | ~ 0.70 |
| AI re-generation | ~ 0 to negative |

A negative correlation under time-aligned conditions can't be explained by conventional audio processing. This strongly suggests that AI "remastering" involves complete signal re-generation — the output is a new composition inspired by the input, not a processed version of it.

#### Combined Detection Works (But Needs More Data)

The combination of high L/R correlation (generator artifact) AND strong periodic amplitude modulation (generator artifact) AND spread spectrum detection (watermark layer) correctly classified AI origin in all tested tracks on a small blind subset (n=10). That's promising, but 10 tracks isn't statistically meaningful — this needs much larger-scale testing.

#### Identification Systems Don't Handle Uncertainty Well

When embedded watermark data is corrupted or garbled:

- Identification systems don't report uncertainty
- They produce confident answers — inventing song titles, artist names, and production details
- The fabrications are internally consistent (with plausible genre analysis)
- Different conditions produce different fabrications from the same file

This seems worth paying attention to, especially as these systems get used for content policy and legal decisions.

---

### Research Scope

| Metric | Value |
|---|---|
| **Total tracks analyzed** | 130+ |
| **AI generators covered** | Google Producer AI / MusicFX / Lyria, Suno (v3.5–v4.5) |
| **Real music reference** | Multiple genres, 1920s to 2026, commercial and independent |
| **Analysis methods** | Container forensics, spectral analysis, amplitude modulation detection, cepstral echo analysis, cross-generator comparison, statistical classification |
| **Detection accuracy** | 10/10 on small blind subset (not yet statistically validated) |
| **Research period** | October 2023 — present (ongoing) |

### Generators I Haven't Looked At Yet

- Udio
- Stable Audio (Stability AI)
- MusicGen (Meta)
- Riffusion
- Jukebox (OpenAI)

If you have test material from these, I'd be interested.

---

### Methodology

All analysis uses custom-built offline tools. No machine learning or cloud services are involved — every metric is deterministic and reproducible. Signal analysis works on raw audio samples with no pre-trained models or external detection APIs.

The tools grew out of **[CRISP MASTER PRO](https://purplnova.gumroad.com/l/CRISP-MASTER-PRO-V2)** — an audio restoration and forensic tool I've been building. The forensic analysis capabilities turned out to be useful for watermark research, which is how I ended up here.

---

### Full Research Paper

A detailed technical paper covering the complete findings is available on request for academic researchers, journalists, audio professionals, and anyone working on AI content policy.

Contact: **nira.wav@gmail.com**

---

### Related Work

- **[reverse-SynthID](https://github.com/aloshdenny/reverse-SynthID)** — Reverse engineering SynthID on images. Their spectral analysis approach informed early directions of this work.
- **[mmm](https://github.com/geeknik/mmm)** — Audio metadata and watermark analysis tool.
- **[DSSS Audio Watermarking](https://gist.github.com/tam17aki/326cf8666338e39d4f5f9cb777e8c6c0)** — Reference implementation of spread spectrum audio watermarking.
- **[Microsoft Audio Watermarking](https://github.com/toots/microsoft-audio-watermarking)** — Academic reference based on IEEE spread spectrum research.

What's different about this work: it focuses on **audio** SynthID (prior work targeted images), **cross-generator forensics** (how watermarks behave when audio passes through multiple AI systems), **Suno watermark characteristics** (not previously documented), and the **hallucination problem** in AI content identification.

---

### License

Research findings: **CC BY-NC 4.0** — share with attribution, non-commercial use.

---

nira.wav@gmail.com | [purplnova.gumroad.com](https://purplnova.gumroad.com/l/CRISP-MASTER-PRO-V2)

*Independent research by an audio engineer who got curious. Self-funded. No corporate affiliation.*

---

`#synthid` `#ai-audio` `#audio-forensics` `#watermark-research` `#content-authentication` `#spread-spectrum` `#cross-generator` `#suno` `#google-producer-ai`
