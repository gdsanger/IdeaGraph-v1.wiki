## Übersicht

Dieses PR implementiert ein vollständiges System zur automatischen Synchronisation zwischen GitHub Issues/Pull Requests und IdeaGraph Tasks, einschließlich ChromaDB-Integration für semantische Suche.

## Problem

Es wurde ein automatisiertes System benötigt, das:
- GitHub Issues überwacht und den Status synchronisiert
- Task-Status auf "Erledigt" setzt, wenn das zugehörige GitHub Issue geschlossen wird
- Issue- und PR-Beschreibungen in ChromaDB mit umfassenden Metadaten speichert
- Als CLI-Tool oder Cron Job ausgeführt werden kann

## Lösung

### Hauptkomponenten

#### 1. GitHub Issue Sync Service (`core/services/github_issue_sync_service.py`)
Ein neuer Service, der:
- Alle Tasks mit verknüpften GitHub Issues findet
- Den Status jedes Issues über die GitHub API prüft
- Task-Status automatisch aktualisiert, wenn Issues geschlossen werden
- Issue- und PR-Daten in ChromaDB mit Embeddings speichert
- Semantische Suche über Issues und PRs ermöglicht

```python
# Beispiel-Verwendung
service = GitHubIssueSyncService()
result = service.sync_tasks_with_github_issues()
# Aktualisiert alle Tasks und synchronisiert mit ChromaDB
```

#### 2. Erweiterte GitHub Service (`core/services/github_service.py`)
Neue Methoden für Pull Request Unterstützung:
- `get_pull_request(pr_number)` - Abrufen eines einzelnen PRs
- `list_pull_requests(state, per_page, page)` - Auflisten von PRs mit Filterung

#### 3. CLI Tool (`sync_github_issues.py`)
Ausführbares Python-Skript mit umfassenden Optionen:
```bash
# Standard-Ausführung
python sync_github_issues.py

# Mit spezifischem Repository
python sync_github_issues.py --owner gdsanger --repo IdeaGraph-v1

# Mit verbose Logging
python sync_github_issues.py --verbose

# Dry Run für Tests
python sync_github_issues.py --dry-run
```

### ChromaDB Integration

Die neue Collection `GitHubIssues` speichert Issues und PRs mit folgenden Metadaten:

**Für Issues:**
- `type`: "issue"
- `github_issue_id`: Issue-Nummer
- `github_issue_title`: Titel des Issues
- `github_issue_state`: Status (open/closed)
- `task_id`: UUID des verknüpften Tasks
- `task_title`: Titel des Tasks
- `task_tags`: Komma-getrennte Tags
- `item_id`: UUID des Items
- `item_title`: Titel des Items

**Für Pull Requests:**
- Alle Issue-Felder plus:
- `type`: "pull_request"
- `pr_merged`: Merge-Status
- `pr_mergeable`: Mergeable-Status

### Cron Job Support

Enthält 10 vorkonfigurierte Cron-Beispiele:
```cron
# Stündliche Synchronisation
0 * * * * cd /path/to/IdeaGraph-v1 && python sync_github_issues.py >> logs/sync_github.log 2>&1

# Alle 15 Minuten für aktive Entwicklung
*/15 * * * * cd /path/to/IdeaGraph-v1 && python sync_github_issues.py >> logs/sync_github.log 2>&1
```

## Features

- ✅ **Automatische Task-Status-Aktualisierung**: Setzt Tasks auf "Erledigt" wenn Issues geschlossen werden
- ✅ **ChromaDB Speicherung**: Vollständige Metadaten für semantische Suche
- ✅ **Pull Request Support**: PRs werden analog zu Issues behandelt
- ✅ **Fehlertoleranz**: Einzelne Fehler stoppen nicht die gesamte Synchronisation
- ✅ **Umfassendes Logging**: Detaillierte Logs und Zusammenfassungen
- ✅ **Flexible Konfiguration**: Via Kommandozeile, Umgebungsvariablen oder DB-Settings
- ✅ **Semantische Suche**: Embeddings ermöglichen natürlichsprachliche Suche

## Tests

7 umfassende Unit Tests hinzugefügt:
- ✅ Service-Initialisierung
- ✅ Issue-Synchronisation zu ChromaDB
- ✅ Pull Request-Synchronisation zu ChromaDB
- ✅ Task-Status-Aktualisierung bei geschlossenen Issues
- ✅ Semantische Suche
- ✅ PR-Abruf über GitHub API
- ✅ PR-Auflistung über GitHub API

Alle Tests bestehen ✅

## Sicherheit

- ✅ CodeQL Security Scan durchgeführt - 0 Schwachstellen gefunden
- ✅ API-Keys sicher in Datenbank gespeichert
- ✅ Keine sensiblen Daten in Logs
- ✅ Fehlerbehandlung überall implementiert

## Dokumentation

