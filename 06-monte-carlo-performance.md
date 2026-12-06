# Monte Carlo Performance Engineering

Your task is to take the Monte Carlo pricer from the Option Pricing Library and make it fast and accurate, then prove both with measurements. You will extend it to path-dependent options (Asian and barrier), then improve it in two ways: engineering (parallel processing, fewer allocations, vectorisation) and mathematics (variance reduction, quasi-random numbers). Every change must be benchmarked and must still produce correct prices.

The purpose of this project is to show the core skill of a quant developer: making pricing code faster without making it wrong. Speed-ups only count if they are measured, reproducible and backed by tests that show the prices haven't changed.

The project is scoped to be completed alongside normal work commitments. We are not looking for a GPU cluster. We are looking for a disciplined sequence of measured improvements, each one explained.

## Key Features

### 1. Baseline

- Before changing anything, benchmark the existing European Monte Carlo pricer with BenchmarkDotNet at 10,000, 100,000 and 1,000,000 paths.
- Record the time, the memory allocated and the standard error for each.
- Commit these results. Every later improvement is compared against them.

### 2. Path Simulation

- Add a path generator that simulates the full price path over `n` time steps using the exact GBM step:

      S(t+Δt) = S(t) × exp[(r − q − ½σ²)Δt + σ√Δt × Z]

- Price these path-dependent options:
  - **Arithmetic Asian** (average-price) call and put
  - **Geometric Asian** call and put. These have a closed-form price, so they serve as a correctness check and as a control variate.
  - **Barrier options:** up-and-out and down-and-in, at least
- Use a common payoff interface, so new path-dependent payoffs can be added without changing the simulation code.

### 3. Parallel Processing

- Split the paths into chunks and run them in parallel (`Parallel.For` or tasks).
- Each chunk has its own random number generator, seeded from the master seed and the chunk index. **Results must be identical whatever the number of threads.** This is the most important requirement in the project.
- Combine the chunk results correctly, so the mean and the standard error match the single-threaded calculation.
- Measure the speed-up at 1, 2, 4 and 8 threads, and explain where it stops scaling.

### 4. Memory and Allocation

- Remove allocations from the hot path: reuse buffers, use `Span<T>` and `stackalloc` or `ArrayPool<T>` where appropriate, and avoid LINQ and boxing inside loops.
- Show the reduction in allocated bytes per pricing call using BenchmarkDotNet's memory diagnoser.

### 5. Vectorisation

- Use SIMD to process several paths at once, with `System.Numerics.Vector<T>`, `Vector256<T>` or the vectorised maths in `System.Numerics.Tensors.TensorPrimitives` (for example `Exp`).
- Keep a scalar version as a reference implementation. The vectorised and scalar versions must agree to within floating-point tolerance.

### 6. Faster Random Numbers

- Compare Box-Muller with at least one alternative: the polar method, Ziggurat, or the inverse normal CDF applied to fast uniforms.
- Check the output statistically: mean, variance, skewness and kurtosis on a large sample.

### 7. Variance Reduction

Implement and measure:

- **Antithetic variates** (already in the library): measure its effect on path-dependent options too.
- **Control variates:** price the arithmetic Asian using the geometric Asian as a control, estimating the optimal coefficient from the simulation.
- **Quasi-random numbers:** Sobol sequences, ideally with a Brownian bridge construction for path-dependent options. Use a well-tested direction-number set and cite it.

### 8. Measuring Efficiency

Speed alone is misleading. A faster method with a higher variance may be worse. Report **efficiency** for each method:

    efficiency = 1 / (variance × time per path)

- For each combination of techniques, report the time, the standard error, and the time needed to reach a fixed accuracy (for example, a standard error of 0.01).
- Plot the convergence: standard error against the number of paths on log-log axes. Plain Monte Carlo should show a slope of −½. Show how quasi-random numbers change it.

### 9. Correctness Safeguards

- European prices still converge to Black-Scholes.
- Geometric Asian prices converge to the closed form.
- Barrier prices are checked against the closed-form barrier formulas (Reiner and Rubinstein, 1991). Document the discrete-monitoring bias and the Broadie-Glasserman-Kou continuity correction.
- The same seed gives identical results, whatever the thread count or code path.

### 10. Input Validation

- Paths, time steps and thread counts are positive and within configured maximums.
- Barrier levels are consistent with the option type, for example an up-and-out barrier must be above spot.
- Unsupported option and technique combinations fail with a clear message.

## Scope Assumptions

- GBM only. Stochastic volatility (Heston) is an optional extension.
- CPU only. A GPU is optional.
- European exercise only. American Monte Carlo (Longstaff-Schwartz) belongs to the option library's roadmap.

## Review Criteria

### GitHub Submission

- Builds on the Option Pricing Library, either as a project in the same repo or as a referenced package.
- `.gitignore` is present. BenchmarkDotNet artefacts are summarised in docs, not committed raw.
- Commits follow the Git standards at the end of this file, with each optimisation in its own branch.
- `main` builds and runs.

### Documentation

