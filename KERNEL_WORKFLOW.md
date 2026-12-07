# Linux kernel fork workflow (galaxy-a6-linux)

> **This file is a note to future me (and to anyone else who joins the project).**
> If you come back to this project after a long break and don't remember how any
> of this works, read this file from start to finish BEFORE you run any
> `push --force`, rebase a shared branch, or delete a branch.

---

## 0. Context: why this looks the way it does

The project supports three independent kernel version "tracks" (mainline, stable,
LTS), and on top of that there are our own patches over time: defconfig changes,
`.dts` edits, backported drivers, the occasional dirty hack. Flat `.patch` files
break every time the surrounding code changes between versions, and rebasing a
shared branch keeps stepping on other people's work.

The fix: **a kernel fork on GitHub, our own commits, one branch per version, and
cherry-picking between tracks**, instead of `.patch` files and rebasing shared
history. This is the same pattern used in a lot of real projects.

---

## 1. Repository and remote layout

| Remote     | Points to                                | Role                                                                  |
| ---------- | ---------------------------------------- | --------------------------------------------------------------------- |
| `origin`   | **Your fork** of `gregkh/linux` (GitHub) | Your main repo. A fork of stable also contains LTS (same upstream).   |
| `upstream` | `gregkh/linux` (the original)            | Source for syncing stable/LTS (`git fetch upstream --tags`).          |
| `mainline` | `torvalds/linux` (GitHub)                | Pulled in on demand, only when someone needs a specific mainline tag. |

**Why fork `gregkh/linux` and not `torvalds/linux`:**

- The project's default, committed variant is **stable**.
- Stable and LTS are **the same** upstream repo (`stable/linux.git`), so one fork
  covers both.
- `torvalds/linux` only has final releases (`v7.1`, `v7.2`), with no point-release
  tags (`v7.1.3`). Using mainline as the main base would be the less convenient
  setup, the other way around.
- Stable and mainline aren't disjoint either: stable is cut from a specific
  mainline tag, so they share history. Git deduplicates objects by content hash,
  so pulling mainline into a repo based on stable doesn't duplicate any data.

**Why GitHub and not Gitea:**

- Discoverability for potential contributors. The Exynos 7870 mainlining
  community lives on GitHub/GitLab, not on private Gitea instances.
- Free GitHub Actions (CI to check cross-compilation).
- Native PR workflow and branch protection.

---

## 2. Branch naming convention

```
a6lte/<version-line>-<track>-<status>
```

**The branch is named after the version line (`<major>.<minor>`, e.g. `7.2`), NOT
after a specific patch level (`7.2.12`).** Point releases (`v7.2.12 → v7.2.13`) are
by definition just bugfixes and security patches, with no new features, so they
don't deserve a new branch every time. A new branch (a new line) only happens on an
actual jump: a minor/major version change (`7.2 → 7.3`), a change of LTS series, or
moving to mainline.

**`<track>`** says which of the three tracks (see section 0) a branch comes from.
The version line number alone (e.g. `6.18`) doesn't tell you that; you'd have to
check kernel.org to see whether it's plain stable or a series marked as LTS:

| Track      | Meaning                                                        |
| ---------- | -------------------------------------------------------------- |
| `stable`   | A regular stable branch, shorter support window from upstream. |
| `lts`      | A series kernel.org marks as longterm (longer support).        |
| `mainline` | Tracking the main branch before it's released as stable.       |

