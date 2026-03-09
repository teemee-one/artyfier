# Build In Public Plan

This document defines how to build Artyfier publicly on Twitch and YouTube while protecting the project, your identity options, and the core trust philosophy.

## Core Positioning

Artyfier is not a "truth oracle."

Artyfier is a **discernment support system** that helps users repeatedly practice:
- source checking
- reasoning checking
- manipulation pattern detection
- trust calibration over time

If users over-trust any single system (including Artyfier), they become easier to manipulate. The product must train users to exercise judgment, not replace it.

## Public Build Goals

- Build product credibility through open process and transparent tradeoffs.
- Attract contributors, researchers, and security-minded users early.
- Document design decisions publicly so trust is earned through evidence.
- Keep product philosophy consistent: "support discernment, do not demand obedience."

## Identity Strategy: Personal Persona vs Anonymous Persona

### Option A: Personal Persona (your face/name)
Pros:
- Stronger trust and relationship with audience
- Easier networking and partnerships
- Faster personal brand growth

Risks:
- Higher personal exposure (doxxing, harassment, targeted attacks)
- Pressure to tie project legitimacy to your identity

### Option B: Project Persona (anonymous or pseudonymous)
Pros:
- Better privacy and personal safety
- Keeps focus on artifacts, code, and evidence
- Easier to separate project operations from personal life

Risks:
- Slower trust-building at the start
- More effort needed for consistent voice/branding
- Some partners may want identity verification later

### Option C: Hybrid (recommended)
- Publicly use a stable project persona and project channels.
- Share selective personal context only when beneficial.
- Keep legal/financial identity private and compartmentalized.
- Build trust through transparency artifacts, not personality dependence.

## Anti-Capture Product Principle

Artyfier should actively resist becoming a control layer users blindly obey.

Required design principles:
- Never issue absolute claims, especially when uncertainty is high.
- Always show confidence, evidence trail, and alternative interpretations.
- Encourage "verify before believing" prompts.
- Include friction to prevent passive acceptance (e.g., trust checks).
- Periodically test whether users can reason without tool hints.

## Trust Muscle Framework

Artyfier must improve the user's trust muscle over time.

Each advisory interaction should include:
- **Claim:** What is being suggested
- **Evidence:** Why (source, pattern, history)
- **Uncertainty:** Confidence + known blind spots
- **Counterview:** What could make this wrong
- **User Check:** A short prompt requiring user judgment

Success condition:
- Users become less dependent on Artyfier and more capable of independent analysis.

Failure condition:
- Users accept Artyfier outputs passively as final truth.

## Complete Setup Checklist

## 1) Security and Identity Baseline

- [ ] Decide identity model: Personal, Anonymous, or Hybrid
- [ ] Create dedicated project email accounts
- [ ] Enable hardware-backed 2FA on all core accounts
- [ ] Store backup/recovery codes offline
- [ ] Use a password manager with unique credentials per platform
- [ ] Register project domain name
- [ ] Configure project email aliases (press, support, security)
- [ ] Create a public security contact method
- [ ] Write a doxxing/harassment response protocol

## 2) Branding and Messaging

- [ ] Finalize project name, tagline, and one-sentence mission
- [ ] Create logo/avatar/banner for project persona
- [ ] Define tone guidelines (calm, evidence-first, non-dogmatic)
- [ ] Publish public philosophy statement (discernment > obedience)
- [ ] Write "What Artyfier is not" section (not a censorship engine)

## 3) GitHub and Open Source Foundation

- [ ] Create GitHub org/account for project
- [ ] Create main repository
- [ ] Add `README.md`, `AGENTS.md`, `MVP Backlog.md`
- [ ] Add `CONTRIBUTING.md`
- [ ] Add `CODE_OF_CONDUCT.md`
- [ ] Add `SECURITY.md`
- [ ] Add issue templates (bug, feature, research, trust-risk)
- [ ] Add PR template with privacy and trust-impact checklist
- [ ] Configure branch protections and required checks
- [ ] Enable Dependabot/security alerts

## 4) Twitch Account Setup

