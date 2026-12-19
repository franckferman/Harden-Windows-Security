# Harden-Windows-Security, mirrored

A mirror of [HotCakeX/Harden-Windows-Security](https://github.com/HotCakeX/Harden-Windows-Security),
by HotCakeX, under the MIT licence: its text is in the `LICENSE` of each
mirrored branch and tag. Nothing here is changed, and nothing here is new
work: the code of Harden System Security and AppControl Manager, the wiki
pages and their history are the author's. Use and report issues upstream.
The apps themselves come from the Microsoft Store:
[Harden System Security](https://apps.microsoft.com/detail/9P7GGFL7DX57),
[AppControl Manager](https://apps.microsoft.com/detail/9PNG1JDDTGP8).

It exists so that [Win-PostInstall](https://github.com/franckferman/Win-PostInstall)
can still find the source archive it pins if the upstream repository moves
or goes away: with it, the apps can be rebuilt. Win-PostInstall checks every
copy against the same pinned SHA256, wherever it comes from: this mirror is
a second source, not a trusted one.

## What is here

| What | What it is |
|---|---|
| the releases `archive-<tag>` | for each Harden System Security tag upstream from `HardenSystemSecurity-v1.0.115.0` on, the archive GitHub makes of the tag, attached unchanged, its SHA256 in the release notes: `https://github.com/franckferman/Harden-Windows-Security/releases/download/archive-<tag>/Harden-Windows-Security-<tag>.zip` |
| `mirror`, the default branch | this README and the workflow that keeps the releases |
| `main`, `test` and the tags without `archive-` | upstream's branches and tags as they were on 2026-12-19, kept as they are and no longer updated |

The archive holds the whole source of a version, Harden System Security and
AppControl Manager both, which is what rebuilding needs. Upstream attaches
no files to its own releases.

The git tag of a release `archive-<tag>` points to the `mirror` branch, not
to upstream's code: GitHub needs a tag for a release. Its own source archive
is this README; the file to take is the one attached.

## How it is kept

`.github/workflows/sync.yml` runs every day and when started by hand:

- every workflow of the repository but its own is turned off first: the old
  branches hold upstream's workflows, which build, sign and publish with
  secrets that are not here. The repository allows local actions only
  besides;
- for each upstream tag `HardenSystemSecurity-v*` without its release here,
  the archive of the tag is downloaded twice, attached when both downloads
  give the same bytes, and its SHA256 written in the notes. A release here
  is never replaced: a tag upstream moved later does not change it.
- a tag that cannot be archived opens an issue, or comments on the one
  still open.

Nothing of upstream's history is pushed, so the token the workflow runs
with is enough, and nothing has to be done by hand: GitHub forbids that
token to push changes to workflow files, which upstream's commits often
make, and mirroring the history would need a push by hand for each of them.

## Removal or credit requests

If you are the author and want this mirror credited differently or
removed, open an issue or write to contact@franckferman.fr. It will be done
promptly.
