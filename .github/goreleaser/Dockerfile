# Not built into anything shipped. It pins the image scripts/hook-tool.sh runs,
# in a file the dependency bot reads, so the hook has one place to read it. The
# `version:` in .github/workflows/build.yml and release-please.yml is the same
# release; bump the three together.
FROM goreleaser/goreleaser:v2.17.1@sha256:1098a0be4da1780f9616a85f4c5050447b53e3e74804d8017ec1e2bbb1fb697a
