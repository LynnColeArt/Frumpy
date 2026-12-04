# Functional gap backlog — 2026-12-04

The signed Hubnot issues are the requirements and status authority. This index records
the initial breakdown of gaps after the five-dtype v0.1 core and subsequent merged
selection, masking and coordinate extensions. It is a bounded next-work backlog,
not a claim that these tickets exhaust NumPy or guarantee a release date.

There are **43 issues: 40 enabled requirements and 3 held planning items**, with
**47 prerequisite edges**. Full issue IDs and the original revision IDs are in
[FUNCTIONAL_BACKLOG.json](FUNCTIONAL_BACKLOG.json). Current signed issue state
supersedes this initial index.

## Gargoyl3 handoff

- Target ID: `LynnColeArt/Frumpy`; integration branch: `main`.
- Signing/admission actor: `72de81c570946d5c0f96624e25cb9f02e766bea3b3cbf8070dcb8192839f8430`
  (`Workbox init Frumpy`). The target owner must configure this actor in
  `admission_actors` if it is not the controller actor.
- Enabled tickets have `gargoyl3:enabled`, explicit completion criteria and
  `gargoyl3/target=LynnColeArt/Frumpy`. This does not grant signer, runner or merge authority.
- Dependencies are native `blocks` relations on the prerequisite issue.
  Gargoyl3 reads these as prerequisite gates. `FR-DOC01` is the initial root;
  completing its coverage audit unlocks the independent work streams.
- Every implementation ticket requires NumPy oracle evidence, native/C/Python
  coverage where in scope, ownership/error checks, relevant regression gates
  and documentation. Design tickets finish with concrete contracts and fixtures.
- Use `~/work-trees` or `/tmp` for new worktrees; commit changes and remove
  owned worktrees. Preserve historical orphaned worktrees and stash until separately reconciled.
- This handoff does not start or configure a controller, alter native trust policy,
  publish a package or grant permission to weaken checks. The owner supplies the
  runtime/toolchain images and authorized author/reviewer/runner/maintainer identities.

Inspect the live inventory from this repository using the qualified Hubnot binary:

```sh
HN=/home/lynn/.local/share/gargoyl3/tools/hubnot/4ff81152f857a6a89c6d90ce0f05164fa936dec2/hn
"$HN" issue list --details --limit 100 --json
"$HN" issue show <full-issue-id> --json
"$HN" issue graph <full-issue-id> --limit 100 --json
```

Hubnot facts travel in `refs/hn/*`, independently of `main`. A second clone
must synchronize and accept the relevant actor history through its native
replication policy; fetching only ordinary branches does not import the tickets.

## Work index

