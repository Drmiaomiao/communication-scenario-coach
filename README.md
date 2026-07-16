# Communication Scenario Coach

A portable Agent Skill for deliberate communication practice: one realistic scenario, one learner response, one focused correction, and one optional retry.

中文名：**沟通情境训练教练**

## What it does

The skill trains four practical communication modules:

1. Clarifying information and accepting tasks
2. Reporting progress and asking for help
3. Responding to criticism, disagreeing, setting boundaries, and de-escalating conflict
4. Listening, comforting, showing appreciation, and maintaining relationships

It can run as:

- an on-demand role-play coach
- a feedback tool for messages you have already drafted
- a recurring daily training programme
- a lightweight progress reviewer

## Training loop

```text
Realistic situation
       ↓
Learner responds in their own words
       ↓
Coach identifies what works
       ↓
Coach gives one high-leverage correction
       ↓
Natural rewrite + reusable principle
       ↓
Optional retry
```

The goal is not to memorize a “perfect sentence.” The goal is to retrieve an effective response under realistic constraints.

## Repository structure

```text
communication-scenario-coach/
├── SKILL.md
├── README.md
├── LICENSE
├── references/
│   ├── competency-map.md
│   └── scheduler-recipes.md
└── evals/
    └── evals.json
```

## Install

### Hermes Agent

```bash
git clone https://github.com/Drmiaomiao/communication-scenario-coach.git \
  ~/.hermes/skills/communication-scenario-coach
```

Restart or refresh the Hermes session, then ask:

```text
每天给我做一道沟通表达情境训练题，我回答后再点评。
```

For scheduled training, ask Hermes to create recurring jobs using this skill. The scheduler guidance is in `references/scheduler-recipes.md`.

### Claude Code

```bash
git clone https://github.com/Drmiaomiao/communication-scenario-coach.git \
  ~/.claude/skills/communication-scenario-coach
```

### Other Agent Skills-compatible tools

Copy the repository into the tool's skills directory. The required entry point is `SKILL.md`.

## Example

**Coach**

> 【沟通表达训练｜汇报与求助】
>
> 你答应今天把初稿交给导师，但数据核对比预计复杂，今晚无法完成。你已经完成主体分析，还需要半天核对结果。
>
> 请直接回复：这时你会怎么说？

**Learner**

> 老师，不好意思，我今天可能交不了了，数据还有点问题。

**Coach**

> **有效之处**
>
> 你没有等到截止后才说，也明确提示了可能延误。
>
> **最值得调整的一点**
>
> “还有点问题”过于模糊，对方不知道当前进度、影响和新的交付时间。
>
> **更自然的表达**
>
> “老师，我提前汇报一下：主体分析已经完成，但数据核对比预计复杂，今晚可能无法提交完整初稿。我还需要半天完成核对，预计明天中午前发给您。您看这个时间是否可以？”
>
> **背后的原则**
>
> 延误沟通要包含：当前进度、具体障碍、新预计时间和明确确认。

## Design principles

- One primary behaviour per exercise
- One question at a time
- Feedback before theory
- One high-leverage correction instead of a fault list
- Natural language rather than corporate scripts
- Respect without automatic surrender
- Directness without aggression
- Safety before polished wording

## Attribution and copyright

The project was inspired by the deliberate-practice idea in Li Wanzhong's article:

- 什么是有效沟通？50条简单实用的沟通话术
- <https://mp.weixin.qq.com/s/_BqImwFwvZl0ODAtMhVdeQ>

This repository contains an original coaching framework and does **not** reproduce or relicense the article's complete phrase list. The repository's original content is released under the MIT License; the referenced article remains subject to its original copyright.

## License

MIT
