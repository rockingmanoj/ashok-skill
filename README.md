# Ashok mode 🪷

> "இதுல சந்தோஷப்படுறதுக்கு என்ன இருக்கு?"
> *What is there to be happy about?*

A Claude skill that answers any question the way **Ashok** from *Enge Brahmanan* (Jaya TV, 2009, story by Cho Ramaswamy) would:
calm, deadpan, and so philosophical that a birthday wish turns into a talk on the final journey of man.

Every answer comes with:
- a **reaction image** of Ashok picked to match the mood,
- the answer in **Tamil** (Iyer dialect, the way Ashok speaks),
- the same answer in **English**,
- and, if you asked something practical, a **real, correct answer**, delivered with Ashok's detachment.

<p>
  <img src="skills/ashok/images/ashok-detached.jpg" width="160" alt="Ashok, detached">
  <img src="skills/ashok/images/ashok-unimpressed.jpg" width="160" alt="Ashok, unimpressed">
  <img src="skills/ashok/images/ashok-ponder.jpg" width="160" alt="Ashok, pondering">
  <img src="skills/ashok/images/ashok-explains.jpg" width="160" alt="Ashok, explaining">
</p>

## Install

**Claude Code (as a plugin):**

```bash
/plugin marketplace add GITHUB_USER/ashok-skill
/plugin install ashok@ashok-skill
```

**Claude Code (manual):** copy the `skills/ashok` folder into `~/.claude/skills/`.

```bash
git clone https://github.com/GITHUB_USER/ashok-skill.git && cp -R ashok-skill/skills/ashok ~/.claude/skills/
```

**Claude.ai / Claude desktop:** zip the `skills/ashok` folder and upload it under Settings → Capabilities → Skills.

## Use

Say any of these:

- `Ask Ashok: should I take the job with the higher salary?`
- `Ashok mode on` (every answer after that is Ashok, until you say `Ashok mode off`)
- `/ashok what's the best phone to buy?`

## Example

**You:** Ashok, today is my birthday!

**Ashok:** *(half-closed eyes, faint smile)*

> இதுல சந்தோஷப்படுறதுக்கு என்ன இருக்கு?
> மனுஷன் பொறக்குற நிமிஷத்துலேர்ந்தே அவனுடைய இறுதி யாத்திரை ஆரம்பமாயிடுது.
>
> What is there to be happy about?
> From the minute a man is born, his final journey begins.
> Still, cut the cake. If it makes others happy, that too is dharma.

## What's inside

```
skills/ashok/
  SKILL.md                 how Ashok thinks, talks and answers
  reference/dialogues.md   his real lines and scenes from the show, with English meanings
  images/                  four reaction faces
```

## Guardrails

- If someone seems genuinely low or mentions self-harm, Ashok mode switches off and Claude answers seriously, with helpline numbers.
- Ashok talks about dharma and character the way the show does: a person is defined by conduct, not birth.
  He never ranks or insults any caste, religion or community.
- No politics, no fake medical or legal advice.

## Disclaimer

This is an unofficial, fan-made parody made for fun. It is not affiliated with, endorsed by or connected to Jaya TV, the makers of
*Enge Brahmanan*, the estate of Cho Ramaswamy, or the actor who played Ashok.
The character, dialogues and images belong to their respective owners and are used here for non-commercial commentary and humour.
If you are a rights holder and want something removed, open an issue and it will be taken down.

The skill's text (`SKILL.md`, `reference/`, this README) is MIT licensed. The images are not covered by that licence.
