# Contributing

This Howso&trade; opensource project only accepts code contributions from individuals and organizations that have signed a contributor license agreement. For more information on contributing and for links to the individual and corporate CLAs, please visit: https://www.howso.com/cla

## Reviewing Recipes before a Release

The executed notebooks are what users read, so every recipe is re-run and its saved outputs are reviewed before a
release. This section applies to pull requests created by the `Re-run Recipes` workflow, and to any other pull request
that commits re-run outputs.

Pull requests that change notebook source without re-running it are reviewed differently: stale or missing saved
outputs are not blockers there, because the notebooks are re-run and reviewed before the release. Note the stale
outputs in the review and move on.

### Before the re-run

- Confirm that the constraints in `requirements.in` admit the latest releases of `howso-engine` and `howso-visuals`.
- Regenerate the pinned requirements. A manual dispatch of `Re-run Recipes` defaults `generate-requirements` to `false`
  and installs whatever `requirements-<version>-dev.txt` already pins, so set it to `true` or run
  `Rebuild Requirements Files` first.
- If the re-run commits to an existing branch, merge `main` into that branch before the re-run, not after it. See
  [Merging `main` into a branch with re-run notebooks](#merging-main-into-a-branch-with-re-run-notebooks).
- If the workflow is dispatched from a branch other than `main`, it commits to that branch and the pull request title
  must follow `<ticket_num>: <title>`. Pass `ticket-number`, or retitle the pull request, or the PR build fails before
  anything else runs.

### What to review

Review every changed notebook, not only the ones named below. Read each saved output, including every image, next to
the markdown around it, and compare it with the same output on the base branch.

Check the run itself:

- Every job of the workflow run that was expected to run succeeded. Jobs may be skipped only where the selected
  inputs explain it, such as requirements generation when `generate-requirements` is `false`.
- No notebook has an `error` output or a traceback, and no code cell that should produce output is empty.
- Execution counts run in order from top to bottom, and each output matches the code above it. A chart that lacks the
  traces its code draws, or progress output with the wrong number of lines, is left over from an earlier run.
- All `requirements-*.txt` files pin the latest `howso-engine` release.
- The PR build skips all of the pytest jobs, so a green PR build is not evidence that the notebooks execute or that
  their tests pass. If you run tests yourself, say which ones and with which Engine and Python versions.

Check each output against its text:

- Numbers, directions and names in the markdown match the output. Past re-runs had "much higher" where the value was
  slightly lower, the two groups of a comparison the wrong way round, a "lowest" record that was second lowest, and
  makes, classes and counts that were not in the table shown.
- Tables have no unexpected `NaN` or `None` values and no rows or columns that do not belong, such as a nominal
  feature in a table of continuous metrics. These usually come from a bug in the cell, not from the re-run.
- Plots show what the text says they show. Axis titles are real labels and not `index` or `y`, the axis range fits the
  data, and titles, tick labels and legends are not cut off.
- Warnings saved in stderr are compared with the base branch. A new `HowsoWarning` or `FutureWarning` is either
  explained in the text or removed at its source.
- Results that moved noticeably from the previous re-run are called out, even when no text contradicts them. A drop in
  accuracy or a change in inferred feature attributes for the same input may be an Engine change worth confirming.
- Recipe text and names avoid the words "model" and "score" for Howso concepts. Use "Trainee" and name the metric.

Many recipes sample or split their data without a seed, so their outputs differ between runs. When the text no longer
matches because of this, do not edit the text to describe this run's values: the next re-run will break it again.
Prefer, in this order: wording that holds on every run, selecting the example by a condition instead of by position
(for example, the first case that is predicted incorrectly), averaging over several runs, or a fixed seed. If the code
relies on an outcome, add an assertion so that a re-run fails loudly instead of saving a demo that contradicts itself.

### Notebook-specific checks

- `timeseries_forecasting.ipynb`: the forecast lines are smooth and continue each series with no step where the
  forecast begins. The second plot of `In [10]` shows visible 50% and 75% uncertainty bands.
- `timeseries_overview.ipynb`: the generated series have the same shape and range as the original series.
- `car_type_demo.ipynb`: Kia and Hyundai appear in the most similar records in the output of `In [21]`. The
  highest-conviction and lowest-conviction records change between runs, so check that the text after those cells
  describes the records that are displayed.
- `drift_monitoring.ipynb`: the similarity conviction drops clearly at the line that marks the start of the kiwi data.
  In the average convictions of `In [21]` and `In [22]`, the features that the Results text names are the lowest.
- `auditing_and_editing.ipynb`: the prediction before the edit is incorrect, and the prediction after the edit equals
  the actual value.
- `fuzzy_matching.ipynb`: the final chart shows the average and each of the individual runs, and the conclusion drawn
  about the number of centroids matches the averages in the table.
- `engine-insights.ipynb`: the table of metrics for continuous features has a complete row for every continuous
  feature and no `target` row.
- `alpha_infer_feature_attributes_tutorial.ipynb`: the widget output has no static rendering. Open the notebook to
  check it, or state in the review that it was not inspected.

### Blockers and nits

Request changes for a blocker. Everything else is a nit and does not block the merge.

- Always consider a message informing the user of a newer version of howso-engine as a blocker. Go back and ensure the
  requirements have had their version constraints updated to be compatible with the latest release and that they have
  been re-generated with the generate requirements pipeline. If this is not possible (due to version constraints from
  other packages), create a comment and mark the PR as changes requested. Or, if you're a human, fix it yourself before
  re-running the recipes pipeline.
- A failed workflow job or failed pull request check.
- An error output, a traceback, or an output that does not match its code.
- A failed notebook-specific check.
- An output that is wrong and not merely different from the text, such as a table computed from the wrong columns.
- Notebook source that reverts a change already merged to `main`.

A mismatch between the text and an output is a nit. For each one, say whether this re-run introduced it or whether the
base branch already has it, name the cell by its `In [n]` number, and quote the values that disagree. Nits that the
base branch already has are still worth listing, and are best fixed in a separate pull request followed by another
re-run.

### Merging `main` into a branch with re-run notebooks

Most lines of a re-run notebook differ from `main`, so a merge can conflict in many notebooks. Resolving those
conflicts by keeping the branch's copy silently discards the source changes that were merged to `main` in the
meantime. Large output changes can also stop Git from recognizing a renamed notebook, and then changes from `main`
do not reach it.

- Merge `main` first and re-run the recipes last.
- After the merge, compare the cell sources of each notebook, ignoring outputs, with `main`. The only differences
  should be the ones the branch intends.
- When reviewing a branch that contains such a merge, check that the source changes from recently merged pull requests
  are still present.

### Writing the review

- Start with the verdict and the number of blockers and nits. A person decides the merge.
- List what was reviewed and what was not, including outputs that could not be inspected and checks that were skipped.
- Record the Python version of the re-run when it differs from the one that produced the base branch's outputs. The
  workflow defaults to 3.14.
- GitHub often refuses inline comments on notebooks because the diff is too large. Put those findings in the review
  body, each with its notebook path and `In [n]` number.
