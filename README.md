# comeni-code-content

**The learning content of [Comeni Code](https://github.com/comeni-project/Comeni-Code)**: the
topic pages ("nodes") that Code weaves into routes, their figure data and their problems.

**Status: no nodes yet.** The node format is defined (Comeni Code M1) and checked on every pull
request; the registries are the only content so far: regions in [`regions.yaml`](regions.yaml),
and the providers a resource may come from, with their licences, in [`providers.yaml`](providers.yaml).

## How content arrives

- **From Comeni Code's Studio.** A node is drafted, checked and approved in Studio; landing opens
  a pull request here with its provenance, CI validates it, and it merges automatically when the
  checks pass. Review happens in Studio, not twice.
- **From anyone, by pull request.** A pull request that does not come from Studio, and is not a
  maintainer's, needs a maintainer's approval on GitHub. The `review` check says which
  ([`.github/scripts/review.py`](.github/scripts/review.py)); maintainers are listed in
  [`MAINTAINERS`](MAINTAINERS), and Studio's app in [`.github/studio-app`](.github/studio-app),
  both read from `main`. Adding a maintainer is a pull request that adds their GitHub login to
  `MAINTAINERS`, reviewed like any other.

**`main` takes pull requests only, for everyone, maintainers included.** Each must pass the
`validate` and `review` checks and is squash-merged, so one landing batch is one commit. The rules are in
[`.github/rulesets/main.json`](.github/rulesets/main.json).

**What `validate` checks:**

- **the repository** — the licence and README are present, every YAML file parses, no file is larger
  than 5 MB ([`.github/scripts/validate.py`](.github/scripts/validate.py));
- **the nodes** — every node folder, `regions.yaml`, and the links between nodes, by Comeni Code's
  `code-schema validate`, pinned to a commit. Errors appear on the lines of the pull request's diff;
- **their names** — a node that was renamed or removed is said in `names.yaml` (below).

Run the node check locally from this folder:

```
uvx --from "git+https://github.com/comeni-project/Comeni-Code@<sha>#subdirectory=packages/code-schema" code-schema validate .
```

**Moving the pin** is a pull request that changes the SHA in
[`.github/workflows/validate.yml`](.github/workflows/validate.yml); its CI proves the content passes
the newer validator before it merges. Content the pinned validator does not understand is refused
by name (*this node is schema 2; this validator understands 1*), never misread.

The site where lessons are written follows this repository's `main` and rebuilds its index on every
merge. Every other site shows published versions, which are numbered, cannot change, and are kept in
[comeni-code-packages](https://github.com/comeni-project/comeni-code-packages). There are no releases here.

## What a node will look like

A folder per node, whose first name is the node's id for good: `node.yaml` (title, claim, region, level, minutes, and
its *needs*, *goes deeper* and *related* links, each with a reason), `body.md` in
[MyST Markdown](https://mystmd.org/) limited to Comeni's own directives, and YAML data files for
figures and problems. The format is defined in Comeni Code's specs for
[the node folder](https://github.com/comeni-project/Comeni-Code/blob/main/docs/superpowers/specs/2026-09-18-m1-node-folder-and-core-fields-design.md)
and [its links](https://github.com/comeni-project/Comeni-Code/blob/main/docs/superpowers/specs/2026-09-18-m1-links-in-the-schema-design.md).

## Renaming or removing a node

Links, and what learners know, name a node by its id, so the id stays when the folder's name changes. Moving a
folder to another region needs nothing. Renaming or removing one is written in `names.yaml`, in the
same pull request:

```yaml
renamed:
  tpm: [transcripts-per-million]   # the id, then every later name, the last being the folder's
removed: [old-topic]               # these ids are never used again
```

## Licence

Everything here is licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE), except images and media
whose own licence is recorded beside them.
