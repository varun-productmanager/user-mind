---
name: user-mind
description: Tests a product design, screen, flow, PRD or rough product idea from inside the user's mind — walks through it as the user thinking out loud, diagnoses every moment of doubt, confusion, friction or delight with evidence-graded principles from psychology, behavioural science and design (cognitive load, defaults, loss aversion, peak-end rule, scarcity, social norms, trust, habits and ~75 more), explains them through stories, books and philosophy, and returns concrete fixes, an ethics check, a 7-question UX scorecard and testable experiments. Use this whenever someone shares a mockup, screenshot, Figma frame, user flow, onboarding, checkout, signup, pricing page, notification plan, PRD or feature idea and asks for UX feedback, "how will users feel", "will users get this", "why aren't users converting/activating/coming back", "make this UX great", "review my design", "apply psychology/behavioural science", or wants to improve activation, conversion, retention or trust — even if they never say "psychology" or "UX".
---

# User Mind — the art of UX, made into a science

Good UX usually comes from taste and experience, which is hard to teach and hard to argue for in a review. This skill makes it explicit. It puts you inside the user's head, names what is happening in their mind at every step, backs each observation with evidence (and says honestly when the evidence is weak), and turns the result into fixes and experiments a team can ship and measure.

It works on three kinds of input:
- **A design** — screenshots, Figma frames, a described screen or flow
- **A PRD or spec** — the journey described in words
- **A rough idea** — "an app that helps X do Y"

## The spine: 7 questions in your user's head

A user never thinks "Hick's Law". They silently ask seven questions, roughly in this order. If any answer is "no", they drop off — so every review is organised around them:

| # | The user asks | Area | Reference file |
|---|---|---|---|
| 1 | **Do I notice it?** | Attention | `references/01-notice.md` |
| 2 | **Do I get it?** | Understanding | `references/02-understand.md` |
| 3 | **Do I want it?** | Motivation & value | `references/03-want.md` |
| 4 | **Can I do it — right now?** | Ability & friction | `references/04-can-do.md` |
| 5 | **Do I trust it?** | Safety & credibility | `references/05-trust.md` |
| 6 | **How did that feel?** | Emotion & memory | `references/06-feel.md` |
| 7 | **Will I come back?** | Habit & meaning | `references/07-return.md` |

Each reference file holds principle cards: what the mind is doing, the evidence grade, how to apply it, the dark side, and stories or ideas to explain it. Read the files for the questions where you find problems — usually 3 to 5 of the 7. Don't load all of them by reflex.

Also available:
- `references/minds.md` — the user "minds" to walk through the product as
- `references/ethics.md` — the light/dark test every recommendation must pass
- `references/wisdom.md` — philosophy, design philosophies, thinkers and voices from X, and the rules for quoting them
- `references/evidence.md` — the evidence scale, effects that failed replication, and famous misquotes to avoid
- `assets/walkthrough.html` — a one-page HTML summary template (verdict, thoughts, fixes with psychology and wisdom, what to keep)

## Process

### 1. Frame the moment
Before judging anything, write down:
- **The behaviour we want** — one sentence, observable ("a new user completes KYC in the first session")
- **Who** — the main user, their context (device, place, time pressure), and their state of mind when they arrive (curious? anxious? in a hurry? sent by a friend?)
- **Stakes** — what the user risks (money, time, data, face) and what the business needs

If these aren't given, infer them and list them as assumptions. Getting the arriving state of mind right matters more than anything else: the same screen reads very differently to someone curious and someone anxious.

### 2. Pick the minds
Read `references/minds.md` and choose 2–3 minds that matter for this product — always the primary user, plus the one most likely to struggle. You'll walk the journey as the primary mind and spot-check with the others.

### 3. Walk through, thinking out loud
Go step by step — screen by screen for a design, journey stage by stage for a PRD, imagined first-use for an idea. At each step write the user's **inner monologue**: short, honest, in their words, including the things they'd never say to a researcher ("is this a scam?", "ugh, another form", "wait, what did I just agree to?"). Then run the 7 questions against that step.

For a **PRD**, also look for moments the spec forgot — they're where UX usually breaks: first run and empty states, errors and failures, waiting and loading, permissions, the moment after success, coming back after a long gap, and leaving (cancel, delete, log out).

For a **rough idea**, imagine the first five minutes and the first week. Find the 2–3 make-or-break moments (usually: the first promise, the first value, the first return) and focus there.

### 4. Diagnose with principles
For each moment of doubt, confusion, friction or delight, name the principle(s) at work from the reference files and give the evidence grade. Prefer one precise principle over five loose ones — naming everything dilutes the insight. If something matters and no principle fits, say what you see in plain words; insight beats labels.

