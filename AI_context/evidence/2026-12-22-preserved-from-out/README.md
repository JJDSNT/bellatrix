# Preserved from `out/` on 2026-12-22

`out/` was removed when the project was put on hold. These are the parts that
could not be rebuilt from the repository.

- `boot-timing.jsonl`: the boot timing record cited by ISSUE-0007, 0017, 0018,
  0042, 0043 and 0057.
- `logs/`: QEMU and hardware serial logs (DWC2, Mesa/Gears, Workbench and
  demo reel boots). Compiler logs were not kept.
- `tlsf-debug-patches/`: the 19 commits of the detached AROS clone
  `out/aros-tlsf-nested-scratch` (August 2026), on AROS commit
  `85705361ca0fd88d02318382f181361485f074a5`. The `debug(...)` ones were
  diagnostic only and never part of `patches/aros`.

The AROS commits made by applying older revisions of `patches/aros` are in
the fork JJDSNT/AROS, branches `archive/bellatrix-series-old`,
`archive/bellatrix-series-new` and `archive/bellatrix-m2a-series`.

Screenshots, audio captures and test disks contain third-party material and
are not in this repository.