Umfassende Dokumentation hinzugefügt:
1. **GITHUB_SYNC_GUIDE.md** (228 Zeilen) - Vollständige Anleitung
2. **GITHUB_SYNC_IMPLEMENTATION.md** (253 Zeilen) - Technische Details
3. **GITHUB_SYNC_QUICKREF.md** (126 Zeilen) - Schnellreferenz
4. **cron_examples.txt** (111 Zeilen) - Cron-Konfigurationen

## Beispiel-Ausgabe

```
================================================================================
GitHub Issues and Tasks Synchronization
Started at: 2025-10-19T19:17:23.897Z
================================================================================
Initializing GitHub Issue Sync Service...
Starting synchronization...
Syncing issue #42 to ChromaDB: Fix authentication bug
Task abc-123-def marked as done (GitHub issue #42 closed)
================================================================================
Synchronization Results:
  Tasks checked: 15
  Tasks updated: 3
  Issues synced to ChromaDB: 10
  Pull Requests synced to ChromaDB: 5
  No errors encountered
================================================================================
Synchronization completed successfully!
```

## Breaking Changes

Keine - alle Änderungen sind additiv.

## Anforderungen

Erforderliche Settings in der Datenbank:
- `github_api_enabled = True`
- `github_token` (GitHub Personal Access Token)
- `chroma_api_key`, `chroma_database`, `chroma_tenant`
- `openai_api_enabled = True`, `openai_api_key`

## Statistik

- **Hinzugefügt**: 1,970+ Zeilen Code und Dokumentation
- **Tests**: 7 neue Tests, alle bestehend
- **Sicherheit**: 0 Schwachstellen
- **Dokumentation**: 4 neue Dokumentationsdateien

Dieses Feature ist produktionsbereit und erfüllt vollständig alle Anforderungen aus dem ursprünglichen Issue.

<!-- START COPILOT CODING AGENT SUFFIX -->



<details>

<summary>Original prompt</summary>

> 
> ----
> 
> *This section details on the original issue you should resolve*
> 
> <issue_title>"Entwicklung eines Python-Skripts zur Synchronisation und Überwachung von GitHub-Issues und Tasks"</issue_title>
> <issue_description>Titel: Implementierung eines CLI / Cron Script / Job zur Überwachung und Synchronisation von GitHub-Issues und Tasks
> 
> Beschreibung:
> 
> Zur Verbesserung unserer Arbeitsabläufe benötigen wir ein Python-Skript, das als Hintergrundjob läuft und regelmäßig den Status von GitHub-Issues überprüft. Wenn ein Issue auf GitHub geschlossen wird, muss das entsprechende Task in unserer eigenen Aufgabenverwaltung auf den Status "Erledigt" gesetzt werden.
> 
> Zusätzlich zu dieser Hauptfunktionalität bitten wir um Implementierung folgender Features:
> 
> 1. Das Skript soll die Beschreibung des GitHub-Issues abrufen und in unserer ChromaDB in der Collection `GitHubIssues` speichern. Zu den Metadaten in der ChromaDB sollen folgende Informationen hinzugefügt werden:
>     - UUID des Tasks, der zum Issue gehört
>     - Titel des Tasks
>     - UUID des Items vom Task
>     - Titel des Items
>     - Tags des Tasks
>     - Titel des GitHub-Issues
>     - ID des GitHub-Issues
>     - Vermerk, dass es sich um ein Issue handelt
> 
> 2. Zu jedem Issue gibt es in der Regel auch einen Pull-Request, welcher Informationen zur Umsetzung, zu Breaking Changes, Konfigurationshinweisen usw. enthält. Diese Pull-Requests sollen ebenfalls in der ChromaDB/GitHubIssues gespeichert werden, analog zu den Issues, aber mit dem Vermerk, dass es sich um einen Pull-Request handelt.
> 
> Bitte beachten Sie bei der Implementierung, dass alle Operationen fehlertolerant und mit geeigneten Fehlermeldungen versehen sein sollten. Der genaue Zeitplan für die regelmäßige Überprüfung sollte konfigurierbar sein.</issue_description>
> 
> ## Comments on the Issue (you are @copilot in this section)
> 
> <comments>
> </comments>
> 


</details>

Fixes gdsanger/IdeaGraph-v1#149

<!-- START COPILOT CODING AGENT TIPS -->
---

✨ Let Copilot coding agent [set things up for you](https://github.com/gdsanger/IdeaGraph-v1/issues/new?title=✨+Set+up+Copilot+instructions&body=Configure%20instructions%20for%20this%20repository%20as%20documented%20in%20%5BBest%20practices%20for%20Copilot%20coding%20agent%20in%20your%20repository%5D%28https://gh.io/copilot-coding-agent-tips%29%2E%0A%0A%3COnboard%20this%20repo%3E&assignees=copilot) — coding agent works faster and does higher quality work when set up for your repo.
