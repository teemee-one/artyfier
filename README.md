# Artyfier

Artyfier is an AI identifier app, plugin, and documentation platform.

It maintains a private ledger of actions performed on a user device (PC, phone, tablet, VR), then uses plugins and analysis services to advise the user on:

- Whether viewed content is likely AI generated
- Whether the source appears questionable
- Whether the reasoning in content appears weak or manipulative
- How current content links to previously viewed content
- Potential echo chambers and rabbit holes
- How the user’s content intake compares to their stated goals

## Vision

Help people understand not just *what* they are consuming, but *how* it is shaping their beliefs, attention, and decisions.

## Product Components

1. **Client Capture Layer**
Collects interaction events from supported environments (web, apps, media contexts).

2. **Personal Ledger**
Stores a tamper-evident timeline of content fingerprints, metadata, and analysis outputs.

3. **Analysis Engine**
Scores content and behavior for:
- AI-generation likelihood
- Source credibility and traceability
- Reasoning quality risks
- Relationship to prior exposure history
- Echo-chamber and rabbit-hole risk
- Goal alignment drift

4. **Plugin Advisory Layer**
Provides inline warnings, confidence scores, rationale, and counter-content recommendations.

5. **Documentation Platform**
Publishes methodology, definitions, model limitations, privacy design, and challenge/correction flow.

## MVP (v0)

- Browser extension + mobile share-sheet ingestion
- Local-first ledger with optional encrypted sync
- Initial scoring for AI likelihood, source credibility, and content-history similarity
- Weekly Content Health Report covering echo chamber, rabbit hole, and goal alignment signals

## Principles

- **User-first privacy:** minimize collection, process locally where possible, and use explicit consent
- **Transparent scoring:** show confidence and reasons, not black-box judgments
- **Decision support, not censorship:** advise users without blocking by default
- **Continuous calibration:** improve models using measured error and user feedback

## Success Signals

- Users can quickly understand why content was flagged
- Users can see measurable patterns in their content diet over time
- Users report better alignment between media intake and stated goals
