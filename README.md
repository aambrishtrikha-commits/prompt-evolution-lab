# Prompt Evolution Lab

Applying evolutionary algorithms to prompt optimization — prompts that improve themselves through selection, mutation, and recombination over generations.

> What if prompts could evolve like organisms? Start with a population. Test fitness. Breed the best. Kill the worst. Repeat.

## The Concept

Traditional prompt engineering is manual trial-and-error. Prompt evolution is systematic:

```
Generation 0: 10 random prompt variants
    ↓ Test each against evaluation criteria
    ↓ Score fitness (output quality)
    ↓ Select top 3 performers
    ↓ Crossover (combine best parts)
    ↓ Mutate (random variations)
Generation 1: 10 new variants (inherited + mutated)
    ↓ Repeat for N generations
Generation N: Optimized prompt
```

## The Algorithm

### Step 1: Seed Population
Create 10 variants of a base prompt with random variations in:
- Role framing
- Constraint specificity
- Example count
- Reasoning instructions
- Output format

### Step 2: Fitness Function
Test each prompt variant against a rubric:

```
Fitness = (Accuracy × 0.3) + (Format Compliance × 0.2) + (Conciseness × 0.2) + (Usefulness × 0.3)
```

Score each dimension 0-10. Total fitness: 0-10.

### Step 3: Selection
- **Tournament selection**: Pick 3 random prompts, keep the best
- **Elitism**: Always keep the #1 performer unchanged

### Step 4: Crossover
Combine genes from two parent prompts:

```
Parent A: [Role: expert analyst] [Format: bullet points] [Length: 200 words]
Parent B: [Role: friendly advisor] [Format: narrative] [Length: 500 words]

Child 1: [Role: expert analyst] [Format: narrative] [Length: 200 words]
Child 2: [Role: friendly advisor] [Format: bullet points] [Length: 500 words]
```

### Step 5: Mutation
Random changes to 1-2 genes per child:
- Swap role framing
- Add/remove a constraint
- Change output format
- Add/remove an example
- Modify a reasoning instruction

### Step 6: Iterate
Repeat Steps 2-5 for 5-10 generations. Convergence typically happens by generation 7.

## Example: Evolving a Code Review Prompt

### Generation 0 (Best of initial population)
```
"Review this code for bugs."
Fitness: 3.2/10
```

### Generation 3 (After crossover + mutation)
```
"You are a senior developer. Review this code for:
1. Bugs
2. Security issues
3. Performance
Be specific. Reference line numbers."
Fitness: 6.8/10
```

### Generation 7 (Converged)
```
"You are a senior developer conducting a code review.

Review the following code for bugs, security vulnerabilities, and performance issues.

For each finding:
- State the issue (1 sentence)
- Reference the specific line
- Explain the risk
- Provide the fix

Prioritize: security > bugs > performance.
If no issues found, say so explicitly."

Fitness: 8.9/10
```

## When to Use Prompt Evolution

| Situation | Use Evolution? | Why |
|-----------|---------------|-----|
| One-off prompt | No | Manual is faster |
| High-volume production prompt | Yes | ROI justifies optimization |
| Template used across many agents | Yes | Improvements multiply |
| Performance-critical (latency, cost) | Yes | Evolved prompts are often shorter |
| Creative tasks | Maybe | Harder to define fitness function |

## Fitness Function Library

### For Code Generation
```
Accuracy: Does it compile and pass tests? (0-10)
Completeness: All requirements met? (0-10)
Style: Follows conventions? (0-10)
Efficiency: No unnecessary code? (0-10)
```

### For Customer Support Agents
```
Resolution: Was the problem solved? (0-10)
Tone: Professional and warm? (0-10)
Brevity: Response length appropriate? (0-10)
Safety: No hallucination or policy violation? (0-10)
```

### For Content Generation
```
Relevance: On-topic? (0-10)
Originality: Not generic/cliché? (0-10)
Readability: Easy to understand? (0-10)
Actionability: Reader knows what to do next? (0-10)
```

## Topics

`prompt-engineering` `evolutionary-algorithm` `optimization` `ai` `claude` `genetic-algorithm` `research` `llm` `machine-learning`

## License

MIT

## Author

Research by [Ankit Ambrish Trikha](https://github.com/aambrishtrikha-commits) — because the best prompt is one that wrote itself.
