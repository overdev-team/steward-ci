# Steward tests

This is Steward’s public test workflow. Maintainers dispatch it on main
with the full revision of Steward’s current source main branch. Jobs run
Swift tests, iOS simulator unit tests, iOS interaction tests and Go tests
with PostgreSQL. Choose one group or all four.

The tests environment is restricted to main. Its two secrets are SOURCE_REPO
and SOURCE_READ (fine-grained, read-only repository contents). The fetch step
checks the revision before extracting a source snapshot. No source credential
is passed to test processes. Keep test logs, caches, screenshots, and build
artifacts off this public repository. Do not add pull request triggers.
There is no signing or release job.
