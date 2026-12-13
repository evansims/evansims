---
title: "The Pin Stops at the Script"
topic: Security
updated: 2026-12-12
description: "A commit SHA pins an action's script. When that script downloads a binary, the pin says nothing about it unless the binary's digest is in the commit too."
---

The binary isn't in the commit.

GitHub's hardening guide tells you to pin third-party actions to a commit SHA. For most actions written in JavaScript that does what you'd expect, because the code that runs is in the commit.

Plenty of actions work another way. The commit holds a short *script*, and at runtime the script downloads a compiled *binary* from a release. Your SHA pins the script. The binary comes from wherever the script points, and the SHA says nothing about it.

I maintain [Coverlint](https://github.com/evansims/coverlint), a coverage-threshold action that works this way. Until v1.4.0 it had the usual answer: download the archive and a `checksums.txt` from the same release, then compare them. That catches a corrupted download. It can't catch a replaced release, because the checksum arrives from the *same place* as the binary.

GitHub's immutable releases narrow that gap. Once a release is published, its assets can't be changed or deleted, and Coverlint's releases already worked that way. But immutability is a setting on my repository, and nothing in your workflow checks it. It also protects whatever was published, including a binary from a build that went wrong.

The fix is easy to state. Write the SHA-256 of each platform binary into `action.yml`, in the release commit. Now the SHA pins `action.yml`, `action.yml` names six digests, and the action refuses to run a download that doesn't match.

```yaml
COVERLINT_VERSION: "v1.4.0"
COVERLINT_SHA256_LINUX_AMD64: "6e210a042462e89ec6477c327c42ace703d295469df38ba15fbd2910e9c23818"
```

The catch is ordering. The commit has to exist *before* the tag, and the tag is what starts the release build.

So the commit needs the hash of a binary nobody has built yet.

A reproducible build gets the same bytes from the same commit on any machine. If you have one, you can run it early. Go makes that cheap:

```bash
CGO_ENABLED=0 go build -mod=vendor -trimpath -buildvcs=false -ldflags="-s -w" ./cmd/coverlint
```

`-trimpath` removes local paths, and `-buildvcs=false` removes the embedded commit and dirty flag. Both sides take their Go version from `go.mod`. The builder reads it, and the release script sets `GOTOOLCHAIN` to match, because Go treats that version as a minimum and a newer install on my Mac would otherwise do the build. The script builds all six targets on my Mac, writes the digests into `action.yml`, commits, and tags.

Then the SLSA Go builder compiles the same commit in an isolated workflow, and a gate compares each binary with the digest in the commit. One differing byte fails the release before the workflow publishes anything.

A release now needs two builders to *agree*. My machine writes the digests and GitHub's has to reproduce them, and neither can ship a different binary alone. For v1.4.0 my Mac, an Ubuntu runner, a macOS runner, and the SLSA builder all produced the same six hashes.

Two details mattered. The builder runs `go mod vendor` and then `go build -mod=vendor`, and the local build has to copy that. The exact command is in the provenance file of any earlier release. CI also builds on Linux and macOS for every pull request and compares the output, so a change that breaks reproducibility shows up in review rather than on release day.

The first release with the gate failed, and the digests were fine.

The error read `expected 6 release binaries, found 3`. Six parallel jobs upload the binaries, and each one looks for a draft release and creates one if it finds none. Two of them looked about a second apart, found nothing, and each created a draft. Three binaries went to one draft and three to the other.

That race predates the gate, and earlier releases got lucky on timing. Without the count check, that run would have packaged three of the six platforms. The fix was one job that creates the draft before the builds start.

If you reference the action as `@v1`, none of this protects you, because a tag can move. The guarantee belongs to a commit SHA, and Dependabot will keep that pin current. Turning off VCS stamping also drops the commit hash from the binary's build info, though the SLSA provenance still records it.

You can check a release yourself. From a checkout of the tag, `./release.sh --digests` rebuilds the six binaries and prints their hashes, which should match the ones in `action.yml`. The release script and workflow are in the repository if you want to copy the approach.

The same gap is in any action that downloads what it runs. Pick one you've pinned and read its `action.yml`. Find the download, then find where the checksum comes from. If both come from the same release, your SHA covers the script and stops there.
