# Project rules for Claude

## What this is

GitlabVisibilitySetter is a Python 3 script that walks all GitLab projects of a user and sets each to
public visibility, through the GitLab REST API. There is no package and no build step. `README.md` is
the user documentation.

- `GitlabVisibilitySetter.py`: the whole program. `userName` and `token` sit at the top as
  placeholders, `loadRepositoriesForDefinedUser` pages through the projects and
  `makeRepositoryPubliclyVisible` sets `visibility` to `public` per project.
- `requirements.txt` pins `requests`.

## Running it

```bash
pip install -r requirements.txt
python GitlabVisibilitySetter.py
```

**Never commit a real GitLab access token.** `token` stays the placeholder `"1234567890"` in the
repository.

## Known quirks

- **The paging relies on the `Link` response header** and indexes into it by hand
  (`lastPageLink[2]`). If GitLab changes the header shape, `loadLastPageOfRepositories` breaks. That
  is existing behaviour.
- **This script makes every project public.** It is a one shot bulk action with no dry run, keep the
  warning in the readme intact.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.3.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.3`, `1.0.2`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
