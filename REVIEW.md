# For reviewers

This is an anonymized copy of firru, the pipeline the paper describes. The
evaluation used an earlier, internal version of the tools; this copy is the
current code, which the paper's correctness claims refer to. Links that would
identify the authors are withheld for review.

**Install.** firru needs Aerleon with a small patch, `vendor/aerleon-1.18.0-firru.patch`;
[`vendor/README.md`](vendor/README.md) gives the four commands.

**What to run, by section of the paper.**

| Paper | Here | Needs |
| --- | --- | --- |
| Correctness of the artifacts | `pytest` (the zone-merge properties: `tests/test_merge_zones_properties.py`) | the install above |
| The public case study, LSPR24 | [`examples/lspr24/README.md`](examples/lspr24/README.md); derived artifacts are committed, so it reads without the 7 GB dataset | nothing to read; the dataset to regenerate |
| Zone merge, verified | `cd examples/lspr24 && make verify-merge` ([`verify/README.md`](examples/lspr24/verify/README.md)) | the install above |
| The same, with Batfish | `make verify-merge-batfish`, `make verify-merge-mutants` | the Batfish container and `pybatfish` |

The exercise data the evaluation rests on cannot be published (see the paper's
Availability paragraph), so none of it is here.
