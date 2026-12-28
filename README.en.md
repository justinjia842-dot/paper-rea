# Paper REA · Reverse engineering research papers

**You know how the paper ends. Could you have picked the next experiment without knowing the answer?**

Paper REA is a Codex skill for practicing research decisions. It traces a result back to the evidence it depends on, then walks forward from the first clue. At each turning point, it explains which options were still plausible and what the next step could resolve.

[简体中文](README.md) · [Worked examples in Chinese](examples/two-papers.md) · [Skill instructions](skills/paper-rea/SKILL.md) · [MIT](LICENSE)

## Install

Paste this line into a **Codex conversation**.

```text
$skill-installer install https://github.com/justinjia842-dot/paper-rea/tree/main/skills/paper-rea
```

On the next turn, type `$paper-rea`. If it doesn't appear, restart Codex. The skill contains Markdown and YAML files only. It needs no extra MCP service or API key.

## Try it

Attach a PDF or provide a paper URL, arXiv identifier, or DOI. The skill defaults to plain Chinese. Ask for English in the prompt.

```text
$paper-rea https://arxiv.org/abs/2510.04212v4
Respond in English. Start with the training failure. At each turning point, tell me what was known and what made the next step worth trying.
```

For a guided exercise, try this prompt.

```text
$paper-rea https://arxiv.org/abs/2310.17813v2
Coach me in English. Give me only the starting problem. Ask me to choose one next step, wait for my answer, then compare my idea with the paper.
```

To focus on a proof, attach the paper and ask which step would fail if a particular lemma were removed. For an experiment, ask which alternatives a control rules out and which ones survive.

## A decision to try

A model uses one intermediate result twice. It feeds the next layer and is reused to compute gradients. Computing that result more precisely restores stable training. **How would you isolate which use matters?**

<details>
<summary>Reveal the experiment</summary>

Keep the low-precision value on the forward pass. Recompute a separate, higher-precision copy only when the backward pass needs it.

Training stabilized in the reported case. If the forward error alone had been enough to cause failure, this change would not have rescued the run. The result still leaves room for interactions between the two paths.

The experiment comes from [Qiu and Yao, §3.2, pp. 4–5](https://arxiv.org/pdf/2510.04212v4#page=4). The alternative explanation and prediction here are a teaching reconstruction.

</details>

## Evidence and limits

A walkthrough distinguishes reported results, plausible reconstructions, and proposed follow-ups. It points to figures, equations, sections, or proofs when available. A published argument can support several possible discovery routes. Unreported attempts and private motives remain unknown. If only the abstract is available, expect a partial reconstruction.

## Manual installation

[Download the ZIP](https://github.com/justinjia842-dot/paper-rea/archive/refs/heads/main.zip) and extract it. Copy only the inner `skills/paper-rea` folder into one of these locations.

- User-wide on macOS or Linux — `~/.agents/skills/`
- User-wide on Windows — `%USERPROFILE%\.agents\skills\`
- One project — `.agents/skills/` in the project root

The installed path should end in `paper-rea/SKILL.md` with `agents/` and `references/` alongside it. If a copy already exists, back up edits and move the old folder outside the skill search path before reinstalling. Keep one active copy per name.

See [Codex skills](https://developers.openai.com/codex/skills/) and [OpenAI’s installation examples](https://github.com/openai/skills#installing-a-skill).

## Credits

The name is inspired by [Reverse Engineer Anything](https://github.com/morluto/rea). Paper REA is an independent project for understanding research decisions. The examples link to the original papers.

Released under the [MIT License](LICENSE).
