---
title: "SPEC 10 — Release Notes"
number: 10
date: 2024-06-03
author:
  - "Inessa Pawson <inessapawson@gmail.com>"
  - "P. L. Lim <2090236+pllim@users.noreply.github.com>"
  - "Stéfan van der Walt <stefanv@berkeley.edu>"
  - "Brigitta Sipőcz <brigitta.sipocz@gmail.com>"
  - "Lars Grüter <lagru@mailbox.org>"
is-draft: true
endorsed-by:
---

## Description

Release notes help users understand what a new version of a library means for them:
what they can now do, what they need to change, and what has been fixed.
A list of merged pull requests or commits may not provide the context users need to
understand how changes affect them.

This SPEC recommends that projects in the scientific Python ecosystem:

- Publish human-curated, user-facing release notes for every public stable release,
  including bug-fix releases.
- Make deprecations, removals, and other compatibility changes easy to find,
  and provide migration guidance where applicable.
- Maintain a documented process for collecting and reviewing release notes.

Projects are encouraged to collect notes throughout the development cycle to
reduce the work required at release time.
This SPEC does not prescribe a filename, format, tool, or development workflow.
For guidance on securing releases, see [SPEC 8 — Securing the Release Process](../spec-0008/).

### Core Project Endorsement

Endorsing this SPEC means that a Core Project supports its recommendations as good practice
for the ecosystem. Endorsement does not imply full adoption of the recommendations.

### Ecosystem Adoption

Adopting this SPEC means that a project:

- Publishes human-curated release notes for every public stable release in a
  persistent, publicly accessible location, and links to them from release announcements.
- Documents deprecations, removals, and other breaking or actionable compatibility
  changes in one or more clearly identifiable, linkable sections, with migration
  guidance where available.
- Documents in its contributor or developer guide how release notes are collected
  and reviewed before publication.

Pre-releases may link to the corresponding draft release notes, with any changes
since an earlier pre-release identified where useful. Nightly builds and other
automated development snapshots are outside the scope of this SPEC.
Releases containing only packaging or metadata changes may have a short note
explaining those changes.

Adoption applies to releases made after a project adopts this SPEC. Earlier
releases do not need to be documented retroactively.

#### Badges

Projects can highlight their adoption of this SPEC by including a SPEC badge.

{{< spec_badge number="10" title="Release Notes" >}}