| Key | Work | Prerequisites | Admission |
| --- | --- | --- | --- |
| FR-DOC01 | Reconcile current API and dtype coverage with merged behavior | — | Enabled |
| FR-DT01 | Specify small signed and unsigned dtype semantics | FR-DOC01 | Enabled |
| FR-DT02 | Implement int8 and int16 array foundations | FR-DT01 | Enabled |
| FR-DT03 | Implement unsigned array foundations | FR-DT02 | Enabled |
| FR-DT04 | Add arithmetic and comparisons for new integer dtypes | FR-DT03 | Enabled |
| FR-DT05 | Add reductions for new integer dtypes | FR-DT04, FR-RD01 | Enabled |
| FR-CX01 | Finalize complex promotion casting and layout contracts | FR-DOC01 | Enabled |
| FR-CX02 | Implement native complex descriptors constructors views and casts | FR-CX01 | Enabled |
| FR-CX03 | Implement native complex arithmetic and conjugation | FR-CX02 | Enabled |
| FR-CX04 | Implement native complex reductions | FR-CX03, FR-RD01 | Enabled |
| FR-CX05 | Expose supported complex operations through C and Python | FR-CX04 | Enabled |
| FR-CX06 | Add complex matrix products and square solve | FR-CX05 | Enabled |
| FR-AR01 | Add integer negative and absolute unary operations | FR-DOC01 | Enabled |
| FR-AR02 | Expand floating elementary functions | FR-DOC01 | Enabled |
| FR-AR03 | Add floating power remainder and floor division | FR-DOC01 | Enabled |
| FR-CR01 | Extend arange and linspace dtype coverage | FR-DOC01 | Enabled |
| FR-CR02 | Add eye identity and diagonal extraction/construction | FR-DOC01 | Enabled |
| FR-RD01 | Support tuple-axis reductions | FR-DOC01 | Enabled |
| FR-RD02 | Add reduction where and initial options | FR-RD01 | Enabled |
| FR-IX01 | Specify advanced indexing and repeated-index assignment | FR-DOC01 | Enabled |
| FR-IX02 | Implement broadcast integer-array gathering | FR-IX01 | Enabled |
| FR-IX03 | Implement advanced indexed assignment | FR-IX02, FR-IX05 | Enabled |
| FR-IX04 | Implement leading-dimension boolean masks | FR-DOC01 | Enabled |
| FR-IX05 | Support explicit assignment casting rules | FR-DOC01 | Enabled |
| FR-LA01 | Add real Cholesky factorization | FR-DOC01 | Enabled |
| FR-LA02 | Add real QR factorization | FR-DOC01 | Enabled |
| FR-LA03 | Add real singular value decomposition | FR-DOC01 | Enabled |
| FR-LA04 | Add real symmetric eigen decomposition | FR-DOC01 | Enabled |
| FR-LA05 | Expand real vector and matrix norm orders | FR-LA03 | Enabled |
| FR-RN01 | Add bounded integer and additional real distributions | FR-DOC01 | Enabled |
| FR-RN02 | Version portable generator state import and export | FR-DOC01 | Enabled |
| FR-FT01 | Specify FFT backend and first transform contract | FR-DOC01 | Enabled |
| FR-FT02 | Implement first complex FFT and inverse slice | FR-FT01, FR-CX05 | Enabled |
| FR-IO01 | Add safe numeric NPY save and load | FR-DOC01 | Enabled |
| FR-IO02 | Add bounded numeric text save and load | FR-DOC01 | Enabled |
| FR-IN01 | Add explicit zero-copy NumPy buffer interchange | FR-EX02 | Enabled |
| FR-PK01 | Build and qualify Linux binary wheels | FR-DOC01 | Held |
| FR-PK02 | Qualify macOS source and wheel packaging | FR-DOC01 | Held |
| FR-EX01 | Specify CPU execution and future device boundaries | FR-DOC01 | Enabled |
| FR-EX02 | Make concurrent independent CPU calls safe | FR-EX01 | Enabled |
| FR-EX03 | Parallelize eligible CPU elementwise kernels with OpenMP | FR-EX02 | Enabled |
| FR-EX04 | Parallelize reductions under an explicit reproducibility policy | FR-EX03, FR-RD01 | Enabled |
| FR-GPU01 | Design a bounded device-resident GPU feasibility slice | FR-EX01 | Held |

## Held boundaries

- **FR-PK01:** Linux binary wheels require the actual selected build/clean-install
  environment; preparing a package does not authorize publication.
- **FR-PK02:** macOS packaging requires actual macOS hardware and a verified
  compiler/backend combination.
- **FR-GPU01:** feasibility/design only. GPU runtime implementation remains outside
  the current charter/roadmap until scope is explicitly changed. CPU execution
  design includes future device/lifetime boundaries without implementing a GPU backend.

## Remaining breadth

These tickets intentionally stage bounded slices. Examples still outside those
slices include general nonsymmetric eig, complex factorizations, real FFTs,
arbitrary mixed advanced indexing, reduction out/dtype options, a broad random
distribution catalog, nonnumeric dtypes and full Array API conformance. Such
work needs separately scoped follow-up requirements rather than expanding an
existing ticket silently. Autograd and Torch compatibility remain out of scope.
