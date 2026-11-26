# PlotlyKaleido for the Dyad distribution

This branch is `PlotlyKaleido` v2.3.1 as the Dyad distribution ships it.
It differs from the upstream release in one way: on Windows, it finds
its fallback Kaleido 0.1.0 artifact in the depot it runs from, not in
the depot it was precompiled in.

The Dyad distribution precompiles its packages on its build machine and
ships the result. Upstream keeps the fallback directory in a top-level
constant, so the build machine's path ends up in the shipped package,
and `PlotlyKaleido.start()` fails on every other Windows machine.

Its version is `2.3.1+dyad.1`. The build metadata tells it apart from
upstream's 2.3.1 while still satisfying exact `= 2.3.1` compat bounds.

## Patches

| Commit subject | What changes for users |
| --- | --- |
| look up the Windows fallback Kaleido when it is started | on Windows, `PlotlyKaleido.start()` and every `savefig` through it work when the package was precompiled on another machine |
| set the version to `2.3.1+dyad.1` | — |

## Checking the branch

The branch has no checks of its own. The upstream test suite does not
cover the change: it precompiles the package on the machine that runs
it, so the fallback path always exists there.

Check it on the Dyad distribution instead: build the distribution for
Windows from this branch, and on a machine other than the one that built
it, save a `Plots` figure as PNG, SVG and PDF with the default `plotly`
backend.

## Moving to a newer upstream release

1. Rebase the commits onto the new upstream tag.
2. Where a commit conflicts, redo it by hand from the "Redo on rebase"
   steps in its message.
3. Point the distribution at the rebased branch and check it as
   described above.
