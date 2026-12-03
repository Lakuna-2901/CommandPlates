# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([insanj/CommandPlates](https://github.com/insanj/CommandPlates)) and in this fork's git history.

## [1.0.0-lakuna.1] — 2026-12-03

Unofficial port of [insanj/CommandPlates](https://github.com/insanj/CommandPlates) to Paper 1.21.1 / Java 21. License: MIT (unchanged from the original).

### Port changes
- Build replaced (makefile/javac) with Maven, original layout kept; Paper API 1.21.1; Java 21.
- Legacy material names mapped to the *_PRESSURE_PLATE family; commons-lang ExceptionUtils replaced with lang3.
- Fixed an original permission-check bug that made /pplates unusable for everyone, including OPs.

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
