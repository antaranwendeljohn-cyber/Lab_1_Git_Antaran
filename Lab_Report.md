# Git Lab Activity 1 Report

**Student:** Wendel Antaran  
**Student ID:** TUPM-26-8401  
**Repository:** [Lab_1_Git_Antaran](https://github.com/antaranwendeljohn-cyber/Lab_1_Git_Antaran)

## Activity results

The supplied project already contained a Git repository on `main`, an initial commit, a `.gitignore`, a Python example, and a `feature-login-antaran` branch. I continued from that existing history rather than reinitializing or replacing it. The `.gitignore` contains `.venv/`; `git check-ignore -v .venv/pyvenv.cfg` confirmed that the virtual environment is ignored.

The Python example ran successfully and printed:

```text
Lab 1: Version Control
Author: Wendel Antaran
Student ID: TUPM-26-8401
Class Section: 1-B
Login Feature: Enabled
```

For the recovery exercise, I appended a temporary test line to `main.py`, verified it appeared in `git diff`, and ran `git restore main.py`. The file returned to its committed contents and `git status --short --branch` showed only `## main` (no pending changes).

For the feature-branch exercise, I updated the login-feature output on `feature-login-antaran`, committed it, and merged that branch into `main` with a merge commit. The resulting history contains the feature commit `2656ccd` and merge commit `c0b9158`.

I created the GitHub repository as **public**, pulled its GitHub-created `README.md` into the existing local history, and pushed both `main` and `feature-login-antaran`. The first push, before adding this report, produced these confirmed remote branch heads; `main` was subsequently advanced by the report commits:

```text
2656ccde5284a778aa7fdab5336543a893f2f652  refs/heads/feature-login-antaran
3650ad35c62894475ae126fcd4a9862c0ca5bd33  refs/heads/main
```

## Report-question limitation

The activity PDF was not present in the supplied folder, so its exact written report questions could not be read or reconstructed. The results above document the requested workflow and actual observations; no answers to unseen questions have been invented.
