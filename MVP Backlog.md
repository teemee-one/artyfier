# MVP Backlog

This backlog defines the initial build sequence for Artyfier.

## Phase 0: Foundation

- [ ] Define canonical event schema for user interactions
- [ ] Define ledger record schema (event, content fingerprint, source metadata, analysis outputs)
- [ ] Create architecture decision records (capture, ledger, analysis boundaries)
- [ ] Set up repository structure and baseline CI

## Phase 1: Capture and Ledger

- [ ] Build browser extension capture (URL, title, timestamp, referrer)
- [ ] Build mobile share-sheet ingestion endpoint
- [ ] Implement local-first ledger storage
- [ ] Add optional encrypted sync design doc (implementation can follow)
- [ ] Implement signed/tamper-evident record chaining

## Phase 2: Core Analysis

- [ ] AI-likelihood scorer (v1 heuristic/model-backed)
- [ ] Source credibility scorer (domain + provenance checks)
- [ ] Content similarity-to-history scorer
- [ ] Basic reasoning-risk flags (unsupported claims, manipulative framing indicators)
- [ ] Unified confidence model across scorers

## Phase 3: Advisory UX

- [ ] Extension UI badges for risk categories and confidence
- [ ] "Why this was flagged" explanation panel
- [ ] Related exposure links (previously seen similar content)
- [ ] Counter-content suggestions (diversity prompts)
- [ ] User feedback controls (agree/disagree with flag)

## Phase 4: Reporting and Goal Alignment

- [ ] User goal setup flow (what they want to optimize for)
- [ ] Weekly Content Health Report generation
- [ ] Echo-chamber trend metric
- [ ] Rabbit-hole trajectory detector
- [ ] Goal alignment delta score

## Phase 5: Documentation Platform

- [ ] Public methodology pages for each score
- [ ] Known limitations and false-positive guidance
- [ ] Privacy model and consent flows documentation
- [ ] Correction/challenge workflow documentation

## Cross-Cutting Non-Functional Tasks

- [ ] Telemetry minimization and PII audit
- [ ] Data retention and deletion policy implementation
- [ ] Test harness with synthetic datasets
- [ ] Performance budget for on-device analysis
- [ ] Accessibility pass for extension UI

## Suggested MVP Milestone Exit Criteria

- [ ] Capture + ledger stable on one desktop browser and one mobile path
- [ ] Three core scores available (AI likelihood, source credibility, similarity)
- [ ] Weekly report delivered with interpretable metrics
- [ ] Users can inspect rationale for each advisory output
- [ ] Privacy and limitations docs published
