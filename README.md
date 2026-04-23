# dozerdb-plugin

## About

DozerDB enhances Neo4j Community Edition with additional capabilities. This project builds the **shaded** plugin JAR that is installed into the Neo4j `lib` directory and takes over the server bootstrap (see [dozerdb.org](https://dozerdb.org) for product details).

## What this build produces

`maven-shade-plugin` bundles these artifacts into a single **uber JAR** named `dozerdb-plugin-${project.version}.jar`:

- `org.dozerdb:dozerdb-core` (version from `dozerdb-core.version` in `pom.xml`)
- `org.dozerdb.client:dozerdb-browser` (version from `dozerdb-browser.version` in `pom.xml`)

The output is written to `target/dozerdb-plugin-<version>.jar`. Copy that JAR into the Neo4j (DozerDB) distribution’s `lib/` directory (or bake it into a distribution tarball; Docker images in [docker-dozerdb-publish](https://github.com/sergeiboikov/docker-dozerdb-publish) consume such a `*-unix.tar.gz` rather than the JAR alone).

## Versioning

- **Plugin version** (`<version>` in this `pom.xml`) is the release line of this artifact (e.g. `2026.04.1`). It does **not** have to match `dozerdb-core`: bumps often happen when `dozerdb-browser` (or policy) changes.
- **Dependency versions** are properties in `pom.xml`: `dozerdb-core.version` and `dozerdb-browser.version`. Align them with the `dozerdb-core` and `dozerdb-browser` builds you intend to ship.
- Historically, some releases used a Neo4j-line scheme such as `5.26.22.0` / `5.26.22.1`; the current POM may use a calendar-style line instead—always take `pom.xml` as the source of truth.

## Java requirements

- **Build (this module):** `pom.xml` sets `maven.compiler.release` **17**. Use **JDK 17+** to run Maven so this project compiles.
- **Run (Neo4j / DozerDB server):** `dozerdb-core` is built for **Java 21** bytecode. The shaded JAR therefore requires a **Java 21+** JRE to load those classes, even if the plugin sources compile to 17.

## Development

A convenient way to install multiple JDKs is [SDKMAN](https://sdkman.io/).

This repo includes the **Maven Wrapper** (`mvnw`); on Windows, run it from Git Bash or WSL, or use a system Maven compatible with the project.

## Building

```bash
./mvnw clean verify
```

The shaded artifact is created at the `package` phase (`verify` includes it). After a successful build:

```
target/dozerdb-plugin-<version>.jar
```

Install that file as above. To skip optional checks, adjust flags only if you know your local setup requires it (for example, Spotless is not part of this minimal `pom.xml`).

## Repository

- Source: [github.com/sergeiboikov/dozerdb-plugin](https://github.com/sergeiboikov/dozerdb-plugin)
- Issues: [github.com/sergeiboikov/dozerdb-plugin/issues](https://github.com/sergeiboikov/dozerdb-plugin/issues)
