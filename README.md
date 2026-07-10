# my-list (V1 retired)

`my-list` was the GitHub Pages companion for the original Pocket-backed
ResearchPocket workflow. That deployment path is retired and must not be used
to fetch or publish a personal library.

The repository now deploys only a checked-in, credential-free notice from
[`site/`](site/). The workflow does not download ResearchPocket, access Pocket,
open a database, or read repository secrets.

Development continues in:

- [ResearchPocket V2](https://github.com/ResearchPocket/ResearchPocket)
- [ResearchPocket V2 project](https://github.com/orgs/ResearchPocket/projects/2)

V2 is being designed around human-first knowledge management, private-by-default
storage, local ownership, and application-level conflict resolution. Git may be
used as storage and transport, but Git merges are not the synchronization model.

## Safety for existing forks

If you previously used this template:

1. Remove old Pocket keys or tokens from **Settings → Secrets and variables →
   Actions**.
2. Replace the old deployment workflow with the one in this repository.
3. Never commit a database, export, token, or other private library data to the
   Pages repository.
4. Review the repository history separately if private data was ever committed;
   deleting the current file does not remove it from history.

## Static notice

There is no build system or runtime dependency. Open [`site/index.html`](site/index.html)
in a browser to inspect the notice locally. GitHub Actions publishes that
directory unchanged.
