# Review instructions for mkl_umath

mkl_umath provides NumPy ufunc loops backed by oneMKL Vector Math and swaps them into NumPy's own
ufuncs at runtime (`patch_numpy_umath()`), so every NumPy user in the process gets its results.
"Breaking" here means: a patched ufunc gives a different result than stock NumPy, patching cannot be
undone, the patching API or a build/CLI option changes without notice, or a conda/wheel build that
installs but fails at import.

## Severity in this repository
- **Critical**: a patched loop returns a result stock NumPy does not (wrong value, NaN sign, -0.0,
  inf handling, dtype); an MKL VM call where an output partially overlaps an input (exact in-place, equal pointers, is allowed) or on
  non-contiguous memory, or with `n` above
  `MKL_INT_MAX` without the `CHUNKED_VML_*` macros; a refcount, free or NULL error in
  `_patch_numpy.pyx` or `ufuncsmodule.c` that can crash the interpreter; patching that cannot be
  restored or leaves `is_patched()` wrong; removing a precision flag (`-fno-fast-math`,
  `-fimf-precision=high`, `-fprotect-parens`, `/fp:precise`, `/Qimf-precision=high`,
  `/Qprotect-parens`) or a hardening flag.
- **High**: a type signature in `generate_umath.py` with no matching NumPy loop (patching raises
  `RuntimeError`); a ufunc added in fewer than its four hand-kept lists; removal or rename of a public
  function, `__all__` entry, deprecated alias, meson option or CLI flag without a deprecation or
  CHANGELOG call-out; a bug fix with no regression test; a `meson.build` change that breaks the GCC or
  the MSVC branch, drops a generated-source dependency, or a linker/rpath setting that the installed
  package needs to import; a recipe or `pyproject.toml` change that lets the package install against a
  NumPy or runtime it was not built for; losing `freethreading_compatible=True` or `Py_MOD_GIL_NOT_USED`.
- **Medium**: a CHANGELOG entry missing for a user-visible change, or landing in a released section; a
  test that does not reach the path it claims to cover; docs or AGENTS.md left stale by the change
  (renamed file, workflow, option, branch); a workflow step that can pass without running; a benchmark
  that measures code mkl_umath does not implement.
- **Low (nit)**: wording of comments and docstrings, naming not enforced by pre-commit. At most 3 low
  findings per review.

## Always check
1. Flag a change to a loop in `mkl_umath_loops.c.src` unless both paths are right: the MKL branch
   (above `VML_TRANSCEDENTAL_THRESHOLD`/`VML_ASM_THRESHOLD`/`VML_D_THRESHOLD`, contiguous,
   `DISJOINT_OR_SAME` between the output and each vector input; a scalar read by value needs none) and the scalar fallback below it.
2. Flag a fallback that differs from NumPy on special values. Bad: `out = in > 0 ? in : -in`
   (turns +NaN into -NaN). Good: `out = fabs(in)`.
3. Flag an MKL function used where its semantics differ from NumPy (C-style `vRemainder` vs Python
   floor-mod), or a loop slower than NumPy (`maximum`/`minimum`); the accepted fix is to drop the loop.
4. Flag a signature added to `generate_umath.py` without checking that NumPy has a loop with the same
   signature for that ufunc on every platform (Windows `long` is 32-bit).
5. Flag a new ufunc missing any of: the `defdict` entry, the loop and declaration in
   `mkl_umath_loops.{c,h}.src`, the docstring in `ufunc_docstrings_numpy2.py`, the import and `__all__`
   entry in `__init__.py`.
6. Flag a removal or rename of `patch_numpy_umath`, `restore_numpy_umath`, `is_patched`,
   `mkl_umath()`, `use_in_numpy`, `restore`, a meson option or a `python -m mkl_umath` flag that has no
   deprecation path, test of the old name, or CHANGELOG note on user impact.
7. Flag a bug fix whose test would pass without the fix, or uses a size that does not reach the fixed
   path (100 elements for the fallback; above the threshold for MKL; `test_basic.py` uses 8193, or
   `10**5 + 1` for add/subtract/multiply). `np.allclose` does not check NaN sign or -0.0: test those
   explicitly.
8. Flag a new or changed MKL loop whose PR gives no timings against stock NumPy at several sizes, or a
   threading/build change with no measurement that performance is unchanged.
9. Flag a `meson.build` change that breaks or diverges from the other compiler branch (a compiler-specific fix,
   such as the icx workaround, need not touch the other one), a flag moved out of the
   `cc.get_id().startswith('intel')` gate, a generated header or C file missing from the sources of the
   target that includes it, or loss of `-Dmkl_umath_loops_EXPORTS` or the `$ORIGIN` rpath link args.
10. Flag error paths in C/Cython that leak or over-release: module objects created before
    `import_array()`/`import_umath()` (they `return NULL`), decref of borrowed references, `free` of a
    pointer never initialized or already released after a failed patch (`free(NULL)` is fine).
11. Flag a recipe or `pyproject.toml` change that loosens the NumPy floor below the NumPy the
    extension was built against, hardcodes a version the git tag or `[tool.gh-ci.pin-compatible]`
    should supply, or adds/removes a run dependency without matching what the libraries link.
