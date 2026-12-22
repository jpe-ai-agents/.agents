# Refresh the PR title and body

Loaded by `finalize-pr` once its phase 3 passes. Run it in a delegate.

1. Read the PR's current title and body, `git log --oneline origin/<BASE>..HEAD`
   and `git diff --stat origin/<BASE>...HEAD`.
2. Write a Conventional Commits title under 70 characters.
3. Fill the repository's pull request template. Without one, use these
   sections: Objective, Approach, Changes, Verification, Related pull requests
   (full URLs), Trace. Say what the change does, never what was broken or is
   still weak.
4. Carry over every reference and session id the old body holds. Add
   `Closes #X` only for an issue the PR fully resolves.
5. Apply title and body together with the heredoc pattern from gh-cli-patterns:
   `gh pr edit <PR_NUMBER> --title "<title>" --body "$(cat <<'EOF' … EOF)"`.
