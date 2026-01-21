# ekctl Command Reference

Complete reference for all ekctl commands.

## Alias Commands

Manage friendly names for calendars and reminder lists.

### Set an alias
```bash
ekctl alias set <name> <calendar_or_list_id>
```

**Examples:**
```bash
ekctl alias set work "CA513B39-1659-4359-8FE9-0C2A3DCEF153"
ekctl alias set groceries "E30AE972-8F29-40AF-BFB9-E984B98B08AB"
```

**Output:**
```json
{
  "status": "success",
  "message": "Alias 'work' set successfully",
  "alias": {
    "name": "work",
    "id": "CA513B39-1659-4359-8FE9-0C2A3DCEF153"
  }
}
```

### List all aliases
```bash
ekctl alias list
```

**Output:**
```json
{
  "aliases": [
    { "name": "groceries", "id": "E30AE972-8F29-40AF-BFB9-E984B98B08AB" },
    { "name": "work", "id": "CA513B39-1659-4359-8FE9-0C2A3DCEF153" }
  ],
  "count": 2,
  "configPath": "/Users/you/.ekctl/config.json",
  "status": "success"
}
```

### Remove an alias
```bash
ekctl alias remove <name>
```

---

## Calendar Commands

### List all calendars
```bash
ekctl list calendars
```

Returns both event calendars and reminder lists.

**Output:**
```json
{
  "calendars": [
    {
      "id": "CA513B39-1659-4359-8FE9-0C2A3DCEF153",
      "title": "Work",
      "type": "event",
      "source": "iCloud",
      "color": "#0088FF",
      "allowsModifications": true
    },
    {
      "id": "E30AE972-8F29-40AF-BFB9-E984B98B08AB",
      "title": "Grocery",
      "type": "reminder",
      "source": "iCloud",
      "color": "#F6CE32",
      "allowsModifications": true
    }
  ],
  "status": "success"
}
```

**Key fields:**
- `type`: Either `"event"` (calendar) or `"reminder"` (reminder list)
- `allowsModifications`: Whether you can add/edit/delete items

---

## Event Commands

### List events
```bash
ekctl list events --calendar <id_or_alias> --from <ISO8601> --to <ISO8601>
```

**Required flags:**
- `--calendar`: Calendar ID or alias
- `--from`: Start date (ISO 8601)
- `--to`: End date (ISO 8601)

**Examples:**
```bash
# Using alias
ekctl list events --calendar work --from "2026-01-01T00:00:00Z" --to "2026-01-31T23:59:59Z"

# Using ID
ekctl list events --calendar "CA513B39-1659-4359-8FE9-0C2A3DCEF153" --from "2026-01-01T00:00:00Z" --to "2026-01-31T23:59:59Z"
```

**Output:**
```json
{
  "count": 2,
  "events": [
    {
      "id": "ABC123:DEF456",
      "title": "Team Meeting",
      "calendar": {
        "id": "CA513B39-1659-4359-8FE9-0C2A3DCEF153",
        "title": "Work"
      },
      "startDate": "2026-01-15T09:00:00Z",
      "endDate": "2026-01-15T10:00:00Z",
      "location": "Conference Room A",
      "notes": "Weekly sync meeting",
      "allDay": false,
      "hasAlarms": true,
      "hasRecurrenceRules": false
    }
  ],
  "status": "success"
}
```

### Show event details
```bash
ekctl show event <event_id>
```

### Add event
```bash
ekctl add event \
  --calendar <id_or_alias> \
  --title "<title>" \
  --start <ISO8601> \
  --end <ISO8601> \
  [--location "<location>"] \
  [--notes "<notes>"] \
  [--all-day]
```

**Required flags:**
- `--calendar`: Calendar ID or alias
- `--title`: Event title
- `--start`: Start date/time (ISO 8601)
- `--end`: End date/time (ISO 8601)

**Optional flags:**
- `--location`: Event location
- `--notes`: Event notes/description
- `--all-day`: Mark as all-day event

