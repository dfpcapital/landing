# Project workflow

- After every requested site change, commit the finished changes on `main` and push them to `origin/main`.
- Use the GitHub SSH key at `~/.ssh/id_ed25519_github_dfp` for pushes. Set `GIT_SSH_COMMAND='ssh -i ~/.ssh/id_ed25519_github_dfp -o IdentitiesOnly=yes'` when needed.
- Keep the header brand lockup on one horizontal line: logo followed immediately by `EHITUS • LAMMUTUS • REMONT • KOLIMISTEENUS • TRANSPORT`, all uppercase and in one consistent type style.
- Follow `DESIGN_SYSTEM.md` for all visual and content decisions. Treat it as the default without asking about routine design choices.
