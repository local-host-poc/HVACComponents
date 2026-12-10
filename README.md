# HVACComponents (authorized security-research marker)

This repository is a **non-functional marker package** created for an authorized
bug-bounty security test of JuliaHub package registration (HackerOne program).

It intentionally publishes the name/UUID that JuliaHub's documentation CDN discloses
for a package in a gated registry, in order to test whether the package-registration
service rejects a cross-registry UUID claim before creating a public General PR.

It contains no code, no dependencies, and does nothing. If you are not the researcher,
do not use, install, or merge this package.