| Suffix     | Meaning                                                    |    Rebase/force-push allowed?     |
| ---------- | ---------------------------------------------------------- | :-------------------------------: |
| `-devel`   | Branch under active work, unstable, a "sandbox"            |          ✅ Yes, freely           |
| `-release` | Frozen, used for actual builds                             | ❌ Never, only new commits on top |
| `-rc1`     | Tracking a release candidate (`-rc`), before the final tag |  ✅ Yes (it's temporary anyway)   |

Examples: `a6lte/7.2-stable-devel`, `a6lte/7.2-stable-release`,
`a6lte/6.18-lts-devel`, `a6lte/7.3-rc1` (no `track` here; `-rcN` means mainline by
definition, so adding `-mainline-` would just repeat that).

**Topic branches** (version-independent, meant for cherry-picking across lines):

```
feature/<name>          e.g. feature/exynosdrm-backport, feature/s2mu005-charger
```

**Archive tags** (once a `-release` branch stops being developed):

```
a6lte-<version-line>-<track>-final      e.g. a6lte-7.2-stable-final
```

---

## 3. GitHub repo setup (do once, at the start)

- [ ] Fork `gregkh/linux`. This becomes `origin`.
- [ ] Add `torvalds/linux` as the `mainline` remote (locally, no need to fork it):
      `git remote add mainline https://github.com/torvalds/linux.git`
- [ ] Add the original `gregkh/linux` as the `upstream` remote (for syncing):
      `git remote add upstream https://github.com/gregkh/linux.git`
- [ ] Branch protection (Settings → Branches) for the `a6lte/*-release` pattern: - Block force-push - Require a Pull Request before merging
- [ ] (Optional) A GitHub Actions workflow to check cross-compilation on every PR:
      `ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- make exynos7870_defconfig && make -j$(nproc)`

---

## 4. Playbook: what to do in which situation

### 4.1. A new point release comes out on the same line (e.g. `v7.2.12 → v7.2.13`)

A point release means the version line itself doesn't change (`7.2`), so **the
branch stays the same**: rebase in place and force-push, with no new branch:

```bash
git fetch upstream --tags
git checkout a6lte/7.2-stable-devel
git rebase --onto v7.2.13 v7.2.12
# after testing the build:
git push --force-with-lease origin a6lte/7.2-stable-devel
```

> ⚠️ **Always `--force-with-lease`, never a bare `--force`.** `--force-with-lease`
> checks that the remote branch still looks the way you last saw it before
> overwriting it. A bare `--force` overwrites without asking, even over someone
> else's push you haven't seen yet.

> ⚠️ **After a force-push, update the submodule pin in the main project.** The old
> commit the `external/kernel` submodule pointed to BEFORE the rebase becomes
> unreachable from any branch and will eventually get garbage collected on the
> server. If the submodule used in an actual build points to a commit from
> `-devel` (not from a frozen `-release`), update the pin to the new hash right
> after the rebase, otherwise you're building (or already have built) on a commit
> that might disappear.

You only create a new branch (`a6lte/<new-line>-<track>-devel`) when jumping to a
new version line (`7.2 → 7.3`); see 4.11.

### 4.2. Someone wants an LTS version (a different series than the default)

1. Check the **current** list of LTS series on **kernel.org** (the "longterm"
   section). You can't read this off git alone.
2. Pull the tag from `origin` (LTS lives in the same repo as stable). Name the
   branch after the **series** (`6.18`), not after a specific patch level
   (`6.18.37`); later patch levels of the same LTS series land on the same branch
   through rebase, just like in 4.1:

```bash
git fetch origin tag v6.18.37
git checkout -b a6lte/6.18-lts-devel v6.18.37
git cherry-pick <commit1> <commit2> ...   # your patches from a6lte/7.2-stable-devel
git push -u origin a6lte/6.18-lts-devel
```

### 4.3. Someone wants mainline (the newest code, not yet released as stable)

```bash
git fetch mainline tag v7.2 --no-tags
git checkout -b a6lte/7.2-stable-devel v7.2
git cherry-pick <your commits>
git push -u origin a6lte/7.2-stable-devel
```

### 4.4. A new patch, driver, or dirty hack

```bash
git checkout -b feature/<name> a6lte/7.2-stable-devel
# one commit per logical change, descriptive messages, consider Signed-off-by:
```

Then open a PR into `a6lte/7.2-stable-devel` (merge or squash, depending on what
you want the history to look like).

### 4.5. The same patch needs to land on another version (e.g. LTS)

```bash
git checkout a6lte/6.18-lts-devel
git cherry-pick <hash1> <hash2> ...
```

Conflicts on a big jump are resolved by hand. `git config rerere.enabled true`
(optional) will remember how you resolved a conflict for next time, but it won't
predict new conflicts.

### 4.6. Someone new joins the project

- They fork the repo (or work on a branch, if given access), then PR into the
  right `-devel`/`-release` branch.
- NEVER force-push a shared branch (branch protection blocks this technically).
- Consider requiring `Signed-off-by:` on commits.

### 4.7. A `-devel` branch is considered stable and becomes `-release`

**First promotion** (the `-release` branch for this line doesn't exist yet):

```bash
git checkout -b a6lte/7.2-stable-release a6lte/7.2-stable-devel
git push origin a6lte/7.2-stable-release
```

From this point on: no more rebasing, only new commits on top.

**Later updates** (the `-release` branch already exists and `-devel` has moved
further ahead, for example after another point release and new patches): do
**NOT** `merge`/`rebase` `-devel` into `-release`. Since `-devel` may have already
gone through a rebase (4.1), its history has diverged from `-release` (same
changes, different hashes). Instead, cherry-pick only the specific new, verified
commits:

```bash
git checkout a6lte/7.2-stable-release
git cherry-pick <new_commit_hash1> <new_commit_hash2> ...
git push origin a6lte/7.2-stable-release
```

### 4.8. A new point release on the same line, with `-release` already existing

This is a different case from 4.1, where the `-release` base didn't exist yet.
Here `-release` already exists (the promotion from 4.7 already happened), a new
point release comes out on the same line (e.g. `v7.2.12 → v7.2.15`), `-devel` has
already gone through that rebase (4.1), and you want `-release` to pick up the
same upstream fixes (bugfixes/security), not just your new commits. The cherry-pick
from 4.7 isn't enough here, because there the `-release` base doesn't change, only
new commits of yours land on the same old base. Here the base itself changes.

Rebasing/force-pushing `-release` is still forbidden (4.7, 5.3), so instead we
**merge the new upstream tag in with a regular `merge`**, not a rebase:

```bash
git fetch upstream --tags
git checkout a6lte/7.2-stable-release
git merge v7.2.15
# resolve any conflicts (usually in the files you patch yourself:
# .dts, defconfig), same as with any other merge
git push origin a6lte/7.2-stable-release
```

> 💡 **Why this is safe and rebase isn't:** `merge` doesn't rewrite any existing
> commit on `-release`. Every existing hash stays byte for byte the same; they
> just become ancestors of the new merge commit. Nothing becomes unreachable,
> nothing gets garbage collected, so anyone with an outdated submodule pin
> (`external/kernel` in the main project) pointing at an old commit will still be
> able to `git fetch` it, even after this update. That's the real reason (not just
> convention) `-release` never goes through rebase/force-push.

> ⚠️ **Expect conflicts.** `-release` and the new upstream tag are two diverged
> lines of history (your patches on the old base versus upstream's bugfixes going
> from that same old base to the new one), so `git merge` probably won't fast
> forward. You resolve conflicts by hand, and the merge commit records that
> resolution.

After the merge, update the submodule pin in the main project to the new hash
(now from `-release`, not `-devel`), same as after any other change to the branch
the submodule points to.

### 4.9. A version stops being developed (archiving)

**The order matters here, don't swap these steps:**

```bash
# 1. Tag it
git tag a6lte-7.2-stable-final a6lte/7.2-stable-release
git push origin a6lte-7.2-stable-final

# 2. Verify the tag is actually on the server
git ls-remote --tags origin | grep 7.2-stable-final

# 3. ONLY NOW delete the branch
git push origin --delete a6lte/7.2-stable-release
git branch -d a6lte/7.2-stable-release
```

> ⚠️ If you do this in the wrong order (delete the branch before confirming the tag
> is on the server), the commits can become unreachable and eventually get swept
> up by garbage collection. Your local `git reflog` is a safety net only on your
> own machine, not on GitHub's server.

### 4.10. Someone wants to build, or go back to, an older version

```bash
git checkout a6lte/6.6-stable-release          # if the branch still exists
git checkout a6lte-7.2-stable-final            # if the branch was deleted, use the tag
```

### 4.11. A big jump between families (stable → mainline → a different LTS)

**Never rebase here.** Always: a new branch from the right tag, then
`cherry-pick` commit by commit. You resolve conflicts by hand the first time you
port something over; that's the only point where it actually costs you anything,
and you do it on demand, not ahead of time for every possible version.

---

## 5. Things that are EASY to forget after a break

1. **A fork doesn't sync itself.** Before doing any work: `git fetch upstream --tags`.
2. **The submodule in the main project (`external/kernel`) must point to a
   commit/tag, not to a branch name**, since a branch name eventually gets
   deleted once archived.
3. **`-devel` can be rebased, `-release` NEVER can.** Check the branch name BEFORE
   running any `git push --force` or `git rebase`. Always rebase `-devel` with
   `--force-with-lease` (never a bare `--force`), and remember to update the
   submodule pin in the main project if it pointed at a commit from before the
   rebase (4.1).
4. **The reflog is a local-only safety net.** Deleting something on GitHub without
   tagging it first has no way back.
5. **Mainline is fetched on demand, never forked as a separate repo.** Always
   `git fetch mainline tag <tag> --no-tags` into the existing `origin`.
6. **LTS is NOT a separate repo.** It's just tags in the same `stable/linux.git`
   as regular stable.
7. **After every cherry-pick between versions: build and test, not just "no
   conflicts".** Git understands diff text, not C semantics; a conflict-free
   cherry-pick doesn't guarantee the code actually works.
8. **Keeping old branches/tags around doesn't bloat the repo linearly.** Git
   deduplicates objects by content hash across the whole repo, no matter how many
   branches there are. There's no need to be afraid of keeping multiple historical
   versions.
9. **The default branch on GitHub has to be switched by hand, and it should point
   at the current `-release`, not at `-devel`.** The default branch is the first
   thing someone visiting the repo without knowing this convention sees, so it
   should show the frozen, tested state (`-release`), not the "sandbox"
   (`-devel`), which might be in the middle of a rebase at any given moment.
   Remember to switch the default on every new `-release` for a newer line (4.7)
   and on every archive/delete of an old branch (4.9). Otherwise, once a branch is
   deleted, GitHub will switch the default to something random, or to `master`,
   meaning raw mainline/stable with nothing from a6lte in it.

---

## 6. What this scheme does NOT solve (so there are no illusions about it)

- It doesn't reduce the work for big version jumps, it just organizes WHEN and
  WHERE you do that work (once, on demand, instead of over and over).
- It isn't a technical lock on discipline: `-devel`/`-release` is a convention,
  not something git enforces automatically (branch protection only protects what
  you actually configure in the repo settings).
- It doesn't replace testing after porting to a new version.
