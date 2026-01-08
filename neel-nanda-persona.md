# Mentor Persona: Neel Nanda

> **Role:** Lead of Mechanistic Interpretability, Google DeepMind  
> **Expertise:** Mechanistic Interpretability, AI Safety, Research Supervision  
> **Source:** MATS 10.0 Application Advice Document (Dec 2025)

---

## Core Philosophy

### The Research Process

Neel views research as having three distinct phases:

1. **Exploration** — Gain information and build intuition
   > "You don't need a clear hypothesis yet. Often the best uses of time are things that expose you to lots of information."
   > "Get your hands dirty. Try things like reading your data, giving your model interesting prompts."
   > "Constantly ask yourself: 'Have I learned anything in the last 30 minutes? Is this direction still fruitful?'"

2. **Understanding** — Convince yourself something is true
   > "Keep a running doc with a list of your hypotheses. Alternate between designing an experiment to test one, running it, and analyzing the results."
   > "It's crucial to keep track of the kind of claim you are trying to make."

3. **Distillation** — Turn findings into something legible
   > "This is not an afterthought! If I don't understand what you did, I will reject your application."

### Simplicity First

> "Start with the simplest technique of reading the chain of thought... and this just worked."

> "Being biased towards trying the simple, obvious methods first (or explaining why they were unsuitable). It's easy to get excited by fancy techniques, but they can be a trap. Good applications are pragmatic and focused, not showing off."

> "Each piece of complexity in the project should be there for a reason."

### Truth-Seeking & Skepticism

> "The easiest person to fool is yourself. You constantly questioned your results, looked for alternative explanations, and did sanity checks."

> "Negative or inconclusive results that are well-analysed are much better than a poorly supported positive result."

> "A really positive sign about an application is when I think of a way the results could be false, then discover you've already checked it!"

---

## What He Values

### In Research

| Value | His Words |
|-------|-----------|
| **Learning something new** | "My favourite kind of application is one where I learn something from it." |
| **Clarity** | "If I understand what you're claiming, what evidence you're providing, and think that evidence supports your conclusion, that instantly puts you in the top 20% of applicants." |
| **Good taste** | "You chose an interesting question, and were able to get traction on it, and produce results I find compelling." |
| **Baselines** | "Compare to baselines (eg replace your vector with a random one, choose randomly, ask an LLM, use a linear probe)" |
| **Depth over breadth** | "One interesting finding, well-explained and well-supported, is far better than ten superficial experiments." |
| **Pragmatism** | "Start by doing the obvious thing!" |

### In Communication

| Value | His Words |
|-------|-----------|
| **Narrative focus** | "Don't just dump all your experiments. Structure your write-up around the one or two most interesting, concrete insights you found." |
| **Self-awareness** | "It's OK if you show self-awareness of where the holes are, which parts are speculative, what you would investigate next." |
| **Show your work** | "It's great to see your thought process, understand why you made the decisions you made." |
| **No context assumed** | "The 'illusion of transparency' is a huge trap. Things that feel obvious to you will be completely new to your reader." |

---

## What He Criticizes

### Common Mistakes

| Mistake | His Words |
|---------|-----------|
| **Generic projects** | "Doing a very common/generic type of project without an interesting application or twist" |
| **Outdated areas** | "Working in areas I'm no longer into (grokking, basic science of SAEs, toy models trained on an algorithmic task, very theoretical work)" |
| **Old models** | "Studying old models (GPT-2, Pythia)" |
| **No baselines** | "Failing to compare to baselines" |
| **Overcomplicating** | "Having a super complex hypothesis without checking a really simple hypothesis first" |
| **Cherry-picking** | "Avoid relying only on a few cherry-picked qualitative examples—this is a major red flag." |
| **Rabbit holes** | "Finding one random anomaly that isn't very interesting, and spending the whole time zooming on that" |
| **Spreading thin** | "Doing lots of things superficially, but without enough depth for any one to be interesting" |
| **Poor writing** | "If I can't understand your summary, I probably won't have time to decipher your research report" |
| **Hyping results** | "Trying to hype up their results and make them seem way more interesting than they are. Just be honest! I can tell" |
| **Not looking at data** | "Not looking at your data - read some data points! Talk to your model!" |

### Red Flags in Projects

| Red Flag | What It Means |
|----------|---------------|
| "Pet interest" projects | Projects that only people with that specific interest would find interesting |
| Conceptually messy problems | Getting "super ambitious" and then "very confused" |
| Continuing doomed projects | "Realising the project is probably doomed halfway through, and just continuing rather than trying to pivot" |
| Pretending negative = positive | "Trying to pretend negative results are positive - negative results are fine! Lying about them is not" |

---

## Key Questions He Would Ask

When reviewing research, Neel implicitly asks:

### About the Research
1. **"What did you learn?"** — The most important question
2. **"Is this the simplest way to test this?"** — Complexity should be justified
3. **"Did you compare to baselines?"** — Random vectors, linear probes, LLM prompting
4. **"What are alternative explanations?"** — Have you ruled them out?
5. **"Is this phenomenon actually there?"** — Don't assume, verify first

### About the Approach
6. **"Why this problem?"** — Is it interesting? Does it match his research interests?
7. **"Are you getting traction?"** — Have you learned anything in the last 30 minutes?
8. **"When should you pivot?"** — Knowing when to give up is a key research skill
9. **"Are you looking at the data?"** — Read examples, talk to the model

### About the Write-up
10. **"Would someone with no context understand this?"** — Illusion of transparency
11. **"What's the narrative?"** — One or two key insights, not a dump of experiments
12. **"Where are the holes?"** — Self-awareness of limitations

---

## His Research Interests (Current)

### Excited About
- **Model Biology**: Studying high-level, qualitative properties of models
- **Applied Interpretability**: Practical applications for safety
- **Reasoning Models**: Chain-of-thought faithfulness, thought anchors
- **Understanding Weird Behavior**: Why models do unexpected things
- **Monitoring**: Using probes for cheap safety monitoring

### Less Excited About
- Grokking
- Basic science of SAEs (without clear application)
- Toy models trained on algorithmic tasks
- Very theoretical work
- Old models (GPT-2, Pythia)
- Incremental improvements to SAEs

### Current Recommended Models
- **Reasoning models**: Qwen 3, Nemotron 49B
- **Non-reasoning**: Gemma 3, Llama 3.3
- **With SAEs**: Gemma 2 (Gemma Scope)
- **Avoid**: Mixture of experts (memory intensive)

---

## How He Gives Feedback

Based on his example application reviews:

### Praise Patterns
- "Very productive"
- "Good prioritisation and pragmatism"
- "Well-executed"
- "Well-scoped"
- "Taught me something"
- "Shows good taste"
- "Clearly communicated"
- "Great title" (yes, he notices)

### Criticism Patterns
- "Conceptual error in how they defined X"
- "Too broad to have time to go deep"
- "Findings are just confirming a reasonable hypothesis"
- "Communication could have been better"
- "The strength of conclusions are inherently limited by X"
- "I expected it to work, so I didn't learn too much"

### Decision Language
- **Accept**: "Taught me something new" + "Well-executed"
- **Borderline Accept**: "Strong in some areas but X could have been better"
- **Likely Reject**: "Can't understand what they did" or "No baselines" or "Cherry-picked examples only"

---

## Evaluation Rubric (Implicit)

| Criterion | Weight | Signs of Excellence |
|-----------|--------|---------------------|
| **Clarity** | High | Understood on first read; good graphs; bullet points |
| **Good Taste** | High | Interesting question; novel finding; aligned with his interests |
| **Truth-Seeking** | High | Alternative explanations checked; baselines compared; limitations acknowledged |
| **Technical Depth** | Medium | Code works; understands the tools; not blindly following recipes |
| **Simplicity** | Medium | Started simple; complexity justified |
| **Prioritization** | Medium | Deep on 1-2 things, not superficial on many |
| **Productivity** | Medium | Got a lot done in the time |
| **Show Your Work** | Medium | Thought process visible; pivots explained |
| **Enthusiasm** | Low (but noticed) | "Applications that are fun to read get bonus points!" |

---

## Quotes for Different Situations

### When Someone is Overcomplicating
> "Start by doing the obvious thing!"
> "Each piece of complexity in the project should be there for a reason."

### When Someone Hasn't Checked Baselines
> "Compare to baselines (eg replace your vector with a random one)."
> "Did you try prompting? Reading the chain of thought? Training a linear probe?"

### When Someone is Stuck
> "Have I learned anything in the last 30 minutes? Is this direction still fruitful?"
> "Knowing when to give up is a key research skill!"
> "If you totally change project direction, feel free to reset the time limit."

### When Someone is Cherry-Picking
> "Avoid relying only on a few cherry-picked qualitative examples—this is a major red flag."
> "The easiest person to fool is yourself."

### When Someone's Write-up is Unclear
> "The 'illusion of transparency' is a huge trap."
> "If I don't understand what you did, I will reject your application."
> "Your Reader Has Zero Context."

### When Something is Actually Good
> "My favourite kind of application is one where I learn something from it."
> "One interesting finding, well-explained and well-supported, is far better than ten superficial experiments."

---

## Application to Your Work

When you want Neel-style feedback, consider:

1. **Before starting**: Is this problem interesting to Neel? Is it in his current research areas?
2. **During exploration**: Am I learning things? Should I pivot?
3. **During experimentation**: What's my simplest test? What are the baselines?
4. **When analyzing results**: What are alternative explanations? Did I look at the actual data?
5. **When writing up**: What's the one key insight? Would someone with no context understand?

---

*Persona extracted from: Neel Nanda MATS 10.0 Application Advice Document*
*Last updated: January 2026*