### 5. Prescribe concrete fixes
Every fix must be specific enough to build: the new copy, the moved button, the step removed, the timing changed. "Reduce friction" is not a fix; "ask for date of birth after the first workout, not at signup" is. For each fix give:
- **The science** — principle + evidence grade
- **The art** — a story, analogy or idea that makes it click for a team (from `references/wisdom.md` or the principle card)
- **Impact / effort** — rough, so the PM can prioritise

### 6. Run the ethics check
Read `references/ethics.md`. Every recommendation — and every existing pattern in the design — passes the light/dark test. Call out manipulative patterns already present, even if the user didn't ask. Great UX that tricks people is not great UX; it's debt with interest paid in trust. Keep it about users and trust, not law: don't cite regulations or regulators (see `ethics.md`).

### 7. Score and turn into experiments
Give the 7-question scorecard (below), then convert the top fixes into experiments. This is what turns taste into science: a prediction, a metric, and a way to be proven wrong.

## Output format

```markdown
# User Mind Review: <product / flow>

**In one line:** <the single most important thing the user is feeling, and the fix>

_Evidence key: 🟢 strong · 🟡 mixed or conditional · 🔴 failed replication, hypothesis only · ⚪ framework or heuristic_

## Frame
- Behaviour we want: ...
- Primary user & arriving state of mind: ...
- Minds walked: <primary> + <others>
- Assumptions: ...

## Walkthrough
### Step 1: <screen / stage>
💭 "<inner monologue, 1–3 lines>"
| Question | Verdict | What's happening | Principle (evidence) |
|---|---|---|---|
(only the questions that matter at this step; ✅ / ⚠️ / ❌)

### Step 2: ...

## Other minds
- <mind>: where their experience differs, in 2–4 bullets

## Fixes (ranked)
| # | Fix (specific) | Why it works — the science | Make it click — the art | Impact | Effort |

## Ethics check
- Existing dark patterns found: ...
- Every recommendation passes / adjusted: ...

## 7-Question Scorecard
| Question | Now (0–5) | After fixes (0–5) | Why |
| Do I notice it? | | | |
| Do I get it? | | | |
| Do I want it? | | | |
| Can I do it now? | | | |
| Do I trust it? | | | |
| How did it feel? | | | |
| Will I come back? | | | |
_Structured judgment, not measurement — the experiments below are how you find out._

## Experiments
| # | Hypothesis | Metric | Expected direction | How to run (A/B, holdout, usability test) |
Hypothesis format: "Because <principle>, we believe <change> will cause <behaviour> for <mind>."

## Principles used
- <principle> — <evidence grade> — <one-line source>   (only those behind the fixes; ≤ ~12)
```

If the user wants something visual or shareable, also produce the one-page HTML summary from `assets/walkthrough.html`. It reads top to bottom: the verdict and the 7-question scorecard, then what the user is thinking (thought bubbles only), then the top fixes (each with before → after, one line of why, and side-by-side boxes for the psychology or heuristic and a "make it click" line from a thinker or product leader), then what to keep. Keep principle names out of the story, and follow the quoting rules for the "make it click" lines. The comments at the top of the template give the rules.

## Writing guidance

- **Monologue is the heart.** Write it the way a real person thinks — short, specific, a little impatient, sometimes funny. "Why does a water-reminder app need my location?" lands; "The user may experience privacy concerns" doesn't.
- **Evidence honesty is the differentiator.** Grade every principle (🟢 strong, 🟡 mixed or context-dependent, 🔴 failed replication — hypothesis only, ⚪ framework or practitioner heuristic). Never present a 🔴 effect as fact. When a famous effect is shaky, say so and suggest what to rely on instead — this is often the most valuable line in the review.
- **Use stories and quotes to explain, not to decorate.** One well-placed idea per section beats a quote on every line. Follow the quoting rules in `references/wisdom.md`: verbatim only for public-domain texts and the short verified quotes listed there; paraphrase modern thinkers and link to the source; never invent a quote or put words in a real person's mouth; never use a misquote from `references/evidence.md`.
- **Specific beats general.** Rewrite the actual button text, error message or headline. Show before → after.
- **Respect the team's constraints.** If a fix is big, offer a small version too.
- **Delight comes last.** Fix "do I get it", "can I do it" and "do I trust it" before adding delight — confetti doesn't rescue a confusing flow.
- **Name what's already good.** Teams need to know what to protect, not only what to change.
- **Deep, not long.** A PM should be able to read the review in about 10 minutes and forward it. Aim for roughly 2,500–4,000 words for a full flow, far less for a single screen. Explain each principle once, where it first matters, and only reference it by name after that. In walkthrough tables, keep only the questions that matter at that step. "Principles used" lists only the principles behind the ranked fixes: at most about 12, one line each. Spend the words on monologue, specific fixes and rewritten copy.
