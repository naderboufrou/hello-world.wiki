Clone via SSH after registering an Ed25519 key on GitHub:

```bash
ssh-keygen -t ed25519 -C "naderboufrou@gmail.com"
git clone git@github.com:naderboufrou/hello-world.git
```
Back to [[Home]].

Navigate to https://github.com/naderboufrou/hello-world/wiki/_new again (or click **New page** from any wiki view).

Fill in:
- **Title:** `Workflow`
- **Page content:**

```markdown
Standard GitHub flow practised throughout the internship:

1. Branch from `main` using `git switch -c <topic>`
2. Commit changes locally
3. Push with `git push -u origin <topic>`
4. Open Pull Request against `main`
5. Review comments on Files Changed tab
6. Merge and delete remote branch

Back to [[Home]].