<p align="center"><a href="https://cernovale-studio-review.workspace-390700.chatgpt.site/"><img src="https://cernovale-studio-review.workspace-390700.chatgpt.site/assets/brand-v03-primary.svg" width="260" alt="Cernovale"></a></p>

# Cernovale Process Guard

Research project for process lifecycle reliability.

**Status:** Experimental. Implementation and validation are pending review. This repository does not claim production readiness or cross-platform compatibility.

## Validation evidence

![Experimental validation: the Windows inherited-pipe scenario took 8.1256 seconds, exceeding the 5-second maximum; two separate workflows passed.](docs/preview.svg)

*Evidence illustration based on the recorded CI outcomes at PR #1 head `441ca0c`; not a product UI or deployment screenshot.* The native Windows adapter probe failed on the inherited-pipe `both` scenario (8.1255832 s vs a 5 s maximum). The installed-wheel smoke and Windows file-spool contrast workflows passed separately. [Failing Windows probe job](https://github.com/husam-cernovale/ten-process-guard/actions/runs/51669187311/job/159717020204) · [Pending implementation PR](https://github.com/husam-cernovale/ten-process-guard/pull/1).

[Official Cernovale website](https://cernovale-studio-review.workspace-390700.chatgpt.site/)

The repository was originally named Ten Process Guard. Its existing repository identifier, technical interfaces, authorship, and historical evidence are retained. See [project identity history](TEN.md).
