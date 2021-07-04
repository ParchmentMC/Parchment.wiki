The exports of the Parchment mapping repository are available as Maven artifacts on the official ParchmentMC maven (at `https://maven.parchmentmc.org/`). The maven coordinates are `org.parchmentmc.data:parchment-<MC_VERSION>:<VERSION>`, where `<MC_VERSION>` is the Minecraft version for the export and `<VERSION>` is the artifact version, as defined below.

## Release Types

Exports are versioned into three categories: releases, nightlies, and the bleeding edge.

> Please prefer using release exports, as these are guaranteed to never disappear. If you wish to use nightly or bleeding edge exports, please see the current retention policy below.

- **Releases exports** are periodically published, and should be the export used by most projects. A release is published periodically, when the ParchmentMC team feels that a release is ready (such as there being no outstanding errors). 
  - _Maven coordinates:_ `org.parchment.data:parchment-<MC_VERSION>:<YYYY>.<MM>.<DD>` _(example: `org.parchment.data:parchment-1.17:2021.01.01`)_
- **Nightly exports** are published each day at 12PM UTC, when there are changes to the mapping data since the last nightly export. This should be only be used by users who wish to try out the mapping set immediately while waiting for a release.
  - _Maven coordinates:_ `org.parchment.data:parchment-<MC_VERSION>:<YYYY>.<MM>.<DD>-nightly-SNAPSHOT` _(example: `org.parchment.data:parchment-1.17:2021.01.01-nightly-SNAPSHOT`)_
- The **bleeding edge export** is published each time a commit is pushed to a version's branch. Usage of this export should be avoided by most users.
  - _Maven coordinates:_ `org.parchment.data:parchment-<MC_VERSION>:BLEEDING-SNAPSHOT` _(example: `org.parchment.data:parchment-1.17:BLEEDING-SNAPSHOT`)_

For the official ParchmentMC maven, we have the following artifact retention policies: Release exports are retained indefinitely. Only 180 nightly exports are retained at any given time. Only 31 bleeding exports are retained at any given time. Mirroring repositories may retain nightly or bleeding edge exports under different policies, but release exports are guaranteed to be retained indefinitely.

### Building Instructions

To create an export, use the `publishExport` Gradle task. A release type may be specified through the `releaseType` project property. The release type will be used in formatting the artifact version: `<YYYY>.<MM>.<DD>-<releaseType>-SNAPSHOT`. By default, if the release type is not specified, it defaults to `local`.

As a special case, a release type of `release` will format the version akin to a release export: `<YYYY>.<MM>.<DD>`. Users should not publish artifacts with the `release` release type, to avoid conflicts with actual release versions published by ParchmentMC.
