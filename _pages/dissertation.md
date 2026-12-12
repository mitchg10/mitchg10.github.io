---
title: "Accountable by Design"
permalink: /dissertation/
layout: single
author_profile: true
---

## What Makes AI-Infused Qualitative Research "Good"?

<p class="diss-meta" markdown="1">
PhD Candidate, Engineering Education, Virginia Tech<br>
Committee: Andrew Katz (Chair), David Knight, Nicole Pitterson, Alexandra Werth<br>
Proposal defended: December 10, 2026 · Expected graduation: June 2027
</p>

<div class="diss-hero" role="img" aria-label="Qualitative research expertise frames three manuscripts — transcription as the historical prior, figurative-language analysis as the practice, and refutable reflexivity as the synthesis — converging on accountability by design.">
  <!-- <div class="diss-hero__banner">Qualitative research expertise</div> -->
  <div class="diss-hero__panels">
    <div class="diss-hero__panel"><strong>M1 · The Prior</strong>Transcription and ASR: interpretive choices deferred and obscured</div>
    <div class="diss-hero__panel"><strong>M2 · The Practice</strong>Figurative language at scale, every decision tracked and published</div>
    <div class="diss-hero__panel"><strong>M3 · The Synthesis</strong>Refutable reflexivity across transcription and figurative-language work</div>
  </div>
  <p class="diss-hero__converge">↓ Converge ↓</p>
  <div class="diss-hero__result">Accountability by Design</div>
</div>

My research asks how GenAI is changing the way expertise is developed, displayed, recognized, and trusted. My dissertation turns that question on qualitative research itself: when AI systems transcribe, interpret, and code alongside researchers, what does it mean to do qualitative analysis expertly, and how would a reader know?

## At a Glance

<div class="table-scroll" markdown="1">

| | M1 · The historical prior | M2 · The practice | M3 · The synthesis |
|---|---|---|---|
| **Studied** | Fifty years of transcription research; how transcription changes interpretation | How engineering instructors describe AI through figurative language | The experience of doing AI-infused transcription and figurative-language analysis |
| **Built / Tested** | Raw vs. notated transcripts across ASR and LLM models | A method validated on 34 CS instructors, then applied to ~170 engineering instructors, with every decision published across papers, appendices, and code | A vocabulary and visual language for AI-infused qualitative research |
| **Lesson / Asks** | A three-phase model of transcript production, fixing, and downstream use | What does a tracked, justified, inspectable AI-infused analysis look like at scale? | Refutable reflexivity: claims traceable to their configuration, and contestable |

</div>

My dissertation argues that accountability for AI-infused qualitative analysis must be designed in, not assumed of analysts. Qualitative research has always accepted accountability on auditable terms: inter-rater reliability bounds disagreement between coders, and reflexivity admits subjective perspectives so long as analysts account for them. Both assume analysts can justify their decisions, but an AI model asked to explain itself will produce a fluent rationale after the decision rather than explain it. Disciplinary training endeavors to develop the judgment that makes research trustworthy in practitioners, and AI systems now participate in that judgment at every research phase, from transcription to coding. Across three manuscripts, I trace how this happened, practice accountability at scale, and synthesize a standard.

## Manuscript 1: The Historical Prior

Automatic speech recognition (ASR) entered qualitative research quietly, as a "good enough" and seemingly neutral step, although transcription has long been understood as theory and as politics, and ASR systems hear some voices worse than others. Reviewing fifty years of transcription research, the manuscript argues that ASR does not resolve transcription's interpretive choices so much as defer them to engineers and ghostworkers and obscure them from researchers. Two experimental cases make this obscuring and deferring concrete. First, ASR systems asked to transcribe with notation that marks pauses, overlap, and intonation vary widely and disagree with a human transcriber, revealing hidden standards of "standard" speech. Second, large language models (LLMs) interpret the same exchange differently in raw and Jefferson-notated form, and notation improved interpretation for every model tested, though some questions always fail. From these diverse sources, the critical review closes with a three-phase model (production, fixing, and downstream use) for accountable ASR-based transcription, guiding researchers on what "good" ASR-based transcription looks like when we consider qualitative research for AI systems, rather than AI systems for qualitative research.

*Status:* Submitted to the *International Journal of Qualitative Methods*, September 2026. *With Alexandra Werth and Soyeon Kim.* [Publication page →](/publication/2026-01-06-Voice-or-Speech-Fifty-Years-of-Transcription)

## Manuscript 2: The Practice

The manuscript examines the figurative language engineering instructors use to describe AI, building on a five-dimension codebook developed in [prior work](/publication/2026-06-01-How-Engineering-Faculty-Metaphors-Construct-GAI-Understanding). It first validates the method on interviews with 34 computer science instructors, then applies it to roughly 170 engineering instructors. Every analytic decision, human or AI, is tracked, justified, and published across what I call a research hub: the journal and conference papers, their appendices, and the code repositories behind them, so a reader can follow any claim back to the choices that produced it rather than taking the analysis on faith.

A methods paper emerged along the way: [*The Problem With Prompting*](/publication/2026-09-30-Problem-With-Prompting) compares decision models, which return a calibrated probability for each researcher-defined option, with prompt-engineered LLMs on the same coding task. It is likely headed to the *International Journal of Qualitative Methods*.

*Status:* Underway.

## Manuscript 3: The Synthesis

Accountable AI-infused qualitative research resembles its pre-AI conceptualizations but transforms as AI enters researchers' interpretive judgments. Yet researchers describe their AI use with such varied terms that "we used AI" tells a reader almost nothing about what a model did. Drawing on the experience of the transcription and figurative-language work, and written for an engineering education audience, the manuscript synthesizes a standard of refutable reflexivity: every AI-infused claim should be traceable to the configuration that produced it and contestable by someone who did not produce it.

It builds on a separate, submitted paper, [*Refutable Reflexivity: A Theoretical and Visual Model for LLM-Infused Qualitative Research*](/publication/2026-01-05-Toward-Reflexive-LLM-Infused-Research) (*International Journal of Qualitative Methods*, September 2026), which supplies the shared vocabulary and 12-figure visual language. The dissertation manuscript adds material and clarifications grounded in the two empirical studies, so the two are distinct manuscripts.



## Status and Contribution

All models in the dissertation are open source and run locally, so participant data never leave institutional hardware. Together, the manuscripts offer researchers a way to show the work and judgment behind AI-infused claims, extending beyond research to ask whether students and researchers alike can still account for AI-produced artifacts.

<!--
TODO(Mitch): Slides. Supply the deck (file, format, talk title, date), then replace this block with:

## Slides

PDF:  <object data="/files/dissertation-slides.pdf" type="application/pdf" width="100%" height="560">…fallback link…</object>
      plus a visible "Download slides (PDF)" link.
HTML: 16:9 responsive <iframe> to files/slides/dissertation/ plus an "Open full screen" link.
Add a one-line caption with talk title and date.
-->
