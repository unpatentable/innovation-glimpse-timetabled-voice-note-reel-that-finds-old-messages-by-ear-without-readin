# Glimpse-Timetabled Voice Note Reel That Finds Old Messages by Ear Without Reading or Typing

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital Media & Entertainment](https://unpatentable.org/innovation/?domain=digital-media-entertainment)
**Subdomain:** [Digital Anthropology](https://unpatentable.org/innovation/?domain=digital-media-entertainment&subdomain=digital-anthropology)

---

### Why We Invented This Technology
Hundreds of millions of adults cannot read (UNESCO's figure is about 739 million, recalled and not re-checked here), and many of those with phones rely on voice notes for family news, prices, work instructions and clinic advice. Every past note looks like the same grey bar, so finding one again means replaying many, asking the sender to repeat it, or giving up. The usual cost is lost time and dependence on others, and sometimes a wrong dose, a missed appointment or a disputed payment. Today's best options are starring a note, scrolling by date, automatic transcripts and AI chat search. Transcripts and typed search assume reading and a well-supported language, and starring only helps if you knew in advance that the note would matter. Fieldwork in Langa and Dharavi criticised WhatsApp-style interfaces for poor retrieval of past recordings ([ACM study](https://dl.acm.org/doi/fullHtml/10.1145/3491102.3517639)), and a small study of 15 people in Pakistan and Kashmir found literacy barriers pushed all of them towards calls and voice notes ([PLOS ONE](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0259719)). The number of people affected each day has not been measured. A fix would also help literate people whose languages lack good transcription.

### The Innovation
## Abstract
Hold the phone to your ear and old voice notes go by as a quick murmur of telling fragments. When you hear the right one, lower the phone, and the note is caught. No reading, typing, transcription or data is involved. A genetic algorithm treats fragments like trains sharing one track. It chooses which 1.4-second piece represents each note, the running order, and how closely neighbours may overlap before they mask each other. The quantity minimised is the listener's expected finding time. Fragment choice uses only acoustic repetition, so it needs no language model. Everything runs offline on inexpensive Android phones, making spoken memory searchable by people whom text search excludes.

## Background & Prior Work
The incumbent is scrolling through WhatsApp and replaying notes one by one. [Reitmaier et al. (CHI 2022)](https://dl.acm.org/doi/fullHtml/10.1145/3491102.3517639) document this difficulty, but their probe relies on speech recognition. **Expected margin: about 28 seconds per find versus about 70 seconds by replaying, roughly 2.5 times faster (estimate derived below), with no reading or supported language required.**

[Acoustic word embeddings](https://arxiv.org/pdf/2401.10543) allow spoken queries without transcripts, but the user must reproduce a word that was actually said. Arons's SpeechSkimmer compressed individual recordings. Guerreiro and Gonçalves studied concurrent speech for blind users' scanning. [Tang and Cooke (2012)](https://www.isca-archive.org/interspeech_2012/tang12_interspeech.pdf) used a genetic algorithm with a glimpse-based objective to tune spectral weights. None of these, as far as I know, jointly evolves fragment choice, order and overlap across a message library to minimise retrieval time.

## Competitive Landscape & Strategic Edge
Messaging platforms are investing in transcription, which helps people who read a supported language. Voice assistants need recognition and often connectivity. Talking-label pens require buying hardware and labelling things in advance. The shared blind spot is assuming that the machine must understand the message. The listener already does: they know the voice, the language and the event. The missing piece is fast, orderly exposure to the right fragments. This design therefore gives recognition to the person and scheduling to the phone. Its advantages are language independence, tolerance of imperfect ranking, and privacy that can be checked, because the app never requests network permission. Older phones can run it without new hardware.

## Core Concept
**Interaction.** The user opens the app by its single icon and raises the phone to the ear. The proximity sensor starts the reel through the earpiece, so bystanders do not hear it. Lowering the phone means "that one". Because human reaction lags the sound, the app treats fragments that began 0.3–2.7 seconds before lowering as candidates, normally three. Raising the phone again plays those candidates separately, likeliest first. Lowering on the right one selects it, and raising once more plays the full note. If none is chosen, the reel resumes. On phones without a reliable proximity sensor, touching anywhere on the screen replaces lowering.

**Indexing.** The user, or a helper, grants access once to the voice-note folder. For each new note, while charging, the app:

1. Decodes to 16 kHz mono and normalises loudness.
2. Computes 24-band log-mel energies every 20 ms, plus 13 cepstral coefficients with per-note mean and variance normalisation.
3. Cuts candidate windows of 0.9–1.8 seconds (nominal 1.4), with edges snapped to energy minima.
4. Resamples each window to 14 time steps, giving a 182-value vector.
5. Scores salience as S = z(R_in) − z(R_out). R_in is the highest cosine similarity to another window at least 2 seconds away in the same note. R_out is the mean of the five highest similarities to windows in other notes.
6. Keeps the eight best windows, stored as pointers into the original file plus 8-bit energies.

This works as an acoustic counterpart to keyword weighting. Greetings recur across notes and are rejected. A price or dose that the speaker repeats is favoured. No words are identified. Storage is about 13 kB per note, or 7 MB for 500 notes. Notes longer than 60 seconds receive two entries.

**The timetable.** Railway planners fit trains onto one track by setting safe headways. Here the track is the listener's ear, and the safe headway is set by intelligibility. A chromosome describes a reel of about 80 slots covering 60 notes. Each slot carries three genes:

- **Note:** which note plays. Every note appears at least once, and likely notes may reappear with a different fragment.
- **Fragment:** one of that note's eight candidates.
- **Headway:** time to the next onset, 0.6–1.5 seconds in 0.05-second steps.

At a typical 0.9-second headway, 1.4-second fragments overlap by 0.5 seconds at each end. The algorithm looks for combinations in which one speaker's syllables fall into the other's pauses.

**Fitness.** For each fragment, the glimpse fraction G is the share of its active time-frequency cells (within 25 dB of its peak) that exceed the summed neighbouring energy by at least 3 dB. The estimated chance of recognition is:

q = 0.9 · s · σ((G − 0.5)/0.07)

Here s is salience mapped to 0.6–1.0 and σ is the logistic function. The algorithm minimises:

J = Σᵢ pᵢ [ Σₖ qᵢₖ tᵢₖ Πₘ₍ₘ<ₖ₎(1 − qᵢₘ) + 2T Πₘ(1 − qᵢₘ) ] + λ Σ Cₐᵦ

- pᵢ is the prior that note i is wanted, proportional to (1 + past catches)/recency rank.
- tᵢₖ is the end time of the note's k-th appearance, and T is the reel length.
- Cₐᵦ is the voice and content similarity (0–1) between slots a and b no more than two apart, with λ = 2 seconds.

The final term keeps similar-sounding notes out of the same catch window, so the three candidates stay easy to tell apart. All terms are in seconds, so the schedule trades speed against clarity directly. The constants are starting values to be fitted in listening tests.

**Evolution.** The population is 60, seeded with a greedy timetable (likeliest first, best fragment, 1.1-second headway) and mutated copies. Selection uses tournaments of three, with two elites. Order crossover acts on the note sequence, followed by repair of missing notes. Uniform crossover acts on fragments and headways. Mutation swaps slots up to five apart, redraws fragments, or shifts headways by ±0.05 seconds. About 400 generations run while charging. At opening, the first eight slots are frozen and played from the stored timetable. The remainder is re-evolved for up to 40 generations to admit new arrivals.

**The ear as judge.** A caught fragment's s rises by 10%, capped at 1.0. If a note passed unnoticed and was caught on a later appearance, the earlier fragment's s falls by 10%, with a floor of 0.6. The timetable therefore adapts to what this listener actually recognises.

**Optional spoken cue.** Before raising the phone, the user may hold the screen and say a remembered word. Acoustic matching across the whole library supplies half of the prior p, and recency supplies the other half. A poor match therefore never removes a note's recency weight, and a good one can bring older notes into the reel.

**Worked estimate.** With 60 notes and p proportional to 1/rank, the mean rank is 60/4.68 ≈ 12.8. Replaying takes an assumed 5.5 seconds per note, or about 70 seconds. In the reel, repeats raise the mean position to about 16 slots, or 14.4 seconds. Assuming q = 0.8, misses add about 6 seconds. Opening, confirmation and fragment completion add about 8, giving about 28 seconds. At q = 0.6 the total is about 35 seconds, still about twice as fast.

## Physics & Logical Feasibility
Speech energy is sparse in time and frequency, so partly overlapped voices leave audible glimpses. Research on [glimpses in speech-modulated maskers](https://pubs.aip.org/asa/jasa/article/143/6/EL449/918025/Explaining-intelligibility-in-speech-modulated) links them to intelligibility. Glimpse measures capture audibility, not divided attention, which is why headway has a floor and similar neighbours are penalised.

One fragment contains about 70 × 24 = 1,680 cells. Eighty slots, 60 individuals and 40 generations need roughly 1.3 billion simple operations at four per cell. That should take on the order of seconds on a budget processor, while the frozen opening slots provide about seven seconds of cover. If evolution runs late, the stored timetable simply continues. The critical assumption is that users can recognise their own notes from short fragments at q ≥ 0.6. This is untested.

## Implementation Readiness & Key Constraints
All required components exist: audio decoding, cepstral features, proximity sensing and genetic search. Planning estimates for a small team are:

1. **Months 0–4:** build the prototype; run listening tests comparing the evolved timetable with greedy and non-overlapping reels.
2. **Months 4–10:** field-test with non-reading adults across at least three unrelated languages, measuring find time and success against ordinary replay.
3. **Months 10–18:** tune for low-memory phones and release openly.

The budget estimate is $1–3 million, far below the ceiling. The main dependency is file access. Android's folder picker can currently expose WhatsApp's media directory, but this must be verified for each release and could change. Files do not reveal the sender's name, so the app relies on voice similarity. Folder permission screens contain text, so setup may need a relative, phone seller or health worker.

## Utility & Purpose
The design addresses a daily loss: information that was received and stored but cannot be found. A mother can recover a medicine dose, a trader an agreed price, and a driver spoken directions. Users need only recognise a voice or phrase, a skill they already use whenever they answer a call. Primary beneficiaries are adults who do not read and speakers of languages without dependable transcription. Blind users and people with dyslexia may also benefit. It does not remove every second of searching. It replaces repeated opening and replaying with one short listen, and always plays the original recording rather than a machine summary, preserving the speaker's exact words.

## Potential Applications & Impact
Beyond personal messaging, the same engine could browse community radio archives, oral histories, farmer hotlines and voicemail. Messaging companies could embed it directly, gaining sender identity and removing the setup step. Anthropologists could explore untranscribed field recordings with community members, who would find passages by ear before any transcription exists.

As an enabling technology, the timetable is a reusable method for scanning any collection of short sounds. Its broader contribution is a different division of labour, in which software arranges exposure and people supply meaning. This could reduce pressure to collect speech data from small language communities merely to make their recordings usable. It could also strengthen voice as a durable record, not just a passing message.

## Market/Adoption Feasibility (If Applicable)
There are no servers, licences or per-query fees, so the marginal cost per user is close to zero. The app should fit within about 10 MB (estimate) and can spread by phone-to-phone sharing or memory card. Demonstration takes one gesture, which suits community health workers, market associations and phone shops. The main barriers are setup permissions, platform policy, and trust in an app that reads voice notes. Open code, reproducible builds and the absence of network permission address trust directly. The strongest route to scale is adoption by messaging platforms, since open publication lets them implement it without licensing.

## Risk & Counterarguments
Overlapping voices may tire older listeners or those with hearing loss. A slow mode sets headway at 1.5 seconds, removing nearly all overlap at the cost of speed. Noise may hide fragments, and the reel then needs quieter surroundings or higher volume. Easier retrieval also helps anyone who picks up a shared phone. The app should therefore require the phone's unlock, let users permanently silence a chosen voice, and exclude deleted notes. A fragment could mislead if treated as the whole message, so medicine doses must always be confirmed from the full note. Critics may argue that transcription will catch up, but it will still exclude people who cannot read it.

## Open Questions & Future Research Directions
What recognition rate do listeners achieve at each headway, and how does it vary with age, hearing and speaker familiarity? Does the evolved timetable beat a greedy schedule by enough to justify its computation? Does acoustic repetition reliably select useful content in tonal languages and in music-filled recordings? Reaction windows should be personalised from observed catches. Researchers should compare earpiece playback with stereo separation on headphones, where wider overlap may be tolerable. Further work could test reels for group chats, larger libraries and feature phones, and could study whether hearing fragments regularly strengthens users' memory of important messages.

## Novelty Threshold Justification
**Medium Novelty**, as a cross-domain synthesis. The closest algorithmic art, [Tang and Cooke](https://www.isca-archive.org/interspeech_2012/tang12_interspeech.pdf), evolves spectral weights to improve glimpses. The closest messaging patent found, [US20130316679A1](https://patents.google.com/patent/US20130316679A1/en), helps listeners distinguish audio messages that arrive together. Neither schedules stored messages for retrieval. The new elements are:

- a chromosome joining fragment, order, repetition and headway;
- an expected-finding-time objective with glimpse-based recognition;
- a similarity penalty matched to the human reaction window;
- lowering the phone as the selection signal.

Genetic timetabling, concurrent speech and audio skimming are individually known and not claimed. Three searches cannot prove absolute novelty.

## References & Prior Art Checks
- Reitmaier et al., CHI 2022: [ACM](https://dl.acm.org/doi/fullHtml/10.1145/3491102.3517639)
- Tang and Cooke, Interspeech 2012: [PDF](https://www.isca-archive.org/interspeech_2012/tang12_interspeech.pdf)
- Glimpse analysis, JASA 2018: [article](https://pubs.aip.org/asa/jasa/article/143/6/EL449/918025/Explaining-intelligibility-in-speech-modulated)
- Zero-resource acoustic word embeddings: [arXiv](https://arxiv.org/pdf/2401.10543)
- [US20130316679A1](https://patents.google.com/patent/US20130316679A1/en); [US7280133](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7280133)
- From recall: Arons, SpeechSkimmer; Guerreiro and Gonçalves, concurrent speech scanning; Cooke (2006), glimpsing model; Aubanel and Cooke, speech retiming against maskers

**Prior art searched** (result excerpts reviewed, not full documents):
1. "patent browsing voice messages by playing overlapping short audio snippets from multiple messages, user selects when recognized, staggered concurrent speech". Used: US20130316679A1; US7280133, which queues colliding messages for one-by-one playback.
2. "optimize onset time offset between concurrent speech streams glimpse proportion masking genetic algorithm scheduling voice messages intelligibility". Used: Tang and Cooke; JASA glimpse analysis.
3. "voice note retrieval low-literate users WhatsApp voice messages search spoken query-by-example without transcription low-resource language". Used: Reitmaier et al.; arXiv 2401.10543.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/glimpse-timetabled-voice-note-reel-that-finds-old-messages-by-ear-without-reading-or-typing)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-glimpse-timetabled-voice-note-reel-that-finds-old-messages-by-ear-without-reading-or-typing)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-glimpse-timetabled-voice-note-reel-that-finds-old-messages-by-ear-without-reading-or-typing)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Glimpse-Timetabled-Voice-Note-Reel-That-Finds-Old-Messages-by-Ear-Without-Reading-or-Typing.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Glimpse-Timetabled-Voice-Note-Reel-That-Finds-Old-Messages-by-Ear-With.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Glimpse-Timetabled-Voice-Note-Reel-That-Finds-Old-Messages-by-Ear-Wi.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/4ya7gfLwbYmeDT_9aDjBKzP2i2u3jOLCTCnSYHwAUcw)
- [View Implementation Guide on Arweave](https://arweave.net/ZlqYYN0Ytz5avYjLRTopOx9r9xS-zFddvPKn3YzWih0)

**Suggested Citation:**
> Unpatentable.org (2026). *Glimpse-Timetabled Voice Note Reel That Finds Old Messages by Ear Without Reading or Typing.* Defensive Publication Series.
> https://unpatentable.org/innovation/glimpse-timetabled-voice-note-reel-that-finds-old-messages-by-ear-without-reading-or-typing

---

```json
{
  "domain": "Digital Media & Entertainment",
  "subdomain": "Digital Anthropology",
  "published": "2026-12-27",
  "arweave_main_tx": "4ya7gfLwbYmeDT_9aDjBKzP2i2u3jOLCTCnSYHwAUcw",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "ZlqYYN0Ytz5avYjLRTopOx9r9xS-zFddvPKn3YzWih0",
  "value_unlocked": "$1.9B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
