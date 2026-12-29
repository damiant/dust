---
name: land-it
description: Review, check, commit, push, and open one PR for the current changes in Dust when the user says "land it", "create PR", or "ship this", or invokes /land-it.
metadata:
  trigger: Asked to land it, create a PR, ship this, or invoked as /land-it
---

# Land it

Land the current work as one commit and one pull request to `main`. Stop when the PR is open. Do not merge, and do not watch the checks.

Do not change version numbers or `changelog.md` here. A release (versionCode and versionName in `android/app/build.gradle`, `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` in `ios/App/App.xcodeproj/project.pbxproj`, and `changelog.md`) is separate work. If the user asks for a release, say that land-it does not do releases.

## 1. Code review

Load the `code-review` skill with `read_skill`, run it on the diff, and fix all critical and major issues. Do not skip this step. If the skill cannot load, say so in the conversation and in the PR body.

## 2. Check the working tree

From the repo root:

```bash
git status --porcelain
```

If the output is empty, say that there is nothing to land and stop. Do not make an empty commit.

If the diff contains unrelated work (for example a feature and an unrelated fix), ask the user before you put it in one commit.

## 3. Local gate

The Git hooks do not run in this repo (see `docs/adr/0001-land-it-local-gate.md`), so land-it runs the checks itself. CI runs the same lint and tests, and also `build-prod`.

In the agent sandbox, `ng` cannot load `~/.angular-config.json`. Use a scratch HOME for each `ng` command:

```bash
export HOME="$TARSK_THREAD_TMP/home" NG_CLI_ANALYTICS=false; mkdir -p "$HOME"
git add -A
bunx lint-staged
bun run lint
bun run test --run
```

- `bunx lint-staged` runs Prettier on the staged files with the `lint-staged` config in `package.json`, and stages the result again.
- `bun run lint` must have 0 errors. Warnings do not block. Fix each error and run the gate again.
- `bun run test --run` must pass. Fix each failure and run the gate again.
- Do not run `bun run build-prod`. It needs `SENTRY_AUTH_TOKEN` and uploads source maps. CI runs it.

## 4. UI evidence

Do this step before the commit: the stash in it works only on uncommitted changes.

### 4.1 Decide

Read the diff and decide if it changes what a user sees: layout, styles, text, a new or removed control, or UI behavior. Say the decision in one line in the conversation. If there is no UI change, go to step 5 and do not add a `## Screenshots` section to the PR.

### 4.2 Capture

Put all files in `"$TARSK_THREAD_TMP/pr-evidence/"`. Capture the same view in both states, with the same viewport and the same data. Give each view one label (for example `camp-detail`) and use it for both states.

1. **Start the server.** Load `dev_server` with `tool_search` and start the app: `{ action: "start", command: "HOME=\"$TARSK_THREAD_TMP/home\" NG_CLI_ANALYTICS=false bun run start" }`. The script uses `ng serve --port 0`, so use the URL that the tool returns. Do not guess a port. Do not use bash `run_in_background` or `&`.
2. **Use a phone viewport.** Dust is an Ionic phone app. Set the `headless_browser` viewport to 390 x 844 for all shots.
3. **Get to the view.** On the first start, the app downloads the event data. Wait until the view shows real content, then go to the changed screen.
4. **Before shots taken earlier.** A Before shot taken before the UI edits is best: `headless_browser` `screenshot { label, stage: "before" }`. Look in `.tarsk/tmp/threads/<thread>/screenshots/<session>/before-<label>.png` and copy each one to `pr-evidence/before-<label>.png`. If each label has a Before shot, skip item 6.
5. **After.** For each label, take `screenshot { label, stage: "after" }` and copy it to `pr-evidence/after-<label>.png`. For a flow with many steps, take one numbered shot for each state.
6. **Before by stash (only for labels with no Before shot).**

   ```bash
   git stash push --include-untracked -m land-it-evidence
   ```

   Reload the page (`ng serve` rebuilds from the old files), do the same steps, and take `screenshot { label, stage: "before" }`. Copy it as `before-<label>.png`. Then always restore the work, also when the capture failed:

   ```bash
   git stash pop
   git stash list
   git status --porcelain
   ```

   Make sure that the `land-it-evidence` entry is gone and the changes are back. If `pop` has a conflict, stop and tell the user. Do not continue to the commit.

7. **Stop the server.** `dev_server { action: "stop", id }`.
8. **Examine the files.** Read each PNG. Make sure that it shows the changed UI, not an error page, a spinner, or the data download screen. If it does not, capture it again.

### 4.3 Show the evidence

This repo has no place to host images, so the screenshots stay in the conversation. Show each local path on its own line, with the label Before or After. If one state of a label is missing, say so (for example `Warning: no Before shot for camp-detail`).

If the capture fails, do not stop. Tell the user why, and continue to step 5.

## 5. Branch

```bash
git branch --show-current
```

- HEAD is `main`: make a branch from the change type and 2 to 4 words, for example `feat/share-favorites-qr`:

  ```bash
  git checkout -b type/slug
  ```

- Any other branch: use it. Session branches (for example `glacier-loopy-snappy`) are normal.

## 6. Commit

One Conventional Commit:

```bash
git add -A
git commit -m "type(scope): subject" -m "- key point one
- key point two"
```

- `type`: `feat`, `fix`, `chore`, `ci`, `docs`, `refactor`, `test`, or `perf`.
- `scope`: the app area that changed, for example `map`, `favorites`, `messages`, `events`, `watch`, `link`, or `deps`.
- `subject`: imperative mood, lower-case start, no period at the end.
- Body: bullet points with the key changes.

## 7. Push

```bash
git push -u origin HEAD
```

If the push is rejected because the remote changed, rebase one time and push again:

```bash
git pull --rebase origin "$(git branch --show-current)"
git push
```

If it fails again, stop and report the error.

## 8. Open the PR

Load the `tarsk-pull-request` skill and open the PR with the `create_pull_request` tool (use `tool_search` if it is not loaded). Do not run `gh pr create`. If the branch already has an open PR, the tool returns it. Report that URL and stop.

```json
{
  "title": "type(scope): subject",
  "body": "## Summary\n\n- what changed and why\n\n## Test plan\n\n- [ ] CI passes (lint, test, build-prod)\n- [ ] manual step (only for user-visible changes)"
}
```

- Title: the commit subject, exactly.
- Body: `## Summary` bullets and `## Test plan`. Add manual steps only for user-visible changes. Do not add a Tarsk link; the tool adds it.
- Open it ready for review, not as a draft.
- For a UI change, add a `## Screenshots` section between `## Summary` and `## Test plan` with this line: `Screenshots are in the Tarsk conversation (no image hosting in this repo).` List the labels that you captured.

Report the PR URL and stop.
