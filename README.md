# HardeningKitty, mirrored

A mirror of [scipag/HardeningKitty](https://github.com/scipag/HardeningKitty),
by scip AG, under the MIT licence: its text is in the `LICENSE` of each
mirrored branch and tag. Nothing here is changed, and nothing here is new
work: the code, the finding lists and their history are the authors'. Use
and report issues upstream.

It exists so that [Win-PostInstall](https://github.com/franckferman/Win-PostInstall)
can still find the release it pins if the upstream repository moves or goes
away. Win-PostInstall checks every copy against the same pinned SHA256,
wherever it comes from: this mirror is a second source, not a trusted one.

## What is here

| Branch or tag | What it is |
|---|---|
| `mirror`, the default branch | this README and the workflow that keeps the mirror |
| `master` and the other branches | upstream's, as they are |
| `v.0.9.4` and the other tags | upstream's tags |
| the releases | for each upstream release, the archive GitHub makes of its tag, `HardeningKitty-<tag>.zip`, attached as is, its SHA256 in the notes |

## How it is kept

`.github/workflows/sync.yml` runs every day and when started by hand:

- upstream's branches and tags are fetched and pushed here **without
  force**. A branch upstream rewrote, or a tag it moved, is refused, and the
  job opens an issue instead: the history already here stays as it was, so
  a change upstream cannot quietly replace what was mirrored. A branch or tag
  deleted upstream is kept here.
- each upstream release that has none here yet gets one: the tag's
  archive is downloaded from upstream and attached, with its SHA256. A
  release already here is never replaced.

Upstream releases attach no files of their own: the archive GitHub makes of
the tag is the release, and that is what is kept.

## Removal or credit requests

If you are one of the authors and want this mirror credited differently or
removed, open an issue or write to contact@franckferman.fr. It will be done
promptly.
