# CommandPlates

Pressure plates that run console commands when stepped on. Full documentation lives in [docs/README.md](docs/README.md).
---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [insanj/CommandPlates](https://github.com/insanj/CommandPlates). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE` in this repository (license: MIT).

Current port version: **1.0.0-lakuna.1** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Build replaced (makefile/javac) with Maven, original layout kept; Paper API 1.21.1; Java 21.
- Legacy material names mapped to the *_PRESSURE_PLATE family; commons-lang ExceptionUtils replaced with lang3.
- Fixed an original permission-check bug that made /pplates unusable for everyone, including OPs.