**Examples:**
```bash
# Basic event
ekctl add event \
  --calendar work \
  --title "Lunch Meeting" \
  --start "2026-01-15T12:00:00Z" \
  --end "2026-01-15T13:00:00Z"

# Event with all options
ekctl add event \
  --calendar work \
  --title "Project Review" \
  --start "2026-01-15T14:00:00Z" \
  --end "2026-01-15T15:30:00Z" \
  --location "Building 2, Room 301" \
  --notes "Bring Q1 reports"

# All-day event
ekctl add event \
  --calendar personal \
  --title "Vacation" \
  --start "2026-01-20T00:00:00Z" \
  --end "2026-01-21T00:00:00Z" \
  --all-day
```

**Output:**
```json
{
  "status": "success",
  "message": "Event created successfully",
  "event": {
    "id": "NEW123:EVENT456",
    "title": "Lunch Meeting",
    "calendar": {
      "id": "CA513B39-1659-4359-8FE9-0C2A3DCEF153",
      "title": "Work"
    },
    "startDate": "2026-01-15T12:00:00Z",
    "endDate": "2026-01-15T13:00:00Z",
    "location": null,
    "notes": null,
    "allDay": false
  }
}
```

### Delete event
```bash
ekctl delete event <event_id>
```

**Output:**
```json
{
  "status": "success",
  "message": "Event 'Team Meeting' deleted successfully",
  "deletedEventID": "ABC123:DEF456"
}
```

---

## Reminder Commands

### List reminders
```bash
ekctl list reminders --list <id_or_alias> [--completed <true|false>]
```

**Required flags:**
- `--list`: Reminder list ID or alias

**Optional flags:**
- `--completed`: Filter by completion status (`true`, `false`, or omit for all)

**Examples:**
```bash
# All reminders
ekctl list reminders --list personal

# Only incomplete
ekctl list reminders --list personal --completed false

# Only completed
ekctl list reminders --list personal --completed true
```

**Output:**
```json
{
  "count": 2,
  "reminders": [
    {
      "id": "REM123-456-789",
      "title": "Buy groceries",
      "list": {
        "id": "4E367C6F-354B-4811-935E-7F25A1BB7D39",
        "title": "Personal"
      },
      "dueDate": "2026-01-20T17:00:00Z",
      "completed": false,
      "priority": 0,
      "notes": null
    }
  ],
  "status": "success"
}
```

### Show reminder details
```bash
ekctl show reminder <reminder_id>
```

### Add reminder
```bash
ekctl add reminder \
  --list <id_or_alias> \
  --title "<title>" \
  [--due <ISO8601>] \
  [--priority <0-9>] \
  [--notes "<notes>"]
```

**Required flags:**
- `--list`: Reminder list ID or alias
- `--title`: Reminder title

**Optional flags:**
- `--due`: Due date/time (ISO 8601)
- `--priority`: Priority level (0=none, 1=high, 5=medium, 9=low)
- `--notes`: Additional notes

**Examples:**
```bash
# Simple reminder
ekctl add reminder --list personal --title "Call the dentist"

# With due date
ekctl add reminder \
  --list personal \
  --title "Submit expense report" \
  --due "2026-01-25T09:00:00Z"

# With priority and notes
ekctl add reminder \
  --list groceries \
  --title "Buy milk" \
  --due "2026-01-16T10:00:00Z" \
  --priority 1 \
  --notes "Check expiration date"
```

**Output:**
```json
{
  "status": "success",
  "message": "Reminder created successfully",
  "reminder": {
    "id": "NEWREM-123-456",
    "title": "Submit expense report",
    "list": {
      "id": "4E367C6F-354B-4811-935E-7F25A1BB7D39",
      "title": "Personal"
    },
    "dueDate": "2026-01-25T09:00:00Z",
    "completed": false,
    "priority": 0,
    "notes": null
  }
}
```

### Complete reminder
```bash
ekctl complete reminder <reminder_id>
```

**Output:**
```json
{
  "status": "success",
  "message": "Reminder 'Buy groceries' marked as completed",
  "reminder": {
    "id": "REM123-456-789",
    "title": "Buy groceries",
    "completed": true,
    "completionDate": "2026-01-21T10:30:00Z"
  }
}
```

### Delete reminder
```bash
ekctl delete reminder <reminder_id>
```

---

## Help Commands

Get help for any command:
```bash
ekctl --help
ekctl list --help
ekctl add event --help
ekctl alias --help
```

Check version:
```bash
ekctl --version
```
