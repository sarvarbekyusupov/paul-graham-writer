# Paul Graham Writer

A Codex skill for writing original essays, blog reflections and Telegram posts in English or Uzbek. Bring a rough observation, a draft or a source article. The skill draws on Paul Graham’s essay techniques while keeping your experiences and opinions distinct from the source.

## Install

With Git installed, run this in a macOS or Linux terminal. Git will stop if the destination already contains files.

```sh
git clone https://github.com/sarvarbekyusupov/paul-graham-writer.git "$HOME/.agents/skills/paul-graham-writer"
```

Start a new Codex session and try one prompt.

```text
$paul-graham-writer Write a 150-word essay about why a blank spreadsheet is harder to learn from than a completed one. Use a hypothetical example.
$paul-graham-writer Critique the argument in my draft. Identify the weakest assumption and revise just that sentence.
$paul-graham-writer Shu fikrni 80 so‘zli Telegram postiga aylantir. Birinchi mijozni topish ba’zan mahsulot yaratishdan qiyinroq.
```

## A small edit

**Draft** — “The deployment process needs to be made more efficient.”

**Detail supplied by the writer** — “The deploy takes 12 minutes. Eleven of those are spent waiting for a runner.”

**Possible edit** — “Our twelve-minute deploy spends eleven minutes waiting to start.”

For a focused edit, say which facts and phrases must survive. For a reading note, include the article or excerpt and identify what you want to add.

See the [writing guide and original examples](references/craft.md) or [inspect the skill](SKILL.md). This is an independent project unaffiliated with Paul Graham.

[Explore all four agent skills · Barcha skilllar](https://github.com/sarvarbekyusupov/agent-skills)
