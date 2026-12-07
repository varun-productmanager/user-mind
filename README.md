# User Mind 🧠

**Turn the art of UX into a science.**

Give it a design, a PRD or a rough idea. It walks through the product *as your user, thinking out loud*. It shows where they'll notice, doubt, stall, trust, smile or leave, and why, with an evidence grade for each reason. Then it tells you exactly what to change and how to test it.

It's built for product managers who know great UX matters but can't always say *why* a screen feels off, or win the argument in a design review.

## Why this exists

Most UX feedback is taste: "feels cluttered", "I'd move this up". Taste is hard to teach, hard to defend and impossible to test. User Mind replaces *"I feel"* with:

| Instead of… | You get… |
|---|---|
| "Users might be confused" | 💭 *"Wait — is ₹499 per month or per year? I'll come back later."* (I won't.) |
| "Reduce friction" | "Move date of birth to after the first workout; cut signup from 7 fields to 2" |
| "Use social proof" | The principle, its evidence grade, and whether it helps *this* user, at *this* moment |
| "I think this will work" | "Because of the peak–end rule, we believe ending on a progress summary will raise D7 return for first-timers": a test that can prove you wrong |

## The 7 questions in your user's head

Users never think "Hick's Law". At every step they silently ask seven questions, and a "no" to any of them loses them. Every review is organised around these:

| # | The user asks | What's at play |
|---|---|---|
| 1 | **Do I notice it?** | attention, visual hierarchy, banner blindness, habituation, satisficing (users scan, they don't read) |
| 2 | **Do I get it?** | cognitive load, mental models, conventions, curse of knowledge, information scent |
| 3 | **Do I want it?** | jobs to be done, Delta 4, loss aversion, framing, anchoring, scarcity, social norms, optimism about our future selves |
| 4 | **Can I do it — right now?** | friction, defaults, Fitts's law, response time, feedback, error forgiveness, the pain of paying |
| 5 | **Do I trust it?** | ability-benevolence-integrity, uncertainty, permissions, credibility, authority & liking |
| 6 | **How did that feel?** | peak–end rule, goal-gradient, endowed progress, tone of voice |
| 7 | **Will I come back?** | habits, cues, commitment & consistency, self-determination, streaks, sunk cost, fresh starts, reactance |

## What you get

- **In one line**: the single most important thing your user is feeling, and the fix
- **The walkthrough**: step by step, with the user's inner monologue and a ✅ ⚠️ ❌ verdict on each of the 7 questions that matters at that step
- **Other minds**: the same flow through the eyes of the First-Timer, Rusher, Sceptic, Expert, Anxious, Returner, Access Mind (accessibility) or Bharat Mind (tier-2/3, vernacular, patchy network)
- **Ranked fixes**: each with *the science* (principle + evidence), *the art* (a story or idea that makes it click for your team), impact and effort
- **Ethics check**: a five-question light/dark test on every recommendation *and* on what's already in your design
- **7-question scorecard**: now vs after fixes
- **Experiments**: hypotheses, metrics and how to run them
- **Optional one-page HTML**: verdict and scorecard, what the user is thinking, fixes with the psychology and a line from a product leader, and what to keep. Shareable in a link or a deck

**See full examples:** [a fitness-app onboarding design](examples/design-review.md) · [a PRD](examples/prd-review.md) · [a rough idea](examples/idea-review.md)

## What makes it different

**1. It's honest about evidence.** Behavioural science has had a replication crisis. All 84 principles are graded 🟢 strong · 🟡 mixed · 🔴 failed replication · ⚪ framework. It knows that ego depletion, the jam-study version of choice overload, the Zeigarnik memory effect, "21 days to form a habit" and "7±2 menu items" didn't hold up, and it tells you what to rely on instead. That's usually the line that earns credibility in a review.

**2. It thinks like a person, not a checklist.** The inner monologue is the heart of it: *"Why does a water-reminder app need my location?"* lands in a way that "privacy concerns may arise" never will.

**3. It explains with wisdom, not jargon.** Lao Tzu on why empty space makes a room useful. Marcus Aurelius on doing few things. Kabir on why habits ripen slowly. Odysseus tied to the mast as the first commitment device. Aesop's milkmaid, spilling the milk while planning the dress. Aristotle on ethos, pathos and logos as the three parts of trust. Plus ideas from people PMs follow on X: Kunal Shah's Delta 4, Rory Sutherland on psychological solutions, Shreyas Doshi on product sense, Julie Zhuo on how products make people feel, Jared Spool's $300 million button. Each one is paraphrased and linked to its source.

**4. Ethics is built in.** Every principle has a dark side, and the skill names it. It flags fake urgency, confirmshaming, sneaking, hard-to-cancel flows and other deceptive patterns even when you didn't ask.

**5. It works before there's a design.** It can review a one-line idea: it imagines the first five minutes and the first week, and finds the two or three moments that make or break it.

## Install

This follows the open [Agent Skills](https://agentskills.io) `SKILL.md` format.

**Claude Code**

```bash
git clone https://github.com/varun-productmanager/user-mind.git ~/.claude/skills/user-mind
```

**Claude.ai / Claude desktop**: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

**Other agents** that support `SKILL.md`: point them at this folder per their docs.

## Try it

> Here's our onboarding: splash → sign up with email, password, name, DOB, gender, height, weight → allow notifications → allow location → pick 3 goals → paywall (₹499/month, 7-day free trial) → home. 60% drop before the paywall. Review it from the user's point of view.

> Review this PRD for a "split the bill" feature in our payments app. [paste PRD]

> Rough idea: an app that reminds small shop owners to collect money customers owe them, over WhatsApp. How will users feel about it, and what could make or break it?

## Repo layout

```
SKILL.md                  the process the agent follows
references/
  01-notice.md … 07-return.md   84 principle cards, one file per question
  minds.md                the user "minds" to walk through as
  ethics.md               the light/dark test and deceptive patterns
  wisdom.md               philosophy, books, voices from X, and quoting rules
  evidence.md             evidence grades, failed replications, famous misquotes
assets/walkthrough.html   one-page HTML summary template
examples/                 full sample outputs
evals/                    test cases with the checks a good answer must pass
```

## Honest limits

- **It doesn't replace watching real users.** It generates sharp, structured hypotheses quickly. The scorecard is structured judgment, not measurement, which is why every review ends with experiments.
- **Quotes are handled carefully.** Verbatim quotes come only from public-domain texts or short, verified sources. Modern thinkers are paraphrased with a link, and famous misquotes (Henry Ford's "faster horses", for one) are blocked. Check the linked source before you put an idea on a slide.

## More skills for PMs

[feature-abuse-review](https://github.com/varun-productmanager/feature-abuse-review) ·
[india-payment-failure-matrix](https://github.com/varun-productmanager/india-payment-failure-matrix) ·
[regulation-to-backlog](https://github.com/varun-productmanager/regulation-to-backlog)

## Contributing

Know a principle that's missing, a study that changed, or a better story to explain one? Open an issue or PR, with a source link for any research claim.

## License

MIT
