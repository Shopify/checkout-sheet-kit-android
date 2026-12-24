# Contributing

The following is a set of guidelines for contributing to the project. Please take a moment to read
through them before submitting your first PR.

## Code of Conduct

This project and everyone participating in it are governed by
the [Code of Conduct](./CODE_OF_CONDUCT.md).
By participating, you are expected to uphold this code. Please report unacceptable
behavior to [opensource@shopify.com](mailto:opensource@shopify.com).

## Welcomed Contributions

- Reporting issues with existing features
- Bug fixes
- Performance improvements
- Documentation
- Usability Improvements

## Things we won't merge

- Additional dependencies that limit sdk use (e.g. android dependencies)
- Any changes that break existing tests
- Any changes without sufficient tests

## Proposing Features

When in doubt about whether we will be interested in including a new feature in this project, please
open an issue to propose the feature so we can confirm the feature should be in scope for the
project before it is implemented.

**NOTE**: Issues that have not been active for 30 days will be marked as stale, and subsequently closed after a further 7 days of inactivity.

## How To Contribute

1. Fork the repo and branch off of main
2. Create a feature branch in your fork
3. Make changes and add any relevant tests
4. Run formatting and lint checks (see below)
5. Verify the changes locally (e.g. via the sample app)
6. Commit your changes and push
7. Ensure all checks (e.g. tests) are passing in GitHub
8. Create a new pull request with a detailed description of what is changing and why

## Formatting

This project uses [detekt](https://detekt.dev/) for Kotlin linting and formatting. Before submitting a PR, please run the following to auto-fix formatting issues:

```bash
./gradlew detekt --auto-correct
```

To check for lint issues without auto-correcting:

```bash
./gradlew detekt
```

## Public API surface

The library's public API is tracked via a committed baseline at `lib/api/lib.api`, managed by the [binary-compatibility-validator](https://github.com/Kotlin/binary-compatibility-validator) Gradle plugin. CI runs `./gradlew :lib:apiCheck` on every PR and fails if the compiled public API diverges from the baseline.

If your change intentionally modifies public API (adds, removes, or changes any public class, method, or field):

1. Run `dev api dump` (or `./gradlew :lib:apiDump`) to regenerate the baseline.
2. Review the diff in `lib/api/lib.api` alongside your code changes.
3. Commit the updated `.api` file in the same PR.

If you did *not* intend to change public API and `apiCheck` is failing, the diff shows what your change inadvertently affected — treat it as a signal that something in your PR has consumer-visible impact.

## Published relocation

The one-time `com.shopify:checkout-sheet-kit:4.0.0` relocation points consumers to
`com.shopify:checkout-kit:4.0.0`. Its publishing configuration and temporary validation
have been removed after publication and verification; the published POM remains on Maven Central.

This follows [Gradle's relocation guidance](https://docs.gradle.org/current/userguide/publishing_maven.html#publishing_maven:relocation),
which recommends removing the configuration after publishing the relocation once.
See also the [Maven relocation guide](https://maven.apache.org/guides/mini/guide-relocation.html).

The relocation does not update pinned 3.x dependencies or perform source migrations.
Consumers must change to the new artifact ID to reliably discover future versions.
New 4.x releases belong in <https://github.com/Shopify/checkout-kit>.
This repository can still publish 3.x maintenance releases using the existing AAR publication.

## Publishing a 3.x maintenance release

The workflow accepts only stable `3.x.y` tags and selects the existing `release` AAR
publication. All other major versions, including the retired `4.0.0` relocation tag,
and prerelease tags are rejected. The workflow selects the publication explicitly rather
than using the aggregate `publish` task. The **Central Repository Deployment** environment
only admits tags matching `3.*` and requires approval from a `checkout-kit-maintainers`
member other than the person who started the run.

The workflow checks out the release tag and passes its normalized version as
`CHECKOUT_SHEET_KIT_VERSION`, keeping the Maven version and SDK build version aligned
instead of falling back to the version in `lib/build.gradle`.

1. Prepare and test the patch on a branch containing this publishing workflow and
   `scripts/release_publication.sh` (backport them if using an older maintenance branch).
2. Create a stable 3.x tag on the patch commit and publish its GitHub release.
3. Use the existing deployment approval process and review the staged AAR publication.

For manual publishing or retrying a release, run **Deploy to Maven Central** with
**Use workflow from** set to the release tag. It builds exactly that tag; runs started
from a branch are rejected by the deployment environment. Published Central versions are
immutable; only retry when the version has not already been released.

GitHub releases are immutable too: once a release is published, its tag cannot be moved
or deleted and its name cannot be reused, so fix a bad release with a new patch version.

Run routing regression tests locally with:

```bash
bash scripts/test_release_publication.sh
```

## Historical library release preparation

Open a pull request with the following changes:

1. Bump the [versionName](https://github.com/Shopify/checkout-kit-android/blob/main/lib/build.gradle#L17)
2. Add an entry to the top of the [CHANGELOG](https://github.com/shopify/checkout-sheet-kit-android/blob/main/CHANGELOG.md)

Once you have merged a pull request with these changes, you will be ready to publish a new version.

To do so, navigate to <https://github.com/Shopify/checkout-sheet-kit-android/releases> and click "Draft a new release" then complete the following steps:

1. Create a tag for the new version
2. Use the same tag as the name for the version
3. Document a full list of changes since the previous release, tagging merged pull requests where applicable, in the description box
4. Choose whether to set it as the latest release (a 3.x maintenance release need not replace the migration announcement)
5. When ready click "Publish release"

This will trigger a GitHub workflow to start the process of publishing a new version of the library to maven central. **Note** - A manual approval by a maintainer is required before release to maven central.
