# Review

![Status: Archived](https://img.shields.io/badge/Status-Archived-lightgrey.svg)

> **Archived 2026-10-27.** [2.6.1](https://github.com/philoserf/obsidian-review/releases/tag/2.6.1) was the final release. The maintainer removed the only known installation. Maintenance and issue triage have ended.

Review picks random notes from an [Obsidian](https://obsidian.md/) vault and tracks review progress. Originally by [Alexander](https://x.com/sashakryzh).

## Before using this fork

This fork was built for one person's workflow. It tracks only whether each note has been reviewed. It has no priorities, ratings, or scheduling.

The data model and interface differ from the [original plugin](https://github.com/SashaKryzh/obsidian-vault-review). **Upgrading from 1.x discards previous review progress.** Version [2.0.0](CHANGELOG.md#200) replaced the snapshot format without a migration.

You can fork and adapt the code under the [MIT license](LICENSE).

## How It Works

Every markdown file in your vault is either **reviewed** or **not reviewed**. The plugin stores only the set of reviewed file paths — the vault itself is the source of truth for which files exist.

**Commands:**

- **Open random unreviewed file** — picks a random file you haven't reviewed yet
- **Mark file as reviewed** — adds the current file to the reviewed set
- **Mark file as reviewed and open next** — mark and immediately get the next random file
- **Mark file as unreviewed** — removes the current file from the reviewed set
- **Open review menu** — command palette-style modal with all review actions

**Status bar** shows "Reviewed" or "Not reviewed" for the active file. Click to change.

**Excluded folders** let you skip folders you don't want to review (templates, daily notes, etc.). Add them in settings from a folder picker. Requires Obsidian 1.13.0 or later.

**Reset** clears all review progress when you're ready to start over. Excluded folders are preserved.

**Statistics** in the settings panel show eligible files, reviewed count, and completion percentage.

**When changes cannot be saved** — the saved data could not be read, or was written by a newer version of the plugin — the settings panel says so at the top, and nothing is written over your existing review until the cause is cleared.
