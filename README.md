# forge-web-artifact

One job: publish `forge-web-v<build>` in `aethongroup/aethon-desktop` from a FORGE payload's own web
tree, so the download feed can name the build the site actually serves.

## Why it is a separate, public repository

The job used to live in `aethongroup/forge`, which is private. Private-repository Actions minutes are
billed, the account has no card, and every run there since 2026-12-10 died at job setup on "recent
account payments have failed or your spending limit needs to be increased". The workflow was disabled
rather than left red every day for a reason that was not the job.

The cost of that was visible: `aethonforge.pages.dev` served `forge-vf17b3cd` while the feed still
named `forge-v242b36f`, because nothing had published a release naming the new bytes. Publishing it by
hand worked twice, and a person is not a mechanism.

A public repository's runners start without billed minutes. That is the whole reason this repository is
public, and it holds no source: it takes a payload tag, reads that payload's web tree, and publishes it.

## What it does

`Name the bytes FORGE deploys` (`workflow_dispatch`):

1. Reads `forge-payload-v<version>` from `aethongroup/aethon-desktop` and downloads its `-web.tar.gz`
   and `-web.zip`.
2. Refuses unless the tree names one build: `version.json`'s `build` and `sw.js`'s `const C=` must
   agree, because a tree that disagrees with itself cannot be named.
3. Publishes `forge-web-v<build>` in `aethon-desktop` with the tarball, the zip, and the sibling record
   that names the commit the bytes came from. If the tag already exists, it compares the tarball's byte
   count and refuses a tag that carries different bytes than the payload.
4. Reads the release back and requires three assets.

`dry_run: true` runs every check and publishes nothing.

## The one secret

`AETHON_TOKEN`, a token that can read the payload release and create the web release in
`aethon-desktop`. It is a repository secret on the default branch. This repository has no
pull-request trigger, so no fork can reach it, and nothing here prints it.
