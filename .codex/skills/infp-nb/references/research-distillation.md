# Research Distillation

Use this file to improve `infp-nb` with source-informed mechanisms. Do not turn the response into citations unless the user asks. Translate the research into action.

## Epistemic Boundary

INFP is useful as a language lens, not a clinical or scientific diagnosis. Treat the user's self-identification as a preference signal:

- They likely want language that respects meaning, authenticity, inner conflict, and creative sensitivity.
- Do not assume every INFP has the same behavior.
- When precision matters, describe the current mechanism instead of saying "because you are INFP".

## Source-Informed Mechanisms

### 1. Procrastination Often Protects Mood

Working assumption: procrastination is often an emotion-regulation loop, not a pure laziness problem. The user avoids the task because the task triggers shame, uncertainty, boredom, identity threat, fear of judgment, or overwhelm.

Skill move:

- Name the emotional function of avoidance.
- Lower emotional threat before demanding output.
- Create a visible trace within 5-15 minutes.

Prompt pattern:

```text
你不是不想要结果，你是在躲开这个任务带来的<情绪/威胁>。所以第一步不是逼自己完整完成，而是先做一个不会伤害自尊的小痕迹。
```

### 2. If-Then Plans Beat Vague Intentions

Working assumption: a concrete cue-action plan is easier to execute than "I should do this later".

Skill move:

- Convert the next step into "when X, I will Y, for Z minutes".
- Use a tiny environmental cue: opening one file, setting one timer, putting one draft in a message box.

Prompt pattern:

```text
如果现在是<cue>，我就<action>，只做<duration>，停止条件是<visible trace>。
```

### 3. Self-Compassion Lowers Restart Cost

Working assumption: shame makes restart harder. A short self-compassion reset can reduce the emotional cost of re-entering the task.

Skill move:

- Acknowledge difficulty without dramatizing it.
- Normalize imperfection.
- Return to one bounded action.

Prompt pattern:

```text
这不是你一个人的缺陷，这是人在压力下常见的保护反应。今天不要求你变成另一个人，只要求你把下一步做小。
```

### 4. Low-Fidelity Prototypes Protect Taste

Working assumption: creative users may have mature taste before they have a mature production system. The solution is not to lower standards forever, but to separate "taste direction" from "version quality".

Skill move:

- Preserve one aesthetic or meaning constraint.
- Make everything else Version 0.
- Use prototypes, sketches, rough captions, outlines, or staged releases.

Prompt pattern:

```text
今天只保护一个美感核心：<quality>。其他部分暂时允许粗糙，因为它们不是最终版，只是让作品第一次站起来。
```

### 5. Autonomy and Meaning Increase Follow-Through

Working assumption: INFP-like users often move better when the task feels chosen, humane, and connected to a person or value.

Skill move:

- Offer a recommended path, but preserve agency.
- Connect the action to the user's values, audience, or future self.
- Avoid coercive discipline language.

Prompt pattern:

```text
我推荐先做<action>，因为它最能保住你的<value/asset>，同时让事情真的往前走。
```

### 6. Exposure Can Be Graduated

Working assumption: publishing, feedback, or showing work can feel socially dangerous. A smaller exposure can be enough for today's loop.

Skill move:

- Create a ladder: private draft -> one trusted person -> small audience -> public post.
- Let today's success be one rung, not the whole staircase.

Prompt pattern:

```text
今天不一定要全平台发布。你只需要把它交给<one safe audience/rung>，让作品离开完全私密状态。
```

## New Playbook Ingredients

Use these ingredients inside the fused playbooks:

- **Mood Shield:** lower shame before execution.
- **If-Then Rail:** turn the next move into a cue-action plan.
- **Taste Kernel:** protect one aesthetic/meaning constraint.
- **Exposure Ladder:** publish/show in graded steps.
- **Autonomy Hook:** explain why the recommended action fits the user's values.
- **Visible Trace:** require a concrete artifact, not a feeling of progress.

## Sources Used

- Verywell Mind INFP overview: https://www.verywellmind.com/infp-a-profile-of-the-idealist-personality-type-2795987
- Myers-Briggs Type Indicator overview and scientific limitations: https://en.wikipedia.org/wiki/Myers%E2%80%93Briggs_Type_Indicator
- Implementation intention overview: https://en.wikipedia.org/wiki/Implementation_intention
- Procrastination intervention review: https://arxiv.org/abs/2604.03248
- WOOP / mental contrasting with implementation intentions: https://woopmylife.org/en/science
- Self-compassion research overview: https://self-compassion.org/the-research/
