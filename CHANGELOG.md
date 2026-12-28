# Changelog

## Unreleased

- Updated the Marketplace extension icon (`images/icon.png`).

## 0.3.9

- The regular release of pre-release [0.3.8](CHANGELOG.md#038), with the same code. New on the regular channel: the
  Patch Reviews title shows the loaded version and where View Patch runs; **Show View Patch Output**;
  **Show Hunks Only for Review** and **Show Complete Files for Review**, which keep reviewed marks while the patch
  is unchanged; screen-reader labels in words; and walkthrough notes on local and remote windows and review modes.

## 0.3.8

Pre-release.

- The Patch Reviews title now shows the loaded extension version and where it runs, such as
  `v0.3.8 · remote Linux`, alongside any path filter.
  **Show Environment** says the same in a sentence without copying diagnostics.
- **Show View Patch Output** opens the correct log channel from the Command Palette or the view's **...** menu.
- **Show Hunks Only for Review** and **Show Complete Files for Review** use the selected review's original patch.
  They reuse its review and retain its repository/base choice while it stays open.
  Each review's menu offers only the switch that applies, and none in VS Code for the Web.
  Files listed in both views keep their reviewed marks while the patch is unchanged.
  A failed switch leaves the existing review available.
- Screen-reader labels give each file's change in words, such as "modified" or "renamed from", and say "reviewed",
  "not reviewed", and "partial context"; review labels include counts.
- The existing first-use walkthrough explains local versus remote windows, review modes, checkmarks, and which
  saved sources can be reopened after a reload.

## 0.3.7

- The regular release of pre-release [0.3.6](CHANGELOG.md#036), with the same code. New on the regular channel:
  **Report a Problem...**, folder paths hidden in **Copy Diagnostics**, and opening a single patch dropped on the
  Patch Reviews view. Before release, 0.3.6 passed the manual remote and web checks recorded in the
  [release runbook](RELEASE_RUNBOOK.md).

## 0.3.6

Pre-release.

- New **Report a Problem...** command, in the Patch Reviews view's menu and on View Patch error messages. It shows
  the diagnostics in a read-only preview, with the home folder as `~` and workspace folders as `<workspace>`, and
  only after you confirm copies them and opens the GitHub issue form. Nothing is sent, and no report content is
  put in the form's address.
- **Copy Diagnostics** now hides the home and workspace folder paths in the same way.
- Dropping a single patch file on the Patch Reviews view now opens that patch, instead of the patch in the active
  editor or a file dialog.
- GitHub releases now carry that version's changelog section, the Marketplace link, and the package's Secure Hash Algorithm (SHA-256) checksum instead of a pointer to this file.

## 0.3.5

- The first regular release since 0.3.0. It carries the 0.3.1 to 0.3.4 pre-releases below; its code is unchanged
  from 0.3.4. Before release it passed manual checks in a real remote window and on public vscode.dev, recorded in
  the [release runbook](RELEASE_RUNBOOK.md).

## 0.3.4

- In VS Code for the Web, opening a patch now goes straight to a hunk-only review and says once why, instead of
  showing an error about a missing repository with choices that cannot work in a browser. **Review a Commit**
  declines there with the same reason.
- **Copy Diagnostics** in VS Code for the Web now says Git cannot run there, instead of a misleading message about
  home-folder repository settings.

## 0.3.3

- Hunk-only views now read the path prefixes Git writes with its `diff.mnemonicPrefix` setting (`i/`, `w/`,
  `c/`, `o/`, and `--no-index`'s `1/` and `2/`), so those patches show `file` instead of `i/file` → `w/file`,
  and merge-conflict diffs no longer show each parent as a rename. A change with no hunks, such as a mode change,
  to a name containing spaces no longer splits that name at its first space.

## 0.3.2

- Releases now publish the exact package that continuous integration built and checked, instead of
  rebuilding it at publish time. The publish job confirms the package's pre-release or regular channel
  before uploading, and both jobs record its SHA-256 digest so the two can be compared.
- Optional Open VSX publishing runs in its own job, which can be re-run alone. It can sign in with Trusted
  Publishing instead of a stored token; a stored token now reaches only the step that publishes.
- Copy Diagnostics works in VS Code for the Web. It failed there because it read Node.js process details that
  the browser does not have; it now reports the platform as a browser.
- The lockfile's own version now matches the package again; it had been left at 0.3.0.

## 0.3.1

- Review a Commit...: review any revision straight from history, no patch file needed - per-parent
  sections for merges, empty-tree base for a root commit, reviewed checkmarks keyed to the commit.
- Open Patch from Clipboard: copied patch text opens directly, without pasting into an editor first.
- Next/Previous Unreviewed File commands walk the remaining checklist, and the optional
  `viewPatch.markReviewedOnOpen` setting checks files off as their diffs are opened.
- Copy Diff for This File: a file entry's change as a valid, applyable unified diff on the clipboard.
- The Markdown review summary adds per-file line counts (+added/-deleted) in complete reviews.
- Hunk-parser rejections now explain the two usual causes inline: a context line that lost its
  leading space, and `@@` header counts smaller than the hunk body.
- A Get Started walkthrough, a sample link in the empty Patch Reviews view, and a README
  troubleshooting section cover the first-contact paths.
- A real headless web session now runs in continuous integration against the browser bundle.
- Dependabot no longer proposes `@types/vscode` bumps (the types floor must equal the oldest
  supported editor; packaging rejects anything newer) or `@types/node` majors.

## 0.3.0

- Explain already-applied patches: when a patch reverse-applies cleanly at `HEAD`, say so instead of
  "does not apply", and still offer the hunk-only view.
- Compare two patch versions: apply both to the same base and review the result difference as its own
  read-only Changes view. Identical results are reported instead of opening an empty review.
- Review merge commits: a combined diff whose commit exists in a known repository opens as real per-parent
  changes from history; without the repository, explicit per-parent hunk views are shown.
- Decode `quoted-printable` and `base64` mail bodies; unsupported encodings and multipart mail are rejected
  with a named reason instead of a confusing Git failure.
- Remember reviews across window reloads: reopening an unchanged patch restores its reviewed checkmarks,
  the previously chosen repository and base are retried first, and **Reopen Recent Patch...** lists past
  reviews, including series.
- Offer the refresh prompt when a source patch is regenerated outside the editor, not only on save.
- Add **Copy Review Summary as Markdown**, **Mark All Reviewed**, **Clear Reviewed Checkmarks**, an
  unreviewed-count badge on Patch Reviews, and drag-and-drop of patch files onto the view.
- Add **Open Sample Patch** and **Copy Diagnostics** to make pre-release bug reports reproducible.
- Ship a web build: hunk-only reviews work in VS Code for the Web and virtual workspaces; Git-backed
  commands explain themselves instead of failing. New and not yet exercised in a real vscode.dev session.
- Pin the empty-window contract with integration tests: complete-file reviews find the repository through
  the patch file's own folder, and hunk-only reviews run, with no workspace folder or configured
  repositories. Document that an open workspace folder is optional.
- Repository hygiene: a structured bug-report form, CodeQL analysis, Dependabot updates, and a unit-test
  coverage report in continuous integration.

## 0.2.0

- Add opt-in **Open With** and explicit repository-free, partial-context hunk views.
- Review mailbox series and separate numbered patch files as cumulative changes and individual patches.
- Add the **Patch Reviews** summary, path filter, and per-file reviewed checklist.
- Reuse existing reviews, offer refresh on save, and preserve checkmarks only for unchanged changes.
- Keep open reviews intact beyond twenty views and release content after the last owned tab closes.
- Show binary fingerprints, marked text encodings, and persistent rename/mode/submodule metadata.
- Cancel and time-bound Git operations, enforce input/output/content budgets, and prevent lazy object fetching.
- Keep Git's own diagnostics for Windows closed-pipe errors without hiding genuine input failures.
- Strengthen scratch-object isolation and test source repository bytes, modes, and timestamps for invariance.
- Gate publishing on all supported-platform checks, including the oldest supported editor and real Restricted Mode.
- Require a clean dependency audit before packaging and publishing verification can pass.

## 0.1.0

First release.

- Open a `.patch` or `.diff` file, or unsaved patch text, as one Changes view of the complete files.
- Find the repository and base from the commit named in a `git format-patch` or `git show` file, or by trying `HEAD`
  in each repository.
- Choose the repository and base yourself.
- Leave the repository untouched: both sides are read from a temporary index and served from memory.
