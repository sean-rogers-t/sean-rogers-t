# Sean Rogers

I’m a mathematician based in Chicago. I spent **five years as a game mathematician** designing slot games and testing the mathematics behind them. My work also spans university teaching, mathematical research, and professional AI evaluation.

I’m open to **research scientist and research engineer roles** in AI for mathematics, especially work on **model evaluation, automated theorem proving, and research agents**. I also welcome collaborations in representation theory and Schubert calculus.

## Professional AI evaluation

I’ve worked as a mathematics subject-matter expert on generative AI training and evaluation projects, with a focus on research-level mathematical reasoning.

A substantial part of my work involved designing **proof reconstruction** tasks from recent mathematics papers. I gave models the statement of a paper’s main theorem and asked them to construct a proof with as little additional context as possible. The challenge was deciding which definitions, hypotheses, and background results a model needed to understand the problem without giving away the key ideas of the proof.

I also evaluated proposed solutions for mathematical correctness, identified gaps in the reasoning, and wrote detailed feedback explaining where an argument broke down and what would justify the missing step.

## Game mathematics and academic research

I worked with game designers to develop slot mechanics, built probability models, and wrote production code. I tested theoretical predictions against simulations. When the results differed, I had to distinguish random variation from errors in the model or the code. I bring the same habit to AI evaluation by looking for an independent way to check a proposed solution.

I earned my PhD in mathematics at UNC–Chapel Hill, specializing in representation theory, Lie theory, and combinatorics. My [papers and dissertation](https://github.com/sean-rogers-t/springer-borel-cayley/tree/master/articles/publications) include work on the Springer morphism and a paper with Shrawan Kumar connecting representations of Levi subgroups to the cohomology of flag varieties.

## Two research projects, one question about symmetry

Follow the solutions of an equation as its inputs move around a loop. When the inputs return to their starting point, the solutions may have traded places. Which permutations are possible? This is the question of **monodromy**.

**[Springer–Borel images and generalized Cayley maps](https://github.com/sean-rogers-t/springer-borel-cayley)**

A representation gives a map from a group to its Lie algebra. I study how many points map to a typical target and how they permute as the target moves. I also use this map to determine which integral combinations of Schubert classes come from characters.

[Check a matrix by hand](https://github.com/sean-rogers-t/springer-borel-cayley/blob/master/RESEARCH_METHOD.md) · [Explore the SageMath library](https://github.com/sean-rogers-t/springer-borel-cayley/tree/master/borel)

**[Schubert monodromy](https://github.com/sean-rogers-t/schubert-monodromy)**

Here the solutions are subspaces satisfying geometric conditions. How many conditions need to move to realize every permutation? For special Schubert problems, one suffices. We also give formulas for how the genus and branching of the solution curve depend on which condition moves.

[Inspect the Lean 4 theorems](https://github.com/sean-rogers-t/schubert-monodromy#what-lean-verifies) · [See the verification runs](https://github.com/sean-rogers-t/schubert-monodromy/actions/workflows/lean.yml)

## How I work with AI agents

I choose the questions and set the criteria for a convincing answer. Two reusable skills guide the work of OpenAI Codex agents.

- **`$research-team`** divides proof development, literature review, and verification among agents. One agent can look for counterexamples while another reconstructs a calculation or formalizes a statement in Lean.
- **`$research-loop`** keeps the original question in view. Agents record the first unsupported step, preserve useful lemmas, and choose the next attempt from that record.

### An evaluation I’d like to build

Can a model spot the difference between moving **any input in a general pencil** and moving **any input in any pencil**?

A pencil is a family parametrized by a projective line. In [one Schubert problem](https://github.com/sean-rogers-t/schubert-monodromy/blob/main/RESEARCH_METHOD.md), a general pencil gives two solutions at a typical parameter. A special choice leaves infinitely many at every parameter. I’d score whether the model can construct that counterexample, explain why it works, and recover the precise theorem.

Agent reviews are internal. Lean checks the formal statement with its hypotheses. Comparing that statement with the original question is a separate part of the work.

**Interested in working together?** Reach me through the email on my GitHub profile.
