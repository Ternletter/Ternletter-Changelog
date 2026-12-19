# Ternletter Changelog

Generate a Markdown Unreleased section with Bash, Git and Python 3.9+. No packages, tokens or network requests required.

1. Copy changelog.sh and changelog.py into a trusted local Git checkout.
2. Run `bash changelog.sh --stdout` to preview.
3. Run `bash changelog.sh` to write CHANGELOG.md.

Uses the nearest reachable tag (including lightweight tags) and excludes merge commits. Without tags it reads all reachable history. A conventional prefix determines Added, Fixed, Removed or the default Changed. The script replaces only its marked section and refuses to overwrite a hand-written Unreleased section.

Run `bash test.sh` for disposable repository tests. SAMPLE.md uses public Gitpay commit subjects replayed in a temporary local repository. The hashes are local and the example is not a test on the upstream checkout. AI-assisted implementation by Ternletter Studio.
