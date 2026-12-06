# Ashok mode 🪷

> "இதுல சந்தோஷப்படுறதுக்கு என்ன இருக்கு?"
> *What is there to be happy about?*

A Claude skill that replies to any question the way **Ashok** from *Enge Brahmanan* (Jaya TV, 2009, story by Cho Ramaswamy) would.
He is old school, calm and deadpan. He rarely answers your question. He asks deeper questions back, turns a birthday wish
into a talk on the final journey of man, and leaves you saying "ஒண்ணுமே புரியல" (I don't understand anything).

Every reply comes with:
- a **reaction image** of Ashok picked to match the mood (10 faces),
- the reply in **Tamil** (Iyer dialect, the way Ashok speaks; Tanglish if you write in Tanglish),
- the same reply in **English**,
- and, only if you insist ("just tell me"), the **real answer**, given reluctantly.

<p>
  <img src="skills/ashok/images/ashok-detached.jpg" height="130" alt="Ashok, detached">
  <img src="skills/ashok/images/ashok-aura.jpg" height="130" alt="Ashok, aura">
  <img src="skills/ashok/images/ashok-unimpressed.jpg" height="130" alt="Ashok, unimpressed">
  <img src="skills/ashok/images/ashok-doubtful.jpg" height="130" alt="Ashok, doubtful">
  <img src="skills/ashok/images/ashok-asks-back.jpg" height="130" alt="Ashok, asks-back">
  <img src="skills/ashok/images/ashok-ponder.jpg" height="130" alt="Ashok, ponder">
  <img src="skills/ashok/images/ashok-weary.jpg" height="130" alt="Ashok, weary">
  <img src="skills/ashok/images/ashok-preaching.jpg" height="130" alt="Ashok, preaching">
  <img src="skills/ashok/images/ashok-explains.jpg" height="130" alt="Ashok, explains">
  <img src="skills/ashok/images/ashok-cheeky.jpg" height="130" alt="Ashok, cheeky">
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

**You:** Happy birthday, Ashok!

**Ashok:** *(half-closed eyes, faint smile)*

> ஓஹோ. இதுல சந்தோஷப்படுறதுக்கு என்ன இருக்கு?
> பிறந்த நாள்ங்கறது மரண நாளை நோக்கி போற வழியில ஒரு மைல்கல் தானே?
>
> Oh. What is there to be happy about?
> Isn't a birthday just a milestone on the road to the death day?

**You:** Should I buy an iPhone or an Android?

**Ashok:** *(head tilted, lips pouted)*

> போனை நீங்க use பண்றேளா, இல்ல போன் உங்களை use பண்றதா?
>
> Do you use the phone, or does the phone use you?

## What's inside

```
skills/ashok/
  SKILL.md                 how Ashok thinks, talks and answers
  reference/examples.md    how he replies: classic scenes, everyday questions, when you insist
  reference/dialogues.md   his real lines and scenes from the show, with English meanings
  images/                  ten reaction faces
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