- A results page (`docs/PERFORMANCE.md`) with one table per stage, each comparing before and after, and the machine specification (CPU, cores, .NET version).
- The convergence and efficiency charts.
- An explanation of each technique and why it helped (or didn't).
- Honest notes on optimisations that didn't pay off.

### Solution Structure

    monte-carlo-performance/
    ├── src/
    │   ├── MonteCarlo.Core/        path generators, RNGs, payoffs, estimators
    │   └── MonteCarlo.Engine/      single-threaded, parallel and vectorised engines
    ├── tests/                      correctness and reproducibility tests
    ├── benchmarks/                 BenchmarkDotNet project
    ├── python/                     optional convergence charts
    └── docs/PERFORMANCE.md         results

### SOLID and Design

- Separate interfaces for the random number source, path generator, payoff and estimator, so each can be swapped and benchmarked independently.
- Variance reduction techniques wrap or decorate the estimator rather than being hard-coded into it.
- No technique changes the public pricing interface.

### Unit Tests

At a minimum, test:

- Geometric Asian Monte Carlo against the closed form (within 4 standard errors)
- European paths against Black-Scholes
- Identical results at 1, 2, 4 and 8 threads with the same seed
- Scalar and vectorised engines agree
- The control variate lowers the standard error
- The Sobol generator matches published reference points for its first few dimensions
- Random number generators have mean, variance and higher moments within tolerance
- Invalid inputs and inconsistent barriers are rejected

## Technical Expectations

- .NET 10 with BenchmarkDotNet
- xUnit tests
- GitHub Actions CI running tests on every push. Benchmarks run manually or on a schedule, never as a pass or fail gate, because shared CI machines give noisy timings.
- A results document with tables and charts

## Optional Enhancements

- GPU pricing with ILGPU, with the crossover point where it beats the CPU
- Heston stochastic volatility paths (Andersen QE scheme)
- Multi-asset baskets with correlated paths (Cholesky)
- Greeks by the pathwise method and the likelihood-ratio method, compared with bump-and-reprice
- Adjoint algorithmic differentiation (AAD) for Greeks

## README Must Cover

- What was optimised, and the headline results
- How to run the tests and the benchmarks
- The machine the benchmarks were run on
- Limitations and what you would try next

## Suggested Build Order

Each step is one branch and one pull request.

1. `chore/benchmark-baseline`: BenchmarkDotNet project and baseline results
2. `feat/path-simulation`: time-stepped paths and the payoff interface
3. `feat/asian-barrier-payoffs`: Asian (arithmetic and geometric) and barrier options
4. `perf/parallel-chunks`: reproducible parallel simulation
5. `perf/allocation-free-hot-path`: buffer reuse and Span
6. `perf/simd-paths`: vectorised engine
7. `perf/faster-normals`: random number generator comparison
8. `feat/control-variates`: geometric Asian control for arithmetic Asian
9. `feat/sobol-brownian-bridge`: quasi-random paths
10. `docs/performance-report`: results, charts and conclusions

## Summary

A successful project shows a clear, measured path from a simple pricer to a fast and accurate one, with every step reproducible and every price still correct. A modest speed-up you can explain is worth more than a large one nobody can verify.

---

# Git history and commit standards

Follow these when drafting commit messages, branch names and PR descriptions.

## Who commits

Claude never commits, stages, pushes or opens PRs. The user does that. When asked, Claude drafts the commit message and PR description, and the user uses them.

## Branching

- Every change gets its own branch cut from `development`. Never work directly on `development`, `staging` or `main`.
- Branch names are `<type>/<kebab-case-summary>`, using the same types as commits: `perf/parallel-chunks`, `fix/sobol-dimension-order`, `chore/benchmark-baseline`.
- Benchmark-only work is prefixed `bench-` (`chore/bench-thread-scaling`). Library work has no prefix.
- Check `git branch --show-current` and `git status` before starting work.
- One optimisation per branch, so each can be measured, reviewed and reverted on its own.

## Commit messages

Conventional Commits, with one commit per branch for most work.

    <type>[(scope)]: <summary>

- **Types in use:** `feat`, `fix`, `perf`, `chore`, `test`, `docs`.
- **Scope** is optional. The only scope in use is `bench`, for benchmark-only changes: `chore(bench): add a 1M-path Asian benchmark`. Leave it off for library changes.
- **Summary:** imperative mood, lowercase after the colon, no trailing full stop. Describe the outcome, not the files touched. Aim for 72 characters or fewer, and don't let it get truncated.
  - Good: `perf: simulate paths in reproducible parallel chunks`
  - Good: `feat: price arithmetic Asians with a geometric control variate`
  - Avoid: a leading space, or an ellipsis from a cut-off subject.
- **Body:** required for every `perf:` commit, with before and after figures (time, allocations, standard error) and the machine they were measured on.

## Pull requests

- Merge with a merge commit (`Merge pull request #N from <owner>/<branch>`), so history stays one commit per branch plus its merge. Don't squash or rebase merged branches.
- The PR title is the commit summary.
- For anything larger than a small fix, the description has these sections:
  - **Summary:** what and why, in a few sentences.
  - **Changes:** grouped bullets.
  - **Tests:** what was added, and the pass count. Confirm that prices are unchanged.
  - **Benchmarks:** a before and after table from BenchmarkDotNet, with the machine specification.
  - **How to verify:** the commands to run the tests and benchmarks.
  - **Notes:** caveats, what wasn't measured, and decisions the reviewer should know about.
- Be honest in Notes. Report optimisations that made things slower, and benchmarks run on a noisy machine.

## Tags

- Tag each milestone with semantic versioning on `main`: `v0.1.0` (baseline and path payoffs), `v0.2.0` (engineering optimisations), `v1.0.0` (variance reduction and performance report).

## History hygiene

- Don't commit secrets, `.env` files, raw BenchmarkDotNet artefacts or build output. `.gitignore` must stay in place.
- Don't rewrite history on shared branches.
- `main` must always build and run. CI (`.github/workflows/ci.yml`) builds and tests the whole solution on every push and PR.
