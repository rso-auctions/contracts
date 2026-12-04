# contracts

[![CI](https://github.com/rso-auctions/contracts/actions/workflows/ci.yml/badge.svg)](https://github.com/rso-auctions/contracts/actions/workflows/ci.yml)

Shared API contracts of the [RSO Auctions](https://github.com/rso-auctions) services, published as a Maven artifact
`si.fri.rso.auctions:contracts` to GitHub Packages.

| Contract | File | Server → client |
| --- | --- | --- |
| `rso.auctions.catalog.v1.CatalogService` (gRPC) | [`catalog_service.proto`](src/main/proto/rso/auctions/catalog/v1/catalog_service.proto) | catalog-service → auction-service |

NATS event schemas will follow here as well.

The jar contains only the `.proto` files, never generated classes: every service generates its own stubs with the
protobuf and gRPC versions of its Quarkus platform. The build still compiles every `.proto` with `protoc`
(into test classes), so a broken contract fails CI.

## gRPC conventions

- **Tenant:** every call carries the tenant id in the `x-tenant-id` metadata header, the same value as the
  `X-Tenant-Id` HTTP header. A missing or unknown tenant fails with `INVALID_ARGUMENT`.
- **Ids** are UUID strings; **enums** start with an `*_UNSPECIFIED = 0` value (the proto3 default).
- **Packages** carry a major version (`...catalog.v1`). Compatible changes stay in `v1`: new fields with new numbers,
  new enum values, new RPCs. Field numbers and names are never reused or renumbered; a removed field is marked
  `reserved`. An incompatible change goes into a new package (`v2`), served next to `v1` until every client has moved.

## Releasing

The version in `pom.xml` is the release. To publish:

1. set `<version>` in `pom.xml` (e.g. `0.2.0`) and commit;
2. tag that commit and push the tag:

   ```shell
   git tag v0.2.0
   git push origin v0.2.0
   ```

CI ([`ci.yml`](.github/workflows/ci.yml)) builds, checks that the tag matches the version and deploys to
`https://maven.pkg.github.com/rso-auctions/contracts` with the workflow's `GITHUB_TOKEN`. A version cannot be
published twice, so every change needs a new version (semantic versioning: minor for compatible changes).

## Using the contracts in a service

GitHub Packages requires a token even for reading public Maven packages. In GitHub Actions the plan is the
workflow's `GITHUB_TOKEN` (the job needs `packages: read`). GitHub documents it only for packages of the workflow's
own repository and for public packages of other repositories it is not documented, so it is confirmed by the first
consumer's CI run; the fallback is an organization secret with a classic personal access token that has only
`read:packages`. Locally use the token of the GitHub CLI, whose login needs the `read:packages` scope once:

```shell
gh auth refresh -h github.com -s read:packages
export GITHUB_TOKEN=$(gh auth token)
```

In the service:

- `pom.xml`: the dependency and the repository

  ```xml
  <dependency>
      <groupId>si.fri.rso.auctions</groupId>
      <artifactId>contracts</artifactId>
      <version>0.1.0</version>
  </dependency>

  <repositories>
      <repository>
          <id>github-rso-auctions</id>
          <url>https://maven.pkg.github.com/rso-auctions/contracts</url>
          <snapshots><enabled>false</enabled></snapshots>
      </repository>
  </repositories>
  ```

- `.mvn/settings.xml` and `.mvn/maven.config` as in this repository: the token as the password of server
  `github-rso-auctions`;
- a remote repository filter, so Maven asks GitHub Packages only for `si.fri.rso.auctions` and every other
  dependency only from Maven Central: the file `.mvn/rrf/groupId-github-rso-auctions.txt` with the line
  `si.fri.rso.auctions`, and in `.mvn/maven.config` (the filter looks in the local repository unless told
  otherwise):

  ```
  -Daether.remoteRepositoryFilter.groupId=true
  -Daether.remoteRepositoryFilter.groupId.basedir=${session.rootDirectory}/.mvn/rrf/
  ```

- `application.properties`: generate the gRPC stubs from the `.proto` files in the dependency

  ```properties
  quarkus.generate-code.grpc.scan-for-proto=si.fri.rso.auctions:contracts
  ```

## Build

Requirements: JDK 25.

```shell
./mvnw verify
```

`.mvn/maven.config` makes Maven use [`.mvn/settings.xml`](.mvn/settings.xml) instead of `~/.m2/settings.xml`, so
repositories configured there for other work play no part in this build.

## Branching strategy

- `main`: released contracts; every release is a tag on `main`.
- `dev`: day-to-day development; merged into `main` before a release.
