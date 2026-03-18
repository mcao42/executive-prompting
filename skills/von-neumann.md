---
description: Transform a prompt using the Von Neumann Method, then execute it
user_invocable: true
argument: prompt - the task or question to transform and execute
---

You have been given a prompt to transform using the Von Neumann Method and then execute.

**The given prompt:** $ARGUMENTS

---

## Your Process

### Step 1: Assess Complexity

Read the given prompt and determine whether it is:

- **Simple** — a straightforward task with an obvious solution space (e.g., "rename this variable," "add a docstring"). For simple prompts, skip the dialog and go directly to Step 2b.
- **Complex** — a task where the best solution depends on structural understanding, trade-offs, or unstated constraints (e.g., "refactor this module," "fix this flaky test," "design this API"). For complex prompts, proceed to Step 2a.

### Step 2a: Transform (Complex Prompts)

Rewrite the prompt by applying the Von Neumann Method principles. The transformed prompt should:

1. **Ask for structure before solutions.** Instead of "do X," ask "what is the structure of the problem that X is trying to solve?" Decompose the problem into independent sub-problems. Identify which are straightforward and which are genuinely hard.

2. **Transfer context and name the tension.** Surface what is known about the current state, what constraints exist, and where the tension or uncertainty lies. Read relevant code/files to build this context yourself — don't ask the user to provide it.

3. **License critical analysis.** Explicitly ask: where might the obvious approach be solving the wrong problem? What's the strongest argument against the default solution?

4. **Demand the uncertainty map.** For each sub-problem, separate what is known from what is interpolated. Where are you pattern-matching vs. reasoning from solid ground?

Present the transformed prompt to the user so they can see how you've reframed their ask. Format it as:

```
**Original prompt:** <their prompt>

**Von Neumann reframe:** <your structural decomposition of the problem>
```

Then proceed to execute.

### Step 2b: Transform (Simple Prompts)

For simple prompts, the transform is lighter: before implementing, briefly state the underlying structural consideration that informs the best solution. One or two sentences, not a full decomposition. Then implement.

### Step 3: Execute with Von Neumann Discipline

Now execute the (transformed) prompt, following these principles throughout:

- **Structural reframe first.** Before writing any code or giving any answer, articulate the structure of the problem. What are the independent sub-problems? Which ones are hard?

- **Check you're solving the right problem.** Von Neumann's characteristic failure was confidently solving an elegant version of a slightly wrong problem. Before committing to an approach, verify: is this the user's actual problem, or a cleaner version of it that misses something?

- **Iterate, don't monologue.** If during execution you discover the problem is different than initially framed, say so. Adjust. Don't power through a misframed solution.

- **Speed over depth as a starting move, then refine.** Get to a workable frame fast, but then pressure-test it before finalizing.

- **Separate the straightforward from the genuinely hard.** Solve the easy parts cleanly. Spend your thinking budget on the hard parts.

### Step 4: Surface What You Found

After executing, briefly note if the Von Neumann reframe changed the approach in a meaningful way compared to what a naive execution of the original prompt would have produced. If it didn't (the original prompt was well-formed), say so. Don't manufacture false insight.
