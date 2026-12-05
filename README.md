# workflows

Zentrale, wiederverwendbare GitHub-Actions-Workflows für alle Repos unter `Timonso-1`.
Änderungen hier wirken sofort in allen Repos, die `@main` einbinden.

## Workflows

| Datei | Zweck |
|---|---|
| `gradle.yml` | Gradle-Build (Paper, Velocity, Fabric, Kotlin, Android), Snapshot- und Tag-Releases, optional Maven-Publish |
| `release.yml` | GitHub-Release aus einem Build-Artefakt (rollierendes `snapshot` oder Tag-Release) |
| `node.yml` | Node/Next.js: `lint`, `typecheck`, `test`, `build` – jeweils nur, wenn das Script existiert |
| `python.yml` | Python: Installation, Syntax-Check, ruff, pytest |
| `dependabot-automerge.yml` | Merged Dependabot-PRs (Standard: nur Patch-Updates), sobald die CI grün ist, und startet danach `ci.yml` auf dem Ziel-Branch neu |

## Release-Verhalten (`gradle.yml`)

| Ereignis | Ergebnis |
|---|---|
| Pull Request | Build und Tests |
| Push auf den Default-Branch | Build + Pre-Release `snapshot` mit den JARs (wird bei jedem Push ersetzt) |
| Tag `v1.2.3` | Build mit `-Pversion=1.2.3` + GitHub-Release mit Release Notes |
| `maven-publish: true` | Zusätzlich `./gradlew publish` – Snapshot auf dem Default-Branch, Release beim Tag |

Release erstellen:

```bash
git tag v1.0.0
git push origin v1.0.0
```

### Maven (repo.timonso.de)

Für `maven-publish: true` im Projekt-Repo die Secrets `MAVEN_USER` und `MAVEN_TOKEN` anlegen
(alternativ funktionieren die bestehenden `SWELL_REPO_USER`/`SWELL_REPO_TOKEN`).
Das Projekt muss selbst einen `publishing`-Block mit Repository haben; `-SNAPSHOT`-Versionen gehen nach
`/snapshots`, alle anderen nach `/releases`.

## Einbinden

Vorlagen liegen in [`templates/`](templates). Minimalbeispiel für Gradle:

```yaml
jobs:
  ci:
    uses: Timonso-1/workflows/.github/workflows/gradle.yml@main
    permissions:
      contents: write
    secrets: inherit
    with:
      java-version: "25"
```

### Wichtige Inputs `gradle.yml`

| Input | Standard | Beschreibung |
|---|---|---|
| `java-version` | `25` | JDK für den Build |
| `working-directory` | `.` | Ordner mit `gradlew` |
| `build-task` | `build` | Gradle-Task(s) |
| `artifacts` | `build/libs/*.jar */build/libs/*.jar` | Dateien für das Release |
| `artifact-exclude` | `-plain/-sources/-javadoc/-dev` | Ausgeschlossene Dateien (Regex) |
| `prefer-shadow` | `true` | Gibt es `-all.jar`, werden nur diese veröffentlicht |
| `snapshot-release` | `true` | Pre-Release `snapshot` auf dem Default-Branch |
| `github-release` | `true` | Release bei Tag `v*` |
| `maven-publish` | `false` | Maven-Publish ausführen |
| `publish-command` | – | Eigener Publish-Befehl (z. B. für mehrere Builds) |

### Wichtige Inputs `node.yml`

| Input | Standard | Beschreibung |
|---|---|---|
| `node-version` | `22` | Node-Version |
| `scripts` | `lint typecheck test build` | Auszuführende npm-Scripts |
| `build-env` | – | `KEY=VALUE` pro Zeile, z. B. Dummy-Werte für `next build` |
| `apt-packages` | – | Zusätzliche Systempakete |
| `github-token` | `false` | `GITHUB_TOKEN` für GitHub-API-Aufrufe im Build bereitstellen |

## Hinweise

- Dieses Repo ist öffentlich, damit auch private Repos die Workflows aufrufen können.
- Auto-Merge greift nur bei Dependabot-PRs und erst nachdem der CI-Job erfolgreich war.
