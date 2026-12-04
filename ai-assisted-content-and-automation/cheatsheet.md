# AI-Assisted Content and Automation: Cheatsheet

Figures are rules of thumb; re-measure in your context. "Position" = judgment, not fact.

## Brief (ch01)
Task -> context (audience, market, goal) -> constraints -> output format -> "ask me what you need first" (capped).
Outline approved -> one section per prompt -> review. Exact item counts. Count words and numbers outside the model.

## Where Do Instructions Live? (ch02)
| Need | Container |
|---|---|
| One-off | Plain chat |
| Client context, voice, plan | One project or folder per client |
| One narrow repeated task, shared | Custom assistant (check data settings) |
| Stable personal preferences | Short global instructions |
| Repeatable procedure with checks | Skill with a "use when" description |
Voice = real approved texts -> analysis -> voice document -> bad-sentence test -> corrections. Countable rules -> script, not prompt.

## Verify (ch03)
Source opened and the exact detail found. No figure or date only from the assistant. Extraction numbers recomputed. Sensitive topics -> expert review. Agreement between assistants is a hint, not proof.

## Pipeline (ch04)
Signals -> ideas -> dedupe -> draft with rules -> checks -> **approval** -> draft/schedule -> verify live -> measure -> reuse.
Gates: scripted checks first, rubric second, person last. Classifier = filter, never sole decider on money or customers.

## Automation (ch05)
| Question | Choose |
|---|---|
| Fixed, repeatable, low risk | Workflow with model calls at named points |
| Variable, tolerant of error | Agent with guardrails (or agent as one node) |
Queue table with states · approve row -> publish one row at a time · async: create, wait, poll with attempt cap · error branch · test account, far-future schedule, delete test posts · spend cap.
Autonomy ladder: read-only -> draft -> sandbox -> real low-risk reversible. Producer and checker separate; check real state, not the agent's summary.

## Generated Media (ch06)
Script -> characters/style -> key frames -> short test clip -> clips -> audio/edit; approve each. Written consent for every real face and voice; no third parties, celebrities, brand marks. Disclose per platform/country (check). Rights for music, images, fonts. Real photos for product, team, premises. Alt text describes. Safe zones; compare export to preview.

## Where May It Go? (ch07)
| Class | Public/shared chat | Paid plan or API | Own hardware |
|---|---|---|---|
| Public | yes | yes | yes |
| Internal | no | check terms | yes |
| Client/personal | no | only with terms and consent checked | preferred |
| Restricted | no | explicit consent + professional advice | preferred |
Keys: keychain or ignored env file; never chat, repo, sheet, screenshot, page code; rotate if exposed. Third-party skills, extensions, scripts = untrusted until read. Read-only first; delete, pay, publish need confirmation. Consumer subscription is not an API.

## Risk Table (ch08, risk only)
Mass automated messages · scraping against terms · link schemes · forced indexing · fake reviews · unconsented likeness -> **do not do**; use the safe alternative in ch08.

## Reading a Success Story (ch08)
Self-reported? Promotional? Absolute numbers and sample? Single account? Dated tool or price? -> treat as an order of magnitude to test with your own small pilot.

## Before Publishing
- [ ] Facts opened at source
- [ ] Rights and consent held
- [ ] Voice and banned-phrase check run
- [ ] Person approved the draft
- [ ] Live account checked after scheduling
