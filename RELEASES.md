# Releases and versioning

Maziwa Intelligence is an early-stage research initiative. A GitHub release should represent a reviewed and identifiable website or research-methodology milestone, not imply that a commercial monitoring service is operational.

## Current release status

No formal release has been published yet. The project is still in research and development.

## When to publish a release

Create a release only after:

- The intended changes have been reviewed on a non-production branch.
- Internal links and page navigation have been checked.
- HTML, CSS, mobile layout and keyboard navigation have been reviewed.
- Sample material is clearly labelled as fictional or illustrative.
- The README and sitemap reflect the published pages.
- The release notes accurately describe what is implemented and what remains experimental.

## Version format

Use semantic versioning where it is useful:

- `0.x.y` — early research and website iterations; interfaces and content may change.
- `1.0.0` — a stable, documented milestone with reviewed scope.
- Increment the patch number for small corrections, the minor number for compatible additions, and the major number for changes that materially alter the documented interface or project scope.

Do not use a release number to imply accuracy, legal verification, source coverage or service availability.

## Release notes

Each release should include:

1. Summary of the changes.
2. Pages or features added or changed.
3. Accessibility, SEO and responsive checks performed.
4. Known limitations.
5. Confirmation that demonstration data is fictional where applicable.
6. The exact commit included in the release.

The `main` branch remains the published website source. Review changes on a working branch before merging and publishing.
