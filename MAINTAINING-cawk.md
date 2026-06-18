# Maintaining cawk against upstream gawk

cawk is a thin, deliberately small fork of GNU `gawk`. The whole point of this
document is to keep it **easy to move onto a new gawk release**. The guiding
rule is: *touch as few upstream files as possible, keep every change small and
clearly marked, and treat generated files as disposable.*

cawk currently tracks **gawk 5.4.60**.

---

## 1. The change surface (what cawk actually modifies)

Keep this list short. Every entry here is a place that can conflict when you
rebase onto a new gawk, so resist adding more.

| File | Change | Conflict risk |
| --- | --- | --- |
| `field.c` | One self-contained block: `set_csv_headers()` + helpers, and `comma_parse_field()` reading the delimiter from `FS`. | Low — additions sit between clearly-marked comments. |
| `io.c` | 4 lines in `inrec()`: call `set_csv_headers()` at `FNR==1`. | Low |
| `awk.h` | 1 line: prototype for `set_csv_headers()`. | Very low |
| `main.c` | 2 usage-example lines. | Low |
| `test/csvodd.ok`, `test/badargs.ok` | Expected-output updates for the new warning / usage text. | Trivial (regenerate). |
| `configure.ac` | 3-line snippet defaulting the **installed** program name to `cawk`. | Very low |
| `configure` | Same snippet mirrored into the generated script (see §4). | Generated — regenerate, don't merge. |
| `README.md`, `MAINTAINING-cawk.md` | Fork-only docs. | None (new files). |

The functional code is intentionally concentrated in **one block of
`field.c`**. Everything else is a one-or-two-line hook. New files never
conflict, so if the feature ever grows, prefer moving it into a new
`csvheader.c` (added to `base_sources` in `Makefile.am`) over expanding the
edits to existing files.

---

## 2. Branch / remote layout

```
origin     -> your GitHub fork (the cawk repo)
upstream   -> https://https.git.savannah.gnu.org/git/gawk.git   (GNU gawk)
```

The `upstream` remote is already configured. Verify with `git remote -v`.

Keep the cawk work as a **short, rebasable series of commits on top of an
upstream tag**, not as a long-lived merge history. Today that series is:

```
<upstream tag>
  └─ Added header support for --csv flag
     └─ added FS support for --csv
        └─ Implemented better variable collision handling
           └─ cawk: install the program as `cawk'      (fork-only)
              └─ docs: README + maintaining guide        (fork-only)
```

The first three commits are the upstream-worthy feature; the rest are
fork-only. This separation is what makes both rebasing *and* upstreaming easy.

---

## 3. Moving to a new gawk version (the routine)

```sh
git fetch upstream --tags

# Start a working branch at the new release (e.g. gawk-5.5.0)
git switch -c rebase-5.5.0 cawk        # cawk = your current feature branch

# Replay the cawk commits onto the new tag
git rebase --onto gawk-5.5.0 <old-upstream-base> rebase-5.5.0
```

Then, in order:

1. **Resolve source conflicts** (only in the small files from §1). The
   feature block in `field.c` is bracketed by comments beginning
   `/* CSV header support ...` and the `comma_parse_field` delimiter logic is
   commented too — re-place them if the surrounding code moved.
2. **Regenerate, never hand-merge, the generated files** (see §4).
3. **Rebuild and test**:
   ```sh
   ./configure && make && make check        # expect: ALL TESTS PASSED
   ```
4. **Refresh the test baselines** if upstream changed `csvodd`/`badargs`
   inputs: rerun the test, inspect the `_<name>` output, and copy it over the
   `.ok` only when the diff is exactly the cawk warning/usage lines.
5. **Re-verify the rename** with a staged install (§5).
6. **Regenerate the upstream patches** (§6).
7. Update the "tracks gawk X.Y.Z" lines in this file and `README.md`.

---

## 4. Generated files: regenerate, don't merge

gawk commits its autotools output (`configure`, `Makefile.in`, `aclocal.m4`,
`configh.in`). **Never resolve a merge conflict inside these by hand.** When
they conflict during a rebase, take *upstream's* version and re-apply the cawk
intent:

* `configure` — the only generated file cawk edits. After taking upstream's
  copy, re-add the 6-line `cawk:` snippet right after the
  `program_transform_name=\`printf ... | sed "$ac_script"\`` line. The
  canonical version lives in `configure.ac`, so if you can run the *matching*
  autoconf you may instead regenerate (see caveat below).
* Everything else (`Makefile.in`, `configh.in`, …) — just `git checkout
  --theirs` and let `./configure` re-substitute.

**Autotools caveat.** This project pins `automake 1.16` / a specific
`autoconf`. If those exact versions aren't installed, a full `autoreconf`
produces a huge, divergent diff (or fails on `aclocal-1.16: not found`). That
is why cawk edits the generated `configure` directly and mirrors the change in
`configure.ac`, instead of regenerating. If you ever *do* regenerate, make sure
your autoconf/automake match gawk's (`./configure --version` of the tools used
upstream), and only commit the regenerated files separately.

If a `configure.ac` edit ever makes `make` try to re-run `aclocal`/`autoheader`
and you don't have the pinned tools, mark the generated files current:

```sh
touch aclocal.m4 configure configh.in */Makefile.in Makefile */Makefile
```

---

## 5. The `cawk` binary name

The rename is done the idiomatic autotools way, with **no change to the build
target or the test harness** (both stay on `gawk`, so `make check` is
untouched). `configure.ac` defaults `program_transform_name` to
`s,gawk,cawk,`, so:

* the build tree still produces `gawk` (tests run `./gawk`);
* `make install` installs it as **`cawk`**, with `awk -> cawk` and a
  `cawkbug` helper;
* a user can still override with `--program-prefix` / `--program-suffix` /
  `--program-transform-name`.

When invoked as `cawk`, the program reports itself as `cawk:` in messages
(it uses `argv[0]`), so no source string needs changing.

Re-verify after any rebase:

```sh
make
make install DESTDIR=/tmp/cawkstage
ls /tmp/cawkstage/usr/local/bin            # expect: cawk, awk -> cawk, cawkbug
/tmp/cawkstage/usr/local/bin/cawk --csv 'FNR>1{print $name}' <<< $'name\nAda'
```

---

## 6. Upstream patches

Ready-to-send patches live in [`patches/`](patches/), generated with:

```sh
git format-patch <upstream-base>..<last-feature-commit> \
    -o patches/ --cover-letter -v1 --subject-prefix="PATCH gawk"
```

Only the three **feature** commits are included — not the fork-only rename or
docs. Regenerate them after a rebase so line numbers stay correct, and verify
they still apply onto a pristine tree:

```sh
git worktree add /tmp/u <upstream-tag>
cd /tmp/u && git am /path/to/cawk/patches/v1-000[123]*.patch
```

A complete upstream submission would additionally want a `doc/gawk.texi`
section, a `NEWS` entry, and a dedicated test under `test/`. The cover letter
notes this.

---

## 7. Quick checklist

- [ ] `git fetch upstream --tags`
- [ ] `git rebase --onto <new-tag> <old-base> <branch>`
- [ ] resolve conflicts only in `field.c`, `io.c`, `awk.h`, `main.c`
- [ ] regenerate (don't merge) `configure` & friends; re-add the `cawk:` snippet
- [ ] `./configure && make && make check` → ALL TESTS PASSED
- [ ] staged install shows a working `cawk`
- [ ] refresh `patches/` and confirm they `git am` onto the new tag
- [ ] bump the version references in this file and `README.md`