To indicate adoption of multiple SPECs with one badge, see [this](../purpose-and-process/#badges).

## Implementation

### Terminology

_Release notes_ are a human-curated account of the notable changes in a release,
written primarily for users of the library. Projects may also call these a
_changelog_, _what's new_, or _history_.

A mechanically generated list of commits or pull requests can complement release
notes but does not replace them unless it is curated to meet the same user-facing purpose.

### Content

Release notes should describe changes users are likely to notice or need to act on:
new features, significant performance changes, bug fixes, security fixes,
deprecations, removals, substantial documentation improvements, such as new tutorials
or user guides, changes to behavior, dependencies, build requirements,
or supported platforms and Python versions. For scientific libraries, this also
includes changes to numerical results (including results obtained with a fixed
random seed), application binary interfaces (ABIs), and data formats. Identify
security fixes by their advisory identifier, such as a CVE or GitHub Security
Advisory (GHSA) ID, where one exists.

Internal refactoring, routine maintenance, and fixes to unreleased functionality
usually do not require separate notes unless they have user-facing consequences.

Group related changes into consistently named sections and give actionable
compatibility changes a prominent, linkable location. For example, NumPy's release
notes use sections such as Deprecations, Expired deprecations, Compatibility notes,
New Features, and Improvements, and changelist's default configuration includes
sections such as Highlights, New Features, API Changes, Enhancements, Performance,
and Bug Fixes. Projects with many compatibility changes may divide them further,
for example, into Removed, Deprecated, and Changed. Deprecations are actionable even
though existing code keeps working, because new warnings can fail test suites that treat
warnings as errors. Within each section, list the changes that matter most to users first,
rather than ordering by merge date.

State the affected API or behavior and explain how users can adapt. For deprecations,
identify the replacement or migration path where available and the anticipated
removal timeline if known. Link to relevant issues, pull requests, or documentation
where useful.

Compare a pull request title from NumPy with its user-facing release note:

**Pull request title:**

> DEP: Proposal to deprecate the `msort` convenience function

**Release note (from NumPy 1.24):**

> The `numpy.msort` function is deprecated. Use `np.sort(a, axis=0)` instead.

See [NumPy PR #22456](https://github.com/numpy/numpy/pull/22456) and the
[NumPy 1.24 release notes](https://numpy.org/doc/1.24/release/1.24.0-notes.html#deprecate-msort).

### Workflow

Projects should choose a collection process that fits their development workflow
and minimizes additional work for contributors and maintainers, particularly
for those unfamiliar with the project's conventions. Writing a note when the
change is made and reviewing it alongside the contribution is encouraged, but
notes may also be collected through another documented process.

Individual release note fragments keep entries under version control and can
reduce merge conflicts compared with editing a shared release notes file.
Collecting notes from pull request titles or descriptions avoids adding separate
files and allows entries to be edited independently of the code. Shared documents
and wikis are also viable approaches. When choosing a workflow, consider contributor
effort, maintenance overhead, and reliance on external services, including how
release note entries can be preserved if the project changes hosting platforms.

Tools such as [towncrier](https://towncrier.readthedocs.io/),
[changelist](https://github.com/scientific-python/changelist), and
[Release Drafter](https://github.com/release-drafter/release-drafter) support different
approaches to collecting and assembling release notes. Pull request templates,
labels, review checklists, or CI checks can help projects track changes that need
a note and record deliberate exceptions. Provide contributors with clear guidance
on when an entry is needed and how to write one.

Automation, including AI-assisted drafting, can reduce the work involved in
preparing release notes. The published content should be reviewed by contributors
familiar with the changes and their implications for users. Unreviewed generated
summaries are not a substitute for human curation.

### Credit

Projects are encouraged to recognize everyone who contributed to a release,
reflecting the diversity of contributions that sustain open source projects.
Automated contributor lists can be useful but should be reviewed for accuracy
and completeness. Bots and automated tools, including AI assistants, should be
excluded from human contributor lists. Acknowledging the use of such tools
separately is a project decision.

### Publishing

Prefer publishing release notes as part of the project's documentation, where they
can be searched, linked to, and maintained alongside historical releases. A release
page on a hosting platform can also serve as the canonical location, provided the
notes remain publicly accessible and have stable links.

Make release notes available when the corresponding release is published.
Identify the version and release date, and clarify the release type if it is not
apparent from the version number. Where releases share a page or an index, present
newer releases first. Give each release a stable link target.
Link to the canonical notes from release announcements and, where applicable,
from the project's PyPI metadata.

Links from release notes to the API reference help readers but may become unresolved
when an API is renamed or removed. In Sphinx's nitpicky mode, unresolved
cross-references generate warnings, which fail documentation builds that treat
warnings as errors. When a reference can no longer be resolved, consider linking to
historical documentation or retaining the API name without a link. Sphinx supports
the latter by prefixing the cross-reference target with `!`.

Published notes may be corrected to improve accuracy or clarity, while preserving
the record of what was released. Date significant corrections.
If release notes are included in an immutable artifact, publish corrections in
maintained documentation instead of replacing the artifact, and link to them
from the release announcement where possible.

## Notes

- [Keep a Changelog](https://keepachangelog.com/) describes related conventions.
  This SPEC does not require its format or filename.
- [Scientific Python Tools & Services](https://tools.scientific-python.org)
  lists tools for release notes, including
  [changelist](https://github.com/scientific-python/changelist), which assembles
  them from pull requests, and 2 GitHub Actions that help enforce release note
  requirements in pull requests:
  [action-towncrier-changelog](https://github.com/scientific-python/action-towncrier-changelog)
  for towncrier fragment files and
  [action-check-changelogfile](https://github.com/scientific-python/action-check-changelogfile)
  for a single reStructuredText changelog file with a section for each version.
- [SciPy release notes](https://docs.scipy.org/doc/scipy/release.html) and the
  [NumPy release notes](https://numpy.org/doc/stable/release.html) are examples
  of curated release documentation.