- [ ] Create Twitch account (project persona or personal)
- [ ] Configure profile image, banner, bio, and links
- [ ] Enable 2FA and account recovery protections
- [ ] Configure moderation settings (automod, blocked terms)
- [ ] Recruit at least one trusted mod
- [ ] Create stream categories/tags (Open Source, Coding, AI Safety)
- [ ] Set schedule in profile (3 sessions per week recommended)
- [ ] Prepare stream overlays: roadmap, current task, disclaimers
- [ ] Add panel text: mission, boundaries, community rules

## 5) YouTube Account Setup

- [ ] Create dedicated channel (brand account recommended)
- [ ] Configure branding (avatar, banner, about section)
- [ ] Enable 2FA and account recovery protections
- [ ] Set upload defaults (description template, links, hashtags)
- [ ] Create playlists (Live Builds, Weekly Demos, Architecture Notes)
- [ ] Define thumbnail style template
- [ ] Publish channel trailer (why this project exists)
- [ ] Configure moderation filters and blocked terms

## 6) Live Production Setup

- [ ] Install and configure OBS/streaming software
- [ ] Create scenes (starting soon, coding, demo, ending)
- [ ] Configure audio chain and noise control
- [ ] Add source redaction workflow (hide secrets/local paths as needed)
- [ ] Add emergency "privacy scene" hotkey
- [ ] Create stream checklist preflight (audio/video/network)
- [ ] Configure VOD recording and local backups
- [ ] Test stream privately before first public session

## 7) Legal and Policy

- [ ] Choose project license (e.g., MIT/Apache-2.0)
- [ ] Add clear disclaimers (decision support, not legal/medical advice)
- [ ] Add privacy notice for telemetry and user data handling
- [ ] Add model limitation disclosure
- [ ] Publish abuse/misuse reporting process
- [ ] Publish vulnerability disclosure policy and response SLA

## 8) Build-in-Public Content Operations

- [ ] Publish 4-week roadmap publicly
- [ ] Maintain weekly stream cadence (Plan / Build / Demo)
- [ ] Post backlog updates after each stream
- [ ] Publish weekly devlog summary
- [ ] Clip and publish 2-3 highlights per stream
- [ ] End each stream with next-task vote
- [ ] Track community feedback in issues/discussions

## 9) Trust and Discernment UX Requirements (MVP)

- [ ] Every warning must include rationale and confidence
- [ ] Show at least one alternative hypothesis for each high-impact flag
- [ ] Include "How to verify this yourself" prompts
- [ ] Add "What evidence would change this score" section
- [ ] Add periodic user discernment drills/quizzes
- [ ] Track user over-reliance indicators (blind acceptance patterns)
- [ ] Introduce trust-friction when over-reliance rises
- [ ] Report "independent verification rate" in weekly report

## 10) Protection Against Tool Capture

- [ ] Threat-model adversarial influence on scoring pipeline
- [ ] Version and sign scoring-policy definitions
- [ ] Maintain immutable audit logs for score changes
- [ ] Require multi-party review for sensitive model/rules updates
- [ ] Publish change logs for trust-impacting logic
- [ ] Run red-team simulations for manipulation scenarios
- [ ] Add rollback plan for compromised model/rule deployments

## Stream Script Template (per episode)

1. Mission reminder: Artyfier trains discernment, not obedience.
2. Today’s objective and acceptance criteria.
3. Live implementation.
4. Test and demo with transparent failures.
5. Trust-impact review: could this feature encourage blind trust?
6. Backlog updates and next stream vote.

## Public Disclaimers to Repeat Frequently

- "Do not trust this tool blindly."
- "Use Artyfier to investigate, not to outsource judgment."
- "Confidence is not certainty."
- "Always verify high-impact claims with independent sources."

## 30-Day Execution Plan

Week 1:
- Finalize identity model, accounts, security baseline, repo standards.

Week 2:
- Start Twitch/YouTube cadence, implement capture + ledger skeleton.

Week 3:
- Ship first scoring outputs (AI likelihood + source checks) with rationale UI.

Week 4:
- Ship first weekly Content Health Report with trust-muscle metrics.

## Initial Metrics

- Stream consistency rate
- Open-source contributor activity
- Advisory explanation click-through rate
- Independent verification rate
- User-reported discernment improvement
- Over-reliance rate (should decrease over time)
