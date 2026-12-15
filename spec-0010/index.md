---
title: "SPEC 10 — Release Notes"
number: 10
date: 2024-06-03
author:
  - "Inessa Pawson <inessapawson@gmail.com>"
  - "P. L. Lim <lim@stsci.edu>"
  - "Brigitta Sipőcz <brigitta.sipocz@gmail.com>"
  - "Stéfan van der Walt <stefanv@berkeley.edu>"
  - "Lars Grüter <lagru@mailbox.org>"
  - "Lucas Colley <lucas.colley8@gmail.com>"
is-draft: true
endorsed-by:
---

## Description

Release notes help users understand what a new version of a library means for them
by describing new features, changes that may affect their code, bug fixes, etc.
By itself, a list of merged pull requests or commits does not always provide sufficient
information.

This SPEC recommends that projects in the scientific Python ecosystem:

- Publish user-facing release notes for every public stable release,
  including bug-fix releases.
- Make deprecations, removals, and other compatibility changes easy to find,
  and include migration guidance, or a link to it, where applicable.
- Maintain a documented process for collecting release notes.

Projects are encouraged to collect notes throughout the development cycle to
reduce the work required at release time.
This SPEC describes what release notes should provide. It does not prescribe a
filename, format, tool, or development workflow.
For guidance on securing releases, see [SPEC 8 — Securing the Release Process](../spec-0008/).

### Core Project Endorsement

Endorsing this SPEC means that a Core Project supports its recommendations as good practice
for the ecosystem. Endorsement does not imply full adoption of the recommendations.

### Ecosystem Adoption

Adopting this SPEC means that a project:

- Publishes user-facing release notes for every public stable release in a
  persistent, publicly accessible location, and links to them from release announcements.
- Documents deprecations, removals, and other breaking or actionable compatibility
  changes in one or more clearly identifiable, linkable sections, with migration
  guidance, or a link to it, where available.
- Documents in its contributor or developer guide how release notes are collected.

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

