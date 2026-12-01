# Setup

Clone via SSH after registering an Ed25519 key on GitHub:

```bash
ssh-keygen -t ed25519 -C "naderboufrou@gmail.com"
git clone git@github.com:naderboufrou/hello-world.git
```
Back to [[Home]].

The `[[Home]]` syntax creates a clickable link back to your Home wiki page once saved.

### Step 2 — Fill edit message
Scroll down to the **Edit message** field (near bottom). Type:

### Step 3 — Save
Click green **Save page** button (bottom-right corner).

You'll land on the rendered Setup page showing:
- H1 heading `Setup`
- Paragraph text
- Styled bash code block with syntax highlighting
- Blue clickable link `Home` at the bottom

📸 Optional: save as `30c-wiki-setup-page.png`.

---

## Repeat for Workflow page (~1 min)

Navigate to https://github.com/naderboufrou/hello-world/wiki/_new again (or click **New page** from any wiki view).

Fill in:
- **Title:** `Workflow`
- **Page content:**

```markdown
# Workflow

Standard GitHub flow practised throughout the internship:

1. Branch from `main` using `git switch -c <topic>`
2. Commit changes locally
3. Push with `git push -u origin <topic>`
4. Open Pull Request against `main`
5. Review comments on Files Changed tab
6. Merge and delete remote branch

Back to [[Home]].