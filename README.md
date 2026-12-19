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

| Branch or tag | What it is |
|---|---|
| `mirror`, the default branch | this README and the workflow that keeps the mirror |
| `main` and the other branches | upstream's, as they are |
| the tags, `HardenSystemSecurity-v1.0.115.0` and others | upstream's tags; `https://github.com/franckferman/Harden-Windows-Security/archive/refs/tags/<tag>.zip` is the same archive, byte for byte, as upstream's |

Upstream attaches no files to its releases, so there are none here either.

## How it is kept

`.github/workflows/sync.yml` runs every day and when started by hand:

- every workflow of the repository but its own is turned off first:
  upstream's workflows build, sign and publish with secrets that are not
  here, and would only fail. The repository allows local actions only
  besides, so one that is not turned off yet cannot start anything;
- upstream's branches and tags are fetched and pushed here **without
  force**. A branch upstream rewrote, or a tag it moved, is refused, and the
  job opens an issue instead: the history already here stays as it was, so
  a change upstream cannot quietly replace what was mirrored. A branch or tag
  deleted upstream is kept here.

A push that brings a change to upstream's own workflows is refused too: the
token a workflow runs with may not write workflow files. The job opens an
issue, and the push is made by hand, by someone whose token may:

```
gh api -X PUT repos/franckferman/Harden-Windows-Security/actions/permissions -F enabled=false
git clone --bare https://github.com/HotCakeX/Harden-Windows-Security.git hc
cd hc
git push https://github.com/franckferman/Harden-Windows-Security.git 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
gh api -X PUT repos/franckferman/Harden-Windows-Security/actions/permissions -F enabled=true -f allowed_actions=local_only
gh workflow run sync.yml -R franckferman/Harden-Windows-Security
```

Without force, as the job does. Actions are off during the push, so that
upstream's workflows do not run on it; the last line turns off the ones it
brought. Until then the branch is behind, and every
tag already here is unaffected.

## Removal or credit requests

If you are the author and want this mirror credited differently or
removed, open an issue or write to contact@franckferman.fr. It will be done
promptly.