To indicate adoption of multiple SPECs with one badge, see [here](../purpose-and-process/#badges).

## Implementation

### Terminology

_Release notes_ are an account of the notable changes in a release, written
primarily for users of the library. Some projects call these a _changelog_,
_what's new_, or _history_, while others use "changelog" for a mechanically
generated list of commits. This SPEC uses "release notes" throughout to avoid
that ambiguity.

A list generated from commits or pull request titles can serve as release notes
when its entries are written with users in mind. Otherwise, it complements
release notes but does not replace them.

### Content

Release notes should describe changes users are likely to notice or need to act on:
new features, significant performance changes, bug fixes, security fixes,
deprecations, removals, substantial documentation improvements such as new tutorials
or user guides, changes to behavior, dependencies, build requirements,
or supported platforms and Python versions. For scientific libraries, this also
includes changes to numerical results (including results obtained with a fixed
random seed), application binary interfaces (ABIs), and data formats. Identify
security fixes by their advisory identifier, such as a CVE or GitHub Security
Advisory (GHSA) ID, where one exists.

Release notes may provide a comprehensive account of changes or focus on those
most relevant to users. Projects should balance the level of detail against the
effort required to prepare them. Internal refactoring, routine maintenance, and
fixes to unreleased functionality usually do not require separate notes unless
they have user-facing consequences.

Readers should be able to find the changes that affect them quickly, especially
those that require action. Grouping related changes into consistently named
sections is one way to achieve this. For example, NumPy's release notes have
sections for deprecations, expired deprecations, and compatibility changes.
Deprecations are actionable even though existing code keeps working, because new
warnings can fail test suites that treat warnings as errors.

Each note should let users determine whether a change affects them and what to do
about it. State the affected API or behavior, and explain how users can adapt or
link to guidance that does. Deprecations should be mentioned in the release notes,
but migration guidance and removal timelines may be documented elsewhere. Where an
established deprecation policy applies, projects can refer users to that policy
rather than repeat it for each change. Link to relevant issues, pull requests,
or documentation where useful.

Compare a pull request title from NumPy with its user-facing release note:

**Pull request title:**

> API: deprecate size-2 inputs for `np.cross` [Array API]

**Release note (from NumPy 2.0):**

> Arrays of 2-dimensional vectors for `np.cross` have been deprecated. Use arrays of 3-dimensional vectors instead.

See [NumPy PR #24818](https://github.com/numpy/numpy/pull/24818) and the
[NumPy 2.0 release notes](https://numpy.org/doc/2.0/release/2.0.0-notes.html#deprecations).

The release note explains the affected input and provides a migration path.
A pull request title that conveys the same information could also serve as a
release note.

### Workflow

Projects should choose a collection process that fits their development workflow
and minimizes additional work for contributors and maintainers, particularly
for those unfamiliar with the project's conventions. Preparing release notes
should not delay a release. Writing and reviewing notes alongside the changes
they describe distributes the effort throughout development and enables automation
at release time. Notes may also be collected through another documented process.

Projects in the scientific Python ecosystem use several approaches:

- Keeping individual release note fragments under version control can reduce
  merge conflicts compared to editing a shared release notes file.
  [NumPy](https://numpy.org/doc/stable/dev/releasing.html) and
  [Astropy](https://docs.astropy.org/en/latest/development/maintainers/maintainer_workflow.html)
  use [towncrier](https://towncrier.readthedocs.io/) to assemble these fragments.
- Collecting entries from pull requests avoids adding separate files.
  [scikit-image](https://scikit-image.org/docs/stable/development/contribute.html)
  uses [changelist](https://github.com/scientific-python/changelist) to generate
  notes from pull requests, including more detailed entries in their descriptions.
  [Release Drafter](https://github.com/release-drafter/release-drafter) is another
  tool for assembling release notes from pull requests.
- Maintaining entries in a shared document or wiki is another option, as in
  [SciPy's release process](https://docs.scipy.org/doc/scipy/dev/core-dev/index.html#release-notes).
- Writing a short release summary by hand is also a viable approach.

When choosing a workflow, consider contributor effort, maintenance overhead,
and reliance on external services, including the portability of release note entries.
Provide contributors with clear guidance on when an entry is needed and how to
write one. Pull request templates, labels, or CI checks can support this process.

Automation, including AI-assisted drafting, can reduce the work involved in
preparing release notes. A contributor familiar with the change should check any
AI-generated text, ideally when the change is merged.

### Credit

Projects are encouraged to recognize everyone who contributed to a release,
reflecting the diversity of contributions that sustain open source projects.
Automated contributor lists can be useful but should be reviewed for accuracy
and completeness. Projects may acknowledge contributors per change, per release, or both.
Automated tools differ in whom they count as a contributor. For example,
[github-activity](https://github-activity.readthedocs.io/en/latest/use/#how-does-this-tool-define-contributions-in-the-reports)
includes people who review and comment on pull requests. The [All Contributors](https://allcontributors.org/) bot
lets projects record contributions that are not captured by version control.
Acknowledging first-time contributors helps welcome them to the project. Marking their names in the contributor list is one way to do so.

Bots and automated tools, including AI assistants, should be
excluded from human contributor lists. Acknowledging the use of such tools
separately is a project decision.

### Publishing

Release notes should be publicly accessible at a stable location, with stable
links to individual releases and access to the notes for earlier releases.

Readers should be able to find the notes for any release and tell which release
they describe. Make release notes available when the corresponding release is
published, and make sure the version and release date are evident, along with the
type of release (for example, a release candidate, a feature release, or a
bug-fix release) if the version number does not make it clear. Where releases
share a page or an index, present newer releases first.
Link to the canonical notes from release announcements and, where applicable,
from the project's PyPI metadata.

Projects may choose to include links to API docs and similar resources from release
notes; it is worth noting the risk of those breaking over time.

The purpose of release notes is to describe the changes in a release correctly.
While it is unusual to edit published notes, errors or omissions may warrant
doing so.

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
  of release documentation written for users.
