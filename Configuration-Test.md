# Configuration Test

<div class="meta"><span class="pill">Iteration 0</span><span class="pill">GitHub Actions</span><span class="pill">Maven multi-module</span></div>

> Source: `Development Workflow and Configuration Plan.pdf` §5. The goal is to prove **end to end** that the team can create a branch, open a PR, pass CI, get a review, merge, and that the multi-module Maven build works on all six machines — using generic module names that are later replaced by the real ones.

## Structure of the test

- Parent project `sescam-parent` with `packaging: pom`.
- `module-a` exposes an interface `Greeter` in an `api` package.
- `module-b` depends on `module-a` and uses **only the interface**.

## Parent POM

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>es.uclm.sescam</groupId>
  <artifactId>sescam-parent</artifactId>
  <version>0.1.0-SNAPSHOT</version>
  <packaging>pom</packaging>

  <modules>
    <module>module-a</module>
    <module>module-b</module>
  </modules>

  <properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>

  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.2</version>
        <scope>test</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>

  <build>
    <pluginManagement>
      <plugins>
        <plugin>
          <artifactId>maven-surefire-plugin</artifactId>
          <version>3.2.5</version>
        </plugin>
      </plugins>
    </pluginManagement>
  </build>
</project>
```

## Module POMs

- `module-a/pom.xml`: parent `sescam-parent`, artifactId `module-a`, test dependency on `junit-jupiter`.
- `module-b/pom.xml`: parent `sescam-parent`, artifactId `module-b`, dependency on `module-a` (same version) and test dependency on `junit-jupiter`.

## Code

- `module-a`: interface `es.uclm.sescam.modulea.api.Greeter` with `String greet(String name)`, and an implementation in a separate `internal` package.
- `module-b`: a class that receives a `Greeter` and calls it, plus one JUnit 5 test that uses a simple implementation of the interface and asserts the result.

## CI workflow

```yaml
name: CI
on:
  pull_request:
    branches: [develop, main]
  push:
    branches: [develop]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
          cache: maven
      - name: Build and test
        run: mvn -B verify
```

## Procedure

1. The administrator pushes the skeleton, the parent POM, both modules and the workflow to `develop` — the only allowed initial push, before protection is enabled.
2. Enable branch protection and require the CI check.
3. Developer 1 creates the issue *Add module-b test* and the branch `feature/1-module-b-test`.
4. Developer 1 changes the test, runs `mvn -B verify` locally and pushes.
5. Developer 1 opens a PR into `develop` with `Closes #1`.
6. CI runs and passes. Developer 2 reviews and approves. **Developer 1 does not merge their own PR**; another member merges.
7. Verify that the issue closed and the board moved it to Done.
8. **Negative test:** open a PR with a deliberately failing test and confirm the merge button is blocked. Try a direct push to `develop` and confirm it is rejected.
9. **Release rehearsal:** create `release/0.1.0` from `develop`, merge into `main`, tag `v0.1.0`, merge back into `develop`.
10. Every other team member clones and runs `mvn -B verify` successfully on their own machine.

## Success criteria

- Multi-module build passes locally for all six members and in CI.
- Direct pushes to protected branches are rejected.
- A failing build blocks merge.
- The full chain works: issue → branch → PR → review → merge → closed issue → board update.
- Tag `v0.1.0` exists on `main` and `develop` contains the release changes.
- An OpenCode session reads `AGENTS.md` and produces a change on a feature branch that is reviewed like any other PR.

## After the test passes

`module-a` and `module-b` are replaced by the first `radio-*` modules and `radio-app` in Iteration 1 (D-13, D-19), and `ArchitectureTest` moves to `radio-app`. The parent POM, the CI workflow and the test procedure do not change.

## Local setup checklist (every member)

1. Git installed, name and email configured, credential manager or SSH key ready for GitHub.
2. JDK installed (17 as the working assumption, to confirm in `DECISIONS.md`).
3. Apache Maven installed and `mvn -v` works.
4. Eclipse (course-required) with Maven support, and Visual Paradigm.
5. OpenCode installed and configured with the team's chosen model; the same `AGENTS.md` for everyone.
6. Clone the repository and check out `develop`.
