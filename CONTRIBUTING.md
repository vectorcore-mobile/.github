# Contributing to VectorCore

Thanks for helping build VectorCore. This guide applies to every repo in the organization unless a repo has its own `CONTRIBUTING.md`.

## Ground rules

- **3GPP specs are the authority.** When behaviour is in question, the relevant TS wins over any other implementation. Please cite the spec number, release and clause (for example *TS 29.272 §7.2.3, Rel-17*) in issues and pull requests that change protocol behaviour.
- **No guessing.** If a change is based on another implementation's behaviour or on observed traffic, say so and include the evidence (pcap, logs or the reference code).
- **Keep pull requests focused.** One fix or feature per PR is much easier to review and test.

## Reporting bugs

Open an issue with the **Bug report** form. The most useful reports include:

- The repo and the commit or release you're running
- What you expected and what happened
- Logs, and a pcap of the failing exchange where possible
- The other network elements involved (RAN, UE model, other core vendors)

> ⚠️ **Scrub captures and logs before posting.** Remove or mask IMSIs, MSISDNs, Ki/OPc values, IMEIs, IP addresses you consider private, and any other subscriber data.

## Submitting changes

1. Fork the repo and branch from the default branch (or `dev` where the repo uses one).
2. Make your change, with tests where the repo has them.
3. Run `go vet ./...` and `gofmt` (or the repo's own lint and test commands) before pushing.
4. Open a pull request and fill in the template.

Patches sent another way (email, an issue comment, a gist) are also welcome; a maintainer may apply them by hand.

## Licensing

Contributions are accepted under the license of the repo you're contributing to. Most VectorCore repos are Apache-2.0; `vectorcore-aaa` is AGPL-3.0.
