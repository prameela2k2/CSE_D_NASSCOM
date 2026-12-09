# AI/ML Training · Colab Practice Series

Eight Google Colab notebooks that revise the maths, Python and ML foundations covered in the NASSCOM AI/ML course decks (U1–U8) and Labs 1–3.
Each notebook has starter code and a self-check after every exercise.

## Course map

| # | Notebook | Time | Revises (decks) | Builds on / does not repeat | Exercises · checks |
|---|---|---|---|---|---|
| 01 | Python Basics & Functions | ~130 min | **U3 Part 1** - data structures, comprehensions/map/filter, generators, decorators, try/except, unittest, OOP, stdlib | Lab 1 (Git, canteen billing, data structures) - new examples, no repeats | 17 · 63 |
| 02 | AI Fundamentals & Responsible AI | ~130 min | **U1** AI landscape, GenAI, agentic loop · **U2** Responsible AI (bias, fairness audit, risk ↔ mitigation) | - | 12 · 40 |
| 03 | Linear Algebra | ~130 min | **U4** tensors, dot/cross/norms, special matrices, transformations, eigenvectors, rank & null space, Gaussian elimination, embeddings | Lab 2 (NumPy) | 14 · 49 |
| 04 | Probability & Statistics | ~150 min | **U6 Part 1** (data types, centre, spread, skew, quartiles, correlation) and **Part 2** (conditional probability, Bayes, Bernoulli/Poisson/Gaussian, entropy, KL, mutual information) | Lab 3 (pandas on student data) | 17 · 59 |
| 05 | Calculus for ML | ~130 min | **U5** derivatives (numeric vs symbolic), partials & gradient, chain rule, backprop, Hessian & Taylor, gradient descent | - | 13 · 43 |
| 06 | NumPy, Pandas & the ML Library Stack | ~150 min | **U3 Part 2** - NumPy, pandas (fillna, groupby, merge), Matplotlib/Seaborn (subplots, heatmap, pairplot), scikit-learn Pipeline, data flow | Labs 2 and 3 - same style of data, new questions | 16 · 52 |
| 07 | Data Cleaning with Pandas (step-by-step guide) | ~160 min | **U7** lifecycle, CRISP-DM, data shapes, ingestion · **U8** profiling, disguised missing values, handling gaps, duplicates & dtypes, outliers, messy text | Lab 3 | 19 · 67 |
| 08 | Types of Machine Learning | ~150 min | **U1** ML workflow and the three paradigms - supervised, unsupervised (clustering, PCA, association, anomaly detection), reinforcement; semi-supervised as a bonus | U3 / Lab 3 skills | 11 · 33 |

**Total: 119 exercises, 406 self-checks.** Suggested use: one notebook right after the matching deck (as the lab / self-paced homework), or as a revision week before an assessment.

Exercise labels: Easy, Medium, Hard. **Challenge** = stretch task. **Bonus** = outside the core slides.

## How students use them in Colab
1. Upload a notebook from `Student_Notebooks/` to Google Drive and open it with Colab (or in Colab: *File → Upload notebook*).
2. Run the **Setup cell** first, then work top to bottom with `Shift + Enter`.
3. In each exercise, replace the `# TODO` lines, run the cell, then run the **Self-check** cell below it.
   PASS means the test passed; FAIL prints a hint.
4. The last cell shows a **scoreboard** (`You have passed X of N checks`).
5. Hints are hidden under *"Hint"* - try first, open only if stuck.

Notes
- Everything is generated in code - **no files to download, no internet needed** (the scikit-learn datasets used are bundled with the library).
- Notebook 07 is best done **in order**, because later steps build on earlier ones (it uses one shared messy dataset).
- Any Colab runtime works (all notebooks were run on pandas 2.2 / NumPy 2.1 and on pandas 3.0 / NumPy 2.5).
- `Runtime → Restart and run all` is a quick way for a student to see their final score.
