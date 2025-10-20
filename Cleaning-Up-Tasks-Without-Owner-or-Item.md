## Overview

This PR implements a Python CLI script to identify and remove faulty tasks that were created without an owner (`assigned_to`) and/or without an associated item. These tasks were generated due to an application bug and need to be cleaned up from the system.

## Problem

Due to a bug in the application, tasks were created that don't meet the expected requirements:
- Some tasks have no owner (assigned_to is NULL)
- Some tasks have no associated item (item is NULL)
- Some tasks have neither owner nor item

These invalid tasks need to be identified and removed while ensuring valid tasks remain untouched.

## Solution

Implemented a comprehensive Python CLI script (`cleanup_tasks.py`) that:

1. **Identifies faulty tasks** using Django ORM queries:
   - Tasks without owner: `Task.objects.filter(assigned_to__isnull=True)`
   - Tasks without item: `Task.objects.filter(item__isnull=True)`
   - Combined with OR logic to catch tasks with either or both issues

2. **Safely deletes identified tasks** using Django transactions:
   - Atomic operations with rollback on errors
   - Preserves related objects (Users, Items, Tags)
   - User confirmation required before deletion

3. **Provides detailed output**:
   - Summary of identified tasks (count and details)
   - Summary of deleted tasks
   - Error reporting if issues occur

4. **Includes robust error handling**:
   - Try-catch blocks for all critical operations
   - Logging to both console and log files
   - Graceful degradation on non-critical errors

## Key Features

- 🔍 **Dry-run mode** (`--dry-run`) - Preview tasks without deleting them
- 🎯 **Flexible filtering** - Filter by `--no-owner-only` or `--no-item-only`
- 📝 **Verbose logging** (`--verbose`) - Show detailed task information
- 🔒 **Safe execution** - User confirmation + transaction rollback
- 📊 **Comprehensive output** - Detailed summary of all actions

## Usage

```bash
# Preview tasks that would be deleted (recommended first step)
python cleanup_tasks.py --dry-run

# Delete tasks without owner and/or item
python cleanup_tasks.py

# Only delete tasks without owner
python cleanup_tasks.py --no-owner-only

# Only delete tasks without item
python cleanup_tasks.py --no-item-only

# Enable verbose logging for detailed output
python cleanup_tasks.py --verbose
```

## Testing

Added comprehensive test suite with 7 unit tests covering:
- Task identification (without owner)
- Task identification (without item)
- Task identification (without owner OR item)
- Task deletion functionality
- Related object preservation
- Edge cases (empty database, GitHub integration)

**All tests passing:** ✅ 7/7

```bash
python manage.py test main.test_task_cleanup
```

## Security

- ✅ CodeQL scan: **0 vulnerabilities** found
- ✅ No SQL injection risks (Django ORM)
- ✅ Safe transaction handling
- ✅ No hardcoded credentials

## Documentation

Added three comprehensive documentation files:
- **`TASK_CLEANUP_GUIDE.md`** - Complete user guide in German with examples and troubleshooting
- **`TASK_CLEANUP_IMPLEMENTATION.md`** - Technical implementation details and acceptance criteria verification
- **`TASK_CLEANUP_QUICKREF.md`** - Quick reference command cheat sheet

## Files Added

- `cleanup_tasks.py` - Main CLI script (304 lines)
- `main/test_task_cleanup.py` - Unit tests (294 lines)
- `create_test_tasks.py` - Test data generator for validation
- `TASK_CLEANUP_GUIDE.md` - User documentation
- `TASK_CLEANUP_IMPLEMENTATION.md` - Implementation summary
- `TASK_CLEANUP_QUICKREF.md` - Quick reference

## Example Output

```
================================================================================
Task Cleanup Script
Started at: 2025-10-19T22:25:30.748905
================================================================================
Step 1: Identifying tasks to cleanup...
Found 3 task(s) to cleanup

Step 2: Task Summary
================================================================================
  Tasks Identified for Cleanup
================================================================================

Task ID: a30b8f3a-5fd9-4f6e-a07d-f4bfa24cb37c
  Title: Invalid Task - No Owner and No Item
  Status: new
  Has Owner: No
  Has Item: No
  Created At: 2025-10-19 22:24:28.897181+00:00

[...more tasks...]

Step 3: Deleting tasks...
Successfully deleted 3 tasks

================================================================================
Cleanup Results:
  Tasks identified: 3
  Tasks deleted: 3
  No errors encountered
================================================================================
Cleanup completed successfully!
```

## Acceptance Criteria ✅

All acceptance criteria from the original issue have been met:

1. ✅ CLI tool implemented in Python
2. ✅ Identifies all tasks without owner and/or item
3. ✅ Removes all identified tasks from the system
4. ✅ Provides action summary (identified count, deleted count)
5. ✅ Error handling with appropriate error messages

## Recommendation

Before running in production:
1. Create a database backup
2. Run with `--dry-run` flag first to preview changes
3. Review the output carefully
4. Execute the actual cleanup: `python cleanup_tasks.py`

<!-- START COPILOT CODING AGENT SUFFIX -->



<details>

<summary>Original prompt</summary>

> 
> ----
> 
> *This section details on the original issue you should resolve*
> 
> <issue_title>"Entwicklung eines Python CLI-Scripts zur Bereinigung fehlerhafter Tasks"</issue_title>
> <issue_description>Titel: Erstellung eines Python CLI-Scripts zur Entfernung von Tasks ohne Owner oder/und Item
> 
> Beschreibung:
> Wir benötigen die Entwicklung eines Python CLI-Scripts, das sämtliche Tasks identifiziert und löscht, welche keinen Owner und/oder kein Item zugeordnet haben. Aufgrund eines Fehlers in der Anwendung sind solche Tasks entstanden, die nicht den erwarteten Anforderungen entsprechen und daher entfernt werden müssen.
> 
> Akzeptanzkriterien:
> 1. Das Script ist als CLI-Tool implementiert und in Python geschrieben.
> 2. Das Script identifiziert alle Tasks, welchen kein Owner und/oder kein Item zugeordnet ist.
> 3. Das Script entfernt alle identifizierten Tasks aus dem System.
> 4. Das Script gibt eine Zusammenfassung der Aktionen aus (Anzahl der identifizierten Tasks, Anzahl der gelöschten Tasks).
> 5. Das Script sollte Fehler abfangen und entsprechende Meldungen ausgeben, falls Probleme bei der Identifizierung oder Löschung der Tasks auftreten.
> 
> Bitte beachten Sie, dass das Script gründlich getestet werden muss, um sicherzustellen, dass nur die intendierten Tasks gelöscht werden und keine unbeabsichtigten Seiteneffekte auftreten.</issue_description>
> 
> ## Comments on the Issue (you are @copilot in this section)
> 
> <comments>
> </comments>
> 


</details>

Fixes gdsanger/IdeaGraph-v1 #164