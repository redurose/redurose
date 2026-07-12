---
icon: lucide/hammer
title: Git setup
tags:
  - Git
  - Setup
---

# Git setup

to setup git you'll need to auth with the github cli:

```bash
gh auth login
```

- go with authentication via a Browser, 
- open the url manually in a browser window
- enter the code that is shown output from the cli

You should have credentials all configured from then on out in `~/.gitconfig`

you can now search and clone any repo your account has access to;

```bash
gh search repos org:MetOffice moving-weather
```

GitHub authenticates each session with a token associated to an overarching oauth app, this can be found here: `https://github.com/settings/applications`

Without using a specifically scoped token, it's not possible to deauthenticate a specific session token that has been lost or deleted locally. To deauthenticate, it is required that the oauth application is revoked entirely and recreated with a new session. This is not as bad as it sounds, and is relatively easily revoked and recreated.

[SSL Decryption](https://metoffice.sharepoint.com/sites/NetworksCommsSite/SitePages/SSL-Decryption.aspx)
git config --global http.sslBackend schannel
git config --global user.name $GITHUB_ACCOUNT_NAME
git config --global user.email $GITHUB_EMAIL

---

# Branching

## Method 1: Create a Local Tracking Branch (Recommended)

Run git fetch origin to ensure you have the latest remote branch data.

List remote branches with git branch -r to confirm the branch exists.

Create and switch to a local branch tracking the remote branch: git checkout -b <local_branch_name> origin/<branch_name>.

Verify the current branch with git branch or git status.

## Method 2: Detached HEAD (Temporary)

Run git fetch origin to update local metadata with all remote branches.

List remote branches with git branch -r to find the branch name.

Checkout the remote branch directly using git checkout origin/<branch_name>.

## Additional tips

If a local branch with the same name exists, rename it using git branch -m <old_name> <new_name> before checkout.

For multiple remotes, specify the correct remote name in commands (e.g., git checkout -b my-feature upstream/feature-x).

Regularly run git fetch --prune to remove stale remote branch references.

---

## References and relevant docs:

- https://cli.github.com/manual/gh_auth_login
- https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/token-expiration-and-revocation