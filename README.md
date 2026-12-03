# self-review-evaluator

A Claude Code skill that evaluates a self-review against your company's leveling framework: a calibrated per-dimension rating, a gap analysis to the next level, probing questions, and a development plan.

Bring your own framework. The skill asks for your career ladder (file path, pasted text, or URL) and rates against its exact language. A short generic example ladder is included for anyone who doesn't have one.

## Install

Claude Code:

```
/plugin marketplace add robertmnyborg/claude-harness
/plugin install self-review-evaluator@claude-harness
```

Codex, Cursor, and other agents that read `SKILL.md`, via the [skills CLI](https://skills.sh):

```bash
npx skills add robertmnyborg/self-review-evaluator
```

### Manual install

```bash
git clone https://github.com/robertmnyborg/self-review-evaluator
cp -R self-review-evaluator/skills/* ~/.claude/skills/
```

Requirements: Claude Code.

## What it does

**Failure it prevents:** rating inflation. An unguarded agent reads a self-review generously, infers scope and impact that were never stated, and hands back a flattering assessment that mis-levels the person.

**How:**

1. **Map.** Every project in the review gets a table of dimension, rating, and a quoted piece of evidence. No quote means "Not Evidenced," which is the default for every dimension.
2. **Probe.** A project that shows almost nothing gets a short interview, one question at a time (what was already decided, what you decided, who you brought along, what changed, what you'd do differently), written up for you to correct. Remaining thin cells become 2-4 targeted questions. Only a concrete answer raises a rating; generosity never does. No written review yet? List your projects and the interview builds one.
3. **Assess.** Per dimension, quote the framework's current-level and next-level language and state Met, Partially Met, or Not Met, with the specific gap.
4. **Plan.** A 30-day track to solidify the current level, a 60-90 day track for the 2-3 biggest gaps, and rewrite suggestions that reframe work the person actually did.

The skill pauses for you after inputs, after the probing questions, and before the plan.

**It's working if:** every rating above "Not Evidenced" points to a quote from the review or from your answer to a probe, and the person reading it finds the rating fair rather than flattering.

**Use it:** "evaluate my self-review", "assess my level", "gap analysis on my review", "am I ready for promotion".

## Product managers: calibration lenses and one-dimension study

`skills/self-review-evaluator/references/pm-calibration-lenses.md` adds, for PMs, a mid / senior / staff ladder per dimension (ambiguity, business impact, execution, communication, mentorship and process, innovation, scope), the signals that separate each level, and probing questions. Your framework stays the rubric.

It also adds a study mode: name one dimension and bring 2-3 examples from your work, e.g. "walk me through the senior PM ambiguity dimension with these examples." If your examples are thin, it first interviews you one question at a time (what was already decided, what you decided, who you brought along, what changed) and writes each example up for you to correct. Then it quotes your framework for your level and the next, rates each example, marks next-level evidence point by point, and names one thing to do in the next two weeks.

## The example ladder

`skills/self-review-evaluator/references/example-ladder.md` is a generic five-level individual-contributor ladder with five dimensions (scope, impact, craft, execution, influence). It was written for this skill from general industry practice and is not any company's framework. Results against it are labeled as such. Use your real ladder whenever you have one.

## License

MIT. See `LICENSE`.