12. Flag a user-visible change with no `## [dev]` CHANGELOG entry and gh-NNN link, or an entry that
    sits inside an already released `[X.Y.Z]` section after a rebase.
13. Flag docs, AGENTS.md or workflow comments the change makes untrue: file and workflow names,
    `master` for `main`, removed recipes or options, CI coverage the workflows do not run.

## By type of change

### Loop templates and loop helpers (`mkl_umath/src/mkl_umath_loops.*`, `*.h`)
- Both branches of each loop, NaN/inf/-0.0 parity with NumPy, overlap and contiguity checks, chunking.
- Thresholds still crossed by the test sizes; reductions (`IS_BINARY_REDUCE`) handled as before.
- A loop that cannot match NumPy is dropped, not approximated; ask for timings on new MKL loops.

### Ufunc table and docstrings (`generate_umath.py`, `generate_umath_doc.py`, `ufunc_docstrings_numpy2.py`)
- Signatures exist in NumPy for that ufunc; the four hand-kept lists stay in step.
- Docstring keys match the generator; edits go here, never to generated C or headers.

### Patching (`_patch_numpy.pyx`, `__init__.py`, `patch.py`, `with_patch.py`, `__main__.py`)
- Reversible, balanced per thread, lock kept; refcounts and malloc/free on every error path.
- Deprecated aliases stay exported, warn, and are tested; examples in docstrings use the new names.
- Changes made for a NumPy pre-release must keep working on older NumPy 2.x.
- CLI install/status/uninstall stay symmetric and covered by `test_cli.py`.

### Module init (`ufuncsmodule.c`)
- Init order, borrowed vs owned references, `Py_MOD_GIL_NOT_USED`.

### Tests (`mkl_umath/tests/`)
- Fails without the fix; reaches the right path; restores NumPy in the same thread; deterministic.
- Free-threading tests: environment variables that cap threads are set before NumPy/MKL load, and the
  cap is shown to work.

### Build (`meson.build`, `meson.options`, `pyproject.toml`)
- GCC and MSVC branches both; Intel-only flags gated; precision and hardening flags kept; no
  unconditional `-O3`/`/Ox` overriding `buildtype`.
- Compiler workarounds gated by a `cc.compiles` probe with a clear `error()` when the probe fails.
- Wheel repair excludes and runtime floors follow the pinned icx and MKL.

### Conda recipe (`conda-recipe/`)
- Matches the conda-forge feedstock unless the PR says why; version from `GIT_DESCRIBE_TAG`.
- Overlinking/overdepending warnings addressed; `CL=/fp:precise` kept on Windows; threading layer per
  platform as documented.

### CI and scripts (`.github/workflows/`, `ci/`)
- SHA-pinned actions with version comments, least-privilege permissions, `persist-credentials: false`.
- Every matrix leg still builds and tests; no step that silently skips (Windows `.bat` without `CALL`).
- Branch filters say `main`; `ci/README.md` stays true.

### Benchmarks (`benchmarks/`)
- Measures ufuncs mkl_umath patches (not matmul/linalg); seeded inputs; warmup in `setup`; only
  mkl_umath patched; a change to the thread default or warmup is called out.

### Vendored (`_vendored/`)
- Minimal, upstream-matching diffs only; no opportunistic refactors.

### Release, dev-cycle and backport PRs
- Version in `_version.py` and the CHANGELOG section rename move together; backports to
  `maintenance/X.Y.x` carry their CHANGELOG entry back to `main`.

### Dependabot and pre-commit bumps
- Check the SHA/tag pin and its version comment. Otherwise report only a concrete problem the bump causes (a
  failing CI job, a hook that now rewrites or rejects files); no other findings.

## Do not report
- Formatting and lint that pre-commit enforces: black, isort, flake8 (+docstrings, bugbear),
  clang-format, cython-lint, codespell, pylint `--errors-only`, shellcheck, gitleaks, actionlint,
  pretty-format-toml; and zizmor for workflow security.
- Style in `_vendored/conv_template.py` and `_vendored/process_src_template.py`; findings in
  generated code (`__umath_generated.c`, `_umath_doc_generated.h`, Cython's `_patch_numpy.c`).
- Guards for states the code rules out: a NumPy ufunc with zero arguments, a zero total loop count
  before `malloc`.
- "No tests added" on PRs that only change CI, workflows, config, benchmarks or docs.
- Guesses about why the Intel-internal `CI` status (cicd.intel.com) failed when its log is not
  visible; say it is unavailable and stop.
- Requests for multi-instance or concurrent-patching support: one patch object per process is by design.

## Evidence bar
- Cite file:line for every behavioural claim; for numerical claims, name the ufunc, dtype, the input
  (e.g. `+NaN`, `-0.0`, size 100 vs 8193) and the result stock NumPy gives.
- Do not claim a NumPy incompatibility without naming the NumPy behaviour it differs from.
- For a build or packaging claim, name the compiler branch (GCC or MSVC syntax) or platform affected.
