# Contributing

KubeFleet cookbook repository welcomes contributions and feedback! Help us make KubeFleet cookbook better by adding new learning
materials, fixing bugs/issues in existing materials, or proposing ideas for new tutorials/labs.

## Terms

All contributions to the repository must be submitted under the terms of the [CC BY 4.0 International](https://creativecommons.org/licenses/by/4.0/deed.en) license.

## Certificate of Origin

By contributing to this project, you agree to the Developer Certificate of Origin (DCO). This document was created by the Linux Kernel community and is a simple statement that you, as a contributor, have the legal right to make the contribution. See the [DCO](DCO) file for details.

### DCO Sign Off

You must sign off your commit to state that you certify the [DCO](DCO). To certify your commit for DCO, add a line like the following at the end of your commit message:

```
Signed-off-by: John Smith <john@example.com>
```

This can be done with the `--signoff` option to `git commit`. See the [Git documentation](https://git-scm.com/docs/git-commit#Documentation/git-commit.txt--s) for details.

## Code of Conduct

The KubeFleet project has adopted the CNCF Code of Conduct. Refer to our [Community Code of Conduct](CODE_OF_CONDUCT.md) for details.

## Adding new materials

To add a new tutorial/lab to the cookbook repository, create a new directory, add scripts/instructions as necessary,
and submit a PR. Maintainers of the cookbook repo will review the contents and process the PR accordingly. Do not forget
to update the list of current materials in the README file in the PR.

The conventions below are guidance, not enforcement — existing samples don't all follow them perfectly. The aim is to
keep the reader experience predictable across samples.

### Directory layout

Each sample lives in its own top-level directory. A typical layout looks like:

```
my-sample/
├── README.md            # the sample's main documentation
├── examples/            # sample manifests / inputs the reader applies
├── scripts/             # bash helpers (idempotent where possible)
├── charts/              # helm charts owned by the sample (optional)
└── images/              # screenshots, diagrams (lowercase — case-sensitive on Linux)
```

If the sample is a Go module (controllers, CLI, etc.), keep `go.mod` at the sample root so it stays independent
from any sibling samples and from the top of the repo.

### README structure

A predictable order helps readers skim. Aim for sections in roughly this order:

1. **Overview** — what the sample demonstrates and which KubeFleet features it exercises.
2. **Architecture diagram** (where useful) — high-level flow.
3. **Prerequisites** — tools, accounts, cluster shape, GPU/quota requirements. Be explicit about cloud-specific
   parts (e.g. "this sample requires AKS").
4. **Setup** — numbered steps the reader follows. Prefer copy-pasteable commands; call out manual edits explicitly.
5. **Verification** — how the reader confirms it worked (expected `kubectl get` output, log lines, dashboards).
6. **Cleanup** — how to undo the setup. A single `az group delete` or `kind delete cluster` is fine; a longer
   teardown deserves a script.

### Portability

`kind`-friendly samples are preferred where possible — they let any reader try the tutorial with no cloud spend.
Cloud-specific samples (AKS, GKE, EKS) are welcome too; just make the dependency clear in **Prerequisites**.

If a sample defaults to a cloud provider, consider documenting a `kind` alternative (or local-registry workflow)
in its README, even briefly.

### Versioning and image tags

If a sample ships container images, prefer a pinned tag (`v0.1.0`) over `latest` in chart `values.yaml` and
sample manifests. A reader following the tutorial today and again in six months should get the same binary unless
they explicitly bump it.

### DCO

All commits in your PR must be DCO-signed (`git commit -s` or `--signoff`). See the [DCO Sign Off](#dco-sign-off)
section above.

### Don't forget the index

Add an entry for your sample under "Current projects" in the top-level [README](README.md) in the same PR that
introduces it.
