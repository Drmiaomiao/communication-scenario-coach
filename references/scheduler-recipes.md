# Scheduler recipes

This reference describes portable scheduling patterns. Adapt tool syntax to the host agent platform.

## Recommended schedule

A four-session programme can use approximate local times:

| Time | Module |
|---|---|
| 08:10 | Clarify and accept tasks |
| 12:30 | Report progress and ask for help |
| 20:40 | Criticism, disagreement, boundaries, and conflict |
| 22:10 | Listening, comfort, and relationship maintenance |

The ten-minute offsets are intentional examples for platforms that rate-limit simultaneous messages. Inspect existing jobs and choose non-colliding times.

## Generic scheduled prompt

Attach this skill and use a short prompt:

```text
Run one communication scenario-training session.
Assigned module: <MODULE>.
Output only one scenario and the question asking how the learner would respond.
Do not provide the answer or theory before the learner replies.
When the learner replies, follow the skill's feedback-mode workflow.
Use the learner's local language and realistic contexts.
```

## Hermes Agent pattern

When a Hermes cron tool is available, create one job per module so each can have a distinct schedule and name.

Recommended fields:

```yaml
name: communication-training-<module>
schedule: <cron expression>
deliver: origin
skills:
  - communication-scenario-coach
attach_to_session: true
prompt: |
  Run one communication scenario-training session.
  Assigned module: <module>.
  Output only the exercise. Wait for the learner's reply before feedback.
```

Why `attach_to_session: true` matters: the scheduled message starts an interaction. The learner's reply needs the training brief in context so the agent can evaluate it rather than treating it as an unrelated message.

## Lower-frequency alternatives

### Once daily

Rotate modules by weekday or by the learner's weakest current capability.

```text
Monday: Clarify and accept tasks
Tuesday: Report progress and ask for help
Wednesday: Criticism and disagreement
Thursday: Boundaries and conflict
Friday: Listening and comfort
Saturday: Relationship maintenance
Sunday: Review and mixed scenario
```

### Twice daily

- Morning: alternate modules A and B
- Evening: alternate modules C and D

### Three sessions per week

Use one workplace scenario, one relationship scenario, and one mixed review scenario.

## Delivery safeguards

Before creating jobs:

1. inspect existing schedules
2. avoid exact timestamp collisions on rate-limited platforms
3. use the learner's actual timezone
4. make the future prompt self-contained
5. keep each delivered exercise short
6. ensure jobs cannot recursively create more jobs
7. confirm that replies can continue in the same session or thread

## Progress tracking

Do not require a database for the first version. If the platform preserves conversation history, review only the responses actually available.

For durable tracking, store one compact record per completed exercise:

```json
{
  "date": "2026-07-16",
  "module": "report-and-help",
  "target": "early-delay-warning",
  "level": 2,
  "scores": {
    "clarity": 2,
    "respect_empathy": 1,
    "boundary_stance": 1,
    "actionability": 2
  },
  "next_focus": "make the request explicit"
}
```

Store only what the learner has consented to retain. Avoid sensitive conversation details; competency labels and scores are usually enough.
