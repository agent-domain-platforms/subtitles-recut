# Retime Korean and English SRT subtitles after multiple video cuts

Apply the same cuts to two independent tracks. Review each cue that crosses a cut and check the exported pair. A CMX 3600 edit decision list (EDL) must use a single source at 25 fps.

## Which subtitles cross a cut?

Four cuts leave six cues to review across two SRT tracks. After those decisions the Korean cue at 9.000 s starts at 5.800 s. This example uses synthetic inputs.

[recut.zip](examples/verified/subtitles/sample/recut.zip) · [Check results](examples/verified/subtitles/sample/workflow-result.json) · [How it works](examples/verified/subtitles/README.md)

Convert a single-source 25 fps CMX 3600 edit list into deletion intervals for SRT review. Distinguish fixed offset, accumulating drift and one timing jump using supplied cue matches.

agent-domain-subtitles 0.1.0a4 is an experimental alpha. This source distribution is maintained from the [Agent Domain Platforms monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms) and uses the same package and public release archives.

[Input limits and commands](packages/subtitles/README.md) · [Agent guide](skills/retime-srt-cuts/SKILL.md) · [Machine-readable index](capabilities.json)

## Check your inputs

Use [first-check.json](first-check.json) to compare your files with this version's supported inputs.
The [online guide](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/subtitles/#your-files) also links to the release and examples.
Before opening files, run the version check in the JSON guide. Stop if
`/result/version` is missing or differs from
`0.1.0a4`.

For a local trial, start with these synthetic source files. Source digests in the JSON guide cover the
originals. Use fresh copies and review all conditions before running each command.

- [examples/ko.srt](packages/subtitles/examples/ko.srt) → interview.ko.srt. Copy the Korean UTF-8 SRT byte for byte for --ko. Use its original video clock and preserve its own cue numbering and line breaks.
- [examples/en.srt](packages/subtitles/examples/en.srt) → interview.en.srt. Copy the English UTF-8 SRT byte for byte for --en. The video clock must match the Korean track. Cue counts and cue boundaries may differ.
- [examples/cuts.json](packages/subtitles/examples/cuts.json) → interview-cuts.json. Copy the deletion list byte for byte for --cuts. Its sorted, non-overlapping intervals use original-video milliseconds, with the start included and the end excluded.

## Check the example offline

Use Python 3.12 at the root of this checkout. These commands show requirements and compare the bundled files with the saved receipt. They need no package installation.

```sh
python tools/try_workflow.py subtitles --plan
python tools/try_workflow.py subtitles --verify examples/verified/subtitles/sample
```

### Run from this source tree

With Python 3.12 and a trusted checkout, run these commands from its root. The first creates a new directory. All three run offline, without installing the package.

```sh
python -I -S -B tools/try_workflow.py subtitles --checkout --out local-subtitles
python -I -S -B tools/try_workflow.py subtitles --verify local-subtitles
python -I -S -B tools/try_workflow.py subtitles --summary local-subtitles
```

To work on your own inputs, use `python -I -S -B tools/source_cli.py subtitles --help` and check the [supported profile](packages/subtitles/README.md).

### Repeat the workflow with the release archive

Use a fresh output directory. The run downloads and checks the archive, installs dependencies temporarily and writes local files. It uploads nothing.

```sh
python tools/try_workflow.py subtitles --out trial-subtitles
python tools/try_workflow.py subtitles --verify trial-subtitles
python tools/try_workflow.py subtitles --summary trial-subtitles
```

The summary checks the bundled run locally. It leaves out personal paths and file contents. You can [report an outcome or a blocker](https://github.com/agent-domain-platforms/agent-domain-platforms/issues/new?template=workflow.yml). Reports are public. Omit private files, paths and personal details. Agents need user permission to post.

## Try the included example

After installation, start at the root of this checkout.

```sh
cd packages/subtitles
adp-subtitles --state review.db propose --request-id plan-1 --video-version demo-v1 --ko examples/ko.srt --en examples/en.srt --cuts examples/cuts.json
```

The four cuts flag six cues. A keep decision preserves all text and shortens the display time.

## Existing-tool integration example

[Read back both subtitle tracks with pysubs2](https://agent-domain-platforms.github.io/agent-domain-platforms/integrations/pysubs2-subtitles/) provides runnable source, tested versions and explicit interoperability limits. The maintainers publish the [example source](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/main/integrations/pysubs2-subtitles) separately from this release snapshot.

## Supported inputs

- Two UTF-8 SRT tracks with independent cue numbers and line breaks
- One or more ordered, non-overlapping deletion intervals in original milliseconds
- Video-only non-drop 25 fps cuts from one source or explicit SRT cue correspondences

## Compose operations

- Review Korean and English cue decisions by deletion interval.
- Experimental. Flag short remaining cues using a caller-supplied duration threshold.
- Convert a single-source 25 fps CMX 3600 edit list into deletion intervals for SRT review.
- Experimental — Distinguish fixed offset, accumulating drift and one timing jump using supplied cue matches.
- Apply one or more original-time deletions, review partial cues per language and validate the revised candidate.
- Commit the reviewed pair, retry the request with its original ID and verify the exported ZIP.

The [CLI reference and worked examples](packages/subtitles/README.md) show how to pass state, validation, artifact and operation references between commands. The [capability contract](packages/subtitles/src/agent_domain_subtitles/capabilities.json) defines the exact request and response fields. The [platform overview](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/97a2e0eb0d74e0ac1db9382f36e0e327d1e75ee8/docs/tasks/subtitles.md) describes release verification.

### Choose another workflow in these cases

- You need translation, audio alignment, insertions, speed changes or other subtitle formats
- Reordered clips, variable speed, ambiguous timecode or automatic correction from timing diagnostics

## Install a verified release

Use Python 3.11 or newer in a fresh virtual environment. ZIP export requires an existing local output directory with hard link support.

Download the Python wheel listed below. Check its SHA-256 against the [published checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/SHA256SUMS) and [release manifest](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/release-manifest.json). Run these commands in an activated virtual environment. Adjust the archive path to match its download location.

```sh
python -m pip install ./agent_domain_subtitles-0.1.0a4-py3-none-any.whl
adp-subtitles capabilities
```

| Archive | SHA-256 |
| --- | --- |
| [agent_domain_subtitles-0.1.0a4-py3-none-any.whl](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/agent_domain_subtitles-0.1.0a4-py3-none-any.whl) | `065240f0bce6724ce02b9a16c55aa80bba0ca676935fdeb585572eea47da7b39` |
| [agent_domain_subtitles-0.1.0a4.tar.gz](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/agent_domain_subtitles-0.1.0a4.tar.gz) | `1023c4dd731e1d2df4bbe4a4205198b519209cf9ba4fe73537696f38daadcd89` |

[Canonical release](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.10)

## Test this checkout

Use Python 3.11 or newer in a fresh virtual environment. ZIP export requires an existing local output directory with hard link support. Start at the root of the checkout.

```sh
cd packages/subtitles
python -m pip install . pytest
python -m pytest -q
```

See the [package README](packages/subtitles/README.md) for setup and the [domain index](capabilities.json) for machine-readable release information.

## Source and contributions

Package code, capability data, tests and fixtures come from the tagged release. The [reviewed setup guide](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/19b845fbe2f8b7c17875456193a65ed743322352/packages/subtitles/README.md) may contain later documentation fixes. Contribute changes to the [canonical monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/CONTRIBUTING.md) under packages/subtitles. The [source manifest](source-manifest.json) records source commits and file digests. To regenerate, use the recorded version of the [generator](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/tools/build_domain_distributions.py) in a canonical checkout with the referenced tags and run the following from its root. Replace new-output-directory with a path that does not exist.

```sh
python tools/build_domain_distributions.py --domain subtitles --output new-output-directory
```

The generated checkout is under subtitles-recut in the output directory. Generation uses local Git objects.

[Apache-2.0 license](LICENSE) · [Package third-party notices](packages/subtitles/THIRD_PARTY_NOTICES.md)
